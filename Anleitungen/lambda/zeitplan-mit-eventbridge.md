[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda nach Zeitplan starten (EventBridge)

**Dienst:** Lambda, EventBridge · **Stichwörter:** lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger

## Ziel
EventBridge ist der Wecker von AWS. Er startet deine Funktion regelmässig, zum Beispiel alle 5 Minuten.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md)

## Schritte in der Konsole
1. Lambda → `report-schreiber` → **Add trigger**.
2. Quelle **EventBridge (CloudWatch Events)**.
3. Neue Regel anlegen, Name `report-alle-5-minuten`.
4. Regeltyp **Schedule expression**, Wert `rate(5 minutes)`.
5. **Add**. Das Recht zum Aufruf setzt die Konsole selbst.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ausdruck |
|---|---|
| jede Minute | `rate(1 minute)` |
| jede Stunde | `rate(1 hour)` |
| täglich 06:00 UTC | `cron(0 6 * * ? *)` |
| Montag bis Freitag 18:00 UTC | `cron(0 18 ? * MON-FRI *)` |
| Schweizer Zeit oder nur einmal | [EventBridge Scheduler](../eventbridge/scheduler-einmal-mit-zeitzone.md) |

Cron heisst: Minute, Stunde, Tag, Monat, Wochentag, Jahr. Tag oder Wochentag ist immer `?`.

## Prüfen
1. **Configuration** → **Triggers**: EventBridge steht dort.
2. Kurz warten → **Monitor** → **View CloudWatch logs**: alle 5 Minuten ein `START`.

## Typische Fehler
- `ScheduleExpression is not valid` → Cron braucht sechs Felder. Bei 1 heisst es `minute`, sonst `minutes`.
- Läuft zur falschen Stunde → Regeln rechnen in UTC (Weltzeit). Schweiz: im Winter 1, im Sommer 2 Stunden abziehen.
- Regel da, Funktion läuft nie → Trigger in Lambda neu anlegen, dann ist das Recht gesetzt.

## Aufräumen
EventBridge → **Rules** → `report-alle-5-minuten` löschen. Sonst läuft und kostet die Funktion weiter.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Zeitplan in EventBridge](../eventbridge/regel-mit-zeitplan.md) · [Policy: Aufruf durch EventBridge](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md) · [AWS: Zeitplan für Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html)
