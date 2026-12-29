[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Ausführung fehlgeschlagen

**Dienst:** Step Functions · **Stichwörter:** step functions, fehlersuche, failed, execution failed, States.TaskFailed, States.Runtime, States.Timeout, States.Permissions, AccessDeniedException, get-execution-history, redrive, ausführung fehlgeschlagen, hängt, running

## Ziel
Finden, welcher Schritt gescheitert ist und warum.

## Der Reihe nach prüfen
1. Step Functions → **State machines** → Ablauf → Ausführung mit **Failed** öffnen.
2. Den roten Schritt anklicken. **Input**, **Output** und **Details** lesen. Bei Express steht alles in den [Logs](express-workflow-mit-logs.md).
3. Fehlernamen in der Tabelle suchen:

| Fehler | Heisst | Beheben |
|---|---|---|
| `AccessDeniedException`, `States.Permissions` | Rolle des Ablaufs darf nicht | Recht ergänzen, siehe unten |
| `States.QueryEvaluationError` | Feld in `{% %}` gibt es nicht | Input des Schritts vergleichen |
| `States.Runtime` | Pfad mit `$.` zeigt ins Leere | Pfad oder Input korrigieren |
| `States.Timeout` | dauerte zu lange | `TimeoutSeconds` erhöhen |
| `States.DataLimitExceeded` | mehr als 256 KiB Daten | Daten in S3 ablegen, nur den Namen weitergeben |
| `KeyError` | Fehler im Python-Code | Logs der Funktion lesen |

**Recht ergänzen:** IAM → **Roles** → Rolle des Ablaufs → **Add permissions** → **Create inline policy**.

**Bleibt auf Running?** Bei `.waitForTaskToken` fehlt die [Bestätigung](auf-bestaetigung-warten-mit-task-token.md). Bei `.sync` läuft der Job noch, oder `ecs:DescribeTasks` fehlt.

## Prüfen
- Nur Recht oder Ziel korrigiert: **Recover** → **Redrive from failure**. Der Ablauf läuft ab dem roten Schritt weiter.
- Ablauf selbst geändert: neu starten. Redrive nimmt den alten Code.

Die Ausführung zeigt **Succeeded**.

## Typische Fehler
- Falsche Rolle geändert → für den Aufruf zählt die Rolle des Ablaufs, nicht die der Funktion.
- `Catch` greift nicht → `States.ALL` fängt `States.Runtime` und `States.DataLimitExceeded` nicht.
- Redrive geht nicht → nur Standard, höchstens 14 Tage.

## Aufräumen
Nichts.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Retry und Catch](aufgaben/fehler-abfangen-und-wiederholen.md) · [AWS: Fehlernamen](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) · [AWS: Redrive](https://docs.aws.amazon.com/step-functions/latest/dg/redrive-executions.html)
