[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda über eine Function URL erreichbar machen

**Dienst:** Lambda · **Stichwörter:** lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway

## Ziel
Die Funktion bekommt eine eigene Webadresse mit HTTPS. Du brauchst dafür kein API Gateway.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md)

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Code** → Code einfügen → **Deploy**:

```python
import json


def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"nachricht": "hallo"}),
    }
```

2. **Configuration** → **Function URL** → **Create function URL**.
3. **Auth type** (wer darf aufrufen) `NONE`. Achtung: Damit ist die Adresse für alle offen.
4. **Save**. Die nötigen Rechte setzt die Konsole selbst.
5. Adresse kopieren: **Function overview** → **Function URL**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur angemeldete AWS-Benutzer | **Auth type** `AWS_IAM` |
| Aufruf aus dem Browser von einer anderen Seite | **Configure cross-origin resource sharing (CORS)** anhaken |
| Webseite statt Daten | `Content-Type` `text/html`, HTML in `body` |
| Eigene Domain, mehrere Pfade, API-Key | [API Gateway](../api-gateway/einfach-erklaert.md) |

## Prüfen
Adresse im Browser öffnen. Es erscheint `{"nachricht": "hallo"}`.

## Typische Fehler
- `403 Forbidden` trotz `NONE` → **Configuration** → **Permissions** → **Resource-based policy**: Es braucht `lambda:InvokeFunctionUrl` und `lambda:InvokeFunction`. Sonst URL löschen und neu anlegen.
- `502` oder `Internal Server Error` → Funktion stürzt ab. [Log lesen](test-event-und-logs-pruefen.md).
- CORS-Fehler im Browser → CORS in der Function URL einschalten.

## Aufräumen
**Configuration** → **Function URL** → **Delete**. Danach unter **Permissions** die zwei Rechte für die URL entfernen.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Python: API-Antwort](../../Policy/lambda/python-api-antwort.md) · [Policy: Lambda aufrufen](../../Policy/lambda/lambda-aufrufen-duerfen.md) · [AWS: Zugriff auf Function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html)
