[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ECS-Task auf Fargate starten und auf das Ende warten

**Dienst:** Step Functions, ECS · **Stichwörter:** step functions, ecs runtask, runTask.sync, fargate, container job, batch, iam:PassRole, StepFunctionsGetEventsForECSTaskRule, events:PutRule, ecs:RunTask, auf task warten

## Ziel
State Machine `job-ablauf` startet den Fargate-Task `nacht-job` und geht erst weiter, wenn er fertig ist.

## Voraussetzungen
Default VPC mit öffentlichen Subnetzen. Der Task kostet, solange er läuft.

## Schritte in der Konsole
1. CLI-Schritt 1 bis 3 ausführen (Cluster, Task Definition, Netz). Danach `echo $KONTO $SUBNETZ $SG` und die Werte notieren.
2. **Step Functions → State machines → Create state machine → Create from blank**, Name `job-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen. Kontonummer, Subnetz und Security Group durch deine Werte ersetzen.
4. **Create** → **Confirm**.
5. **IAM → Roles** → neue Rolle öffnen. Fehlt `iam:PassRole`: **Add permissions → Create inline policy → JSON**, `rechte.json` (unten) mit deiner Kontonummer einfügen.
6. **Start execution** → Input aus «Prüfen» einfügen → **Start execution**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Cluster, Logs, Execution Role
aws ecs create-cluster --cluster-name job-cluster
aws logs create-log-group --log-group-name /ecs/nacht-job
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name nacht-job-execution-rolle --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name nacht-job-execution-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

# 2. Task Definition
cat > taskdef.json <<'EOF'
{
  "family": "nacht-job",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::111122223333:role/nacht-job-execution-rolle",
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
EOF
sed -i "s/111122223333/$KONTO/g" taskdef.json   # echte Kontonummer einsetzen
sleep 10
aws ecs register-task-definition --cli-input-json file://taskdef.json

# 3. Netz
VPC=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNETZ=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC Name=default-for-az,Values=true \
  --query 'Subnets[0].SubnetId' --output text)
SG=$(aws ec2 create-security-group --group-name nacht-job-sg \
  --description "nacht-job" --vpc-id $VPC --query GroupId --output text)

# 4. Rolle der State Machine
sed -i 's/ecs-tasks.amazonaws.com/states.amazonaws.com/' trust.json
aws iam create-role --role-name job-ablauf-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<'EOF'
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
      "Resource": "arn:aws:iam::111122223333:role/nacht-job-execution-rolle"
    },
    {
      "Effect": "Allow",
      "Action": ["events:PutTargets", "events:PutRule", "events:DescribeRule"],
      "Resource": "arn:aws:events:eu-central-1:111122223333:rule/StepFunctionsGetEventsForECSTaskRule"
    }
  ]
}
EOF

# 5. Ablauf
cat > ablauf.json <<'EOF'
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
EOF
sed -i "s/111122223333/$KONTO/g" rechte.json ablauf.json
sed -i "s/subnet-0123456789abcdef0/$SUBNETZ/; s/sg-0123456789abcdef0/$SG/" ablauf.json

aws iam put-role-policy --role-name job-ablauf-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name job-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/job-ablauf-rolle \
  --query stateMachineArn --output text)
```
`.sync` wartet auf das Ende des Tasks.

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"datei": "bericht.csv"}' --query executionArn --output text)
sleep 90
aws stepfunctions describe-execution --execution-arn $EXEC --query status
aws logs tail /ecs/nacht-job --since 10m
```
Erwartet: `SUCCEEDED`, im Log `Start bericht.csv` und `Fertig`. Bei `RUNNING` kurz warten.

## Typische Fehler
- `AccessDeniedException` mit `iam:PassRole` → Execution Role (und Task Role, falls vorhanden) in der Policy ergänzen.
- `AccessDeniedException` schon beim Anlegen → die drei `events:`-Rechte fehlen.
- Task startet nicht, Image nicht ladbar → `AssignPublicIp` auf `ENABLED` oder NAT Gateway, siehe [Tasks stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md).
- Ablauf geht sofort weiter → `.sync` fehlt am Ende von `Resource`.
- `.sync` bei Typ Express → geht nicht, Standard nehmen.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role-policy --role-name job-ablauf-rolle --policy-name rechte
aws iam delete-role --role-name job-ablauf-rolle
aws ecs deregister-task-definition --task-definition nacht-job:1
aws ecs delete-cluster --cluster job-cluster
aws ec2 delete-security-group --group-id $SG
aws iam detach-role-policy --role-name nacht-job-execution-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name nacht-job-execution-rolle
aws logs delete-log-group --log-group-name /ecs/nacht-job
```
Die EventBridge-Regel `StepFunctionsGetEventsForECSTaskRule` stehen lassen, alle State Machines teilen sie.

## Mehr dazu
- [AWS: ECS und Fargate aus Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html)
- [iam:PassRole](../../Policy/iam/iam-passrole.md)
- [ECS Task Execution Role](../../Policy/ecs/ecs-task-execution-role.md)
