[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# Lambda einfach erklärt

**Dienst:** Lambda · **Stichwörter:** lambda, serverless, einfach erklärt, überblick, welcher trigger, welche einstellung, funktion ohne server, unbekannte aufgabe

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
| Funktion selber schreiben | [Python-Baukasten](code-selber-schreiben.md) |
| Zugriff auf einen Dienst | [Funktion mit eigener Rolle](funktion-mit-eigener-rolle-erstellen.md) |
| Datei wird hochgeladen | [S3-Trigger](s3-trigger.md) |
| Nachrichten in Queue | [SQS-Trigger](sqs-trigger.md) |
| Tabelle ändert sich | [DynamoDB Streams](dynamodb-streams-trigger.md) |
| Jeden Tag um 6 Uhr | [Zeitplan](zeitplan-mit-eventbridge.md) |
| Aufruf per Webadresse | [Function URL](function-url.md) oder [API Gateway](../api-gateway/http-api-mit-lambda.md) |
| Private Datenbank | [Lambda in der VPC](lambda-in-vpc.md) |
| Wert nicht im Code | [Umgebungsvariablen](umgebungsvariablen-setzen.md) |
| Läuft zu lange | [Timeout und Speicher](timeout-und-speicher-einstellen.md) |
| Neues zuerst für 10 % | [Alias](versionen-und-alias.md) |
| Höchstens 5 gleichzeitig | [Concurrency](reserved-und-provisioned-concurrency.md) |
| Fehler aufheben | [Destination](destinations-und-dlq-bei-async.md) |
| Python-Paket fehlt | [Layer](layer-mit-python-paket.md) |
| Ablauf | [Step Functions](../step-functions/lambda-aufrufen.md) |

## Neue Aufgabe? So gehst du vor
1. Was startet sie? Das ist der Trigger.
2. Worauf greift sie zu? Das gehört in die Rolle.
3. Funktion testen, dann den Trigger dazu.

## Prüfen
Tab **Test** → **Test**, dann **Monitor** → **View CloudWatch logs**: kein Fehler.

## Typische Fehler
- Alter Code → **Deploy** klicken.
- `AccessDenied` → Recht an die Execution Role hängen.
- `Task timed out` → Timeout oder Netz prüfen.
- Kein Log → Rolle braucht `AWSLambdaBasicExecutionRole`.
