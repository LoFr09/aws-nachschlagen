[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Task Role: Container darf auf AWS-Dienste zugreifen

**Dienst:** ECS, IAM · **Stichwörter:** ecs, fargate, task role, taskRoleArn, execution role, AccessDenied, Unable to locate credentials, ecs-tasks.amazonaws.com, s3 aus container, iam:PassRole

## Ziel
Ein Container listet einen S3-Bucket auf. Die Rechte kommen aus der Task Role `s3-leser-rolle`.

| Rolle | Wofür |
|---|---|
| Task Role | dein Code im Container (S3, DynamoDB, SQS …) |
| Execution Role | ECS selbst (Image ziehen, Logs, Secrets) |

## Voraussetzungen
- Cluster `webshop-cluster` und Rolle `ecsTaskExecutionRole`: [Cluster und Task Definition](cluster-und-task-definition-fargate.md).
- VPC mit öffentlichem Subnetz `10.0.1.0/24`: [Eigene VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON** → Policy aus CLI-Schritt 2, `$BUCKET` durch deinen Bucket ersetzen → Name `s3-leser`.
2. IAM → **Roles** → **Create role** → **AWS service** → **Elastic Container Service** → **Elastic Container Service Task**.
3. Policy `s3-leser` anhaken → Name `s3-leser-rolle` → **Create role**.
4. ECS → **Task definitions** → deine Definition öffnen → **Create new revision**.
5. **Task role** = `s3-leser-rolle` → **Create**.
6. Service auf die neue Revision umstellen: [Neues Image ausrollen](neues-image-ausrollen.md).

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=task-rolle-test-$KONTO

# 1. Testbucket mit einer Datei
aws s3 mb s3://$BUCKET
echo hallo | aws s3 cp - s3://$BUCKET/hallo.txt

# 2. Trust Policy und Rechte
cat > trust-ecs.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "ecs-tasks.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
cat > s3-leser.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::$BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::$BUCKET/*" }
  ]
}
EOF
aws iam create-role --role-name s3-leser-rolle --assume-role-policy-document file://trust-ecs.json
aws iam put-role-policy --role-name s3-leser-rolle --policy-name s3-leser \
  --policy-document file://s3-leser.json

# 3. Task Definition mit taskRoleArn
aws logs create-log-group --log-group-name /ecs/s3-leser
cat > s3-leser-task.json <<EOF
{
  "family": "s3-leser",
  "requiresCompatibilities": ["FARGATE"], "networkMode": "awsvpc",
  "cpu": "256", "memory": "512",
  "executionRoleArn": "arn:aws:iam::$KONTO:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::$KONTO:role/s3-leser-rolle",
  "containerDefinitions": [
    {
      "name": "cli",
      "image": "public.ecr.aws/aws-cli/aws-cli:latest",
      "command": ["s3", "ls", "s3://$BUCKET"],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": { "awslogs-group": "/ecs/s3-leser", "awslogs-region": "$AWS_REGION", "awslogs-stream-prefix": "ecs" }
      }
    }
  ]
}
EOF
aws ecs register-task-definition --cli-input-json file://s3-leser-task.json
sleep 10

# 4. Einmal starten. Ohne securityGroups gilt die Default-SG, ausgehend offen.
PUB_A=$(aws ec2 describe-subnets --filters Name=cidr-block,Values=10.0.1.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
TASK=$(aws ecs run-task --cluster webshop-cluster --task-definition s3-leser \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$PUB_A],assignPublicIp=ENABLED}" \
  --query 'tasks[0].taskArn' --output text)
aws ecs wait tasks-stopped --cluster webshop-cluster --tasks $TASK
```

## Prüfen, ob es geht
```bash
aws ecs describe-tasks --cluster webshop-cluster --tasks $TASK --query 'tasks[0].containers[0].exitCode'
aws logs tail /ecs/s3-leser --since 10m
```
Erwartet: Exit Code `0`, im Log steht `hallo.txt`.

## Typische Fehler
- `AccessDenied` im Log → Recht an die Task Role hängen, nicht an die Execution Role.
- `Unable to locate credentials` → `taskRoleArn` fehlt, neue Revision mit Task Role anlegen.
- Rolle erscheint in der Konsole nicht zur Auswahl → Trust Policy auf `ecs-tasks.amazonaws.com` stellen.
- Service hat die Rolle nicht → Service auf die neue Revision umstellen.
- `not authorized to perform: iam:PassRole` → deinem Benutzer das Recht geben: [iam:PassRole](../../Policy/iam/iam-passrole.md).

## Aufräumen
```bash
aws ecs deregister-task-definition --task-definition s3-leser:1
aws iam delete-role-policy --role-name s3-leser-rolle --policy-name s3-leser
aws iam delete-role --role-name s3-leser-rolle
aws logs delete-log-group --log-group-name /ecs/s3-leser
aws s3 rb s3://$BUCKET --force
```

## Mehr dazu
- [AWS: Task IAM Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)
- [Policy: Task Role für S3](../../Policy/ecs/ecs-task-role-s3.md)
- [Secret in ECS-Task](../secrets-manager/secret-in-ecs-task.md)
