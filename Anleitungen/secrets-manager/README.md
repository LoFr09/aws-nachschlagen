[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Secrets Manager

Wofür: Passwörter sicher ablegen.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Lambda liest ein Passwort aus Secrets Manager](aufgaben/lambda-liest-secret.md) | secret, get_secret_value, lambda, umgebungsvariable, passwort nicht im code, getsecretvalue, arn mit zufallszeichen, sechs zeichen |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [RDS-Masterpasswort von Secrets Manager verwalten und rotieren lassen](rds-masterpasswort-von-secrets-manager-verwalten.md) | rds, masterpasswort, master user password, manage master credentials in aws secrets manager, manage-master-user-password, managed rotation, rotation rds, rotate-master-user-password, secret kms key, rds!db, rotationsplan, schedule expression |
| [Rotation für ein selbst angelegtes RDS-Secret mit Lambda einrichten](rotation-mit-lambda-fuer-rds-secret.md) | rotation, secret rotieren, rotation function, lambda rotation, edit rotation, automatic rotation, single user, alternating users, rotate-secret, rotation-lambda-arn, rds secret, schedule expression, rotation fehlgeschlagen |
| [Secret in Secrets Manager anlegen und lesen](secret-anlegen-und-lesen.md) | secrets manager, secret, geheimnis, create-secret, get-secret-value, secretstring, kms key, aws/secretsmanager, passwort speichern, api key, key/value, other type of secret |

## Dazu: KMS

| Anleitung | Stichwörter |
|---|---|
| [Eigenen KMS-Key mit Alias und automatischer Rotation anlegen](../kms/eigenen-key-mit-alias-und-rotation.md) | kms, customer managed key, kundenverwalteter schlüssel, cmk, create-key, alias, create-alias, key rotation, schlüsselrotation, enable-key-rotation, symmetric, schedule-key-deletion |
| [Key Policy eines KMS-Keys anpassen](../kms/key-policy-anpassen.md) | key policy, schlüsselrichtlinie, put-key-policy, get-key-policy, key users, key administrators, kms:decrypt, kms:viaservice, policy view, lockout, root, accessdenied kms |
