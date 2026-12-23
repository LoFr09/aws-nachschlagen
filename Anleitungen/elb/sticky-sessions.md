[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Sticky Sessions beim ALB einschalten

**Dienst:** Elastic Load Balancing · **Stichwörter:** sticky sessions, session affinity, stickiness, cookie, AWSALB, lb_cookie, app_cookie, login verloren, warenkorb weg, modify-target-group-attributes

## Ziel
Ein Besucher landet immer auf derselben Instanz. Nötig, wenn die Anwendung Logins oder Warenkörbe nur lokal auf der Instanz speichert.

## Voraussetzungen
- ALB `web-alb` mit `web-tg` und mindestens 2 gesunden Zielen: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)

## Schritte in der Konsole
1. EC2 → **Target Groups** → `web-tg` → Tab **Attributes** → **Edit**.
2. **Turn on stickiness** einschalten.
3. **Stickiness type:** **Load balancer generated cookie**.
4. **Stickiness duration:** `1` hour → **Save changes**.

Hat die Anwendung ein eigenes Session-Cookie: **Application-based cookie** und dessen Namen eintragen.

## Schritte mit der CLI
```bash
TG_ARN=$(aws elbv2 describe-target-groups --names web-tg \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 modify-target-group-attributes --target-group-arn "$TG_ARN" --attributes \
  Key=stickiness.enabled,Value=true \
  Key=stickiness.type,Value=lb_cookie \
  Key=stickiness.lb_cookie.duration_seconds,Value=3600
```
Mit Cookie der Anwendung: `stickiness.type` auf `app_cookie`, dazu `stickiness.app_cookie.cookie_name` (z. B. `PHPSESSID`) und `stickiness.app_cookie.duration_seconds`.

## Prüfen, ob es geht
Die Startseite muss pro Instanz anders aussehen, z. B. die Instance-ID zeigen.
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
# Cookie holen
curl -s -c cookies.txt -o /dev/null "http://$ALB_DNS/"
grep AWSALB cookies.txt
# Mit Cookie: immer dieselbe Instanz
for i in 1 2 3 4 5; do curl -s -b cookies.txt "http://$ALB_DNS/"; done
# Ohne Cookie: wechselt
for i in 1 2 3 4 5; do curl -s "http://$ALB_DNS/"; done
```
Erwartet: Cookie `AWSALB` ist da, mit Cookie fünfmal dieselbe Instanz, ohne Cookie verschiedene.

## Typische Fehler
- Login trotzdem weg → Instanz wurde ersetzt, Sessions ausserhalb speichern (DynamoDB, ElastiCache).
- Last ungleich verteilt → Dauer verkürzen.
- Cookie `AWSALB` fehlt → falsche Target Group geändert, Regel des Listeners prüfen.
- App-Cookie wirkt nicht → Name genau wie im Browser eintragen.

## Aufräumen
```bash
aws elbv2 modify-target-group-attributes --target-group-arn "$TG_ARN" \
  --attributes Key=stickiness.enabled,Value=false
rm -f cookies.txt
```

## Mehr dazu
- [AWS: Attribute der Target Group, Sticky Sessions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
- [Gewichtete Target Groups](gewichtete-target-groups-blue-green.md)
