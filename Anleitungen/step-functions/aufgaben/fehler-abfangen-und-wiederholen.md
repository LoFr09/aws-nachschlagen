[Startseite](../../../README.md) · [Step Functions](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehler abfangen und Schritt wiederholen (Retry, Catch)

**Dienst:** Step Functions · **Stichwörter:** retry, catch, wiederholen, fehlerbehandlung, states.all, backoffrate, maxattempts, intervalseconds, sns publish, benachrichtigung bei fehler

## Aufgabe
Ein Schritt ruft einen Dienst auf, der manchmal kurz ausfällt. Der Ablauf soll es dreimal neu versuchen. Klappt es nicht, geht eine Meldung an SNS, und der Ablauf endet als Fehler.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

«Neu versuchen» heisst `Retry`. «Klappt es nicht» heisst `Catch`.

1. SNS → Topic `betrieb-alarm` mit Mail-Abo: [Anleitung](../../sns/topic-mit-email-abo.md).
2. Lambda → Funktion `bezahlen`, Runtime Python. Zum Testen stürzt sie immer ab:

```python
def lambda_handler(event, context):
    raise Exception("Test")
```

3. Step Functions → **State machines** → **Create state machine** → **Create from blank**, Name `bezahl-ablauf`, Typ **Standard** → **Continue**.
4. Auf **Code** wechseln, alles ersetzen, Kontonummer anpassen → **Create** → **Confirm**.

```json
{
  "StartAt": "Bezahlen",
  "States": {
    "Bezahlen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "arn:aws:lambda:eu-central-1:111122223333:function:bezahlen",
        "Payload.$": "$"
      },
      "TimeoutSeconds": 30,
      "Retry": [
        { "ErrorEquals": ["States.ALL"], "IntervalSeconds": 2, "MaxAttempts": 3, "BackoffRate": 2 }
      ],
      "Catch": [
        { "ErrorEquals": ["States.ALL"], "ResultPath": "$.fehler", "Next": "Melden" }
      ],
      "End": true
    },
    "Melden": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:eu-central-1:111122223333:betrieb-alarm",
        "Message.$": "States.JsonToString($.fehler)"
      },
      "Next": "Fehlgeschlagen"
    },
    "Fehlgeschlagen": { "Type": "Fail", "Error": "BezahlungFehlgeschlagen" }
  }
}
```

- `Retry` wartet 2, dann 4, dann 8 Sekunden. `BackoffRate` 2 verdoppelt die Pause.
- `Catch` greift erst, wenn alle Versuche vorbei sind.
- `States.ALL` heisst «jeder Fehler». Es steht allein und als letzter Eintrag.

</details>

## Prüfen
**Start execution** mit `{}`. Der Verlauf zeigt 4 Versuche (1 plus 3), dann «Melden», dann «Fehlgeschlagen». Die Mail ist da. Danach `raise` durch `return {"ok": True}` ersetzen: **Succeeded**.

## Wenn es nicht geht
- Keine Wiederholung → die Funktion fängt den Fehler selbst ab. Sie muss abstürzen.
- «Melden» scheitert → der Rolle fehlt `sns:Publish`.
- Eingabe ist nach dem Fehler weg → `ResultPath` im `Catch` fehlt.
- Ablauf endet grün trotz Fehler → nach «Melden» fehlt der Fail-Schritt.

## Aufräumen
State Machine, Funktion, Log Group, Topic, Rollen.

Quelle: [AWS: Fehler behandeln](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html)
