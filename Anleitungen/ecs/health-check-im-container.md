[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Health Check im Container einrichten

**Dienst:** ECS · **Stichwörter:** ecs, health check, healthcheck, container health, HEALTHY, UNHEALTHY, UNKNOWN, CMD-SHELL, startPeriod, interval, retries, Task failed container health checks, wget, curl

## Ziel
ECS prüft im Container `webshop` alle 10 Sekunden Port 80. Antwortet er nicht mehr, ersetzt der Service den Task.

## Voraussetzungen
- Service läuft: [Service hinter ALB](service-hinter-alb-zwei-az.md).
- `wget` ist im Image (bei `nginx:alpine` ist es dabei).
- `jq` für den CLI-Weg.

## Schritte in der Konsole
1. ECS → **Task definitions** → `webshop-api` → **Create new revision**.
2. Container `webshop` → **HealthCheck** aufklappen.
3. Command: `CMD-SHELL, wget -q -O /dev/null http://127.0.0.1/ || exit 1`
4. Interval `10`, Timeout `5`, Start period `30`, Retries `3`.
5. **Create**.
6. Service `webshop-api` → **Update service** → neue Revision → **Update**.

| Feld | Standard | Bereich |
|---|---|---|
| interval | 30 s | 5 bis 300 |
| timeout | 5 s | 2 bis 60 |
| retries | 3 | 1 bis 10 |
| startPeriod | aus | 0 bis 300 |

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
CLUSTER=webshop-cluster
SERVICE=webshop-api

# 1. Health Check als Datei
cat > health.json <<'EOF'
{
  "command": ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1/ || exit 1"],
  "interval": 10,
  "timeout": 5,
  "retries": 3,
  "startPeriod": 30
}
EOF

# 2. Laufende Revision merken und mit Health Check ergänzen
ALT=$(aws ecs describe-services --cluster $CLUSTER --services $SERVICE \
  --query 'services[0].taskDefinition' --output text)
aws ecs describe-task-definition --task-definition $ALT --query taskDefinition \
  | jq --slurpfile h health.json '
      {family, taskRoleArn, executionRoleArn, networkMode, requiresCompatibilities,
       cpu, memory, runtimePlatform, volumes, containerDefinitions}
      | with_entries(select(.value != null))
      | .containerDefinitions[0].healthCheck = $h[0]' > taskdef-health.json

# 3. Registrieren und ausrollen
NEU=$(aws ecs register-task-definition --cli-input-json file://taskdef-health.json \
  --query taskDefinition.taskDefinitionArn --output text)
aws ecs update-service --cluster $CLUSTER --service $SERVICE --task-definition $NEU
aws ecs wait services-stable --cluster $CLUSTER --services $SERVICE
```

## Prüfen, ob es geht
```bash
aws ecs describe-tasks --cluster $CLUSTER \
  --tasks $(aws ecs list-tasks --cluster $CLUSTER --service-name $SERVICE --query 'taskArns[]' --output text) \
  --query 'tasks[].[lastStatus,healthStatus]' --output table
```
Erwartet: bei jedem Task `RUNNING` und `HEALTHY`.

## Typische Fehler
- Immer `UNHEALTHY`, App läuft aber → `curl` oder `wget` fehlt im Image, installieren.
- `UNKNOWN` → kurz warten, dann prüfen, ob der Task die neue Revision hat.
- `HEALTHCHECK` im Dockerfile wirkt nicht → in der Task Definition eintragen, ECS liest nur diese.
- Tasks werden beim Start ständig ersetzt → `startPeriod` erhöhen.
- `HEALTHY`, aber Target Group meldet `unhealthy` → das ist eine eigene Prüfung: [Health Check am ALB](../elb/health-check-einstellen-und-fehler-finden.md).

## Aufräumen
Zurück auf die vorherige Revision, dann die neue abmelden:
```bash
aws ecs update-service --cluster $CLUSTER --service $SERVICE --task-definition $ALT
aws ecs wait services-stable --cluster $CLUSTER --services $SERVICE
aws ecs deregister-task-definition --task-definition $NEU
```

## Mehr dazu
- [AWS: Container Health Checks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/healthcheck.html)
- [Deployment Circuit Breaker](deployment-circuit-breaker-rollback.md)
- [Fehlersuche: Tasks stoppen sofort](fehlersuche-tasks-stoppen-sofort.md)
