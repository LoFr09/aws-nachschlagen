[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service auf Fargate Spot laufen lassen

**Dienst:** ECS · **Stichwörter:** ecs, fargate spot, FARGATE_SPOT, capacity provider, capacity provider strategy, base, weight, kosten sparen, SpotInterruption, Your Spot Task was interrupted, stopTimeout

## Ziel
Fargate Spot ist günstiger, aber AWS darf die Tasks (laufende Container) mit 2 Minuten Vorwarnung stoppen. Hier laufen 2 Tasks normal und 3 auf Spot.

## Voraussetzungen
[Laufender Service `webshop-api`](service-hinter-alb-zwei-az.md)

## Schritte in der Konsole
1. ECS → `webshop-cluster` → Service `webshop-api` → **Update service**.
2. **Force new deployment** anhaken.
3. Desired tasks `5`.
4. **Compute options** → **Capacity provider strategy** → **Use custom**.
5. `FARGATE`: Base `1`, Weight `1`.
6. **Add capacity provider strategy** → `FARGATE_SPOT`: Base `0`, Weight `3`.
7. **Update**.

Base heisst: So viele Tasks laufen sicher dort. Weight ist das Verhältnis für den Rest, hier 1 zu 3.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alles auf Spot | nur `FARGATE_SPOT`, Weight `1` |
| Mindestens 2 sicher | `FARGATE` Base `2` |
| Halb und halb | beide Weight `1`, Base `0` |
| Einmaliger Task auf Spot | gleiche Auswahl bei [Run task](einmaligen-task-starten.md) |

## Prüfen
Service → **Tasks** → Tasks öffnen: Capacity provider ist zweimal `FARGATE` und dreimal `FARGATE_SPOT`.

## Typische Fehler
- `FARGATE_SPOT` fehlt in der Auswahl → Cluster wurde nicht in der Konsole angelegt. In der Konsole neu anlegen, dort ist beides dabei.
- Update abgelehnt → **Force new deployment** fehlt.
- Tasks bleiben `PENDING` → kein Spot frei. Base bei `FARGATE` erhöhen.
- `Your Spot Task was interrupted` → normal. Mehrere Tasks laufen lassen.

## Aufräumen
Desired tasks `2`, nur `FARGATE` mit Weight `1`, **Force new deployment** → **Update**. Auch Spot kostet, solange Tasks laufen.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Auto Scaling](service-auto-scaling-cpu.md) · [AWS: Fargate Spot](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html)
