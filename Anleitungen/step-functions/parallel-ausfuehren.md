[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Schritte gleichzeitig ausführen mit Parallel

**Dienst:** Step Functions · **Stichwörter:** step functions, parallel, branches, gleichzeitig, zweige, zusammenführen, merge, catch, States.ALL, asl

## Ziel
Zwei verschiedene Arbeiten laufen gleichzeitig statt nacheinander. Danach fasst der Ablauf beide Ergebnisse zusammen.

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `doppel-pruefung`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen durch den Code unten.
4. **Create** → **Confirm**.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Beides",
  "States": {
    "Beides": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "LagerWarten",
          "States": {
            "LagerWarten": { "Type": "Wait", "Seconds": 5, "Next": "Lager" },
            "Lager": { "Type": "Pass", "Output": { "lager": "ok" }, "End": true }
          }
        },
        {
          "StartAt": "KreditWarten",
          "States": {
            "KreditWarten": { "Type": "Wait", "Seconds": 5, "Next": "Kredit" },
            "Kredit": { "Type": "Pass", "Output": { "kredit": "ok" }, "End": true }
          }
        }
      ],
      "Output": "{% $merge($states.result) %}",
      "Catch": [
        { "ErrorEquals": ["States.ALL"], "Next": "Gescheitert" }
      ],
      "Next": "Fertig"
    },
    "Fertig": { "Type": "Succeed" },
    "Gescheitert": { "Type": "Fail", "Error": "ZweigGescheitert" }
  }
}
```
Jeder Block in `Branches` ist ein Zweig. `Wait` und `Pass` sind Platzhalter für echte Schritte, z. B. [Lambda](lambda-aufrufen.md).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Drei Arbeiten gleichzeitig | dritten Block in `Branches` einfügen |
| Dasselbe für jeden Eintrag einer Liste | [Map](map-ueber-liste.md) statt Parallel |
| Fehler in einem Zweig ist egal | `Catch` an den Schritt im Zweig setzen |

## Prüfen
**Start execution** mit `{}`. Der Output ist `{"lager": "ok", "kredit": "ok"}`. Es dauert etwa 5 statt 10 Sekunden.

## Typische Fehler
- Ein Zweig scheitert, alles bricht ab → normal. `Catch` fängt es auf.
- Output ist eine Liste → `$merge` fehlt.
- Speichern geht nicht → der letzte Schritt im Zweig braucht `"End": true`. `Next` darf nicht aus dem Zweig hinauszeigen.

## Aufräumen
State Machine und Rolle löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [AWS: Parallel](https://docs.aws.amazon.com/step-functions/latest/dg/state-parallel.html)
