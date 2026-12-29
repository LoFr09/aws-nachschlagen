[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EventBridge: Zeitplan anlegen (Regel oder Scheduler)

**Dienst:** EventBridge · **Stichwörter:** eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone

## Ziel
Regelmässig starten, hier die Funktion `report-schreiber`. Nimm den **Scheduler**. Verlangt die Aufgabe eine «Regel», nimm die alte Art (legacy).

## Schritte in der Konsole
**Scheduler (neu, kann Zeitzonen):**
1. EventBridge → **Scheduler** → **Schedules** → **Create schedule**, Name `report-taeglich`.
2. **Recurring schedule** → **Cron-based schedule**: `0 6 * * ? *`, Zeitzone `Europe/Zurich`.
3. **Flexible time window** auf **Off** → **Next**.
4. **Templated targets** → **AWS Lambda Invoke** → `report-schreiber` → **Next**.
5. **Create new role for this schedule** → **Next** → **Create schedule**.

**Regel (legacy, rechnet in UTC):**
1. EventBridge → unter **Scheduler** → **Scheduled rule (legacy)** → **Create scheduled rule**.
2. Name `report-alle-5-minuten`. Zeitplan: regelmässige Rate, `5` Minuten → **Next**.
3. **AWS service** → **Lambda function** → `report-schreiber` → **Next** bis **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ausdruck |
|---|---|
| Alle 5 Minuten | `rate(5 minutes)` |
| Täglich 06:00 | `cron(0 6 * * ? *)` |
| Montag bis Freitag 18:00 | `cron(0 18 ? * MON-FRI *)` |

Cron: Minute, Stunde, Tag, Monat, Wochentag, Jahr. Bei Tag oder Wochentag steht ein `?`.
UTC: 06:00 in der Schweiz ist im Winter `5`, im Sommer `4`.

## Prüfen
Lambda → **Monitor** → **View CloudWatch logs** zeigt einen neuen Aufruf.

## Typische Fehler
- Ausdruck ungültig → sechs Felder nötig, oder `?` fehlt.
- Funktion startet nicht → Rolle braucht `lambda:InvokeFunction`. Bei der Regel das Ziel neu hinzufügen.

## Aufräumen
Zeitplan und Rolle löschen, oder die Regel.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Einmal ausführen](scheduler-einmal-mit-zeitzone.md) · [AWS: Regel (legacy)](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)
