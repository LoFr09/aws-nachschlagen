[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Einmaligen Task starten (run-task)

**Dienst:** ECS · **Stichwörter:** ecs, fargate, run-task, standalone task, einmaliger task, job, batch, migration, command override, overrides, exit code, tasks-stopped

## Ziel
Ein Container läuft einmal, macht seine Arbeit und stoppt. Kein Service, kein Neustart.

## Voraussetzungen
- Cluster `webshop-cluster` und Rolle `ecsTaskExecutionRole`: [Cluster und Task Definition](cluster-und-task-definition-fargate.md).
- VPC mit öffentlichem Subnetz `10.0.1.0/24`: [Eigene VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. ECS → **Clusters** → `webshop-cluster` → Tab **Tasks** → **Run task**.
2. **Compute options** → **Launch type** → **FARGATE**.
3. **Task definition** `einmal-job` (anlegen: CLI-Schritt 1), **Desired tasks** `1`.
4. **Networking** aufklappen → VPC, öffentliches Subnetz, Security Group, **Public IP** an.
5. Anderer Befehl nötig: **Container Overrides** → **Command override**.
6. **Create**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Log Group und Task Definition
aws logs create-log-group --log-group-name /ecs/einmal-job
cat > einmal-job.json <<EOF
{
  "family": "einmal-job",
  "requiresCompatibilities": ["FARGATE"], "networkMode": "awsvpc",
  "cpu": "256", "memory": "512",
  "executionRoleArn": "arn:aws:iam::$KONTO:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "job",
      "image": "public.ecr.aws/docker/library/alpine:latest",
      "command": ["sh", "-c", "echo Job fertig"],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": { "awslogs-group": "/ecs/einmal-job", "awslogs-region": "$AWS_REGION", "awslogs-stream-prefix": "ecs" }
      }
    }
  ]
}
EOF
aws ecs register-task-definition --cli-input-json file://einmal-job.json

# 2. Subnetz holen und Task starten
PUB_A=$(aws ec2 describe-subnets --filters Name=cidr-block,Values=10.0.1.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
NETZ="awsvpcConfiguration={subnets=[$PUB_A],assignPublicIp=ENABLED}"
TASK=$(aws ecs run-task --cluster webshop-cluster --task-definition einmal-job \
  --launch-type FARGATE --network-configuration "$NETZ" \
  --query 'tasks[0].taskArn' --output text)

# 3. Warten, bis er fertig ist
aws ecs wait tasks-stopped --cluster webshop-cluster --tasks $TASK
```
Gleiche Task Definition mit anderem Befehl und einer Variable:
```bash
aws ecs run-task --cluster webshop-cluster --task-definition einmal-job \
  --launch-type FARGATE --network-configuration "$NETZ" \
  --overrides '{"containerOverrides":[{"name":"job","command":["sh","-c","echo Hallo $WER"],"environment":[{"name":"WER","value":"Welt"}]}]}'
```

## Prüfen, ob es geht
```bash
aws ecs describe-tasks --cluster webshop-cluster --tasks $TASK \
  --query 'tasks[0].{Status:lastStatus,Grund:stoppedReason,Exit:containers[0].exitCode}'
aws logs tail /ecs/einmal-job --since 10m
```
Erwartet: `STOPPED`, Exit `0`, im Log `Job fertig`.

## Typische Fehler
- `TASK` ist `None` → `run-task` ohne `--query` wiederholen und `failures` lesen.
- Image lässt sich nicht ziehen → `assignPublicIp=ENABLED` im öffentlichen Subnetz, im privaten braucht es NAT oder Endpoints.
- Override wirkt nicht → `name` muss gleich sein wie der Container in der Task Definition.
- Exit Code nicht `0` → Log lesen, das Programm ist gescheitert.
- Task stoppt nie → `aws ecs stop-task --cluster webshop-cluster --task $TASK`.

## Aufräumen
```bash
aws ecs deregister-task-definition --task-definition einmal-job:1
aws logs delete-log-group --log-group-name /ecs/einmal-job
```

## Mehr dazu
- [AWS: Task einmalig starten](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/standalone-task-create.html)
- [Geplanter Task](geplanter-task-mit-eventbridge.md)
- [Fehlersuche: Tasks stoppen sofort](fehlersuche-tasks-stoppen-sofort.md)
