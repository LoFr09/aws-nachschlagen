[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Event Pattern: alle Filter zum Abschreiben

**Dienst:** EventBridge · **Stichwörter:** eventbridge, event pattern, filter, prefix, suffix, anything-but, numeric, exists, wildcard, equals-ignore-case, cidr, or, oder, und, test-event-pattern, InvalidEventPatternException

## Ziel
Ein Event Pattern ist das Muster, nach dem eine Regel Ereignisse auswählt. Hier findest du jeden Filter zum Abschreiben.

| Ziel | Filter |
|---|---|
| Genau gleich | `"status": ["neu"]` |
| Eins von mehreren | `"status": ["neu", "offen"]` |
| Beginnt mit | `"datei": [{"prefix": "bilder/"}]` |
| Endet mit | `"datei": [{"suffix": ".jpg"}]` |
| Platzhalter | `"datei": [{"wildcard": "bilder/*/klein.jpg"}]` |
| Gross/klein egal | `"land": [{"equals-ignore-case": "ch"}]` |
| Alles ausser | `"status": [{"anything-but": ["test", "storno"]}]` |
| Beginnt nicht mit | `"datei": [{"anything-but": {"prefix": "tmp/"}}]` |
| Zahl grösser als | `"betrag": [{"numeric": [">", 100]}]` |
| Zahl im Bereich | `"betrag": [{"numeric": [">", 0, "<=", 100]}]` |
| Feld vorhanden / fehlt | `"rabatt": [{"exists": true}]` / `false` |
| IP-Bereich | `"ip": [{"cidr": "192.0.2.0/24"}]` |
| Leer oder null | `"notiz": ["", null]` |

Mehrere Felder: Alle müssen passen (UND). ODER über verschiedene Felder:
```json
{
  "detail": {
    "$or": [
      { "betrag": [{ "numeric": [">", 1000] }] },
      { "land": [{ "anything-but": "CH" }] }
    ]
  }
}
```

## Prüfen
Ohne etwas anzulegen:
1. EventBridge → **Developer resources** → **Sandbox** → Reiter **Event pattern**.
2. **Sample events** → **Enter my own**, einfügen:
   ```json
   {
     "id": "1", "account": "111122223333", "source": "firma.webshop",
     "time": "2027-03-01T08:00:00Z", "region": "eu-central-1", "resources": [],
     "detail-type": "Bestellung erstellt",
     "detail": { "status": "neu", "betrag": 250, "land": "CH" }
   }
   ```
3. **Custom pattern (JSON editor)**, einfügen → **Test pattern**. Die Meldung sagt, dass es passt.
   ```json
   { "source": ["firma.webshop"], "detail": { "betrag": [{ "numeric": [">", 100] }] } }
   ```

## Typische Fehler
- `InvalidEventPatternException` → jeder Wert muss in `[...]` stehen.
- Zahl trifft nicht → im Event steht sie als Text (`"250"`).
- Nur ein Filter wirkt → dasselbe Feld steht zweimal. Beide in eine Liste schreiben.
- `exists` geht nicht → nur auf dem innersten Feld erlaubt.

## Aufräumen
Nichts.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Regel anlegen](regel-mit-event-pattern.md) · [AWS: Operatoren](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-pattern-operators.html)
