[Startseite](../../../README.md) · [Step Functions](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Ablauf mit Entscheidung bauen (Step Functions)

**Dienst:** Step Functions · **Stichwörter:** step functions, state machine, zustandsautomat, workflow, choice, task, lambda invoke, pass, succeed, fail, asl, jsonpath, bestellung prüfen

## Aufgabe

Eine Bestellung wird von einer Funktion geprüft. Ist sie gültig, wird sie gespeichert, sonst endet der Ablauf mit einem Fehler. Man soll sehen, bei welchem Schritt eine Bestellung steht.

## So hängt es zusammen

- **State Machine:** der ganze Ablauf, geschrieben als JSON.
- **Task:** macht etwas, z. B. eine Funktion aufrufen.
- **Choice:** entscheidet, wohin es weitergeht.
- **Succeed / Fail:** Ende, gut oder schlecht.
- **Execution:** ein einzelner Durchlauf.

## Lösung

1. Zwei Funktionen: `validate-order` gibt `{"gueltig": true}` oder `{"gueltig": false}` zurück, `save-order` speichert.
2. **Step Functions > Zustandsautomat erstellen**, Typ **Standard**. Im Editor «Code» einfügen:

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

3. **Rolle:** die Konsole kann sie anlegen. Selbst gemacht: Vertrauen für `states.amazonaws.com` ([Vorlage](../../../Policy/vertrauen/trust-step-functions.md)) und `lambda:InvokeFunction` auf beide Funktionen.

*Warum `ResultPath`:* Ohne ihn überschreibt das Ergebnis der Prüfung die Bestellung. So bleibt sie erhalten, und das Ergebnis kommt dazu.
*Warum `.$`:* Ein Feldname mit `.$` am Schluss heisst «Wert aus den Daten holen», nicht «Text».

## Prüfen

**Ausführung starten** mit einer gültigen und einer ungültigen Bestellung. Das Bild zeigt grün, welchen Weg der Ablauf genommen hat. Klick auf einen Schritt zeigt Eingabe und Ausgabe.

```bash
aws stepfunctions validate-state-machine-definition --definition file://ablauf.json
ARN=arn:aws:states:eu-central-1:111122223333:stateMachine:bestellung
aws stepfunctions start-execution --state-machine-arn $ARN --input '{"id":"1","menge":2}'
aws stepfunctions list-executions --state-machine-arn $ARN --query 'executions[].[name,status]' --output table
```

## Wenn es nicht geht

- `Invalid path '$.pruefung.gueltig'` → die Funktion gibt das Feld nicht zurück oder schreibt es anders.
- Immer «Abgelehnt» → Funktion liefert `"true"` als Text statt `true`.
- `AccessDeniedException` → der Rolle fehlt `lambda:InvokeFunction`.

## Aufräumen

Zustandsautomat, Funktionen, Log Groups, Rollen.

Weiter mit: [Fehler abfangen und wiederholen](fehler-abfangen-und-wiederholen.md)
