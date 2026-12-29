[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Verzweigen mit Choice

**Dienst:** Step Functions · **Stichwörter:** step functions, choice, verzweigung, bedingung, condition, if else, entscheidung, default, exists, und, oder, jsonata, States.NoChoiceMatched, fail

## Ziel
Choice ist die Weiche im Ablauf: wenn dies, dann dorthin. Hier entscheiden Betrag, Land und Typ einer Bestellung über den Weg.

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `bestell-weiche`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen durch den Code unten.
4. **Create** → **Confirm**.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Entscheiden",
  "States": {
    "Entscheiden": {
      "Type": "Choice",
      "Choices": [
        {
          "Condition": "{% $not($exists($states.input.betrag)) %}",
          "Next": "BetragFehlt"
        },
        {
          "Condition": "{% $states.input.betrag >= 1000 and $states.input.land = 'CH' %}",
          "Next": "Freigabe"
        },
        {
          "Condition": "{% $states.input.typ in ['express', 'sofort'] %}",
          "Next": "Express"
        }
      ],
      "Default": "Normal"
    },
    "Freigabe": { "Type": "Pass", "Output": { "weg": "freigabe" }, "End": true },
    "Express": { "Type": "Pass", "Output": { "weg": "express" }, "End": true },
    "Normal": { "Type": "Pass", "Output": { "weg": "normal" }, "End": true },
    "BetragFehlt": { "Type": "Fail", "Error": "BetragFehlt", "Cause": "Feld betrag fehlt" }
  }
}
```
Die erste passende Regel von oben gilt, sonst `Default`. `Pass` ist nur ein Platzhalter für echte Schritte, z. B. [Lambda](lambda-aufrufen.md).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Condition |
|---|---|
| Text gleich | `{% $states.input.land = 'CH' %}` |
| Zahl zwischen | `{% $states.input.betrag > 10 and $states.input.betrag <= 100 %}` |
| Eins oder das andere | `or` statt `and` |
| Wahr oder falsch | `{% $states.input.bezahlt = true %}` |
| Feld ist da | `{% $exists($states.input.mail) %}` |

## Prüfen
**Start execution**, jedes Mal mit anderem Input:
- `{"betrag":1500,"land":"CH"}` → `freigabe`
- `{"betrag":50,"typ":"express"}` → `express`
- `{"betrag":50}` → `normal`
- `{}` → **Failed** mit `BetragFehlt`

## Typische Fehler
- Abbruch in der Weiche → keine Regel passt und `Default` fehlt.
- Immer `Default` → Zahl kommt als Text (`"1500"`), oder gross und klein stimmt nicht.
- `Condition` nicht erlaubt → oben fehlt `"QueryLanguage": "JSONata"`.

## Aufräumen
State Machine und Rolle löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Üben](aufgaben/ablauf-mit-entscheidung.md) · [AWS: Choice](https://docs.aws.amazon.com/step-functions/latest/dg/state-choice.html)
