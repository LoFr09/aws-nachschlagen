[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Lambda aus Step Functions aufrufen

**Dienst:** Step Functions, Lambda · **Stichwörter:** step functions, lambda invoke, task, payload, arn:aws:states:::lambda:invoke, retry, lambda:InvokeFunction, States.TaskFailed, AccessDeniedException, funktion aufrufen

## Ziel
Der Ablauf `preis-ablauf` ruft die Funktion `preis-rechner` auf und gibt ihr Ergebnis zurück.

## Schritte in der Konsole
1. Lambda → **Create function** → Name `preis-rechner`, Runtime Python. Diesen Code einfügen → **Deploy**.
```python
def lambda_handler(event, context):
    return {"total": event["menge"] * event["preis"]}
```
2. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
3. Name `preis-ablauf`, Typ **Standard** → **Continue**.
4. Auf **Code** wechseln, alles ersetzen, Kontonummer anpassen.
```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "PreisRechnen",
  "States": {
    "PreisRechnen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Arguments": {
        "FunctionName": "arn:aws:lambda:eu-central-1:111122223333:function:preis-rechner",
        "Payload": "{% $states.input %}"
      },
      "Output": "{% $states.result.Payload %}",
      "Retry": [
        {
          "ErrorEquals": ["Lambda.ServiceException", "Lambda.SdkClientException", "Lambda.TooManyRequestsException"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2
        }
      ],
      "End": true
    }
  }
}
```
5. **Create** → **Confirm**. Die Konsole legt die Rolle mit `lambda:InvokeFunction` an.

`Payload` geht an die Funktion. `Retry` versucht es bei kurzen Störungen nochmals.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Zweite Funktion danach | zweiten Task anfügen, beim ersten `"Next"` statt `"End"` |
| Bei Fehler etwas tun | [Retry und Catch](aufgaben/fehler-abfangen-und-wiederholen.md) |
| Nur Mail oder Datenbank | geht [ohne Lambda](sns-und-sqs-direkt-aufrufen.md) |

## Prüfen
**Start execution** mit `{"menge": 3, "preis": 20}`. Output ist `{"total": 60}`.

## Typische Fehler
- `AccessDeniedException` → der Rolle fehlt `lambda:InvokeFunction` auf diese Funktion. Bei Version oder Alias `:*` an die ARN hängen.
- Output voller fremder Felder → `$states.result.Payload` fehlt.
- `KeyError` → Feld fehlt im Input.

## Aufräumen
State Machine, Funktion, Log Group und beide Rollen löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Policy: Lambda aufrufen](../../Policy/lambda/lambda-aufrufen-duerfen.md) · [AWS: Lambda aus Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-lambda.html)
