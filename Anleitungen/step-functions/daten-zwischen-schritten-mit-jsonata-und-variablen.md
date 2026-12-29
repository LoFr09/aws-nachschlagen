[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Daten zwischen Schritten: JSONata und Variablen

**Dienst:** Step Functions · **Stichwörter:** step functions, jsonata, variablen, assign, output, arguments, $states.input, $states.result, $states.context, daten weitergeben, umformen, jsonpath, querylanguage, States.QueryEvaluationError

## Ziel
Daten von einem Schritt zum nächsten geben. Der Ablauf merkt sich die Bestellnummer, rechnet die Summe und gibt am Schluss beides aus. JSONata ist die Schreibweise für Berechnungen in `{% ... %}`.

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `daten-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen durch den Code unten.
4. **Create** → **Confirm**.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Merken",
  "States": {
    "Merken": {
      "Type": "Pass",
      "Assign": {
        "bestellId": "{% $states.input.id %}",
        "kunde": "{% $states.input.kunde.name %}"
      },
      "Output": { "positionen": "{% $states.input.positionen %}" },
      "Next": "Rechnen"
    },
    "Rechnen": {
      "Type": "Pass",
      "Assign": {
        "summe": "{% $sum($states.input.positionen.(menge * preis)) %}"
      },
      "Next": "Ausgeben"
    },
    "Ausgeben": {
      "Type": "Pass",
      "Output": {
        "text": "{% $kunde & ': Bestellung ' & $bestellId %}",
        "summe": "{% $summe %}"
      },
      "End": true
    }
  }
}
```

## Andere Werte in der Aufgabe?
| Du willst | Schreibweise |
|---|---|
| Eingabe lesen | `{% $states.input.feld %}` |
| Antwort eines Dienstes lesen | `{% $states.result.feld %}` |
| An den Dienst geben | `"Arguments": { ... }` |
| An den nächsten Schritt geben | `"Output": { ... }` |
| Für später merken | `"Assign": { "x": ... }`, lesen mit `$x` |
| Text verbinden | `{% 'Hallo ' & $name %}` |
| Zahl zu Text und zurück | `$string($x)`, `$number($x)` |
| Anzahl, Summe | `$count($liste)`, `$sum($liste.preis)` |
| Text mit JSON lesen | `{% $parse($states.input.body) %}` |

## Prüfen
**Start execution** mit diesem Input. Output: `Mia: Bestellung A-100`, Summe 35.
```json
{"id":"A-100","kunde":{"name":"Mia"},"positionen":[{"menge":2,"preis":10},{"menge":3,"preis":5}]}
```

## Typische Fehler
- `States.QueryEvaluationError` → das Feld gibt es nicht. Input des Schritts ansehen.
- Ausdruck erscheint als Text → er muss genau mit `{%` beginnen und mit `%}` enden.
- Variable ist leer → sie gilt erst ab dem **nächsten** Schritt.
- `Parameters` oder `ResultPath` abgelehnt → ältere Schreibweise (JSONPath). `Arguments` und `Output` nehmen.

## Aufräumen
State Machine und Rolle löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [AWS: Variablen](https://docs.aws.amazon.com/step-functions/latest/dg/workflow-variables.html) · [AWS: JSONata](https://docs.aws.amazon.com/step-functions/latest/dg/transforming-data.html)
