[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# JWT Authorizer mit Cognito

**Dienst:** API Gateway (HTTP API), Cognito · **Stichwörter:** jwt, cognito, user pool, app client, access token, bearer, issuer, audience, 401 unauthorized, www-authenticate, invalid_token, login, initiate-auth

## Ziel
Benutzer melden sich bei Cognito an. `GET /bestellungen` geht nur mit gültigem Token.

## Voraussetzungen
HTTP API `bestellungen-api` mit Route `GET /bestellungen`: [HTTP API mit Lambda](http-api-mit-lambda.md).

## Schritte in der Konsole
**Cognito**
1. **User pools** → **Create user pool** → **Single-page application (SPA)**, Name `shop-web`. Dieser Typ hat kein Client Secret.
2. Sign-in identifiers: **Username**. Required attributes: **email** → **Create your application**.
3. User Pool öffnen, **User pool ID** notieren.
4. **App clients** → `shop-web` → **Client ID** notieren → **Edit** → Authentication flows: **ALLOW_USER_PASSWORD_AUTH** ankreuzen → **Save changes**.
5. **Users** → **Create user** → **Don't send an invitation**, Username `testkunde`, Passwort setzen → **Create user**.
6. Das Passwort ist noch vorläufig. Endgültig setzen geht nur per CLI: `admin-set-user-password` aus Schritt 2 unten.

**API Gateway**
1. `bestellungen-api` → **Authorization** → Tab **Manage authorizers** → **Create**.
2. **Authorizer type** **JWT**, Name `cognito`, Identity source `$request.header.Authorization`.
3. Issuer URL `https://cognito-idp.eu-central-1.amazonaws.com/` + User pool ID.
4. Audience: Client ID → **Create**.
5. **Authorization** → Route `GET /bestellungen` → `cognito` wählen → **Attach authorizer**.

## Schritte mit der CLI
```bash
REGION=eu-central-1

# 1. User Pool und App Client (ohne Secret)
POOL_ID=$(aws cognito-idp create-user-pool --pool-name shop-benutzer \
  --query UserPool.Id --output text)
CLIENT_ID=$(aws cognito-idp create-user-pool-client --user-pool-id $POOL_ID \
  --client-name shop-web --no-generate-secret \
  --explicit-auth-flows ALLOW_USER_PASSWORD_AUTH ALLOW_REFRESH_TOKEN_AUTH \
  --query UserPoolClient.ClientId --output text)

# 2. Testbenutzer mit erzeugtem Passwort (Pool verlangt ein Sonderzeichen, darum -)
ZUFALL=$(aws secretsmanager get-random-password --password-length 20 \
  --exclude-punctuation --require-each-included-type \
  --query RandomPassword --output text)
PASSWORT="$ZUFALL-"
aws cognito-idp admin-create-user --user-pool-id $POOL_ID \
  --username testkunde --message-action SUPPRESS
aws cognito-idp admin-set-user-password --user-pool-id $POOL_ID \
  --username testkunde --password "$PASSWORT" --permanent

# 3. Authorizer
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)
AUTH_ID=$(aws apigatewayv2 create-authorizer --api-id $API_ID \
  --name cognito --authorizer-type JWT \
  --identity-source '$request.header.Authorization' \
  --jwt-configuration Audience=$CLIENT_ID,Issuer=https://cognito-idp.$REGION.amazonaws.com/$POOL_ID \
  --query AuthorizerId --output text)

# 4. An die Route hängen
ROUTE_ID=$(aws apigatewayv2 get-routes --api-id $API_ID \
  --query "Items[?RouteKey=='GET /bestellungen'].RouteId" --output text)
aws apigatewayv2 update-route --api-id $API_ID --route-id $ROUTE_ID \
  --authorization-type JWT --authorizer-id $AUTH_ID
```

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen"
curl -s -o /dev/null -w '%{http_code}\n' "$URL"
# erwartet: 401

TOKEN=$(aws cognito-idp initiate-auth --client-id $CLIENT_ID \
  --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters "USERNAME=testkunde,PASSWORD=$PASSWORT" \
  --query AuthenticationResult.AccessToken --output text)
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $TOKEN" "$URL"
# erwartet: 200
```
In der Lambda stehen die Angaben unter `event["requestContext"]["authorizer"]["jwt"]["claims"]`.

## Typische Fehler
- `401` trotz Token → Grund steht im Header `www-authenticate` → `curl -i` benutzen.
- `the token does not have a valid audience` → falsche Client ID beim Authorizer. Issuer: Region und Pool ID prüfen, kein Schrägstrich am Ende.
- `TOKEN` ist `None` → Passwort noch vorläufig → `admin-set-user-password … --permanent`.
- `401` nach einer Weile → Token abgelaufen → neu anmelden.
- `NotAuthorizedException` mit «SECRET_HASH» → App Client hat ein Secret → Client ohne Secret anlegen.

## Aufräumen
```bash
aws apigatewayv2 update-route --api-id $API_ID --route-id $ROUTE_ID --authorization-type NONE
aws apigatewayv2 delete-authorizer --api-id $API_ID --authorizer-id $AUTH_ID
aws cognito-idp delete-user-pool-client --user-pool-id $POOL_ID --client-id $CLIENT_ID
aws cognito-idp delete-user-pool --user-pool-id $POOL_ID
```
`delete-user-pool` meldet eine Domain: zuerst die Domain des Pools löschen, dann wiederholen.

## Mehr dazu
- [AWS: JWT Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [AWS: Fehlersuche JWT Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-troubleshooting-jwt.html)
- [Lambda Authorizer](lambda-authorizer-http-api.md)
