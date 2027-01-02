[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Laufzeit & Handler

## Ziel
AWS weiss, welche Datei und welche Funktion es starten soll.

## Das trägst du ein
```
datei.funktion
```

| Teil | Wo du ihn findest | Beispiel |
|---|---|---|
| **Datei** | links in der Dateiliste, **ohne** `.py` | `rental_api` |
| **Punkt** | immer genau einer | `.` |
| **Funktion** | im Code hinter `def`, in der Zeile mit `(event, context)` | `handle_request` |

Zusammen: `rental_api.handle_request`

## Wo trägst du es ein?
1. Funktion öffnen → Tab **Code**.
2. Ganz nach unten zu **Laufzeiteinstellungen** (Runtime settings) → **Bearbeiten** (Edit).
3. **Laufzeit** (Runtime): Endet die Datei auf `.py`, nimmst du Python. Endet sie auf `.js` oder `.mjs`, nimmst du Node.js.
4. **Handler** eintragen → **Speichern** (Save).

## Mehrere Dateien, mehrere def?
Such in jeder Datei nach `(event, context)`. Nur diese Zeile zählt.

```python
# Datei: shop.py
def rabatt(preis):            # nein, hier steht kein event
    return preis * 0.9

def start(event, context):    # ja, das ist die richtige
    return rabatt(100)
```

Handler: `shop.start`

## Beispiele
| Datei | Zeile im Code | Handler |
|---|---|---|
| `index.py` | `def handler(event, context):` | `index.handler` |
| `lambda_function.py` | `def lambda_handler(event, context):` | `lambda_function.lambda_handler` |
| `parkhaus.py` | `def schranke(event, context):` | `parkhaus.schranke` |
| `index.mjs` (Node.js) | `export const handler = async (event) =>` | `index.handler` |

## Prüfen
Die Funktion nochmals aufrufen. Kommt noch ein Fehler, sagt er dir, welcher Teil falsch ist:

| Im Log steht | Falsch ist |
|---|---|
| `No module named 'abc'` | die **Datei**, links vom Punkt |
| `Handler 'abc' missing on module` | die **Funktion**, rechts vom Punkt |
| `Cannot find module 'index'` | meistens die **Laufzeit**: Node.js statt Python |

## Aufräumen
Nichts nötig.

## Mehr dazu
[Hilfe: Funktion](hilfe-funktion.md) · [AWS: Handler in Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)

---

**Dienst:** Lambda · **Stichwörter:** lambda, handler, laufzeit, runtime, laufzeiteinstellungen, runtime settings, def, event context, datei.funktion, no module named, handler missing on module, einstiegspunkt
