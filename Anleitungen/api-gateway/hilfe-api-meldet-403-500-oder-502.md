[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: API meldet 403, 500 oder 502

## Ziel
Die API gibt einen Fehler. Zahl und Text sagen dir, wo du suchen musst.

## Zuerst: die echte Antwort ansehen
In der CloudShell, mit deiner Adresse:
```bash
curl -i https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen
```

## Fall 1: Die Adresse stimmt nicht
```
404 Not Found
403 Missing Authentication Token
```
**Das heisst:** Diesen Pfad kennt die API nicht. Mit Anmelden hat es trotz des Textes meistens nichts zu tun.

**Das machst du:** Pfad und Methode (GET, POST) mit den Routen vergleichen. Bei einer REST API danach **Deploy API**.

## Fall 2: Du darfst nicht
```
403 Forbidden
401 Unauthorized
```
**Das heisst:** Die API verlangt einen Ausweis, und er fehlt oder ist falsch.

**Das machst du:** Nachsehen, was sie verlangt: [Schlüssel](api-mit-schluessel-und-limit-pro-kunde-api-key.md), [Anmeldung](benutzer-muessen-sich-an-der-api-anmelden-cognito.md) oder [IAM](nur-aws-benutzer-duerfen-die-api-aufrufen-iam.md).

## Fall 3: Etwas ist hinter der API kaputt
```
500 Internal Server Error
502 Bad Gateway
```
**Das heisst:** Die API geht, aber die Funktion dahinter nicht.

**Das machst du:**
1. Lambda → **Monitor** → **View CloudWatch logs**. Steht dort ein Fehler: [Hilfe: Funktion gibt einen Fehler](../lambda/hilfe-funktion-gibt-einen-fehler.md).
2. Steht dort gar nichts, darf die API die Funktion nicht starten: **Configuration** → **Permissions** → **Resource-based policy statements** → [diesen Eintrag](../../Policy/lambda/api-darf-die-funktion-starten.md) ergänzen.
3. Kein Fehler im Log? Dann ist die Antwort falsch gebaut. So muss sie aussehen:
```python
import json

def lambda_handler(event, context):
    return {"statusCode": 200, "body": json.dumps({"ok": True})}
```

## Fall 4: Zu langsam
```
504
```
**Das heisst:** Die Funktion braucht zu lange. Eine HTTP API wartet höchstens 30 Sekunden, REST normal 29.

**Das machst du:** Lange Arbeit über eine [Warteschlange](api-legt-anfragen-direkt-in-eine-queue.md) machen.

## Fall 5: Zu viele Anfragen
```
429 Too Many Requests
```
**Das heisst:** Das Limit ist erreicht.

**Das machst du:** [Limit ansehen](zu-viele-anfragen-bremsen-throttling.md).

## Prüfen
Den Befehl von oben nochmals ausführen: `200`.

## Typische Fehler
- `KeyError: 'httpMethod'` → Bei einer HTTP API `event["routeKey"]` nehmen.
- GET hat keinen Inhalt → Im Code `event.get("body") or "{}"` schreiben.
- Immer noch unklar → [Access Logs](alle-aufrufe-der-api-aufschreiben-access-logs.md) einschalten.

## Aufräumen
Access Logs wieder ausschalten, sie kosten.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Policy: Aufruf](../../Policy/lambda/api-darf-die-funktion-starten.md) · [AWS: Fehler mit Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-troubleshooting-lambda.html) · [AWS: Alle Antworten](https://docs.aws.amazon.com/apigateway/latest/developerguide/supported-gateway-response-types.html)

---

**Dienst:** API Gateway, Lambda · **Stichwörter:** 403 forbidden, Missing Authentication Token, 500 internal server error, 502 bad gateway, 504 endpoint request timed out, 401, 404, 429, Malformed Lambda proxy response, add-permission, Fehlersuche
