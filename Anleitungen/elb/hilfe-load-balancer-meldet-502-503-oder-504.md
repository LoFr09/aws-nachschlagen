[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Load Balancer meldet 502, 503 oder 504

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
| 503, Liste ist leer | Server eintragen oder [Auto Scaling Group](../auto-scaling/mehrere-server-hinter-einem-load-balancer.md) verbinden |
| 503, Ziel ist `unused` | Zone beim Load Balancer einschalten, Regel prüfen |
| 502, `curl` scheitert auch | Webserver starten, Port vergleichen |
| 502 bei Lambda | [Antwort prüfen](funktion-hinter-dem-load-balancer-lambda.md) |
| 502 nur beim Austauschen von Servern | [Deregistration Delay](server-sanft-wegnehmen-deregistration-delay.md) erhöhen |
| 502 ab und zu | Keep-Alive am Webserver länger als 60 Sekunden |
| 504, `curl` ist schnell | Firewall: Port von `alb-sg` erlauben. [Network ACL](../vpc/firewall-fuer-ein-ganzes-subnetz-network-acl.md): zurück `1024-65535` |
| 504, `curl` ist langsam | Load Balancer → **Attributes** → **Connection idle timeout** erhöhen |

## Prüfen
Seite 10-mal laden: kein Fehler. Alle Ziele sind `healthy`.

## Typische Fehler
- Ziel ist `unhealthy` → [Grund nachschlagen](hilfe-server-ist-unhealthy-health-check.md).
- Falscher Port in der Target Group → Neue anlegen.
- `500` → Meist die Anwendung. Log auf dem Server lesen.

## Aufräumen
**Connection idle timeout** zurück auf `60`. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [Access Logs](alle-anfragen-aufschreiben-access-logs.md) · [AWS: ALB-Fehler](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)

---

**Dienst:** Elastic Load Balancing · **Stichwörter:** 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout, Fehlersuche
