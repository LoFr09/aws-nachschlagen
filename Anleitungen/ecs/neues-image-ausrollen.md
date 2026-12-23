[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Neues Image in einen laufenden Service ausrollen

**Dienst:** ECS · **Stichwörter:** ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen

## Ziel

Der Service `webshop-api` läuft danach mit dem Image `webshop:v2` statt `v1`, ohne dass die Seite ausfällt.

## Voraussetzungen

- Laufender Service, siehe [service-hinter-alb-zwei-az.md](service-hinter-alb-zwei-az.md).
- Neues Image `webshop:v2` im ECR, siehe [../ecr/repository-anlegen-image-pushen.md](../ecr/repository-anlegen-image-pushen.md).

Zwei Wege:

- **Neues Tag (sauber, nötig bei Tag immutability):** neue Revision der Task Definition mit `:v2`, dann Service darauf umstellen.
- **Gleiches Tag (nur bei MUTABLE, z. B. `latest` neu gepusht):** Service mit «Force new deployment» neu starten. Die Task Definition bleibt gleich.

## Schritte in der Konsole

1. ECS, **Task definitions**, `webshop-api` wählen, neueste Revision markieren, **Create new revision**.
2. Beim Container `webshop` die Image URI auf `...webshop:v2` ändern. **Create**. Es entsteht z. B. `webshop-api:2`.
3. Cluster `webshop-cluster`, Service `webshop-api`, **Update service**.
4. Task definition revision: die neue Revision wählen. Bei gleichem Tag stattdessen **Force new deployment** ankreuzen.
5. **Update**. Im Service unter Deployments sieht man die alte und die neue Bereitstellung, bis die alte abgebaut ist.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1

# Weg A: neue Revision mit neuem Image
# 1. In taskdef.json die Zeile "image" auf ...webshop:v2 ändern, dann registrieren
NEU=$(aws ecs register-task-definition --cli-input-json file://taskdef.json \
  --query 'taskDefinition.taskDefinitionArn' --output text)
echo $NEU   # ...:task-definition/webshop-api:2

# 2. Service auf die neue Revision umstellen
aws ecs update-service --cluster webshop-cluster --service webshop-api --task-definition $NEU

# 3. Warten, bis das Deployment durch ist
aws ecs wait services-stable --cluster webshop-cluster --services webshop-api

# Weg B: gleiches Tag neu gepusht (Repository MUTABLE)
aws ecs update-service --cluster webshop-cluster --service webshop-api --force-new-deployment
```

## Prüfen, ob es geht

```bash
# Welche Revision nutzt der Service, und ist das Deployment fertig?
aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].deployments[].{Status:status,TaskDef:taskDefinition,Running:runningCount,Rollout:rolloutState}' --output table

# Welches Image steht in der aktiven Revision?
aws ecs describe-task-definition --task-definition webshop-api \
  --query 'taskDefinition.containerDefinitions[0].image' --output text
```

Erwartet: nur noch ein Deployment mit Status `PRIMARY`, `Rollout` `COMPLETED`, TaskDef ist die neue Revision. `curl` auf den ALB zeigt die neue Seite.

## Typische Fehler

- Neue Revision registriert, aber Service läuft weiter mit der alten → Service nicht aktualisiert → `update-service --task-definition` ausführen.
- `force-new-deployment` bringt das neue Image nicht → Tag ist gleich geblieben, aber das Repository ist IMMUTABLE, der Push wurde abgelehnt → neues Tag und Weg A.
- Neue Tasks starten und stoppen immer wieder, das alte Deployment bleibt → Fehler im neuen Image oder Image nicht gefunden → gestoppte Tasks ansehen, siehe [fehlersuche-tasks-stoppen-sofort.md](fehlersuche-tasks-stoppen-sofort.md).
- Image-Tag in der Task Definition verschrieben → `CannotPullContainerError` mit «failed to resolve ref» → Tag mit `aws ecr describe-images --repository-name webshop` vergleichen.

## Aufräumen

Alte Revisionen bei Bedarf deregistrieren: `aws ecs deregister-task-definition --task-definition webshop-api:1`. Sonst wie in der Service-Anleitung.

## Passende Policys

- [ECS Service deployen](../../Policy/ecs/ecs-service-deployen.md)
- [iam:PassRole](../../Policy/iam/iam-passrole.md)
