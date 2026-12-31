[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Funktion gibt einen Fehler

## Ziel
Im Browser steht nur `Internal Server Error`. Der echte Grund steht im Log.

## Der Reihe nach
1. Adresse der Funktion im Browser aufrufen, damit ein neuer Eintrag entsteht.
2. Lambda → Funktion → **Monitor** → **View CloudWatch logs** → obersten Log Stream öffnen.
3. Zeile mit `ERROR` suchen und in der Tabelle nachsehen.
4. **Einen** Fehler beheben, dann nochmals ab 1. Oft kommt danach der nächste.

| Im Log steht | Grund | Beheben |
|---|---|---|
| `Cannot find module 'index'`, Dateien enden auf `.py` | Python-Code, aber Laufzeit Node.js | Laufzeit auf Python |
| `Unable to import module 'abc'`: `No module named 'abc'` | Datei `abc.py` gibt es nicht | Handler: Teil **vor** dem Punkt |
| `Handler 'abc' missing on module` | Funktion `abc` gibt es nicht | Handler: Teil **nach** dem Punkt |
| `No module named 'requests'` | Paket fehlt | [Layer](python-paket-dazugeben-layer.md) |
| `unexpected indent`, `expected an indented block` | Einrückung falsch | Code neu einfügen, **Deploy** |
| `KeyError: 'NAME'`, im Code `os.environ["NAME"]` | Umgebungsvariable fehlt | [Variable anlegen](werte-ausserhalb-vom-code-speichern-umgebungsvariablen.md) |
| `KeyError: 'name'`, im Code `event["name"]` | Feld fehlt in der Anfrage | Anfrage oder Test-Event anpassen |
| `AccessDenied`, `not authorized to perform` | Recht fehlt | genanntes Recht in die Rolle |
| `Task timed out` | zu wenig Zeit | [Timeout erhöhen](laufzeit-und-speicher-einstellen-timeout.md) |

## Laufzeit und Handler ändern
Tab **Code** → unten **Runtime settings** (Laufzeiteinstellungen) → **Edit** (Bearbeiten).

Handler = Datei ohne `.py` + Punkt + Funktion. Nimm das `def` mit zwei Werten in der Klammer, meistens `(event, context)`:

| Datei | Im Code | Handler |
|---|---|---|
| `rental_api.py` | `def handle_request(event, context):` | `rental_api.handle_request` |
| `index.py` | `def handler(event, context):` | `index.handler` |

Namen kopieren, nicht abtippen.

## Prüfen
Jede Adresse aus der Aufgabe aufrufen, nicht nur die erste.

## Typische Fehler
- «Der Code ist richtig» in der Aufgabe → nur Einstellungen ändern, nie **Deploy**.
- Test `hello-world` meldet `KeyError: 'rawPath'` → das Test-Event passt nicht. Im Browser testen.

## Aufräumen
Nichts nötig, du hast nur Einstellungen geändert.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Funktion testen und Fehler lesen](funktion-testen-und-fehler-lesen.md) · [AWS: Fehler beim Import](https://docs.aws.amazon.com/lambda/latest/dg/troubleshooting-deployment.html)

---

**Dienst:** Lambda, CloudWatch Logs · **Stichwörter:** lambda, internal server error, Runtime.HandlerNotFound, Runtime.ImportModuleError, handler missing on module, cannot find module, unable to import module, KeyError, os.environ, runtime, laufzeit, handler, Fehlersuche
