[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CORS einrichten (HTTP API und REST API)

**Dienst:** API Gateway · **Stichwörter:** cors, Access-Control-Allow-Origin, preflight, options, blocked by cors policy, Cross-Origin Request Blocked, enable cors, mock, gateway response, browser fehler

## Ziel
Ein Browser blockiert Aufrufe zu einer fremden Adresse. Mit CORS erlaubst du sie für deine Webseite.

## Voraussetzungen
[HTTP API](http-api-mit-lambda.md) **oder** [REST API](rest-api-mit-methoden-und-stage.md). Mach nur den passenden Teil.

## Schritte in der Konsole
**HTTP API**
1. API öffnen → **CORS** → **Configure**.
2. Allow-Origin `https://www.example.com` → **Add**.
3. Allow-Methods `GET` und `POST` → je **Add**.
4. Allow-Headers `content-type` und `authorization` → je **Add** → **Save**.

**REST API**
1. **Resources** → `/bestellungen` → **Enable CORS**.
2. Gateway responses 4XX und 5XX ankreuzen, dazu `GET`, `POST`, `OPTIONS`.
3. Allow-Origin `https://www.example.com` → **Save**.
4. In der Lambda den Header in **jede** Antwort einbauen → **Deploy**:
```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {"Access-Control-Allow-Origin": "https://www.example.com"},
        "body": json.dumps({"bestellungen": []}),
    }
```
5. API Gateway → **Deploy API** → `prod` → **Deploy**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| alle Webseiten | `*` statt der Adresse |
| auch PUT und DELETE | bei den Methoden ergänzen |
| Dateien aus S3 | [CORS am Bucket](../s3/cors-einrichten.md) |

## Prüfen
In CloudShell, mit deiner Adresse:
```bash
curl -si https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen -H 'Origin: https://www.example.com' | grep -i access-control
```
Es kommt `access-control-allow-origin: https://www.example.com`. Bei REST gehört `/prod` in die Adresse.

## Typische Fehler
- Kein Header bei REST → er fehlt in der Lambda, oder nicht deployt.
- Adresse stimmt nicht → mit `https://`, ohne Schrägstrich am Ende.
- CORS-Meldung, aber die API ist kaputt → mit `curl -i` den echten Fehler ansehen.
- `OPTIONS` gibt `401` → bei HTTP API die Route `OPTIONS /{proxy+}` ohne Authorizer anlegen.

## Aufräumen
HTTP API: Einträge unter **CORS** löschen. REST API: Methode `OPTIONS` löschen, **Deploy API**. CORS kostet nichts.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [AWS: CORS HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) · [AWS: CORS REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)
