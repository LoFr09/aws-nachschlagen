[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Zugang zur API selber prüfen (Lambda Authorizer)

## Ziel
Eine kleine Lambda ist der Türsteher (Authorizer). Sie prüft ein Token (geheimer Text) und sagt Ja oder Nein.

## Voraussetzungen
[HTTP API `bestellungen-api`](einfache-api-mit-einer-funktion-dahinter-http-api.md) mit `GET /bestellungen`.

## Schritte in der Konsole
1. Lambda → **Create function** → Name `api-waechter`, Python → **Create function**.
2. Code einfügen → **Deploy**:
```python
import hmac, os

def lambda_handler(event, context):
    token = event["headers"].get("authorization", "")
    ok = hmac.compare_digest(token.encode(), os.environ["TOKEN"].encode())
    return {"isAuthorized": ok}
```
3. **Configuration** → **Environment variables** → **Edit** → `TOKEN` = langer zufälliger Text → **Save**.
4. API Gateway → `bestellungen-api` → **Authorization** → **Manage authorizers** → **Create**.
5. **Lambda**, Name `waechter`, Funktion `api-waechter`, Payload format **2.0**, Response mode **Simple**.
6. Identity source `$request.header.Authorization` → **Create**.
7. **Authorization** → `GET /bestellungen` → `waechter` → **Attach authorizer**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Header `x-token` | in Schritt 6 `$request.header.x-token`, im Code `"x-token"` |
| Token sicher speichern | [Lambda liest Secret](../secrets-manager/aufgaben/funktion-liest-ein-passwort.md) |
| Benutzer mit Login | [JWT mit Cognito](benutzer-muessen-sich-an-der-api-anmelden-cognito.md), ohne eigenen Code |

## Prüfen
In CloudShell, mit deiner Adresse und deinem Token:
```bash
URL=https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen
curl -i $URL                                 # 401
curl -i -H 'Authorization: falsch' $URL      # 403
curl -i -H 'Authorization: DEIN-TOKEN' $URL  # 200
```

## Typische Fehler
- `500` → Lambda stürzt ab, antwortet falsch, oder die API darf sie nicht aufrufen. Log der Lambda lesen.
- `401` trotz Token → Header heisst anders als in Schritt 6.
- Änderung wirkt nicht → Stage ohne **Auto-deploy**, von Hand deployen.

## Aufräumen
Authorizer von der Route lösen und löschen, dann Lambda, Log Group und Rolle. Kosten entstehen nur pro Aufruf.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Policy: Aufruf](../../Policy/lambda/api-darf-die-funktion-starten.md) · [AWS: Lambda Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-lambda-authorizer.html)

---

**Dienst:** API Gateway (HTTP API), Lambda · **Stichwörter:** lambda authorizer, custom authorizer, token prüfen, isAuthorized, simple response, authorizer payload format 2.0, 401 unauthorized, 403 forbidden, 500, authorizerResultTtlInSeconds
