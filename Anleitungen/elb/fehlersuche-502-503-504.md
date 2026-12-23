[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: ALB meldet 502, 503 oder 504

**Dienst:** Elastic Load Balancing · **Stichwörter:** 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout

## Ziel
Aus dem Fehlercode die Ursache hinter `web-alb` finden.

| Code | Bedeutung | Zuerst prüfen |
|---|---|---|
| 502 | Ziel antwortet kaputt oder bricht ab | Läuft der Dienst? Lambda-Antwort? |
| 503 | Keine Ziele in der Target Group | Schritt 1 |
| 504 | Ziel antwortet nicht rechtzeitig | Security Group, NACL, langsame Anwendung |

## Voraussetzungen
- ALB `web-alb` mit Target Group `web-tg`: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)

## Der Reihe nach prüfen
**1. Ziele ansehen.** Konsole: **Target Groups** → `web-tg` → Tab **Targets**.
```bash
TG_ARN=$(aws elbv2 describe-target-groups --names web-tg \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].[Target.Id,Target.Port,TargetHealth.State,TargetHealth.Reason]' \
  --output text
```
- Leer → **503**: Ziele registrieren oder die Auto Scaling Group mit der Target Group verbinden.
- `unused` → **503**: AZ des Ziels ist beim ALB nicht eingeschaltet oder die Gruppe hängt an keiner Regel.
- `Target.Timeout` → Security Group des Ziels muss den Port von der ALB-Security-Group erlauben.
- `Target.FailedHealthChecks` oder `Target.ResponseCodeMismatch` → [Health Check prüfen](health-check-einstellen-und-fehler-finden.md).

**2. Zeigt die Regel auf die richtige Target Group?**
```bash
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
for L in $(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query 'Listeners[].ListenerArn' --output text); do
  aws elbv2 describe-rules --listener-arn "$L" \
    --query 'Rules[].[Priority,Conditions[0].Values[0],Actions[-1].Type,Actions[-1].TargetGroupArn]' \
    --output text
done
```

**3. Direkt auf der Instanz testen** (Session Manager):
```bash
sudo ss -tlnp
curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' http://localhost/
```
- Verbindung abgelehnt → Dienst läuft nicht oder hört auf einem anderen Port → **502**.
- Dauert länger als 60 Sekunden → **504**: Idle Timeout (Wartezeit des ALB) erhöhen:
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" \
  --attributes Key=idle_timeout.timeout_seconds,Value=120
```

**4. 504, aber die Instanz antwortet lokal schnell?** Netz prüfen:
- Security Group des Ziels: eingehend Ziel-Port von der ALB-Security-Group.
- Network ACL: Ziel-Port hin und Ports `1024-65535` zurück erlaubt, siehe [../vpc/network-acl-anlegen.md](../vpc/network-acl-anlegen.md).

**5. 502 nur ab und zu?**
- Keep-Alive des Webservers ist kürzer als der Idle Timeout des ALB (60 Sekunden) → am Webserver länger einstellen.
- Nur während Deployments → [Deregistration Delay](deregistration-delay-einstellen.md) erhöhen.
- Ziel ist Lambda → Antwortformat und Log prüfen: [lambda-als-ziel.md](lambda-als-ziel.md).

**6. Kommt der Fehler vom ALB oder von der Anwendung?** Metriken der letzten Stunde:
```bash
for M in HTTPCode_ELB_5XX_Count HTTPCode_Target_5XX_Count TargetConnectionErrorCount; do
  echo "$M"
  aws cloudwatch get-metric-statistics --namespace AWS/ApplicationELB --metric-name "$M" \
    --dimensions Name=LoadBalancer,Value="${ALB_ARN##*:loadbalancer/}" \
    --start-time "$(date -u -d '1 hour ago' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
    --period 300 --statistics Sum --query 'Datapoints[].[Timestamp,Sum]' --output text
done
```
`HTTPCode_Target_5XX_Count` hat Werte → Fehler steckt in der Anwendung, dort ins Log schauen. Keine Ausgabe → Fehler kam nicht vor.

## Prüfen, ob es geht
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
for i in $(seq 20); do
  curl -s -o /dev/null -w '%{http_code}\n' "http://$ALB_DNS/"
done | sort | uniq -c
```
Erwartet: `20 200`. Leitet der Listener auf HTTPS um, kommt `301`, dann mit `https://` testen.

## Typische Fehler
- Alle Ziele `unhealthy`, trotzdem kommen Antworten → der ALB schickt dann an alle, Health Check beheben.
- Port der Target Group ist falsch → lässt sich nicht ändern, Ziele mit richtigem Port neu registrieren.

## Aufräumen
Falls geändert, Idle Timeout zurückstellen:
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" \
  --attributes Key=idle_timeout.timeout_seconds,Value=60
```

## Mehr dazu
- [AWS: ALB-Fehler lösen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS: Metriken des ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [Access Logs einschalten](access-logs-nach-s3.md)
