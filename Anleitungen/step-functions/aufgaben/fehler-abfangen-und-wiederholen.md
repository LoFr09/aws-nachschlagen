[Startseite](../../../README.md) · [Step Functions](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehler abfangen und Schritt wiederholen (Retry, Catch)

**Dienst:** Step Functions · **Stichwörter:** retry, catch, wiederholen, fehlerbehandlung, states.all, backoffrate, maxattempts, intervalseconds, sns publish, benachrichtigung bei fehler

## Aufgabe

Ein Schritt ruft einen Dienst auf, der manchmal kurz ausfällt. Der Ablauf soll es dreimal neu versuchen. Klappt es nicht, geht eine Meldung an SNS, und der Ablauf endet als Fehler.

## Lösung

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

- **Retry** kommt zuerst: wartet 2, dann 4, dann 8 Sekunden (`BackoffRate` 2 verdoppelt).
- **Catch** greift erst, wenn alle Versuche vorbei sind.
- `States.ALL` heisst «jeder Fehler». Es muss allein und als letzter Eintrag stehen.
- Die Rolle braucht zusätzlich `sns:Publish` auf das Thema.

## Prüfen

In der Funktion kurz `raise Exception("Test")` einbauen und starten. Im Verlauf stehen 4 Versuche (1 plus 3), dann «Melden», dann «Fehlgeschlagen». Die Mail ist da. Code zurückstellen.

## Wenn es nicht geht

- Keine Wiederholung → die Funktion fängt den Fehler selbst ab und gibt etwas zurück. Sie muss abstürzen.
- Eingabe ist nach dem Fehler weg → `ResultPath` im `Catch` fehlt.
- Ablauf endet grün trotz Fehler → nach «Melden» fehlt der Fail-Schritt.

## Aufräumen

Zustandsautomat, Funktion, Log Group, Thema, Rolle.

Quelle: <https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html>
