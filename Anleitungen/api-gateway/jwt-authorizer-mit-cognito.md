[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# JWT Authorizer mit Cognito

**Dienst:** API Gateway (HTTP API), Cognito · **Stichwörter:** jwt, cognito, user pool, app client, access token, bearer, issuer, audience, 401 unauthorized, www-authenticate, invalid_token, login, initiate-auth

## Ziel
Benutzer melden sich bei Cognito (Benutzerverwaltung) an und bekommen einen Ausweis (Token, JWT). Nur damit geht die API.

## Voraussetzungen
[HTTP API `bestellungen-api`](http-api-mit-lambda.md) mit `GET /bestellungen`.

## Schritte in der Konsole
**Cognito**
1. **User pools** → **Create user pool** → **Single-page application (SPA)**, Name `shop-web`.
2. **Username** und **email** wählen → **Create your application**.
3. Pool öffnen, **User pool ID** kopieren.
4. **App clients** → `shop-web` → **Client ID** kopieren → **Edit** → **ALLOW_USER_PASSWORD_AUTH** → **Save changes**.
5. **Users** → **Create user** → **Don't send an invitation**, `testkunde`, Passwort → **Create user**.

**API Gateway**
1. `bestellungen-api` → **Authorization** → **Manage authorizers** → **Create**.
2. **JWT**, Name `cognito`, Identity source `$request.header.Authorization`.
3. Issuer `https://cognito-idp.eu-central-1.amazonaws.com/` plus User pool ID.
4. Audience: Client ID → **Create**.
5. **Authorization** → `GET /bestellungen` → `cognito` → **Attach authorizer**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Anmeldung über Google, Entra ID usw. | deren Issuer und Audience |
| wer hat aufgerufen? | im Code `event["requestContext"]["authorizer"]["jwt"]["claims"]` |

## Prüfen
1. Adresse im Browser: `Unauthorized` (`401`).
2. Passwort endgültig setzen und Token holen geht nur per Befehl, in CloudShell:
```bash
POOL=eu-central-1_ABC123; CLIENT=deine-client-id
URL=https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen
read -rsp 'Passwort: ' PW; echo
aws cognito-idp admin-set-user-password --user-pool-id $POOL --username testkunde --password "$PW" --permanent
TOKEN=$(aws cognito-idp initiate-auth --client-id $CLIENT --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters "USERNAME=testkunde,PASSWORD=$PW" --query AuthenticationResult.AccessToken --output text)
curl -i -H "Authorization: Bearer $TOKEN" $URL
```
Es kommt `200`.

## Typische Fehler
- `401` trotz Token → Grund steht bei `www-authenticate`. Meist falsche Client ID oder Pool ID.
- `401` nach einer Weile → Token abgelaufen, neu holen.
- `SECRET_HASH` → App Client ohne Secret anlegen (SPA).

## Aufräumen
Authorizer von der Route lösen und löschen, dann den User Pool.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [AWS: JWT Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [AWS: Fehlersuche](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-troubleshooting-jwt.html)
