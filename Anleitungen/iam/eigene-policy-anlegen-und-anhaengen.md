[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene IAM-Policy anlegen, anhängen und ändern

**Dienst:** IAM · **Stichwörter:** customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy

## Ziel
Eine Policy ist eine Liste von Rechten in JSON. Du schreibst eine eigene und hängst sie an eine Rolle, Gruppe oder einen Benutzer.

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy**.
2. Auf **JSON** umschalten und die Policy unten einfügen.
3. Bucket-Namen anpassen, Fehler unten beheben → **Next**.
4. **Policy name** `report-bucket-lesen` → **Create policy**.
5. In **Policies** die Policy wählen → **Actions** → **Attach**.
6. Rolle, Gruppe oder Benutzer ankreuzen → **Attach policy**.

Beispiel, Dateien im Bucket `firma-reports` lesen:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::firma-reports" },
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::firma-reports/*" }
  ]
}
```
`Resource` ist der ARN, der eindeutige Name in AWS.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| auch hochladen | `s3:PutObject` beim zweiten Teil ergänzen |
| auch löschen | `s3:DeleteObject` beim zweiten Teil ergänzen |
| anderer Dienst | [Vorlage suchen](../../Policy/INDEX.md) |
| «Inline Policy» | Rolle → **Permissions** → **Add permissions** → **Create inline policy** |

## Prüfen
Rolle öffnen → **Permissions**: Die Policy steht dort. Dann den [Policy Simulator](policy-mit-simulator-pruefen.md) benutzen.

## Typische Fehler
- `AccessDenied` bei `s3:ListBucket` → der Bucket steht ohne `/*`, Dateien mit `/*`.
- Zu viele Rechte → kein `"Action": "*"` und kein `"Resource": "*"`, ausser es geht nicht anders.
- Bucket mit eigenem KMS-Key → zusätzlich `kms:Decrypt` auf den ARN des Keys, nicht auf den Alias.
- Ändern geht nicht → höchstens fünf Versionen erlaubt, unter **Policy versions** eine alte löschen.

## Aufräumen
**Policies** → Policy wählen → **Actions** → **Delete**. Vorher überall abhängen.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Aufbau einer Policy](../../Policy/grundlagen/policy-aufbau.md) · [Aufbau eines ARN](../../Policy/grundlagen/arn-aufbau.md)
