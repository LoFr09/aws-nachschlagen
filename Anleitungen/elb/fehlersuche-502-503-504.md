[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: ALB meldet 502, 503 oder 504

**Dienst:** Elastic Load Balancing · **Stichwörter:** 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout

## Ziel
Die Zahl sagt dir, wo du suchen musst.

| Code | Heisst |
|---|---|
| 502 | Der Server antwortet kaputt oder bricht ab |
| 503 | Es gibt keinen Server für diese Anfrage |
| 504 | Der Server antwortet nicht rechtzeitig |

## Der Reihe nach prüfen
1. EC2 → **Target Groups** (Zielliste) → Tab **Targets** ansehen.
2. **Load Balancers** → **Listeners and rules**: Zeigt die Regel auf die richtige Target Group?
3. Auf dem Server (**Connect** → **Session Manager**) testen:
```bash
sudo ss -tlnp                 # Welcher Port ist offen?
curl -i http://localhost/     # Antwortet der Webserver?
```

| Symptom | Beheben |
|---|---|
| 503, Liste ist leer | Server eintragen oder [Auto Scaling Group](../auto-scaling/asg-mit-launch-template-hinter-alb.md) verbinden |
| 503, Ziel ist `unused` | Zone beim Load Balancer einschalten, Regel prüfen |
| 502, `curl` scheitert auch | Webserver starten, Port vergleichen |
| 502 bei Lambda | [Antwort prüfen](lambda-als-ziel.md) |
| 502 nur beim Austauschen von Servern | [Deregistration Delay](deregistration-delay-einstellen.md) erhöhen |
| 502 ab und zu | Keep-Alive am Webserver länger als 60 Sekunden |
| 504, `curl` ist schnell | Firewall: Port von `alb-sg` erlauben. [Network ACL](../vpc/network-acl-anlegen.md): zurück `1024-65535` |
| 504, `curl` ist langsam | Load Balancer → **Attributes** → **Connection idle timeout** erhöhen |

## Prüfen
Seite 10-mal laden: kein Fehler. Alle Ziele sind `healthy`.

## Typische Fehler
- Ziel ist `unhealthy` → [Grund nachschlagen](health-check-einstellen-und-fehler-finden.md).
- Falscher Port in der Target Group → Neue anlegen.
- `500` → Meist die Anwendung. Log auf dem Server lesen.

## Aufräumen
**Connection idle timeout** zurück auf `60`. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [Access Logs](access-logs-nach-s3.md) · [AWS: ALB-Fehler](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
