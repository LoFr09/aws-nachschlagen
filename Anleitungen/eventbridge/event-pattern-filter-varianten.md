[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Event Pattern: alle Filter zum Abschreiben

**Dienst:** EventBridge · **Stichwörter:** eventbridge, event pattern, filter, prefix, suffix, anything-but, numeric, exists, wildcard, equals-ignore-case, cidr, or, oder, und, test-event-pattern, InvalidEventPatternException

## Ziel
Den passenden Filter finden und testen, ohne etwas anzulegen.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **EventBridge → Event buses → default → Rules → Create rule → Advanced Builder**, Name `test` → **Next**.
2. Unter **Sample event** das Event aus `event.json` (unten) einfügen.
3. **Custom pattern (JSON editor)**, Pattern einfügen → **Test pattern**.
4. Danach **Cancel**, es wird nichts angelegt.

| Ziel | Filter |
|---|---|
| Genau gleich | `"status": ["neu"]` |
| Eins von mehreren (ODER) | `"status": ["neu", "offen"]` |
| Beginnt mit | `"datei": [{"prefix": "bilder/"}]` |
| Endet mit | `"datei": [{"suffix": ".jpg"}]` |
| Platzhalter | `"datei": [{"wildcard": "bilder/*/klein.jpg"}]` |
| Gross/klein egal | `"land": [{"equals-ignore-case": "ch"}]` |
| Alles ausser | `"status": [{"anything-but": ["test", "storno"]}]` |
| Beginnt nicht mit | `"datei": [{"anything-but": {"prefix": "tmp/"}}]` |
| Zahl grösser als | `"betrag": [{"numeric": [">", 100]}]` |
| Zahl im Bereich | `"betrag": [{"numeric": [">", 0, "<=", 100]}]` |
| Feld vorhanden | `"rabatt": [{"exists": true}]` |
| Feld fehlt | `"rabatt": [{"exists": false}]` |
| IP-Bereich | `"ip": [{"cidr": "192.0.2.0/24"}]` |
| Leer oder null | `"notiz": ["", null]` |

Mehrere Felder nebeneinander heissen UND. Für ODER über verschiedene Felder:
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

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
cat > event.json <<'EOF'
{
  "id": "1",
  "account": "111122223333",
  "source": "firma.webshop",
  "time": "2027-03-01T08:00:00Z",
  "region": "eu-central-1",
  "resources": [],
  "detail-type": "Bestellung erstellt",
  "detail": {
    "status": "neu",
    "betrag": 250,
    "land": "CH",
    "datei": "bilder/2027/klein.jpg"
  }
}
EOF
cat > pattern.json <<'EOF'
{
  "source": ["firma.webshop"],
  "detail": {
    "status": [{ "anything-but": ["test", "storno"] }],
    "betrag": [{ "numeric": [">", 100] }],
    "datei": [{ "suffix": ".jpg" }]
  }
}
EOF
aws events test-event-pattern --event-pattern file://pattern.json --event file://event.json
```

## Prüfen, ob es geht
Erwartet: `"Result": true`. Setze `betrag` im Event auf 50 und teste nochmals, dann kommt `false`.

## Typische Fehler
- `InvalidEventPatternException` → jeder Wert muss in `[...]` stehen, auch ein einzelner.
- Zahl trifft nicht → im Event steht `"250"` als Text, `numeric` braucht eine echte Zahl.
- Nur ein Filter wirkt → derselbe Schlüssel steht zweimal, der letzte gilt. Beide in eine Liste schreiben.
- `exists` geht nicht → nur auf dem innersten Feld erlaubt, nicht auf einem Objekt.
- Testaufruf scheitert → `event.json` braucht alle Felder oben, auch `id` und `resources`.

## Aufräumen
Nichts, es wurde nichts angelegt.

## Mehr dazu
- [AWS: Vergleichsoperatoren](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-pattern-operators.html)
- [Regel mit Event Pattern anlegen](regel-mit-event-pattern.md)
