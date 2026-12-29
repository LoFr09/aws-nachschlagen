[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# REST API mit Ressource, Methoden GET/POST, Lambda-Proxy und Stage

**Dienst:** API Gateway (REST API), Lambda · **Stichwörter:** api gateway, rest api, resource, ressource, method, methode, lambda proxy, AWS_PROXY, deployment, stage, prod, invoke url, 502 bad gateway, enable cors, test-invoke-method

## Ziel
Eine Webadresse vor einer Lambda (Code ohne Server). REST kann mehr als HTTP API, z. B. API Keys.

## Voraussetzungen
[Lambda `report-schreiber`](../lambda/funktion-mit-eigener-rolle-erstellen.md) mit Python.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Code einfügen → **Deploy**:
```python
import json

def lambda_handler(event, context):
    if event.get("httpMethod") == "POST":
        daten = json.loads(event.get("body") or "{}")
        return {"statusCode": 201, "body": json.dumps({"gespeichert": daten})}
    return {"statusCode": 200, "body": json.dumps({"bestellungen": []})}
```
2. API Gateway → **Create API** → **REST API** → **Build**.
3. **New API**, Name `bestellungen-rest`, **Regional** → **Create API**.
4. **Create resource** (Pfad) → Name `bestellungen` → **Create resource**.
5. `/bestellungen` wählen → **Create method** → `GET`, **Lambda function**.
6. **Lambda proxy integration** einschalten, `report-schreiber` → **Create method**.
7. Schritte 5 und 6 mit `POST`.
8. **Deploy API** → **New stage**, Name `prod` → **Deploy**.
9. **Stages** → `prod` → **Invoke URL** kopieren.

**Nach jeder Änderung nochmals Deploy API.**

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| `/bestellungen/{id}` | unter `/bestellungen` neue Ressource `{id}`, im Code `event["pathParameters"]["id"]` |
| Stage `dev` und `prod` | zweimal deployen, je eine Stage |
| Browser ruft auf | [CORS](cors-einrichten.md) |

## Prüfen
1. Invoke URL plus `/bestellungen` im Browser: `{"bestellungen": []}`.
2. `POST` → Reiter **Test** → Body `{"artikel":"A-100"}` → **Test**: Status `201`.

## Typische Fehler
- `Missing Authentication Token` → Pfad falsch, `/prod` fehlt oder nicht deployt.
- `502` → Lambda stürzt ab, oder `body` ist kein Text (`json.dumps` fehlt).
- `500` → Recht zum Aufrufen fehlt. [Fehlersuche](fehlersuche-403-500-502.md).

## Aufräumen
API löschen, dann Lambda und Rolle. Kosten entstehen nur pro Aufruf.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Policy: Aufruf durch API Gateway](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md) · [Python: Antwort](../../Policy/lambda/python-api-antwort.md) · [AWS: REST API mit Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/getting-started-rest-new-console.html)
