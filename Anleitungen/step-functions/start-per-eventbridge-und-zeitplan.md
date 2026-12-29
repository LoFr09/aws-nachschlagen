[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# State Machine per Ereignis und per Zeitplan starten

**Dienst:** Step Functions, EventBridge · **Stichwörter:** step functions, eventbridge, regel, rule, scheduler, zeitplan, cron, automatisch starten, states:StartExecution, trigger, events.amazonaws.com, scheduler.amazonaws.com

## Ziel
Ein Ablauf startet von selbst: bei jedem Ereignis «Bestellung erstellt» und täglich um 06:00.

## Voraussetzungen
State Machine `hallo-ablauf`, siehe [Erste State Machine](erste-state-machine-anlegen.md).

## Schritte in der Konsole
**Bei einem Ereignis:**
1. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
2. Name `bestellung-startet-ablauf`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, einfügen → **Next**.
   ```json
   {
     "source": ["firma.webshop"],
     "detail-type": ["Bestellung erstellt"]
   }
   ```
4. **AWS service** → **Step Functions state machine** → `hallo-ablauf`.
5. **Create a new role for this specific resource** → **Next** bis **Create rule**.

**Nach Uhrzeit:**
1. EventBridge → **Scheduler** → **Schedules** → **Create schedule**, Name `ablauf-taeglich`.
2. **Recurring schedule** → **Cron-based schedule**: `0 6 * * ? *`, Zeitzone `Europe/Zurich`, **Flexible time window** auf **Off** → **Next**.
3. **Templated targets** → **StartExecution** → `hallo-ablauf`, Input `{"quelle": "zeitplan"}` → **Next**.
4. **Create new role for this schedule** → **Next** → **Create schedule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Datei in S3 startet den Ablauf | [S3-Muster](../eventbridge/s3-events-ueber-eventbridge.md) in Schritt 3 |
| Andere Zeiten | [Zeitausdrücke](../eventbridge/regel-mit-zeitplan.md) |

## Prüfen
**Event buses** → **Send events**: Source `firma.webshop`, Detail type `Bestellung erstellt`, Detail `{"id": "A-100"}`. Die State Machine zeigt eine neue Ausführung.

## Typische Fehler
- Keine Ausführung → der Rolle fehlt `states:StartExecution`.
- Falsche Stunde → Zeitzone ist UTC.
- Daten nicht gefunden → beim Ereignis stehen sie in `$states.input.detail`.

## Aufräumen
Zeitplan, Regel und beide Rollen löschen, dann die State Machine.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Regel löst nicht aus](../eventbridge/fehlersuche-regel-loest-nicht-aus.md) · [AWS: Start durch Ereignis](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-cloudwatch-events-s3.html) · [AWS: Ziele im Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-targets-templated.html)
