[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Ein Secret mit mehreren Werten (JSON)

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, json, key value, mehrere werte, SecretString, einzelner wert, jq, json.loads, get-random-password, zugangsdaten

## Ziel
Benutzer, Passwort und Adresse liegen zusammen in **einem** Secret (Tresorfach). Das spart Kosten und ist übersichtlich.

## Schritte in der Konsole
1. Secrets Manager → **Store a new secret** → **Other type of secret**.
2. **Key/value pairs**: pro Wert eine Zeile, `username`, `password`, `host`, `port`.
3. **Next** → Name `demo/app/db` → **Next** → **Next** → **Store**.

Einen Wert ändern: Secret öffnen → **Retrieve secret value** → **Edit** → nur diese Zeile ändern → **Save**.

So liest eine Lambda einen einzelnen Wert. Die Rolle braucht `secretsmanager:GetSecretValue`:
```python
import json
import boto3

client = boto3.client("secretsmanager", region_name="eu-central-1")
antwort = client.get_secret_value(SecretId="demo/app/db")
werte = json.loads(antwort["SecretString"])
benutzer = werte["username"]
passwort = werte["password"]
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | So geht es |
|---|---|
| fertiges JSON gegeben | **Plaintext** wählen und einfügen |
| Container (ECS) braucht einen Wert | ARN mit `:password::` am Ende, siehe [ECS](secret-in-ecs-task.md) |
| CloudFormation braucht einen Wert | `{{resolve:secretsmanager:demo/app/db:SecretString:password}}` |

## Prüfen
Secret öffnen → **Retrieve secret value**: Alle vier Zeilen sind da.

## Typische Fehler
- `string indices must be integers` in Python → `json.loads` fehlt.
- `KeyError` in Python → Name falsch geschrieben, `Password` ist nicht `password`.
- Name schon vergeben → anderen Namen nehmen oder das bestehende Secret ändern.

## Aufräumen
**Actions** → **Delete secret** → `7` Tage. Ein Secret kostet laufend.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Python: Secret in Lambda lesen](../../Policy/lambda/python-secret-lesen.md) · [AWS: Was in einem Secret steckt](https://docs.aws.amazon.com/secretsmanager/latest/userguide/whats-in-a-secret.html)
