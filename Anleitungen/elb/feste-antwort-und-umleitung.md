[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ALB: feste Antwort und Umleitung ohne Server

**Dienst:** Elastic Load Balancing · **Stichwörter:** fixed-response, feste antwort, wartungsseite, 503, redirect, umleitung, 301, 302, pfad sperren, 403, listener rule

## Ziel
Der ALB `web-alb` antwortet selbst: `/admin` wird mit 403 gesperrt, `/alt/…` wird nach `/neu/` umgeleitet. HTTP nach HTTPS umleiten steht in [https-listener-mit-acm-und-umleitung.md](https-listener-mit-acm-und-umleitung.md).

## Voraussetzungen
- ALB `web-alb` mit Listener auf Port 80: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)

## Schritte in der Konsole
1. EC2 → **Load Balancers** → `web-alb` → **Listeners and rules** → `HTTP:80` anklicken.
2. **Add rule**, Name `admin-sperren`.
3. **Add condition** → **Path** → `/admin` und `/admin/*` → **Confirm**.
4. **Return fixed response**: Code `403`, Typ `text/plain`, Text `Kein Zugriff`.
5. **Priority** `5` → **Next** → **Add rule**.
6. **Add rule**, Name `alt-nach-neu`, Path `/alt/*`.
7. **Redirect to URL** → Path `/neu/`, Status **301** → **Priority** `6` → **Next** → **Add rule**.

## Schritte mit der CLI
```bash
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
LISTENER_HTTP=$(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query 'Listeners[?Port==`80`].ListenerArn | [0]' --output text)

# Feste Antwort
cat > sperre.json <<'EOF'
[
  {
    "Type": "fixed-response",
    "FixedResponseConfig": {
      "StatusCode": "403",
      "ContentType": "text/plain",
      "MessageBody": "Kein Zugriff"
    }
  }
]
EOF
SPERRE_RULE=$(aws elbv2 create-rule --listener-arn "$LISTENER_HTTP" --priority 5 \
  --conditions 'Field=path-pattern,Values=/admin,/admin/*' \
  --actions file://sperre.json --query 'Rules[0].RuleArn' --output text)

# Umleitung
cat > umleitung.json <<'EOF'
[
  {
    "Type": "redirect",
    "RedirectConfig": { "Path": "/neu/", "StatusCode": "HTTP_301" }
  }
]
EOF
UMLEITUNG_RULE=$(aws elbv2 create-rule --listener-arn "$LISTENER_HTTP" --priority 6 \
  --conditions 'Field=path-pattern,Values=/alt/*' \
  --actions file://umleitung.json --query 'Rules[0].RuleArn' --output text)
```
**Wartungsseite für alles:** gleiche Regel wie die Sperre, aber `StatusCode` `503`, Pfad `/*` und Priorität `1`. Nach der Wartung die Regel löschen.

## Prüfen, ob es geht
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
curl -si "http://$ALB_DNS/admin"
curl -sI "http://$ALB_DNS/alt/seite"
```
Erwartet: zuerst `403` mit `Kein Zugriff`, dann `301` mit `Location: …/neu/`.

## Typische Fehler
- Zu viele Weiterleitungen → Ziel trifft dieselbe Regel, Muster enger machen.
- Browser leitet nach dem Löschen weiter um → 301 ist gespeichert, zum Testen `HTTP_302` nehmen.
- Regel greift nicht → die kleinere Prioritätszahl gewinnt, Reihenfolge prüfen.
- Umlaute falsch → Text ohne Umlaute schreiben.

## Aufräumen
```bash
aws elbv2 delete-rule --rule-arn "$SPERRE_RULE"
aws elbv2 delete-rule --rule-arn "$UMLEITUNG_RULE"
```

## Mehr dazu
- [AWS: Aktionen für Regeln](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html)
- [Nach Pfad verteilen](pfad-regeln-anlegen.md)
