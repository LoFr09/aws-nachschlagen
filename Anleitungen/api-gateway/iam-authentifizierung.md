[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# API mit IAM schützen (AWS_IAM, SigV4)

**Dienst:** API Gateway (HTTP API, REST API), IAM · **Stichwörter:** iam authorization, AWS_IAM, sigv4, signieren, execute-api:Invoke, 403 forbidden, Missing Authentication Token, curl aws-sigv4, rolle darf api aufrufen

## Ziel
Nur wer das passende Recht in AWS hat, darf die API aufrufen. Gut für Server und Lambdas, nicht für Kunden im Browser.

## Voraussetzungen
- [HTTP API `bestellungen-api`](http-api-mit-lambda.md) mit `GET /bestellungen`.
- Rolle des Aufrufers, hier `api-client-rolle`.

## Schritte in der Konsole
1. API Gateway → `bestellungen-api` → **Authorization**.
2. `GET /bestellungen` → in der Auswahl **IAM** → **Attach authorizer**.
3. IAM → **Policies** → **Create policy** → **JSON**. Konto und API-ID (`abc123`) einsetzen:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "execute-api:Invoke",
    "Resource": "arn:aws:execute-api:eu-central-1:111122223333:abc123/*/GET/bestellungen"
  }]
}
```
4. **Next** → Name `api-bestellungen-lesen` → **Create policy**.
5. **Roles** → `api-client-rolle` → **Add permissions** → **Attach policies** → `api-bestellungen-lesen` → **Add permissions**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| REST API | statt 1 und 2: `GET` → **Method request** → **Edit** → **AWS IAM** → **Save** → **Deploy API** |
| alle Methoden und Pfade | ARN endet auf `abc123/*/*` |
| nur Stage `prod` | `abc123/prod/GET/bestellungen` |
| Benutzer mit Login | [JWT mit Cognito](jwt-authorizer-mit-cognito.md) |

## Prüfen
1. Adresse im Browser: `Forbidden`.
2. Eine Anfrage mit Unterschrift geht nur per Befehl. In CloudShell, sie nutzt **deine** Rechte:
```bash
URL=https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen
eval "$(aws configure export-credentials --format env)"
curl -i --aws-sigv4 "aws:amz:eu-central-1:execute-api" --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" $URL
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```
Es kommt `200`.

## Typische Fehler
- `Forbidden` mit Unterschrift → ARN passt nicht zu Stage, Methode oder Pfad.
- Fehler bei der Unterschrift → Region falsch.
- REST API bleibt offen → **Deploy API** fehlt.

## Aufräumen
Authorizer von der Route lösen, Policy von der Rolle lösen und löschen. IAM kostet nichts.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Rolle übernehmen](../iam/rolle-uebernehmen-assume-role.md) · [AWS: IAM bei HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-access-control-iam.html) · [AWS: Policy](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-control-access-using-iam-policies-to-invoke-api.html)
