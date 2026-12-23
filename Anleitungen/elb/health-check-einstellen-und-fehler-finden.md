[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Health Check der Target Group einstellen und unhealthy Ziele finden

**Dienst:** Elastic Load Balancing · **Stichwörter:** health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch

## Ziel
Den Health Check passend zur Anwendung einstellen und bei `unhealthy` Zielen über den Reason Code schnell die Ursache finden.

## Voraussetzungen
- Target Group mit Zielen: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)

## Schritte in der Konsole
1. EC2 → **Target Groups** → `web-tg` → Tab **Targets**: Spalte **Health status** und **Health status details** lesen.
2. Ändern: Tab **Health checks** → **Edit**.
3. **Health check path:** z. B. `/` oder `/health.html`. Unter **Advanced health check settings**: Healthy threshold, Unhealthy threshold, Timeout, Interval, **Success codes** (z. B. `200` oder `200-299`).
4. **Save changes**.

## Schritte mit der CLI
```bash
# Zustand und Grund pro Ziel
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason,TargetHealth.Description]' \
  --output table

# Health Check anpassen: Pfad und erlaubte Codes
aws elbv2 modify-target-group --target-group-arn "$TG_ARN" \
  --health-check-path / --matcher HttpCode=200-299

# Schneller gesund werden (zum Testen): kürzeres Intervall, weniger Schwellwerte
aws elbv2 modify-target-group --target-group-arn "$TG_ARN" \
  --health-check-interval-seconds 10 --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 --unhealthy-threshold-count 2
```

Auf der Instanz selbst prüfen (Session Manager oder Run Command):
```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost/
systemctl is-active httpd
ls -l /var/www/html/
```

## Prüfen, ob es geht
`describe-target-health` zeigt für alle Ziele `healthy`. Ein Aufruf über den ALB-DNS-Namen liefert die Seite.

## Typische Fehler
Den Reason Code lesen und von dort aus suchen. Er sagt, wo der Weg bricht.

| Reason | Bedeutung | Was du prüfst |
|---|---|---|
| `Elb.RegistrationInProgress` / `Elb.InitialHealthChecking` | Ziel ist neu, Prüfung läuft | Warten, bis die nötige Zahl Prüfungen (Healthy threshold) durch ist. |
| `Target.Timeout` | ALB erreicht die Instanz nicht | `web-sg` erlaubt Port 80 von `alb-sg`? Apache läuft? |
| `Target.ResponseCodeMismatch` | Webserver antwortet, aber mit falschem Code | Bei 403: `index.html` fehlt. Bei 404: Health-Check-Pfad gibt es nicht. Success codes prüfen. |
| `Target.FailedHealthChecks` | Fehler beim Verbindungsaufbau oder kaputte Antwort | Läuft der Dienst auf dem Port der Target Group? |
| `Target.NotInUse` | Target Group hängt an keinem Load Balancer, oder die AZ des Ziels ist am ALB nicht aktiviert | Listener leitet an diese Target Group weiter? Subnet dieser AZ am ALB? |
| `Target.NotRegistered` | Ziel ist nicht in der Gruppe | Registrieren oder ASG mit der Target Group verbinden. |
| `Target.InvalidState` | Instanz gestoppt oder beendet | Instanz starten oder ersetzen lassen. |

Weitere:
- Alle Ziele kurz nach dem Start `unhealthy`, später `healthy` → User Data war noch nicht fertig. Normal. Mit Auto Scaling eine Health Check Grace Period setzen.
- Auto Scaling ersetzt Instanzen ständig → ASG-Health-Check-Typ `ELB`, aber Webseite kaputt → Ursache auf der Instanz beheben, nicht den Health Check abschalten.
- Fehlerbild ohne ALB lesen: Timeout heisst Firewall, «Verbindung verweigert» heisst kein Dienst, 403 heisst Dienst läuft, Startseite fehlt.

## Aufräumen
Nichts Zusätzliches. Einstellungen gehören zur Target Group und verschwinden mit ihr.

## Passende Policys
- [../../Policy/ec2/ec2-nur-lesen.md](../../Policy/ec2/ec2-nur-lesen.md)
