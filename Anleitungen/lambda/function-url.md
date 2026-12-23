[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda über eine Function URL erreichbar machen

**Dienst:** Lambda · **Stichwörter:** lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway

## Ziel
`report-schreiber` bekommt eine eigene HTTPS-Adresse und lässt sich mit `curl` oder aus dem Browser aufrufen, ohne API Gateway.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md). Die Funktion gibt eine HTTP-Antwort zurück (`statusCode`, `headers`, `body`), siehe Code unten.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Configuration** → **Function URL** → **Create function URL**.
2. **Auth type**: `NONE` für öffentlichen Zugriff, `AWS_IAM` nur für angemeldete IAM-Benutzer und Rollen.
3. Optional CORS aktivieren (Häkchen bei CORS unter den zusätzlichen Einstellungen), Allow origin z. B. `*`.
4. **Save**. Bei `NONE` legt die Konsole die nötige Resource-based Policy selbst an.
5. Die URL steht im **Function overview** unter **Function URL**.

## Schritte mit der CLI
Seit Oktober 2025 braucht eine neue Function URL **zwei** Berechtigungen auf der Funktion: `lambda:InvokeFunctionUrl` und `lambda:InvokeFunction`. Die Konsole setzt beide, mit der CLI musst du beide selbst setzen.

```bash
FUNKTION=report-schreiber

# 1. URL anlegen (öffentlich), URL merken
URL=$(aws lambda create-function-url-config \
  --function-name $FUNKTION \
  --auth-type NONE \
  --cors 'AllowOrigins=*,AllowMethods=GET,POST' \
  --query FunctionUrl --output text)
echo $URL

# 2. Berechtigung 1: jeder darf die URL aufrufen, aber nur solange Auth type NONE ist
aws lambda add-permission \
  --function-name $FUNKTION \
  --statement-id url-oeffentlich \
  --action lambda:InvokeFunctionUrl \
  --principal '*' \
  --function-url-auth-type NONE

# 3. Berechtigung 2: Aufruf der Funktion, aber nur über die URL
aws lambda add-permission \
  --function-name $FUNKTION \
  --statement-id url-oeffentlich-invoke \
  --action lambda:InvokeFunction \
  --principal '*' \
  --invoked-via-function-url
```
`'*'` muss in Anführungszeichen stehen, sonst setzt die Shell Dateinamen ein.

Code mit HTTP-Antwort:
```python
import json


def lambda_handler(event, context):
    methode = event.get("requestContext", {}).get("http", {}).get("method", "?")
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"nachricht": "hallo", "methode": methode}),
    }
```

## Prüfen, ob es geht
```bash
aws lambda get-function-url-config --function-name report-schreiber
curl -i "$URL"
```
Erwartet: `HTTP/1.1 200` und `{"nachricht": "hallo", "methode": "GET"}`.

## Typische Fehler
- `403 Forbidden` bei `curl` trotz Auth type `NONE` → eine der zwei Berechtigungen fehlt → `aws lambda get-policy --function-name report-schreiber` prüfen, beide Statements müssen da sein.
- `502` oder `Internal Server Error` → Funktion stürzt ab → Log lesen: [Test-Event und Logs prüfen](test-event-und-logs-pruefen.md).
- Browser meldet CORS-Fehler → CORS in der Function-URL-Konfiguration setzen.
- `zsh: no matches found: *` → `--principal` ohne Anführungszeichen.

## Aufräumen
```bash
aws lambda delete-function-url-config --function-name report-schreiber
aws lambda remove-permission --function-name report-schreiber --statement-id url-oeffentlich
aws lambda remove-permission --function-name report-schreiber --statement-id url-oeffentlich-invoke
```
Beim Löschen der URL bleiben die Berechtigungen stehen, darum einzeln entfernen.

Quelle: <https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html> (abgerufen 04.12.2026).

## Passende Policys
- [Lambda aufrufen dürfen](../../Policy/lambda/lambda-aufrufen-duerfen.md)
- [Python: API-Antwort](../../Policy/lambda/python-api-antwort.md)
