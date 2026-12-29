[Startseite](../../../README.md) · [Lambda](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Aufräumen](#aufräumen)

# Lambda baut aus einer Bestellung eine Quittung

**Dienst:** Lambda · **Stichwörter:** lambda, python, event, liste, schleife, summe, rabatt, text formatieren, übung code schreiben, ohne api

## Aufgabe
Die Kasse eines Kiosks schickt eine Bestellung. Alle Daten sind schon im Event, es braucht keine API.

Schreib die Funktion `quittung`. Dieses Event:

```json
{"kunde": "Mia", "artikel": [
  {"name": "Brot", "menge": 2, "preis": 3.5},
  {"name": "Milch", "menge": 1, "preis": 1.8}
]}
```

ergibt genau diesen Text:

```
Quittung für Mia
2 x Brot = 7.00
1 x Milch = 1.80
Total: 8.80
```

1. Fehlt `kunde`, steht dort `Gast`.
2. Ist die Liste leer, kommt nur `Keine Artikel`.
3. Ab einem Total von 100 gibt es 10 % Rabatt. `Total` zeigt den Preis nach Abzug.

## Tipps
<details><summary>Tipp 1: Wie fange ich an?</summary>

Gib zuerst nur die erste Zeile zurück: `return f"Quittung für {event['kunde']}"`. Läuft das, kommt die Schleife dazu.

</details>

<details><summary>Tipp 2: Wie sammle ich Zeilen?</summary>

Leere Liste anlegen, in der Schleife mit `zeilen.append(...)` füllen, am Schluss `"\n".join(zeilen)`.

</details>

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

```python
def lambda_handler(event, context):
    if not event["artikel"]:
        return "Keine Artikel"
    zeilen = [f"Quittung für {event.get('kunde', 'Gast')}"]
    total = 0
    for a in event["artikel"]:
        summe = a["menge"] * a["preis"]
        total = total + summe
        zeilen.append(f"{a['menge']} x {a['name']} = {summe:.2f}")
    if total >= 100:
        total = total * 0.9
    zeilen.append(f"Total: {total:.2f}")
    return "\n".join(zeilen)
```

</details>

## Prüfen
Test mit dem Event oben, einmal ohne `kunde`, einmal mit `"artikel": []` und einmal mit Menge 100.

## Aufräumen
Funktion löschen.
