[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Jeden Eintrag einer Liste verarbeiten mit Map

**Dienst:** Step Functions · **Stichwörter:** step functions, map, inline map, liste, array, schleife, for each, items, itemprocessor, itemselector, maxconcurrency, iteration

## Ziel
Map macht denselben Schritt für jeden Eintrag einer Liste. Hier rechnet der Ablauf für jede Position einer Bestellung den Betrag und dann die Summe.

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `positionen-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen durch den Code unten.
4. **Create** → **Confirm**.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "JedePosition",
  "States": {
    "JedePosition": {
      "Type": "Map",
      "Items": "{% $states.input.positionen %}",
      "MaxConcurrency": 5,
      "ItemProcessor": {
        "ProcessorConfig": { "Mode": "INLINE" },
        "StartAt": "Rechnen",
        "States": {
          "Rechnen": {
            "Type": "Pass",
            "Output": {
              "artikel": "{% $states.input.artikel %}",
              "total": "{% $states.input.menge * $states.input.preis %}"
            },
            "End": true
          }
        }
      },
      "Output": {
        "positionen": "{% $states.result %}",
        "summe": "{% $sum($states.result.total) %}"
      },
      "End": true
    }
  }
}
```
`Items` ist die Liste. Im `ItemProcessor` steht, was mit jedem Eintrag passiert. `Rechnen` ist ein Platzhalter, z. B. für [Lambda](lambda-aufrufen.md) oder [DynamoDB](dynamodb-direkt-schreiben.md).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Der Reihe nach | `"MaxConcurrency": 1` |
| Möglichst schnell | `40`, mehr laufen hier nicht gleichzeitig |
| Tausende Einträge oder Dateien in S3 | Distributed Map (Map für sehr grosse Listen) |

## Prüfen
**Start execution** mit diesem Input. `total` ist 20 und 15, `summe` ist 35.
```json
{"positionen":[{"artikel":"Stift","menge":2,"preis":10},{"artikel":"Heft","menge":3,"preis":5}]}
```

## Typische Fehler
- `Items` ist keine Liste → im Input muss `[...]` stehen, und der Feldname muss stimmen.
- Ein Eintrag scheitert, alles bricht ab → `Catch` an den Schritt im `ItemProcessor` setzen.
- Retry wiederholt alles → `Retry` an den inneren Schritt setzen, nicht an Map.

## Aufräumen
State Machine und Rolle löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Verschiedenes gleichzeitig](parallel-ausfuehren.md) · [AWS: Map](https://docs.aws.amazon.com/step-functions/latest/dg/state-map-inline.html)
