[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Cluster und Task Definition für Fargate anlegen (Execution Role, Logs, Port Mapping)

**Dienst:** ECS · **Stichwörter:** ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition

## Ziel

Ein ECS-Cluster `webshop-cluster` und eine Task Definition `webshop-api` für Fargate. Der Container `webshop` startet das Image `webshop:v1`, hört auf Port 80 und schreibt seine Logs nach CloudWatch in `/ecs/webshop-api`.

## Voraussetzungen

- Image im ECR, siehe [../ecr/repository-anlegen-image-pushen.md](../ecr/repository-anlegen-image-pushen.md). Image für `linux/amd64` gebaut.
- Merksatz: **erst das Rezept (Task Definition), dann der Kellner (Service).** Den Service baust du danach mit [service-hinter-alb-zwei-az.md](service-hinter-alb-zwei-az.md).

## Schritte in der Konsole

1. **Execution Role:** IAM, **Roles**, **Create role**, Trusted entity **AWS service**, Service **Elastic Container Service**, Use case **Elastic Container Service Task**. Policy `AmazonECSTaskExecutionRolePolicy` anhängen, Name `ecsTaskExecutionRole`. Gibt es die Rolle schon im Konto, nimm die bestehende.
2. **Cluster:** ECS-Konsole, **Clusters**, **Create cluster**, Name `webshop-cluster`, bei der Infrastruktur AWS Fargate wählen (keine EC2-Instanzen). Erstellen.
3. **Task Definition:** **Task definitions**, **Create new task definition**.
   - Family: `webshop-api`
   - Launch type: AWS Fargate
   - Operating system/Architecture: Linux/X86_64
   - CPU `.25 vCPU`, Memory `.5 GB`
   - Task execution role: `ecsTaskExecutionRole`
   - Task role: leer lassen, ausser der Code im Container braucht AWS-Rechte (oder du willst ECS Exec, siehe [ecs-exec-shell-im-container.md](ecs-exec-shell-im-container.md))
   - Container: Name `webshop`, Image URI `111122223333.dkr.ecr.eu-central-1.amazonaws.com/webshop:v1`, Essential Yes
   - Port mappings: Container port `80`, Protocol TCP
   - Logs: Sammeln nach Amazon CloudWatch einschalten, Log-Gruppe `/ecs/webshop-api`, Stream-Präfix `ecs`. Den vorgeschlagenen Namen prüfen und wenn nötig anpassen.
4. **Create**. Den Container-Namen `webshop` merken, er wird beim Load Balancer und in der Pipeline gebraucht.

## Schritte mit der CLI

Trust Policy als `trust-ecs-tasks.json` (Inhalt aus [../../Policy/vertrauen/trust-ecs-tasks.md](../../Policy/vertrauen/trust-ecs-tasks.md)).

```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Execution Role (zieht das Image aus ECR und schreibt Logs)
aws iam create-role --role-name ecsTaskExecutionRole \
  --assume-role-policy-document file://trust-ecs-tasks.json
aws iam attach-role-policy --role-name ecsTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
EXEC_ROLE_ARN=$(aws iam get-role --role-name ecsTaskExecutionRole --query Role.Arn --output text)

# 2. Log-Gruppe vorher anlegen. Die verwaltete Execution-Policy enthält nur
#    logs:CreateLogStream und logs:PutLogEvents, kein logs:CreateLogGroup.
aws logs create-log-group --log-group-name /ecs/webshop-api

# 3. Cluster
aws ecs create-cluster --cluster-name webshop-cluster
```

Task Definition als `taskdef.json` (EXEC_ROLE_ARN und Konto-ID von Hand einsetzen):

```json
{
  "family": "webshop-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "runtimePlatform": {
    "operatingSystemFamily": "LINUX",
    "cpuArchitecture": "X86_64"
  },
  "executionRoleArn": "arn:aws:iam::111122223333:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "webshop",
      "image": "111122223333.dkr.ecr.eu-central-1.amazonaws.com/webshop:v1",
      "essential": true,
      "portMappings": [
        { "containerPort": 80, "protocol": "tcp" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/webshop-api",
          "awslogs-region": "eu-central-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

```bash
# 4. Task Definition registrieren (jeder Aufruf erzeugt eine neue Revision: webshop-api:1, :2, ...)
aws ecs register-task-definition --cli-input-json file://taskdef.json \
  --query 'taskDefinition.[family,revision,status]' --output text
```

Gültige CPU/Memory-Paare für Fargate (Linux), die kleinsten: CPU `256` mit `512`, `1024` oder `2048` MiB; CPU `512` mit 1 bis 4 GB.

## Prüfen, ob es geht

```bash
aws ecs describe-clusters --clusters webshop-cluster --query 'clusters[0].status'
# erwartet: "ACTIVE"

aws ecs describe-task-definition --task-definition webshop-api \
  --query 'taskDefinition.{Rev:revision,Status:status,CPU:cpu,Mem:memory,Role:executionRoleArn,Port:containerDefinitions[0].portMappings[0].containerPort,Log:containerDefinitions[0].logConfiguration.options."awslogs-group"}'
# erwartet: Status ACTIVE, CPU 256, Mem 512, Port 80, Log /ecs/webshop-api
```

## Typische Fehler

- Register scheitert mit ungültiger CPU/Memory-Kombination → Paar nicht erlaubt → z. B. `256`/`512` nehmen.
- Service meldet später, die Task Definition sei inactive → Revision wurde deregistriert oder nie angelegt → Task Definition zuerst registrieren, dann Service.
- Task stoppt mit `failed to initialize logging driver` → Log-Gruppe fehlt oder Name falsch → Log-Gruppe genau so anlegen wie in `awslogs-group`.
- Task stoppt, weil das Image nicht gezogen werden kann → Execution Role fehlt oder ohne `AmazonECSTaskExecutionRolePolicy` → Rolle in der Task Definition eintragen. Weitere Ursachen: [fehlersuche-tasks-stoppen-sofort.md](fehlersuche-tasks-stoppen-sofort.md).
- Task Role und Execution Role verwechselt → Execution Role ist für ECS selbst (Image, Logs, Secrets), Task Role ist für deinen Code im Container.

## Aufräumen

1. Erst Services im Cluster löschen (siehe Service-Anleitung).
2. Task Definition deregistrieren: `aws ecs deregister-task-definition --task-definition webshop-api:1`
3. Cluster löschen: `aws ecs delete-cluster --cluster webshop-cluster`
4. Log-Gruppe löschen: `aws logs delete-log-group --log-group-name /ecs/webshop-api`
5. Execution Role nur löschen, wenn du sie selbst angelegt hast und nichts anderes sie braucht.

## Passende Policys

- [ECS Task Execution Role](../../Policy/ecs/ecs-task-execution-role.md)
- [Execution Role mit Secrets](../../Policy/ecs/ecs-execution-role-secrets.md)
- [Task Role für S3](../../Policy/ecs/ecs-task-role-s3.md)
- [Trust Policy ECS Tasks](../../Policy/vertrauen/trust-ecs-tasks.md)
- [iam:PassRole](../../Policy/iam/iam-passrole.md)
