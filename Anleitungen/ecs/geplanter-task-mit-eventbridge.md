[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Task nach Zeitplan starten (EventBridge Scheduler)

**Dienst:** ECS, EventBridge · **Stichwörter:** ecs, geplanter task, scheduled task, cron, eventbridge scheduler, run-task, zeitplan, create-schedule, scheduler.amazonaws.com, iam:PassRole, zeitzone

## Ziel
Der Task `nacht-job` läuft jeden Tag um 02:00 Uhr Schweizer Zeit.

## Voraussetzungen
- Cluster `webshop-cluster` und Rolle `ecsTaskExecutionRole`: [Cluster und Task Definition](cluster-und-task-definition-fargate.md).
- VPC mit öffentlichem Subnetz `10.0.1.0/24`: [Eigene VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Der Container endet von selbst, sonst laufen jeden Tag mehr Tasks.

## Schritte in der Konsole
1. Task Definition `nacht-job` anlegen (CLI-Schritt 1).
2. EventBridge → Scheduler → **Schedules** → **Create schedule**.
3. Name `nacht-job-plan`, **Recurring schedule**, **Cron-based schedule**: `0 2 * * ? *`.
4. **Flexible time window** **Off**, **Timezone** `Europe/Zurich` → **Next**.
5. **All APIs** → `ECS` suchen → **Amazon ECS** → **RunTask**.
6. Cluster `webshop-cluster`, Task `nacht-job`, **Launch type** **FARGATE**.
7. ID des Subnetzes und der Security Group eintragen, öffentliche IP einschalten → **Next**.
8. **Permissions** → **Create new role for this schedule** → **Next**.
9. **Create schedule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Log Group und Task Definition
aws logs create-log-group --log-group-name /ecs/nacht-job
cat > nacht-job.json <<EOF
{
  "family": "nacht-job",
  "requiresCompatibilities": ["FARGATE"], "networkMode": "awsvpc",
  "cpu": "256", "memory": "512",
  "executionRoleArn": "arn:aws:iam::$KONTO:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "job",
      "image": "public.ecr.aws/docker/library/alpine:latest",
      "command": ["sh", "-c", "echo Nachtjob fertig"],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": { "awslogs-group": "/ecs/nacht-job", "awslogs-region": "$AWS_REGION", "awslogs-stream-prefix": "ecs" }
      }
    }
  ]
}
EOF
aws ecs register-task-definition --cli-input-json file://nacht-job.json

# 2. Rolle für den Scheduler
cat > trust-scheduler.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "scheduler.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
cat > task-starten.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecs:RunTask",
      "Resource": [
        "arn:aws:ecs:$AWS_REGION:$KONTO:task-definition/nacht-job",
        "arn:aws:ecs:$AWS_REGION:$KONTO:task-definition/nacht-job:*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::$KONTO:role/ecsTaskExecutionRole",
      "Condition": { "StringLike": { "iam:PassedToService": "ecs-tasks.amazonaws.com" } }
    }
  ]
}
EOF
aws iam create-role --role-name nacht-job-scheduler --assume-role-policy-document file://trust-scheduler.json
aws iam put-role-policy --role-name nacht-job-scheduler --policy-name task-starten \
  --policy-document file://task-starten.json
sleep 10

# 3. Zeitplan. Ohne SecurityGroups gilt die Default-SG.
PUB_A=$(aws ec2 describe-subnets --filters Name=cidr-block,Values=10.0.1.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
cat > ziel.json <<EOF
{
  "Arn": "arn:aws:ecs:$AWS_REGION:$KONTO:cluster/webshop-cluster",
  "RoleArn": "arn:aws:iam::$KONTO:role/nacht-job-scheduler",
  "EcsParameters": {
    "TaskDefinitionArn": "arn:aws:ecs:$AWS_REGION:$KONTO:task-definition/nacht-job",
    "LaunchType": "FARGATE",
    "NetworkConfiguration": {
      "awsvpcConfiguration": { "Subnets": ["$PUB_A"], "AssignPublicIp": "ENABLED" }
    }
  }
}
EOF
aws scheduler create-schedule --name nacht-job-plan \
  --schedule-expression 'cron(0 2 * * ? *)' \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF --target file://ziel.json
```
Hat die Task Definition auch eine Task Role, deren ARN bei `iam:PassRole` ergänzen.

## Prüfen, ob es geht
Zum Testen auf jede Minute stellen, danach zurück auf 02:00 Uhr:
```bash
aws scheduler update-schedule --name nacht-job-plan --schedule-expression 'rate(1 minutes)' \
  --flexible-time-window Mode=OFF --target file://ziel.json
sleep 150
aws logs tail /ecs/nacht-job --since 5m
aws scheduler update-schedule --name nacht-job-plan --schedule-expression 'cron(0 2 * * ? *)' \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF --target file://ziel.json
```
Erwartet: mindestens einmal `Nachtjob fertig`.

## Typische Fehler
- Nichts startet → ARN der Execution Role (und Task Role) bei `iam:PassRole` eintragen.
- `The execution role you provide must allow ... to assume the role` → Trust Policy auf `scheduler.amazonaws.com` prüfen, 10 Sekunden warten, wiederholen.
- Läuft zur falschen Stunde → `--schedule-expression-timezone` setzen, sonst gilt UTC.
- `cron` abgelehnt → sechs Felder, eines der Tagesfelder ist `?`: `0 2 * * ? *`.
- Task stoppt mit Pull-Fehler → `AssignPublicIp` auf `ENABLED`.

## Aufräumen
```bash
aws scheduler delete-schedule --name nacht-job-plan
aws iam delete-role-policy --role-name nacht-job-scheduler --policy-name task-starten
aws iam delete-role --role-name nacht-job-scheduler
aws ecs deregister-task-definition --task-definition nacht-job:1
aws logs delete-log-group --log-group-name /ecs/nacht-job
```

## Mehr dazu
- [AWS: ECS-Tasks mit EventBridge Scheduler](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/tasks-scheduled-eventbridge-scheduler.html)
- [AWS: Cron und Rate](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- [Einmaligen Task starten](einmaligen-task-starten.md)
