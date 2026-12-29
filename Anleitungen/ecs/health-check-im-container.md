[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Health Check im Container einrichten

**Dienst:** ECS · **Stichwörter:** ecs, health check, healthcheck, container health, HEALTHY, UNHEALTHY, UNKNOWN, CMD-SHELL, startPeriod, interval, retries, Task failed container health checks, wget, curl

## Ziel
ECS fragt regelmässig im Container: Lebst du noch? Kommt keine gute Antwort, ersetzt der Service den Task (laufender Container).

## Voraussetzungen
[Laufender Service `webshop-api`](service-hinter-alb-zwei-az.md). Im Image ist `wget`, bei `nginx:alpine` ist es dabei.

## Schritte in der Konsole
1. ECS → **Task definitions** → `webshop-api` → **Create new revision**.
2. Container `webshop` → **HealthCheck** aufklappen.
3. Command eintragen:

```
CMD-SHELL, wget -q -O /dev/null http://127.0.0.1/ || exit 1
```

4. Interval `10`, Timeout `5`, Start period `30`, Retries `3`.
5. **Create**.
6. Service `webshop-api` → **Update service** → neue Revision → **Update**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Port 8080, Pfad `/health` | `http://127.0.0.1:8080/health` |
| Im Image ist nur `curl` | `curl -f http://127.0.0.1/ \|\| exit 1` |
| Alle 30 Sekunden | Interval `30` |
| Nach 5 Fehlversuchen | Retries `5` (höchstens 10) |
| Programm startet langsam | Start period höher (höchstens 300) |

## Prüfen
Service → **Tasks** → Task öffnen: Health status **Healthy**.

## Typische Fehler
- Immer `UNHEALTHY`, Programm läuft aber → `wget` oder `curl` fehlt im Image, oder Port falsch.
- `UNKNOWN` → kurz warten, dann prüfen, ob der Task die neue Revision hat.
- `HEALTHCHECK` im Dockerfile wirkt nicht → ECS liest nur die Task Definition.
- Target Group meldet `unhealthy` → das ist eine eigene Prüfung: [Health Check am ALB](../elb/health-check-einstellen-und-fehler-finden.md).

## Aufräumen
Service auf die alte Revision stellen, dann die neue abmelden: **Actions** → **Deregister**.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Circuit Breaker](deployment-circuit-breaker-rollback.md) · [Fehlersuche](fehlersuche-tasks-stoppen-sofort.md) · [AWS: Container Health Checks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/healthcheck.html)
