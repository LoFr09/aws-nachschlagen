[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service auf Fargate Spot laufen lassen

**Dienst:** ECS · **Stichwörter:** ecs, fargate spot, FARGATE_SPOT, capacity provider, capacity provider strategy, base, weight, kosten sparen, SpotInterruption, Your Spot Task was interrupted, stopTimeout

## Ziel
Der Service `webshop-api` läuft mit 5 Tasks: 2 auf normalem Fargate, 3 auf dem günstigeren Fargate Spot. AWS darf Spot-Tasks mit 2 Minuten Vorwarnung stoppen.

## Voraussetzungen
Service existiert: [Service hinter ALB](service-hinter-alb-zwei-az.md).

## Schritte in der Konsole
1. ECS → `webshop-cluster` → Service `webshop-api` → **Update service**.
2. **Force new deployment** anhaken.
3. Desired tasks `5`.
4. **Compute options** → **Capacity provider strategy** → **Use custom**.
5. `FARGATE`: Base `1`, Weight `1`.
6. **Add capacity provider strategy** → `FARGATE_SPOT`: Base `0`, Weight `3`.
7. **Update**.

Fehlt `FARGATE_SPOT` in der Auswahl: CLI-Schritt 1 ausführen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
CLUSTER=webshop-cluster
SERVICE=webshop-api

# 1. Capacity Provider am Cluster einschalten.
#    Der Befehl ersetzt bestehende Provider und die Standard-Strategie.
aws ecs put-cluster-capacity-providers --cluster $CLUSTER \
  --capacity-providers FARGATE FARGATE_SPOT \
  --default-capacity-provider-strategy capacityProvider=FARGATE,weight=1
until [ "$(aws ecs describe-clusters --clusters $CLUSTER --include ATTACHMENTS \
  --query 'clusters[0].attachmentsStatus' --output text)" != UPDATE_IN_PROGRESS ]; do sleep 5; done

# 2. Service umstellen. Ohne --force-new-deployment geht der Wechsel nicht.
aws ecs update-service --cluster $CLUSTER --service $SERVICE --desired-count 5 \
  --capacity-provider-strategy capacityProvider=FARGATE,base=1,weight=1 capacityProvider=FARGATE_SPOT,weight=3 \
  --force-new-deployment
aws ecs wait services-stable --cluster $CLUSTER --services $SERVICE
```
`base` = so viele Tasks laufen sicher auf diesem Provider. `weight` = Verhältnis für den Rest, hier 1 zu 3.

Alles auf Spot: nur `capacityProvider=FARGATE_SPOT,weight=1` angeben.

## Prüfen, ob es geht
```bash
aws ecs describe-tasks --cluster $CLUSTER \
  --tasks $(aws ecs list-tasks --cluster $CLUSTER --service-name $SERVICE --query 'taskArns[]' --output text) \
  --query 'tasks[].[capacityProviderName,lastStatus]' --output table
```
Erwartet: 2-mal `FARGATE`, 3-mal `FARGATE_SPOT`, alle `RUNNING`.

## Typische Fehler
- Strategie abgelehnt → Provider zuerst am Cluster einschalten (Schritt 1).
- Update abgelehnt → `--force-new-deployment` angeben.
- Kein Task auf Spot → `weight` angeben, die CLI nimmt sonst `0`.
- Tasks bleiben `PENDING` → gerade keine Spot-Kapazität, `base` bei `FARGATE` erhöhen.
- `Your Spot Task was interrupted` → normal bei Spot, mehrere Tasks laufen lassen.

## Aufräumen
Zurück auf normales Fargate mit 2 Tasks:
```bash
aws ecs update-service --cluster $CLUSTER --service $SERVICE --desired-count 2 \
  --capacity-provider-strategy capacityProvider=FARGATE,weight=1 --force-new-deployment
```

## Mehr dazu
- [AWS: Fargate und Fargate Spot](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html)
- [Service Auto Scaling](service-auto-scaling-cpu.md)
- [Einmaligen Task starten](einmaligen-task-starten.md)
