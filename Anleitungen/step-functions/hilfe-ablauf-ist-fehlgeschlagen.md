[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Ablauf ist fehlgeschlagen

## Ziel
Ein Ablauf ist rot. Du findest heraus, welcher Schritt schuld ist und warum.

## Zuerst: den Fehler finden
1. Step Functions → **State machines** → deinen Ablauf öffnen.
2. Die Ausführung mit **Failed** öffnen.
3. Den roten Schritt anklicken und den Fehler lesen. Bei Express steht er in den [Logs](kurzer-guenstiger-ablauf-express.md).

## Fall 1: Der Ablauf darf etwas nicht
```
AccessDeniedException
States.Permissions
```
**Das heisst:** Der Rolle des Ablaufs fehlt ein Recht. Es zählt die Rolle des **Ablaufs**, nicht die der Funktion.

**Das machst du:** IAM → **Roles** → Rolle des Ablaufs → **Add permissions** → **Create inline policy** → genanntes Recht ergänzen.

## Fall 2: Ein Feld gibt es nicht
```
States.Runtime
States.QueryEvaluationError
```
**Das heisst:** Der Schritt sucht ein Feld, das er nicht bekommen hat. Oft ist es falsch geschrieben.

**Das machst du:** Beim roten Schritt **Input** ansehen und den Namen vergleichen mit dem, was bei `$.` oder in `{% %}` steht.

## Fall 3: Fehler im Python-Code
```
KeyError
```
**Das heisst:** Der Ablauf ist gut, aber die Funktion darin stürzt ab.

**Das machst du:** [Hilfe: Funktion gibt einen Fehler](../lambda/hilfe-funktion-gibt-einen-fehler.md).

## Fall 4: Zu langsam
```
States.Timeout
```
**Das heisst:** Der Schritt hat länger gedauert als erlaubt.

**Das machst du:** `TimeoutSeconds` erhöhen.

## Fall 5: Zu viele Daten
```
States.DataLimitExceeded
```
**Das heisst:** Zwischen zwei Schritten gehen höchstens 256 KiB.

**Das machst du:** Daten in S3 ablegen und nur den Dateinamen weitergeben.

## Fall 6: Er hört nicht auf
```
Running
```
**Das heisst:** Der Ablauf wartet auf etwas.

**Das machst du:** Bei `.waitForTaskToken` fehlt die [Bestätigung](warten-bis-jemand-ja-sagt-task-token.md). Bei `.sync` läuft der Job noch, oder der Rolle fehlt `ecs:DescribeTasks`.

## Prüfen
- Nur ein Recht geändert? **Recover** → **Redrive from failure**. Es geht beim roten Schritt weiter.
- Den Ablauf selbst geändert? Neu starten.

Am Schluss steht **Succeeded**.

## Typische Fehler
- `Catch` greift nicht → `States.ALL` fängt `States.Runtime` und `States.DataLimitExceeded` nicht.
- Redrive fehlt → Geht nur bei Standard und höchstens 14 Tage lang.

## Aufräumen
Nichts nötig.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Retry und Catch](aufgaben/bei-fehler-nochmals-versuchen.md) · [AWS: Fehlernamen](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html) · [AWS: Redrive](https://docs.aws.amazon.com/step-functions/latest/dg/redrive-executions.html)

---

**Dienst:** Step Functions · **Stichwörter:** step functions, fehlersuche, failed, execution failed, States.TaskFailed, States.Runtime, States.Timeout, States.Permissions, AccessDeniedException, get-execution-history, redrive, ausführung fehlgeschlagen, hängt, running
