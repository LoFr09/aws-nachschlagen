[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Task nach Zeitplan starten (EventBridge Scheduler)

**Dienst:** ECS, EventBridge · **Stichwörter:** ecs, geplanter task, scheduled task, cron, eventbridge scheduler, run-task, zeitplan, create-schedule, scheduler.amazonaws.com, iam:PassRole, zeitzone

## Ziel
Ein Container startet täglich um 02:00 Uhr Schweizer Zeit. Der Scheduler ist der Wecker.

## Voraussetzungen
[Einmaliger Task `einmal-job`](einmaligen-task-starten.md). Er muss von selbst enden, sonst laufen jeden Tag mehr.

## Schritte in der Konsole
1. VPC → **Subnets**: ID des öffentlichen Subnetzes kopieren.
2. VPC → **Security Groups**: ID kopieren.
3. EventBridge → Scheduler → **Schedules** → **Create schedule** → Name `nacht-job-plan`.
4. **Recurring schedule** → **Cron-based schedule**: `0 2 * * ? *`.
5. **Flexible time window** **Off**, **Timezone** `Europe/Zurich` → **Next**.
6. **All APIs** → `ECS` suchen → **Amazon ECS** → **RunTask**.
7. Cluster `webshop-cluster`, Task `einmal-job`, **Launch type** **FARGATE**.
8. Beide IDs eintragen, öffentliche IP einschalten → **Next**.
9. **Permissions** → **Create new role for this schedule** → **Next** → **Create schedule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Werktags um 18:30 | `30 18 ? * MON-FRI *` |
| Alle 15 Minuten | **Rate-based schedule**, 15 Minuten |
| Nur einmal | **One-time schedule** |
| Lambda statt Container | [Lambda-Zeitplan](../lambda/zeitplan-mit-eventbridge.md) |

## Prüfen
Kurz auf jede Minute stellen. ECS → Cluster → **Tasks** → Filter **Stopped**: Exit code `0`. Danach zurückstellen.

## Typische Fehler
- Nichts startet → Rolle des Zeitplans braucht `ecs:RunTask` und `iam:PassRole` auf Execution Role und Task Role.
- Falsche Stunde → **Timezone** prüfen.
- Cron abgelehnt → sechs Felder, Tag oder Wochentag ist `?`.
- Image nicht ladbar → öffentliche IP an.

## Aufräumen
Zuerst den Zeitplan löschen, sonst kostet er weiter. Dann Rolle und Task Definition.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [AWS: ECS mit Scheduler](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/tasks-scheduled-eventbridge-scheduler.html) · [AWS: Cron und Rate](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
