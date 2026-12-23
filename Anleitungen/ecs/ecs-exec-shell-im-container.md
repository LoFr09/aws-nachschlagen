[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ECS Exec: Shell in einem laufenden Fargate-Container öffnen

**Dienst:** ECS · **Stichwörter:** ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh

## Ziel

Im laufenden Container `webshop` eines Tasks des Service `webshop-api` eine Shell öffnen, ohne SSH und ohne offenen Port.

## Voraussetzungen

- Laufender Service, siehe [service-hinter-alb-zwei-az.md](service-hinter-alb-zwei-az.md).
- Eine **Task Role** (nicht die Execution Role) mit den vier `ssmmessages`-Rechten, eingetragen in der Task Definition.
- Auf dem eigenen Rechner: AWS CLI und das **Session Manager Plugin** für die AWS CLI. Ohne Plugin geht `execute-command` nicht. Alternativ in der Konsole **Connect** am Container, das öffnet eine CloudShell-Sitzung.
- Fargate-Plattformversion 1.4.0 oder neuer (Linux).
- Das Container-Dateisystem darf nicht read-only sein (`readonlyRootFilesystem`).

## Schritte in der Konsole

1. IAM: Rolle `webshop-task-role` anlegen, Trusted entity AWS service, Elastic Container Service, Use case **Elastic Container Service Task**. Inline-Policy mit den `ssmmessages`-Rechten (siehe Policy-Link unten).
2. ECS: neue Revision der Task Definition `webshop-api`, bei **Task role** `webshop-task-role` eintragen.
3. Service `webshop-api`, **Update service**: neue Revision wählen, ECS Exec einschalten (Option zum Ausführen von Befehlen), **Force new deployment**. ECS Exec gilt nur für **neue** Tasks.
4. Nach dem Deployment: Service, **Tasks**, einen laufenden Task öffnen, unter Containers den Container `webshop` wählen, **Connect**.

## Schritte mit der CLI

Inline-Policy als `exec.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssmmessages:CreateControlChannel",
        "ssmmessages:CreateDataChannel",
        "ssmmessages:OpenControlChannel",
        "ssmmessages:OpenDataChannel"
      ],
      "Resource": "*"
    }
  ]
}
```

```bash
export AWS_REGION=eu-central-1

# 1. Task Role anlegen (Trust: ecs-tasks.amazonaws.com) und Exec-Rechte geben
aws iam create-role --role-name webshop-task-role \
  --assume-role-policy-document file://trust-ecs-tasks.json
aws iam put-role-policy --role-name webshop-task-role \
  --policy-name ecs-exec --policy-document file://exec.json

# 2. In taskdef.json ergänzen: "taskRoleArn": "arn:aws:iam::111122223333:role/webshop-task-role"
NEU=$(aws ecs register-task-definition --cli-input-json file://taskdef.json \
  --query 'taskDefinition.taskDefinitionArn' --output text)

# 3. Exec am Service einschalten und neue Tasks starten
aws ecs update-service --cluster webshop-cluster --service webshop-api \
  --task-definition $NEU --enable-execute-command --force-new-deployment
aws ecs wait services-stable --cluster webshop-cluster --services webshop-api

# 4. Einen laufenden Task holen
TASK=$(aws ecs list-tasks --cluster webshop-cluster --service-name webshop-api \
  --query 'taskArns[0]' --output text)

# 5. Shell öffnen (nginx:alpine hat /bin/sh, kein bash). Beenden mit exit.
aws ecs execute-command --cluster webshop-cluster --task $TASK \
  --container webshop --interactive --command "/bin/sh"
```

## Prüfen, ob es geht

```bash
aws ecs describe-tasks --cluster webshop-cluster --tasks $TASK \
  --query 'tasks[0].{Exec:enableExecuteCommand,Agent:containers[0].managedAgents[?name==`ExecuteCommandAgent`].lastStatus|[0]}'
```

Erwartet: `Exec` = `true`, `Agent` = `RUNNING`. Danach öffnet `execute-command` eine Shell, in der z. B. `ls /usr/share/nginx/html` deine `index.html` zeigt.

## Typische Fehler

- `Exec` ist `false` → Task wurde vor dem Einschalten gestartet → `--force-new-deployment`, neue Tasks nehmen.
- Agent fehlt oder ist nicht `RUNNING` → Task Role fehlt oder ohne `ssmmessages`-Rechte → Task Role in der Task Definition eintragen, neue Revision, neu ausrollen.
- Rechte an die Execution Role statt an die Task Role gehängt → nützt nichts → an die Task Role.
- CLI meldet, das Session Manager Plugin fehle → Plugin lokal installieren oder **Connect** in der Konsole benutzen.
- Tasks in privaten Subnetzen ohne NAT → Verbindung kommt nicht zustande → Interface Endpoint `ssmmessages` anlegen oder NAT.
- `bash` nicht gefunden → Image hat nur `sh` → `--command "/bin/sh"`.
- Die Sitzung bricht nach 20 Minuten ohne Eingabe ab. Das ist fest eingestellt.

## Aufräumen

1. Exec wieder aus: `aws ecs update-service --cluster webshop-cluster --service webshop-api --disable-execute-command --force-new-deployment`
2. Task Role löschen, wenn nicht mehr gebraucht: zuerst `aws iam delete-role-policy --role-name webshop-task-role --policy-name ecs-exec`, dann `aws iam delete-role --role-name webshop-task-role`.

## Passende Policys

- [ECS Exec](../../Policy/ecs/ecs-exec.md)
- [Trust Policy ECS Tasks](../../Policy/vertrauen/trust-ecs-tasks.md)
