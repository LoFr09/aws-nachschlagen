[Startseite](../../../README.md) · [Step Functions](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Ablauf mit Entscheidung bauen (Step Functions)

**Dienst:** Step Functions · **Stichwörter:** step functions, state machine, zustandsautomat, workflow, choice, task, lambda invoke, pass, succeed, fail, asl, jsonpath, bestellung prüfen

## Aufgabe
Eine Funktion prüft eine Bestellung. Ist sie gültig, wird sie gespeichert, sonst endet der Ablauf mit einem Fehler. Man soll sehen, bei welchem Schritt eine Bestellung steht.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

«Man soll den Schritt sehen» heisst: Step Functions. **Task** macht etwas, **Choice** entscheidet, **Fail** beendet mit Fehler.

1. Lambda → zwei Funktionen mit Runtime Python anlegen. Zuerst `validate-order`:

```python
def lambda_handler(event, context):
    return {"gueltig": event.get("menge", 0) > 0}
```

2. Dann `save-order`, hier nur als Platzhalter für das Speichern:

```python
def lambda_handler(event, context):
    print("Gespeichert:", event)
    return {"gespeichert": True}
```

3. Step Functions → **State machines** → **Create state machine** → **Create from blank**, Name `bestellung`, Typ **Standard** → **Continue**.
4. Auf **Code** wechseln, alles ersetzen, Kontonummer anpassen → **Create** → **Confirm**.

```json
{
  "StartAt": "Pruefen",
  "States": {
    "Pruefen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "arn:aws:lambda:eu-central-1:111122223333:function:validate-order",
        "Payload.$": "$"
      },
      "ResultSelector": { "gueltig.$": "$.Payload.gueltig" },
      "ResultPath": "$.pruefung",
      "Next": "IstGueltig"
    },
    "IstGueltig": {
      "Type": "Choice",
      "Choices": [
        { "Variable": "$.pruefung.gueltig", "BooleanEquals": true, "Next": "Speichern" }
      ],
      "Default": "Abgelehnt"
    },
    "Speichern": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "arn:aws:lambda:eu-central-1:111122223333:function:save-order",
        "Payload.$": "$"
      },
      "End": true
    },
    "Abgelehnt": {
      "Type": "Fail",
      "Error": "BestellungUngueltig",
      "Cause": "Die Pruefung hat die Bestellung abgelehnt."
    }
  }
}
```

Das ist die ältere Schreibweise JSONPath. `.$` am Namen heisst «Wert aus den Daten holen». `ResultPath` hängt das Ergebnis an die Bestellung an, statt sie zu überschreiben. Die neue Schreibweise steht in [Choice](../choice-verzweigung.md).

</details>

## Prüfen
**Start execution** mit `{"id":"1","menge":2}`: Der Weg über «Speichern» ist grün. Mit `{"id":"2","menge":0}`: **Failed** bei «Abgelehnt».

## Wenn es nicht geht
- `Invalid path '$.pruefung.gueltig'` → die Funktion gibt das Feld nicht zurück.
- Immer «Abgelehnt» → Funktion liefert `"true"` als Text statt `True`.
- `AccessDeniedException` → der [Rolle](../../../Policy/vertrauen/trust-step-functions.md) fehlt `lambda:InvokeFunction`.

## Aufräumen
State Machine, Funktionen, Log Groups, Rollen.

Weiter mit: [Fehler abfangen und wiederholen](fehler-abfangen-und-wiederholen.md)
