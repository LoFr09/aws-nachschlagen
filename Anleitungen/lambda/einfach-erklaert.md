[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Lambda einfach erklärt

## Ziel
Wie ein Licht mit Bewegungsmelder: Passiert etwas, läuft dein Code.

## Wörter
| Wort | Heisst |
|---|---|
| Trigger | startet die Funktion |
| Event | Daten, die sie bekommt |
| Handler | Startpunkt im Code |
| Execution Role | ihre Rechte in AWS |
| Timeout | längste erlaubte Laufzeit |
| Layer | Zusatzpaket mit Bibliotheken |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Daten von einer Adresse holen | [Daten von einer Adresse holen (Code zum Kopieren)](daten-von-einer-adresse-holen-code-zum-kopieren.md) |
| Zugriff auf einen Dienst | [Funktion erstellen (mit Rolle)](funktion-erstellen-mit-rolle.md) |
| Datei wird hochgeladen | [Funktion startet, wenn eine Datei kommt (S3)](funktion-startet-wenn-eine-datei-kommt-s3.md) |
| Nachrichten in Queue | [Funktion verarbeitet Nachrichten aus einer Queue (SQS)](funktion-verarbeitet-nachrichten-aus-einer-queue-sqs.md) |
| Tabelle ändert sich | [Funktion startet, wenn sich eine Tabelle ändert](funktion-startet-wenn-sich-eine-tabelle-aendert.md) |
| Jeden Tag um 6 Uhr | [Funktion nach Zeitplan starten](funktion-nach-zeitplan-starten.md) |
| Aufruf per Webadresse | [Funktion im Browser aufrufen (Function URL)](funktion-im-browser-aufrufen-function-url.md) oder [Einfache API mit einer Funktion dahinter (HTTP API)](../api-gateway/einfache-api-mit-einer-funktion-dahinter-http-api.md) |
| Private Datenbank | [Funktion darf ins private Netz (VPC)](funktion-darf-ins-private-netz-vpc.md) |
| Wert nicht im Code | [Werte ausserhalb vom Code speichern (Umgebungsvariablen)](werte-ausserhalb-vom-code-speichern-umgebungsvariablen.md) |
| Läuft zu lange | [Laufzeit und Speicher einstellen (Timeout)](laufzeit-und-speicher-einstellen-timeout.md) |
| Neues zuerst für 10 % | [Version festhalten und umschalten (Alias)](version-festhalten-und-umschalten-alias.md) |
| Höchstens 5 gleichzeitig | [Wie viele gleichzeitig laufen (Concurrency)](wie-viele-gleichzeitig-laufen-concurrency.md) |
| Fehler aufheben | [Fehlgeschlagene Aufrufe aufheben (DLQ)](fehlgeschlagene-aufrufe-aufheben-dlq.md) |
| Python-Paket fehlt | [Python-Paket dazugeben (Layer)](python-paket-dazugeben-layer.md) |
| Ablauf | [Funktion im Ablauf aufrufen (Lambda)](../step-functions/funktion-im-ablauf-aufrufen-lambda.md) |

## Neue Aufgabe? So gehst du vor
1. Was startet sie? Das ist der Trigger.
2. Worauf greift sie zu? Das gehört in die Rolle.
3. Funktion testen, dann den Trigger dazu.

## Prüfen
**Test** klicken, dann **Monitor** → **View CloudWatch logs**.

## Typische Fehler
- Alter Code → **Deploy** klicken.
- `AccessDenied` → Recht an die Execution Role hängen.
- `Task timed out` → Timeout oder Netz prüfen.
- Kein Log → Rolle braucht `AWSLambdaBasicExecutionRole`.

---

**Dienst:** Lambda · **Stichwörter:** lambda, serverless, einfach erklärt, überblick, welcher trigger, welche einstellung, funktion ohne server, unbekannte aufgabe
