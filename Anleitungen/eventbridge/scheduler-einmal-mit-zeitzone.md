[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Einmal zu einer bestimmten Zeit ausführen, mit Zeitzone

**Dienst:** EventBridge Scheduler, SQS · **Stichwörter:** eventbridge scheduler, einmalig, one-time schedule, at, zeitzone, europe/zurich, action-after-completion, delete, erinnerung, sommerzeit, scheduler.amazonaws.com

## Ziel
Der Scheduler ist ein Wecker für AWS. Hier schickt er genau einmal eine Nachricht in die Queue (Warteschlange) `erinnerung-queue` und löscht sich danach selbst.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `erinnerung-queue` → **Create queue**.
2. EventBridge → **Scheduler** → **Schedules** → **Create schedule**, Name `erinnerung-einmal`.
3. **One-time schedule**, Datum, Zeit, Zeitzone `Europe/Zurich`, **Flexible time window** auf **Off** → **Next**.
4. **Templated targets** → **Amazon SQS SendMessage**, Queue `erinnerung-queue`, Text `Wartung beginnt` → **Next**.
5. **Action after schedule completion**: **DELETE**.
6. **Create new role for this schedule** → **Next** → **Create schedule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Jeden Tag, jede Woche | **Recurring schedule**, siehe [Zeitplan](regel-mit-zeitplan.md) |
| Funktion starten | Ziel **AWS Lambda Invoke** |
| Mail senden | Ziel **Amazon SNS Publish** |
| Instanz stoppen | [EC2 stoppen und starten](ec2-abends-stoppen-morgens-starten.md) |
| Zeitplan soll bleiben | bei Schritt 5 **NONE** |

## Prüfen
Zum Testen eine Zeit in 3 Minuten wählen. Danach zeigt `erinnerung-queue` → **Poll for messages** den Text. Der Zeitplan verschwindet kurz darauf aus der Liste.

## Typische Fehler
- Eine oder zwei Stunden daneben → Zeitzone steht auf UTC (Weltzeit).
- Nichts kommt an → eigene Rolle vertraut nicht `scheduler.amazonaws.com`, oder ihr fehlt `sqs:SendMessage`.
- Bis zu einer Minute zu spät → normal.

## Aufräumen
Zeitplan (falls noch da), Queue und Rolle löschen.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Üben](aufgaben/zeitplan-mit-scheduler.md) · [AWS: Arten von Zeitplänen](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) · [AWS: Löschen nach Ablauf](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-delete.html)
