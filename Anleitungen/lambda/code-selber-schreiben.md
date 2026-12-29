[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Code selber schreiben, ohne Vorwissen (Python-Baukasten)

**Dienst:** Lambda · **Stichwörter:** lambda, python, code schreiben, baukasten, event, return, api abfragen, urllib, urlopen, json, 404, httperror, replace, join, f-string, liste, schleife, handler, syntaxerror, text formatieren

## Ziel
Eine Funktion bekommt etwas und gibt etwas zurück. Du baust sie in kleinen Schritten.

## Zuerst auf Papier
1. **Was kommt rein?** Zum Beispiel `{"id": 1}`.
2. **Woher kommen die Daten?** API, S3, Tabelle oder direkt aus dem Event.
3. **Was kommt raus?** Das Beispiel aus der Aufgabe abschreiben.

## Schritte in der Konsole
Nach **jedem** Schritt **Deploy** und **Test**. So findest du Fehler sofort.

**1. Gerüst:** läuft es überhaupt?
```python
def lambda_handler(event, context):
    return event
```
**2. Holen:** Kommen die Daten?
```python
import json
import urllib.request

API = "https://jsonplaceholder.typicode.com"

def lambda_handler(event, context):
    with urllib.request.urlopen(f"{API}/posts/{event['id']}") as antwort:
        return json.load(antwort)
```
**3. Fertig:** Text bauen, Fehler abfangen, mehrere erlauben.
```python
import json
import urllib.error
import urllib.request

API = "https://jsonplaceholder.typicode.com"

def einer(nummer):
    try:
        with urllib.request.urlopen(f"{API}/posts/{nummer}") as antwort:
            daten = json.load(antwort)
    except urllib.error.HTTPError as fehler:
        if fehler.code == 404:
            return "Nicht gefunden"
        raise
    titel = daten["title"].replace(";", ",")
    return f"{daten['id']};{titel}"

def lambda_handler(event, context):
    if "ids" in event:
        return "\n".join(einer(n) for n in event["ids"])
    return einer(event["id"])
```

## Bausteine
| Ich will | Code |
|---|---|
| Wert aus dem Event | `event["id"]` |
| Wert, der fehlen darf | `event.get("name", "Gast")` |
| Feld im Feld | `daten["address"]["city"]` |
| Wert in Text einsetzen | `f"Hallo {name}"` |
| Zeichen ersetzen | `text.replace(";", ",")` |
| Nur wenn | `if menge > 10:` |
| Für jeden Eintrag | `for x in liste:` |
| Liste zu Zeilen | `"\n".join(liste)` |
| Text zu Zahl | `int("5")` |
| Zwei Kommastellen | `f"{preis:.2f}"` |
| Wert ansehen | `print(daten)`, steht im Log |

Daten aus AWS: [S3](../../Policy/lambda/python-s3-get.md) · [DynamoDB](../../Policy/lambda/python-dynamodb-get.md) · [Secret](../../Policy/lambda/python-secret-lesen.md)

## Prüfen
Jedes Beispiel aus der Aufgabe testen, auch eine Nummer, die es nicht gibt.

## Typische Fehler
- `SyntaxError` → Zeile ansehen: Anführungszeichen, Klammer, Doppelpunkt.
- `IndentationError` → immer 4 Leerzeichen einrücken.
- `KeyError` → das Feld heisst anders.
- `Handler … missing` → **Runtime settings**: Dateiname, Punkt, `lambda_handler`.

## Aufräumen
Funktion löschen.

## Mehr dazu
Üben: [Kontakte aus einer API](aufgaben/kontakte-aus-api-formatieren.md) · [Quittung ohne API](aufgaben/quittung-aus-bestellung-bauen.md)
[Lambda einfach erklärt](einfach-erklaert.md) · [AWS: Handler in Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)
