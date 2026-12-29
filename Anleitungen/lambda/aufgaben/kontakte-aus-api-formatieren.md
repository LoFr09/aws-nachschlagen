[Startseite](../../../README.md) · [Lambda](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Aufräumen](#aufräumen)

# Lambda holt Kontakte aus einer API und macht Text daraus

**Dienst:** Lambda · **Stichwörter:** lambda, python, api, urllib, json, 404, text formatieren, liste, übung code schreiben

## Aufgabe
Ein altes Telefon versteht nur Textzeilen. Die Kontakte liefert eine API als JSON: <https://jsonplaceholder.typicode.com/users/1> (öffentliche Test-API, im Browser ansehen).

Schreib die Funktion `kontakt-formatter` mit 256 MB und 10 Sekunden Timeout:

1. `{"id": 1}` ergibt `Leanne Graham;Gwenborough;Romaguera-Crona` (Name, Ort, Firma).
2. Steht in einem Text ein `;`, wird daraus ein `,`.
3. Gibt es die Nummer nicht, kommt `Unbekannt`.
4. `{"ids": [1, 999, 2]}` ergibt drei Zeilen in dieser Reihenfolge.

## Tipps
<details><summary>Tipp 1: Wie fange ich an?</summary>

Nimm Schritt 2 aus dem [Baukasten](../code-selber-schreiben.md). Ändere nur die Adresse auf `/users/`.

</details>

<details><summary>Tipp 2: Wo stehen Ort und Firma?</summary>

Sie stecken ein Feld tiefer: `daten["address"]["city"]` und `daten["company"]["name"]`.

</details>

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

```python
import json
import urllib.error
import urllib.request

API = "https://jsonplaceholder.typicode.com"

def einer(nummer):
    try:
        with urllib.request.urlopen(f"{API}/users/{nummer}") as antwort:
            daten = json.load(antwort)
    except urllib.error.HTTPError as fehler:
        if fehler.code == 404:
            return "Unbekannt"
        raise
    teile = [daten["name"], daten["address"]["city"], daten["company"]["name"]]
    return ";".join(t.replace(";", ",") for t in teile)

def lambda_handler(event, context):
    if "ids" in event:
        return "\n".join(einer(n) for n in event["ids"])
    return einer(event["id"])
```

</details>

## Prüfen
Test mit `{"id": 1}`, `{"id": 999}` und `{"ids": [1, 999, 2]}`.

## Aufräumen
Funktion löschen.
