[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Funktion gibt einen Fehler

## Ziel
Im Browser steht nur `Internal Server Error`. Du findest heraus, was wirklich kaputt ist.

## Zuerst: den echten Fehler finden
1. Die Adresse der Funktion im Browser öffnen.
2. In Lambda die Funktion öffnen → **Monitor** → **View CloudWatch logs**.
3. Den obersten Eintrag öffnen und die Zeile mit `ERROR` lesen.
4. Unten den Fehler suchen, der gleich aussieht.

## Fehler 1: Falsche Sprache
```
Cannot find module 'index'
```
**Das heisst:** Dein Code ist Python (Dateien enden auf `.py`), aber AWS startet ihn als Node.js.

**Das machst du:** Tab **Code** → ganz unten **Laufzeiteinstellungen** (Runtime settings) → **Bearbeiten** → bei Laufzeit Python wählen.

## Fehler 2: AWS findet den Start nicht
```
Handler 'py' missing on module 'rental_api'
No module named 'index'
```
**Das heisst:** Beim Handler steht ein falscher Name. Der Handler sagt AWS, welche Datei und welche Funktion starten soll.

**Das machst du:** Am gleichen Ort den Handler ändern. Er besteht aus zwei Namen mit einem Punkt dazwischen:

| Was | Wo du es findest | Beispiel |
|---|---|---|
| Datei, ohne `.py` | links in der Dateiliste | `rental_api` |
| Funktion | im Code beim `def` mit `(event, context)` | `handle_request` |

Zusammen: `rental_api.handle_request`

## Fehler 3: Eine Einstellung fehlt
```
KeyError: 'DISCOUNT_PERCENT'
```
**Das heisst:** Der Code braucht einen Wert, den niemand eingetragen hat.

**Das machst du:** Den Namen im Code suchen. Steht `os.environ` davor, trägst du ihn ein: **Configuration** → **Environment variables** → **Edit**. Den Wert liest du in der Aufgabe. [Beispiel ansehen](werte-ausserhalb-vom-code-speichern-umgebungsvariablen.md)

## Fehler 4: Die Funktion darf etwas nicht
```
AccessDenied ... not authorized to perform: s3:GetObject
```
**Das heisst:** Der Funktion fehlt ein Recht. Es steht hinter `perform:`.

**Das machst du:** Dieses Recht bei der Rolle der Funktion ergänzen. [Rechte zum Kopieren](../../Policy/INDEX.md)

## Fehler 5: Zu langsam
```
Task timed out after 3.00 seconds
```
**Das heisst:** Die Zeit hat nicht gereicht.

**Das machst du:** [Mehr Zeit geben](laufzeit-und-speicher-einstellen-timeout.md).

## Fehler 6: Abstände im Code falsch
```
unexpected indent
```
**Das heisst:** Am Anfang einer Zeile hat es zu viele Leerzeichen.

**Das machst du:** Den Code nochmals sauber einfügen, dann **Deploy**.

## Prüfen
Die Adresse nochmals öffnen. Kommt ein **anderer** Fehler? Gut, der erste ist weg. Such den neuen oben.

## Aufräumen
Nichts nötig.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Funktion testen und Fehler lesen](funktion-testen-und-fehler-lesen.md) · [AWS: Fehler beim Import](https://docs.aws.amazon.com/lambda/latest/dg/troubleshooting-deployment.html)

---

**Dienst:** Lambda, CloudWatch Logs · **Stichwörter:** lambda, internal server error, Runtime.HandlerNotFound, Runtime.ImportModuleError, handler missing on module, cannot find module, unable to import module, KeyError, os.environ, runtime, laufzeit, handler, Fehlersuche
