[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Filtermuster bauen

## Ziel
Du machst aus einer Logzeile selbst ein Filtermuster.

## Schritt 1: Zwei Zeilen vergleichen
Gezählt werden nur **fehlgeschlagene Zahlungen**.
```
{"aktion": "bezahlen", "ort": "Automat", "fehler": "Karte abgelehnt"}   soll zählen
{"aktion": "bezahlen", "ort": "Automat", "betrag": 6}                    soll nicht zählen
```

## Schritt 2: Zwei Fragen
| Frage | In der Zeile steht |
|---|---|
| Worum geht es? | `"aktion": "bezahlen"` |
| Was macht sie anders? | `"fehler": "Karte abgelehnt"` |

## Schritt 3: Jedes Paar umschreiben
Links kommt `$.` davor, aus `:` wird `=`, rechts bleibt alles gleich.

| Aus der Zeile | Wird zu |
|---|---|
| `"aktion": "bezahlen"` | `$.aktion = "bezahlen"` |
| `"fehler": "Karte abgelehnt"` | `$.fehler = "Karte abgelehnt"` |

## Schritt 4: Zusammensetzen
Mit `&&` verbinden, aussen `{ }`:
```
{ $.aktion = "bezahlen" && $.fehler = "Karte abgelehnt" }
```

## Prüfen
Links und rechts vom `=` gehören immer zum **gleichen Paar**. Text steht in `" "`, Zahlen nicht.

## Typische Fehler
| Falsch | Warum |
|---|---|
| `$.aktion = fehler` | `fehler` ist ein anderes Feld, nicht der Wert von `aktion` |
| `"Karteabgelehnt"` | Leerschlag fehlt |
| nur `$.fehler = …` | zählt auch Fehler bei anderen Aktionen |

## Aufräumen
Nichts nötig.

## Mehr dazu
Danach: [Metrik Beispiele](metrik-beispiele.md) · [Filter Alarm](filter-alarm.md)

---

**Dienst:** CloudWatch Logs · **Stichwörter:** filtermuster, filter pattern, metrikfilter, metric filter, json, feld, wert, bedingung, und, &&, fehlgeschlagen, anmeldung, errorMessage
