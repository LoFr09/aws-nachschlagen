[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Ausführung fehlgeschlagen

**Dienst:** Step Functions · **Stichwörter:** step functions, fehlersuche, failed, execution failed, States.TaskFailed, States.Runtime, States.Timeout, States.Permissions, AccessDeniedException, get-execution-history, redrive, ausführung fehlgeschlagen, hängt, running

## Ziel
Herausfinden, welcher Schritt gescheitert ist und warum. Danach ab dieser Stelle weiterlaufen lassen.

## Voraussetzungen
State Machine vom Typ Standard. Bei Express stehen Fehler nur in den [Logs](express-workflow-mit-logs.md).

## Der Reihe nach prüfen
Konsole: **State machines** → Name → fehlgeschlagene Ausführung → roter Schritt → Tabs **Input**, **Output**, **Details**.

```bash
export AWS_REGION=eu-central-1
NAME=preis-ablauf   # Name deiner State Machine
SM_ARN=$(aws stepfunctions list-state-machines \
  --query "stateMachines[?name=='$NAME'].stateMachineArn" --output text)

# 1. Letzte fehlgeschlagene Ausführung
EXEC=$(aws stepfunctions list-executions --state-machine-arn $SM_ARN \
  --status-filter FAILED --query 'executions[0].executionArn' --output text)

# 2. Fehler und Ursache
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Fehler:error,Ursache:cause,Input:input}'

# 3. Letzte Ereignisse: welcher Schritt war es?
aws stepfunctions get-execution-history --execution-arn $EXEC --reverse-order --max-items 5

# 4. Rolle und ihre Rechte
ROLLE=$(aws stepfunctions describe-state-machine --state-machine-arn $SM_ARN --query roleArn --output text)
aws iam list-role-policies --role-name ${ROLLE##*/}
aws iam list-attached-role-policies --role-name ${ROLLE##*/}
```

| Fehler | Ursache | Lösung |
|---|---|---|
| `AccessDeniedException`, `States.Permissions` | Rolle der State Machine darf den Dienst nicht aufrufen | Recht in der Rolle ergänzen |
| `States.QueryEvaluationError` | JSONata-Feld gibt es nicht oder hat den falschen Typ | Input des Schritts ansehen |
| `States.Runtime` | JSONPath zeigt ins Leere | Pfad oder Input korrigieren |
| `States.Timeout` | Schritt dauerte länger als `TimeoutSeconds` | Zeit erhöhen oder Ziel prüfen |
| `States.DataLimitExceeded` | mehr als 256 KiB Daten | Daten in S3 ablegen, nur den Key weitergeben |
| `Lambda.TooManyRequestsException` | Lambda ausgelastet | `Retry` ergänzen |
| Python-Fehler wie `KeyError` | Fehler im Lambda-Code | Logs der Funktion lesen |

Ist kein Fehler da, aber die Ausführung bleibt auf `RUNNING`:
- `.waitForTaskToken` → niemand hat das [Token](auf-bestaetigung-warten-mit-task-token.md) zurückgeschickt.
- `.sync` → der Job läuft noch, oder der Rolle fehlen Rechte wie `ecs:DescribeTasks` und `events:PutRule`.

## Prüfen, ob es geht
War nur ein Recht oder das Ziel falsch, ab dem gescheiterten Schritt weiterlaufen lassen (Konsole: **Recover → Redrive from failure**):
```bash
aws stepfunctions redrive-execution --execution-arn $EXEC
sleep 10
aws stepfunctions describe-execution --execution-arn $EXEC --query status
```
Erwartet: `SUCCEEDED`. Hast du den Ablauf selbst geändert, neu starten statt Redrive, denn Redrive nimmt die alte Definition.

## Typische Fehler
- `EXEC` ist `None` → keine Ausführung mit `FAILED`, auch `TIMED_OUT` und `ABORTED` prüfen.
- Rolle der Funktion statt der State Machine angepasst → für den Aufruf zählt die Rolle der State Machine.
- `Catch` mit `States.ALL` greift nicht → fängt `States.Runtime` und `States.DataLimitExceeded` nicht.
- Redrive geht nicht → nur Standard, höchstens 14 Tage alt.

## Aufräumen
Nichts, es wurde nichts angelegt.

## Mehr dazu
- [AWS: Fehlernamen, Retry und Catch](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html)
- [AWS: Redrive](https://docs.aws.amazon.com/step-functions/latest/dg/redrive-executions.html)
- [Fehler abfangen und wiederholen](aufgaben/fehler-abfangen-und-wiederholen.md)
