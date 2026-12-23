[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EFS-Volume in einen Fargate-Task einbinden

**Dienst:** ECS, EFS · **Stichwörter:** ecs, fargate, efs, volume, mountpoints, efsVolumeConfiguration, mount target, nfs, port 2049, persistente daten, gemeinsamer speicher, ResourceInitializationError, failed to invoke EFS utils

## Ziel
Der Container sieht unter `/daten` ein EFS-Dateisystem. Die Dateien bleiben, wenn der Task endet.

## Voraussetzungen
- Cluster `webshop-cluster` und Rolle `ecsTaskExecutionRole`: [Cluster und Task Definition](cluster-und-task-definition-fargate.md).
- VPC `10.0.0.0/16` mit DNS eingeschaltet, öffentliche Subnetze `10.0.1.0/24` und `10.0.2.0/24`: [Eigene VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. EC2 → **Security Groups** → `efs-task-sg` anlegen, inbound leer.
2. `efs-sg` anlegen, inbound **NFS** (2049), Source `efs-task-sg`.
3. EFS → **Create file system** → Name `task-daten`, deine VPC → **Customize**.
4. **File system settings** → **Next**.
5. **Network access**: bei jeder AZ die Security Group durch `efs-sg` ersetzen → **Next**.
6. Policy leer lassen → **Next** → **Create**.
7. ECS → **Task definitions** → Definition öffnen → **Create new revision** → **Storage** → **Add volume**.
8. **Volume name** `daten`, **Volume type** **EFS**, **File system ID** wählen.
9. **Advanced configurations** → **Transit encryption** anhaken.
10. **Add mount point** → Container wählen, **Source volume** `daten`, **Container path** `/daten` → **Create**.
11. Task oder Service mit `efs-task-sg` starten.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
VPC_ID=$(aws ec2 describe-vpcs --filters Name=cidr-block,Values=10.0.0.0/16 \
  --query 'Vpcs[0].VpcId' --output text)
PUB_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.1.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
PUB_B=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.2.0/24 \
  --query 'Subnets[0].SubnetId' --output text)

# 1. Security Groups: Port 2049 nur vom Task
TASK_SG=$(aws ec2 create-security-group --group-name efs-task-sg --description "Task mit EFS" \
  --vpc-id $VPC_ID --query GroupId --output text)
EFS_SG=$(aws ec2 create-security-group --group-name efs-sg --description "EFS" \
  --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $EFS_SG \
  --protocol tcp --port 2049 --source-group $TASK_SG

# 2. Dateisystem und ein Mount Target pro AZ
FS_ID=$(aws efs create-file-system --encrypted --tags Key=Name,Value=task-daten \
  --query FileSystemId --output text)
until [ "$(aws efs describe-file-systems --file-system-id $FS_ID \
  --query 'FileSystems[0].LifeCycleState' --output text)" = available ]; do sleep 5; done
for SUBNETZ in $PUB_A $PUB_B; do
  aws efs create-mount-target --file-system-id $FS_ID --subnet-id $SUBNETZ --security-groups $EFS_SG
done
until [ "$(aws efs describe-mount-targets --file-system-id $FS_ID \
  --query 'length(MountTargets[?LifeCycleState==`available`])' --output text)" = 2 ]; do sleep 10; done

# 3. Task Definition mit volumes und mountPoints
aws logs create-log-group --log-group-name /ecs/efs-test
cat > efs-test.json <<EOF
{
  "family": "efs-test",
  "requiresCompatibilities": ["FARGATE"], "networkMode": "awsvpc",
  "cpu": "256", "memory": "512",
  "executionRoleArn": "arn:aws:iam::$KONTO:role/ecsTaskExecutionRole",
  "volumes": [
    { "name": "daten", "efsVolumeConfiguration": { "fileSystemId": "$FS_ID", "transitEncryption": "ENABLED" } }
  ],
  "containerDefinitions": [
    {
      "name": "test",
      "image": "public.ecr.aws/docker/library/alpine:latest",
      "command": ["sh", "-c", "date >> /daten/test.txt; cat /daten/test.txt"],
      "mountPoints": [{ "sourceVolume": "daten", "containerPath": "/daten" }],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": { "awslogs-group": "/ecs/efs-test", "awslogs-region": "$AWS_REGION", "awslogs-stream-prefix": "ecs" }
      }
    }
  ]
}
EOF
aws ecs register-task-definition --cli-input-json file://efs-test.json
```

## Prüfen, ob es geht
Task zweimal nacheinander starten:
```bash
for i in 1 2; do
  TASK=$(aws ecs run-task --cluster webshop-cluster --task-definition efs-test --launch-type FARGATE \
    --network-configuration "awsvpcConfiguration={subnets=[$PUB_A],securityGroups=[$TASK_SG],assignPublicIp=ENABLED}" \
    --query 'tasks[0].taskArn' --output text)
  aws ecs wait tasks-stopped --cluster webshop-cluster --tasks $TASK
done
aws logs tail /ecs/efs-test --since 15m
```
Erwartet: Der zweite Task zeigt zwei Zeilen mit Datum, die erste stammt vom ersten Task.

## Typische Fehler
- `ResourceInitializationError ... EFS`, Timeout → `efs-sg` muss Port 2049 von `efs-task-sg` erlauben, und der Task muss `efs-task-sg` haben.
- Name des Dateisystems wird nicht aufgelöst → DNS hostnames und DNS resolution der VPC einschalten.
- Mount scheitert nur in einer AZ → dort ein Mount Target anlegen.
- `/daten` ist nicht gemountet → `sourceVolume` muss gleich heissen wie `name` im Volume.
- Service nutzt EFS nicht → neue Revision und `efs-task-sg` am Service eintragen.

## Aufräumen
EFS kostet nach gespeicherter Menge.
```bash
aws ecs deregister-task-definition --task-definition efs-test:1
for MT in $(aws efs describe-mount-targets --file-system-id $FS_ID \
  --query 'MountTargets[].MountTargetId' --output text); do
  aws efs delete-mount-target --mount-target-id $MT
done
until [ "$(aws efs describe-mount-targets --file-system-id $FS_ID \
  --query 'length(MountTargets)' --output text)" = 0 ]; do sleep 10; done
aws efs delete-file-system --file-system-id $FS_ID
aws ec2 delete-security-group --group-id $EFS_SG
aws ec2 delete-security-group --group-id $TASK_SG
aws logs delete-log-group --log-group-name /ecs/efs-test
```

## Mehr dazu
- [AWS: EFS in der Task Definition](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specify-efs-config.html)
- [AWS: EFS mit ECS, Hinweise](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/efs-volumes.html)
- [Einmaligen Task starten](einmaligen-task-starten.md)
