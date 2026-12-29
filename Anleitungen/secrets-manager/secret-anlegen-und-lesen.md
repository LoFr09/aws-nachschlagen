[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret in Secrets Manager anlegen und lesen

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, secret, geheimnis, create-secret, get-secret-value, secretstring, kms key, aws/secretsmanager, passwort speichern, api key, key/value, other type of secret

## Ziel
Ein Secret ist ein Passwort im Tresor. Anwendungen holen es dort ab, es steht nie im Code.

## Schritte in der Konsole
1. Secrets Manager → **Store a new secret**.
2. **Secret type** → **Other type of secret**.
3. **Key/value pairs**: links der Name, rechts der Wert, z. B. `api_user` und `api_key`.
4. **Encryption key**: eigenen Key nur, wenn verlangt → **Next**.
5. **Secret name** `firma/reports/api` → **Next** → **Next** → **Store**.
6. Secret öffnen, **Secret ARN** (eindeutigen Namen) kopieren.
7. IAM → **Roles** → Rolle der Anwendung → **Add permissions** → **Create inline policy** → **JSON** → [diese Policy](../../Policy/secrets-ssm-kms/secret-lesen.md) mit deinem ARN → **Next** → Name → **Create policy**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Passwort einer RDS-Datenbank | [RDS macht es selbst](rds-masterpasswort-von-secrets-manager-verwalten.md) |
| nur ein Text | bei Schritt 3 **Plaintext** |
| eigener Key | [Key anlegen](../kms/eigenen-key-mit-alias-und-rotation.md), Rolle braucht auch `kms:Decrypt` |
| nachträglich anderer Key | Secret → **Actions** → **Edit encryption key** |

## Prüfen
1. Secret öffnen → **Retrieve secret value**: Die Werte stimmen.
2. Lesen [auf EC2](secret-auf-ec2-lesen.md) oder [in Lambda](aufgaben/lambda-liest-secret.md).

## Typische Fehler
- `AccessDenied` → der ARN endet auf sechs zufällige Zeichen. Ganz kopieren oder `-*` anhängen.
- `AccessDenied` mit KMS → `kms:Decrypt` fehlt.
- Aufruf hängt → privates Netz ohne Weg hinaus, [Endpoint](zugriff-ueber-vpc-endpoint.md) anlegen.
- Name schon vergeben → das alte Secret [wartet auf die Löschung](secret-loeschen-und-wiederherstellen.md).

## Aufräumen
**Actions** → **Delete secret** → `7` Tage. Es kostet laufend. Eigenen Key erst danach löschen.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [AWS: Secret anlegen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html)
