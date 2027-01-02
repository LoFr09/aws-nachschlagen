[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Lambda einfach erklärt

## Ziel
Wie ein Licht mit Bewegungsmelder: Passiert etwas, läuft dein Code.

## Wörter
| Wort | Heisst |
|---|---|
| Trigger | startet die Funktion |
| Event | Daten, die sie bekommt |
| [Handler](laufzeit-handler.md) | Startpunkt im Code: `datei.funktion` |
| Execution Role | ihre Rechte in AWS |
| Timeout | längste erlaubte Laufzeit |
| Layer | Zusatzpaket mit Bibliotheken |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Daten von einer Adresse holen | [Daten holen](daten-holen.md) |
| Zugriff auf einen Dienst | [Funktion erstellen](funktion-erstellen.md) |
| Datei wird hochgeladen | [S3 Auslöser](s3-ausloeser.md) |
| Nachrichten in Queue | [SQS Auslöser](sqs-ausloeser.md) |
| Tabelle ändert sich | [DynamoDB Auslöser](dynamodb-ausloeser.md) |
| Jeden Tag um 6 Uhr | [Zeitplan](zeitplan.md) |
| Aufruf per Webadresse | [Function URL](function-url.md) oder [HTTP API](../api-gateway/http-api.md) |
| Private Datenbank | [Privates Netz](privates-netz.md) |
| Wert nicht im Code | [Umgebungsvariablen](umgebungsvariablen.md) |
| Falsche Sprache oder Handler | [Laufzeit & Handler](laufzeit-handler.md) |
| Läuft zu lange | [Timeout & Speicher](timeout-speicher.md) |
| Neues zuerst für 10 % | [Version & Alias](version-alias.md) |
| Höchstens 5 gleichzeitig | [Gleichzeitige Aufrufe](gleichzeitige-aufrufe.md) |
| Fehler aufheben | [Fehler Queue](fehler-queue.md) |
| Python-Paket fehlt | [Layer](layer.md) |
| Ablauf | [Lambda aufrufen](../step-functions/lambda-aufrufen.md) |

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
