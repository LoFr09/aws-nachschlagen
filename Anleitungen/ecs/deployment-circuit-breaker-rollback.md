[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlerhaftes Deployment automatisch zurückrollen (Circuit Breaker)

**Dienst:** ECS · **Stichwörter:** ecs, deployment circuit breaker, rollback, automatisch zurückrollen, rolloutState, FAILED, ROLLBACK_SUCCESSFUL, deploymentConfiguration, rolling update, kaputtes image

## Ziel
Startet eine neue Revision nicht, geht der Service `webshop-api` von selbst auf die letzte funktionierende zurück.

## Voraussetzungen
- Service läuft und hat mindestens ein fertiges Deployment (`COMPLETED`): [Service hinter ALB](service-hinter-alb-zwei-az.md).
- `jq` für den Test.

## Schritte in der Konsole
1. ECS → `webshop-cluster` → Service `webshop-api` → **Update service**.
2. **Deployment failure detection** aufklappen.
3. **Use the Amazon ECS deployment circuit breaker** anhaken.
4. **Rollback on failures** anhaken.
5. **Update**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
CLUSTER=webshop-cluster
SERVICE=webshop-api

aws ecs update-service --cluster $CLUSTER --service $SERVICE \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},maximumPercent=200,minimumHealthyPercent=100"
aws ecs wait services-stable --cluster $CLUSTER --services $SERVICE
```
Ausgelöst wird bei der Hälfte der gewünschten Tasks, aber frühestens nach 3 Fehlern.

## Prüfen, ob es geht
Einstellung:
```bash
aws ecs describe-services --cluster $CLUSTER --services $SERVICE \
  --query 'services[0].deploymentConfiguration.deploymentCircuitBreaker'
```
Erwartet: `enable` und `rollback` sind `true`.

Test mit einem Image, das es nicht gibt:
```bash
# 1. Aktuelle Revision merken
GUT=$(aws ecs describe-services --cluster $CLUSTER --services $SERVICE \
  --query 'services[0].taskDefinition' --output text)

# 2. Kaputte Revision registrieren
aws ecs describe-task-definition --task-definition $GUT --query taskDefinition \
  | jq '{family, taskRoleArn, executionRoleArn, networkMode, requiresCompatibilities,
         cpu, memory, runtimePlatform, volumes, containerDefinitions}
        | with_entries(select(.value != null))
        | .containerDefinitions[0].image |= sub(":[^:/]+$"; ":gibt-es-nicht")' > kaputt.json
grep gibt-es-nicht kaputt.json
KAPUTT=$(aws ecs register-task-definition --cli-input-json file://kaputt.json \
  --query taskDefinition.taskDefinitionArn --output text)

# 3. Ausrollen und zusehen (mehrmals ausführen, dauert einige Minuten)
aws ecs update-service --cluster $CLUSTER --service $SERVICE --task-definition $KAPUTT
aws ecs describe-services --cluster $CLUSTER --services $SERVICE \
  --query 'services[0].deployments[].[taskDefinition,rolloutState,failedTasks]' --output table

# 4. Ergebnis
aws ecs list-service-deployments --cluster $CLUSTER --service $SERVICE \
  --query 'serviceDeployments[0].status'
aws ecs describe-services --cluster $CLUSTER --services $SERVICE \
  --query 'services[0].taskDefinition'
```
Erwartet: am Schluss `ROLLBACK_SUCCESSFUL` und wieder die Revision aus `$GUT`.

## Typische Fehler
- Deployment `FAILED`, kein Rollback → auch `rollback=true` setzen.
- Kein Rollback beim ersten Deployment → zuerst eine funktionierende Revision ausrollen.
- Rollback dauert lange → zum Üben `thresholdConfiguration={type=COUNT,value=1}` in `deploymentCircuitBreaker` ergänzen.
- App ist kaputt, trotzdem kein Rollback → es fehlt eine Prüfung: [Health Check im Container](health-check-im-container.md) oder Target Group.
- Einstellung abgelehnt → geht nur mit Rolling Update (Deployment Controller `ECS`).

## Aufräumen
```bash
aws ecs deregister-task-definition --task-definition $KAPUTT
aws ecs update-service --cluster $CLUSTER --service $SERVICE \
  --deployment-configuration "deploymentCircuitBreaker={enable=false,rollback=false},maximumPercent=200,minimumHealthyPercent=100"
```

## Mehr dazu
- [AWS: Deployment Circuit Breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html)
- [Neues Image ausrollen](neues-image-ausrollen.md)
- [Fehlersuche: Tasks stoppen sofort](fehlersuche-tasks-stoppen-sofort.md)
