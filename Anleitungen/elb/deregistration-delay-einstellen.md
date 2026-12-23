[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Deregistration Delay einstellen (Connection Draining)

**Dienst:** Elastic Load Balancing · **Stichwörter:** deregistration delay, connection draining, draining, ziel entfernen dauert, deployment langsam, 300 sekunden, deregistration_delay.timeout_seconds, unused

## Ziel
Beim Entfernen eines Ziels wartet der ALB 30 statt 300 Sekunden auf laufende Anfragen. So gehen Deployments und Scale-in schneller.

## Voraussetzungen
- Target Group `web-tg` mit mindestens 2 Zielen: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)
- Die längste Anfrage (z. B. ein Upload) dauert weniger als 30 Sekunden. Sonst höheren Wert nehmen, erlaubt sind 0 bis 3600.

## Schritte in der Konsole
1. EC2 → **Target Groups** → `web-tg` → Tab **Attributes** → **Edit**.
2. **Deregistration delay** auf `30` seconds.
3. **Save changes**.

## Schritte mit der CLI
```bash
TG_ARN=$(aws elbv2 describe-target-groups --names web-tg \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 modify-target-group-attributes --target-group-arn "$TG_ARN" \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30
```

## Prüfen, ob es geht
Ein Ziel entfernen und den Zustand ansehen. Nur bei Zielen, die **nicht** aus einer Auto Scaling Group kommen.
```bash
EIN_ZIEL=$(aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[0].Target.Id' --output text)
aws elbv2 deregister-targets --target-group-arn "$TG_ARN" --targets Id="$EIN_ZIEL"
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" --targets Id="$EIN_ZIEL" \
  --query 'TargetHealthDescriptions[0].TargetHealth.State' --output text
```
Erwartet: `draining`, nach etwa 30 Sekunden `unused`. Danach wieder aufnehmen:
```bash
aws elbv2 register-targets --target-group-arn "$TG_ARN" --targets Id="$EIN_ZIEL"
```

## Typische Fehler
- 502 beim Deployment → Anfragen dauern länger als der Wert, Wert erhöhen.
- Scale-in dauert lange → Wert steht noch auf 300, senken.
- Attribut wird abgelehnt → Target Groups vom Typ Lambda haben die Einstellung nicht.

## Aufräumen
Standard wiederherstellen:
```bash
aws elbv2 modify-target-group-attributes --target-group-arn "$TG_ARN" \
  --attributes Key=deregistration_delay.timeout_seconds,Value=300
```

## Mehr dazu
- [AWS: Attribute der Target Group](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
- [Instance Refresh](../auto-scaling/instance-refresh.md)
