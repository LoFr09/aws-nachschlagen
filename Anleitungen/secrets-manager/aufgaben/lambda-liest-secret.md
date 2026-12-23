[Startseite](../../../README.md) · [Secrets Manager](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Lambda liest ein Passwort aus Secrets Manager

**Dienst:** Secrets Manager · **Stichwörter:** secret, get_secret_value, lambda, umgebungsvariable, passwort nicht im code, getsecretvalue, arn mit zufallszeichen, sechs zeichen

## Aufgabe

Eine Funktion hat ein Passwort fest im Code. Es soll in Secrets Manager liegen, und die Funktion darf nur dieses eine Secret lesen.

## Lösung

1. **Secrets Manager > Neues Secret:** anderer Typ, Schlüssel `username` und `password`, Name `webshop/db`.
2. **Rolle der Funktion:** `secretsmanager:GetSecretValue` nur auf dieses Secret. Vorlage: [Lambda und Secrets](../../../Policy/lambda/lambda-secrets.md).
   *Achtung:* AWS hängt an den ARN ein `-` und 6 zufällige Zeichen. Den ganzen ARN kopieren oder `webshop/db-??????` schreiben.
3. **Umgebungsvariable** `SECRET_NAME` = `webshop/db`. Nur der Name, nie der Wert.
4. **Code:**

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

## Prüfen

Der Test liefert den Benutzernamen. In Code, Umgebungsvariablen und Logs steht kein Passwort.

## Wenn es nicht geht

- `AccessDeniedException` → ARN in der Policy ohne die 6 Zeichen.
- `ResourceNotFoundException` → Name oder Region falsch.
- Timeout → Funktion ist in einer VPC ohne NAT und ohne Endpoint für Secrets Manager.
- `AccessDenied` mit `kms` → eigener Schlüssel, dazu braucht es `kms:Decrypt`.

## Aufräumen

Ein gelöschtes Secret bleibt noch 7 bis 30 Tage wiederherstellbar. Der Name ist so lange besetzt. Zum Üben sofort löschen:

```bash
aws secretsmanager delete-secret --secret-id webshop/db --force-delete-without-recovery
```

**Das lässt sich nicht rückgängig machen.**
