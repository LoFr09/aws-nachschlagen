[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# ECS-Task auf Fargate starten und auf das Ende warten

**Dienst:** Step Functions, ECS · **Stichwörter:** step functions, ecs runtask, runTask.sync, fargate, container job, batch, iam:PassRole, StepFunctionsGetEventsForECSTaskRule, events:PutRule, ecs:RunTask, auf task warten

## Ziel
Der Ablauf startet einen Container (verpacktes Programm) auf Fargate, also ohne eigenen Server. Er geht erst weiter, wenn der Container fertig ist.

## Voraussetzungen
- Rolle `ecsTaskExecutionRole`, Schritte 1 und 2 in [dieser Anleitung](../ecs/cluster-und-task-definition-fargate.md).
- VPC → **Subnets**: ID eines öffentlichen Subnetzes notieren. **Security groups**: ID der Gruppe `default` derselben VPC.

## Schritte in der Konsole
1. ECS → **Clusters** → **Create cluster** → `job-cluster`, AWS Fargate → **Create**.
2. CloudWatch → **Log groups** → **Create log group** → `/ecs/nacht-job`.
3. ECS → **Task definitions** → **Create new task definition with JSON**. Code A einfügen → **Create**.
4. Step Functions → **Create state machine** → **Create from blank**, Name `job-ablauf`, **Standard** → **Continue**.
5. **Code**: Code B einfügen, Kontonummer, Subnetz und Security Group ersetzen → **Create** → **Confirm**.
6. IAM → **Roles** → neue Rolle des Ablaufs → **Add permissions** → **Create inline policy** → **JSON**: Code C einfügen, speichern.

**Code A, Container:**
```json
{
  "family": "nacht-job",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::111122223333:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "job",
      "image": "public.ecr.aws/docker/library/busybox:latest",
      "essential": true,
      "command": ["sh", "-c", "echo Start $DATEI; sleep 10; echo Fertig"],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/nacht-job",
          "awslogs-region": "eu-central-1",
          "awslogs-stream-prefix": "job"
        }
      }
    }
  ]
}
```
**Code B, Ablauf:**
```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "JobStarten",
  "States": {
    "JobStarten": {
      "Type": "Task",
      "Resource": "arn:aws:states:::ecs:runTask.sync",
      "Arguments": {
        "LaunchType": "FARGATE",
        "Cluster": "arn:aws:ecs:eu-central-1:111122223333:cluster/job-cluster",
        "TaskDefinition": "nacht-job",
        "NetworkConfiguration": {
          "AwsvpcConfiguration": {
            "Subnets": ["subnet-0123456789abcdef0"],
            "SecurityGroups": ["sg-0123456789abcdef0"],
            "AssignPublicIp": "ENABLED"
          }
        },
        "Overrides": {
          "ContainerOverrides": [
            {
              "Name": "job",
              "Environment": [
                { "Name": "DATEI", "Value": "{% $states.input.datei %}" }
              ]
            }
          ]
        }
      },
      "TimeoutSeconds": 600,
      "End": true
    }
  }
}
```
**Code C, Rechte:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecs:RunTask",
      "Resource": "arn:aws:ecs:eu-central-1:111122223333:task-definition/nacht-job:*"
    },
    {
      "Effect": "Allow",
      "Action": ["ecs:StopTask", "ecs:DescribeTasks"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/ecsTaskExecutionRole"
    },
    {
      "Effect": "Allow",
      "Action": ["events:PutTargets", "events:PutRule", "events:DescribeRule"],
      "Resource": "arn:aws:events:eu-central-1:111122223333:rule/StepFunctionsGetEventsForECSTaskRule"
    }
  ]
}
```

## Prüfen
**Start execution** mit `{"datei": "bericht.csv"}`. Nach ein bis zwei Minuten **Succeeded**. In `/ecs/nacht-job` steht `Start bericht.csv` und `Fertig`.

## Typische Fehler
- `AccessDeniedException` → Kontonummer oder Rolle in Code C falsch.
- Image nicht ladbar → Subnetz nicht öffentlich. Siehe [Tasks stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md).
- Ablauf wartet nicht → `.sync` fehlt. Das geht nur mit Typ Standard.

## Aufräumen
State Machine, Rolle, Task Definition (**Deregister**), Cluster, Log Group. Der Container kostet nur, solange er läuft.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [iam:PassRole](../../Policy/iam/iam-passrole.md) · [AWS: ECS](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html)
