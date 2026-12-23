[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# API mit IAM schützen (AWS_IAM, SigV4)

**Dienst:** API Gateway (HTTP API, REST API), IAM · **Stichwörter:** iam authorization, AWS_IAM, sigv4, signieren, execute-api:Invoke, 403 forbidden, Missing Authentication Token, curl aws-sigv4, rolle darf api aufrufen

## Ziel
Nur wer AWS-Zugangsdaten mit dem Recht `execute-api:Invoke` hat, darf `GET /bestellungen` aufrufen. Passt für Server, Lambda und EC2, nicht für Kunden im Browser.

## Voraussetzungen
- HTTP API `bestellungen-api` mit Route `GET /bestellungen`: [HTTP API mit Lambda](http-api-mit-lambda.md).
- Rolle, die aufrufen soll, hier `api-client-rolle`.

## Schritte in der Konsole
1. API Gateway → `bestellungen-api` → **Authorization**.
2. Route `GET /bestellungen` wählen → in der Auswahl den eingebauten **IAM** nehmen → **Attach authorizer**.
3. IAM → **Policies** → **Create policy** → **JSON** → `api-policy.json` von unten mit deinen Werten einfügen → **Next** → Name `api-bestellungen-lesen` → **Create policy**.
4. **Roles** → `api-client-rolle` → **Add permissions** → **Attach policies** → `api-bestellungen-lesen` ankreuzen → **Add permissions**.

REST API statt Schritt 1 und 2: **Resources** → `GET` → **Method request** → **Edit** → Authorization **AWS IAM** → **Save** → **Deploy API** → `prod` → **Deploy**.

## Schritte mit der CLI
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)

# 1. Route auf IAM stellen
ROUTE_ID=$(aws apigatewayv2 get-routes --api-id $API_ID \
  --query "Items[?RouteKey=='GET /bestellungen'].RouteId" --output text)
aws apigatewayv2 update-route --api-id $API_ID --route-id $ROUTE_ID \
  --authorization-type AWS_IAM

# 2. Policy für den Aufrufer. Aufbau: API-ID/Stage/Methode/Pfad
cat > api-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "execute-api:Invoke",
      "Resource": "arn:aws:execute-api:$REGION:$KONTO:$API_ID/*/GET/bestellungen"
    }
  ]
}
EOF
aws iam create-policy --policy-name api-bestellungen-lesen \
  --policy-document file://api-policy.json
aws iam attach-role-policy --role-name api-client-rolle \
  --policy-arn arn:aws:iam::$KONTO:policy/api-bestellungen-lesen
```
REST API: diesen Block statt Schritt 1. In Schritt 2 dann `$REST_ID` statt `$API_ID`.
```bash
REST_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='bestellungen-rest'].id" --output text)
RES_ID=$(aws apigateway get-resources --rest-api-id $REST_ID \
  --query "items[?path=='/bestellungen'].id" --output text)
aws apigateway update-method --rest-api-id $REST_ID --resource-id $RES_ID --http-method GET \
  --patch-operations op=replace,path=/authorizationType,value=AWS_IAM
aws apigateway create-deployment --rest-api-id $REST_ID --stage-name prod
```

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen"
# REST API: URL="https://$REST_ID.execute-api.$REGION.amazonaws.com/prod/bestellungen"

# Ohne Signatur
curl -s -o /dev/null -w '%{http_code}\n' "$URL"
# erwartet: 403

# Mit Signatur. Lädt die aktuellen Zugangsdaten in Variablen, ohne sie anzuzeigen
eval "$(aws configure export-credentials --format env)"
curl -s -o /dev/null -w '%{http_code}\n' \
  --aws-sigv4 "aws:amz:$REGION:execute-api" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" "$URL"
# erwartet: 200
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```
Der Test benutzt deine eigenen Rechte. Als Admin geht er immer.

## Typische Fehler
- `403 {"message":"Forbidden"}` mit Signatur → Policy fehlt oder ARN passt nicht zu Stage, Methode, Pfad.
- Signaturfehler → falsche Region oder falscher Dienstname → `execute-api`.
- `security token … invalid` → Session Token fehlt bei Zugangsdaten einer Rolle.
- REST API bleibt offen → nicht neu deployt → **Deploy API**.

## Aufräumen
```bash
aws apigatewayv2 update-route --api-id $API_ID --route-id $ROUTE_ID --authorization-type NONE
aws iam detach-role-policy --role-name api-client-rolle \
  --policy-arn arn:aws:iam::$KONTO:policy/api-bestellungen-lesen
aws iam delete-policy --policy-arn arn:aws:iam::$KONTO:policy/api-bestellungen-lesen
rm api-policy.json
# Falls REST API umgestellt:
aws apigateway update-method --rest-api-id $REST_ID --resource-id $RES_ID --http-method GET \
  --patch-operations op=replace,path=/authorizationType,value=NONE
aws apigateway create-deployment --rest-api-id $REST_ID --stage-name prod
```

## Mehr dazu
- [AWS: IAM bei HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-access-control-iam.html)
- [AWS: Policy für den API-Aufruf](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-control-access-using-iam-policies-to-invoke-api.html)
- [Rolle übernehmen](../iam/rolle-uebernehmen-assume-role.md)
