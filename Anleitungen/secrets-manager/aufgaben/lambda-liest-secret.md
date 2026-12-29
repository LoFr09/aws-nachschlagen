[Startseite](../../../README.md) · [Secrets Manager](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Lambda liest ein Passwort aus Secrets Manager

**Dienst:** Secrets Manager · **Stichwörter:** secret, get_secret_value, lambda, umgebungsvariable, passwort nicht im code, getsecretvalue, arn mit zufallszeichen, sechs zeichen

## Aufgabe
Eine Funktion hat ein Passwort fest im Code. Es soll in Secrets Manager liegen (Tresor für Passwörter). Die Funktion darf nur dieses eine Secret lesen.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. Secrets Manager → **Store a new secret** → **Other type of secret**, Felder `username` und `password` → Name `webshop/db` → **Store**.
2. Secret öffnen und den ganzen ARN (eindeutigen Namen) kopieren. AWS hängt ein `-` und sechs zufällige Zeichen an, die gehören dazu.
3. Lambda → Funktion → **Configuration** → **Permissions** → Rolle anklicken.
4. **Add permissions** → **Create inline policy** → **JSON** → `secretsmanager:GetSecretValue` nur auf diesen ARN: [Vorlage](../../../Policy/lambda/lambda-secrets.md).
5. Funktion → **Configuration** → **Environment variables**: `SECRET_NAME` = `webshop/db`. Nur der Name, nie das Passwort.
6. Code ersetzen → **Deploy**:

```python
import json, os
import boto3

sm = boto3.client("secretsmanager")

def lambda_handler(event, context):
    roh = sm.get_secret_value(SecretId=os.environ["SECRET_NAME"])["SecretString"]
    daten = json.loads(roh)
    # daten["password"] hier benutzen, aber nie ausgeben oder loggen
    return {"statusCode": 200, "benutzer": daten["username"]}
```

</details>

## Prüfen
**Test** liefert den Benutzernamen. In Code, Variablen und Logs steht kein Passwort.

## Wenn es nicht geht
- `AccessDeniedException` → im ARN fehlen die sechs Zeichen.
- `ResourceNotFoundException` → Name oder Region falsch.
- Timeout → Funktion ist in einer VPC ohne NAT Gateway und ohne [Endpoint](../zugriff-ueber-vpc-endpoint.md).
- `AccessDenied` mit `kms` → eigener Schlüssel, es braucht auch `kms:Decrypt`.

## Aufräumen
Secret → **Actions** → **Delete secret** → `7` Tage. Der Name bleibt so lange besetzt. Sofort weg: [siehe hier](../secret-loeschen-und-wiederherstellen.md).
