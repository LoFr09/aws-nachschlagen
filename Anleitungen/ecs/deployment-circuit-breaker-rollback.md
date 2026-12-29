[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlerhaftes Deployment automatisch zurückrollen (Circuit Breaker)

**Dienst:** ECS · **Stichwörter:** ecs, deployment circuit breaker, rollback, automatisch zurückrollen, rolloutState, FAILED, ROLLBACK_SUCCESSFUL, deploymentConfiguration, rolling update, kaputtes image

## Ziel
Der Circuit Breaker ist eine Sicherung. Startet die neue Fassung nicht, geht der Service von selbst auf die letzte gute zurück.

## Voraussetzungen
[Laufender Service `webshop-api`](service-hinter-alb-zwei-az.md) mit mindestens einem fertigen Deployment (Ausrollen).

## Schritte in der Konsole
1. ECS → `webshop-cluster` → Service `webshop-api` → **Update service**.
2. **Deployment failure detection** aufklappen.
3. **Use the Amazon ECS deployment circuit breaker** anhaken.
4. **Rollback on failures** anhaken.
5. **Update**.

Bei neuen Services aus der Konsole ist beides schon an.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Zurück bei hoher Fehlerzahl oder CPU | **Use CloudWatch alarm(s)** und Alarm wählen |
| Nur stoppen, nicht zurück | **Rollback on failures** weglassen |
| Keine Unterbrechung beim Ausrollen | **Min running tasks** `100`, **Max running tasks** `200` |
| Von Hand zurück | alte Revision wählen: [Ausrollen](neues-image-ausrollen.md) |

## Prüfen
1. Neue Revision der Task Definition mit falschem Tag anlegen, zum Beispiel `webshop:gibt-es-nicht`.
2. Service darauf umstellen.
3. Unter **Deployments** einige Minuten warten: Rollback, danach läuft wieder die alte Revision.

## Typische Fehler
- Kein Rollback → **Rollback on failures** fehlt, oder es gab noch nie ein gutes Deployment.
- Dauert lange → er löst frühestens nach 3 Fehlern aus.
- Programm kaputt, trotzdem kein Rollback → [Health Check](health-check-im-container.md) fehlt.
- Einstellung abgelehnt → geht nur mit **Rolling update**.

## Aufräumen
Kaputte Revision: **Actions** → **Deregister**. Die Sicherung selbst kann eingeschaltet bleiben.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-tasks-stoppen-sofort.md) · [AWS: Circuit Breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html)
