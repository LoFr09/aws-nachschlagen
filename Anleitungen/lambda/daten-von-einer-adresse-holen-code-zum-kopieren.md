[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Daten von einer Adresse holen (Code zum Kopieren)

## Ziel
Du musst kein Python können. Kopiere den Code und ändere **nur die 5 Zeilen oben**.

## 1. Kopieren
```python
API      = "https://jsonplaceholder.typicode.com/posts/"
FELDER   = ["id", "title"]
TRENNER  = "|"
ERSATZ   = "/"
NICHT_DA = "Nicht gefunden"

# Ab hier nichts ändern
import json
import urllib.request
import urllib.error

def holen(nummer):
    try:
        antwort = urllib.request.urlopen(API + str(nummer))
    except urllib.error.HTTPError:
        return NICHT_DA
    daten = json.load(antwort)
    teile = [str(daten[f]).replace(TRENNER, ERSATZ) for f in FELDER]
    return TRENNER.join(teile)

def lambda_handler(event, context):
    if "ids" in event:
        return "\n".join(holen(n) for n in event["ids"])
    return holen(event["id"])
```

## 2. Die 5 Zeilen ändern
| Zeile | Was kommt hin? | Beispiel |
|---|---|---|
| `API` | Adresse bis und mit letztem `/`, ohne Nummer | `"https://…/jokes/"` |
| `FELDER` | Namen aus dem JSON, in der verlangten Reihenfolge | `["id", "type", "setup"]` |
| `TRENNER` | Zeichen zwischen den Teilen | <code>"&#124;"</code> |
| `ERSATZ` | was stattdessen im Text stehen soll | `"/"` |
| `NICHT_DA` | Text, wenn es die Nummer nicht gibt | `"No joke found"` |

Die Anführungszeichen `"` bleiben immer stehen.

## 3. Klicken
1. Lambda → deine Funktion → **Code**. Alten Code löschen, neuen einfügen.
2. **Deploy**.
3. **Test** → Inhalt ersetzen durch `{"id": 1}` → **Test**.

## Prüfen
Vergleiche die Antwort mit dem Beispiel in der Aufgabe. Dann noch `{"id": 99999}` und `{"ids": [1, 2]}` testen.

## Fehler?
| Meldung | Das tust du |
|---|---|
| `unexpected indent` | Ctrl+A, dann einmal Shift+Tab |
| `Syntax error` | Fehlt oben ein `"`? |
| `KeyError: 'id'` | Im Test muss `{"id": 1}` stehen |
| `KeyError` mit anderem Namen | Name in `FELDER` falsch geschrieben |
| `Handler … missing` | **Runtime settings** → Dateiname ohne `.py`, dann `.lambda_handler` |

## Aufräumen
Funktion löschen.

**Üben:** [Kontakte](aufgaben/kontakte-von-einer-adresse-holen.md) · **Ohne Adresse, mit Rechnen:** [Quittung](aufgaben/quittung-aus-einer-bestellung-machen.md) · [Lambda einfach erklärt](einfach-erklaert.md)

---

**Dienst:** Lambda · **Stichwörter:** lambda, python, code schreiben, api abfragen, json, 404, urllib, text formatieren, handler, syntaxerror, unexpected indent, keyerror
