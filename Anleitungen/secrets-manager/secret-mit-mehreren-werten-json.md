[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Ein Secret mit mehreren Werten (JSON)

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, json, key value, mehrere werte, SecretString, einzelner wert, jq, json.loads, get-random-password, zugangsdaten

## Ziel
Benutzer, Passwort und Host liegen in **einem** Secret `demo/app/db`. Einzelne Werte lassen sich gezielt lesen und ändern.

## Voraussetzungen
`jq` ist installiert. Ein Secret kostet laufend.

## Schritte in der Konsole
1. Secrets Manager → **Store a new secret** → **Other type of secret**.
2. Unter **Key/value pairs** pro Wert eine Zeile: `username`, `password`, `host`, `port`.
3. **Next** → Name `demo/app/db` → **Next** → **Next** → **Store**.

## Schritte mit der CLI
```bash
# 1. JSON mit erzeugtem Passwort bauen, nur für dich lesbar
umask 077
aws secretsmanager get-random-password --password-length 24 --exclude-punctuation \
  --query RandomPassword --output text |
  jq -R '{username: "app", password: ., host: "db.example.com", port: "3306"}' > secret.json

# 2. Secret anlegen
aws secretsmanager create-secret --name demo/app/db --secret-string file://secret.json

# 3. Nur einen Wert ändern: lesen, anpassen, ganz zurückschreiben
aws secretsmanager get-secret-value --secret-id demo/app/db \
  --query SecretString --output text | jq '.host = "db2.example.com"' > secret.json
aws secretsmanager put-secret-value --secret-id demo/app/db --secret-string file://secret.json
rm -f secret.json
```
Einen Wert in Python lesen (die Rolle braucht `secretsmanager:GetSecretValue`):
```python
import json
import boto3

client = boto3.client("secretsmanager", region_name="eu-central-1")
antwort = client.get_secret_value(SecretId="demo/app/db")
werte = json.loads(antwort["SecretString"])
benutzer = werte["username"]
passwort = werte["password"]
```

## Prüfen, ob es geht
```bash
aws secretsmanager get-secret-value --secret-id demo/app/db \
  --query SecretString --output text | jq -r 'keys[], .host'
```
Erwartet: `host`, `password`, `port`, `username` und `db2.example.com`. Das Passwort erscheint nicht.

## Typische Fehler
- Andere Werte sind nach dem Ändern weg → `put-secret-value` ersetzt alles → Schritt 3 benutzen.
- `string indices must be integers` in Python → `json.loads` fehlt.
- `ResourceExistsException` → Name ist vergeben → anderen Namen nehmen oder `put-secret-value`.

## Aufräumen
```bash
aws secretsmanager delete-secret --secret-id demo/app/db --recovery-window-in-days 7
```

## Mehr dazu
- [AWS: Was in einem Secret steckt](https://docs.aws.amazon.com/secretsmanager/latest/userguide/whats-in-a-secret.html)
- [Secret anlegen und lesen](secret-anlegen-und-lesen.md)
- [Python: Secret in Lambda lesen](../../Policy/lambda/python-secret-lesen.md)
