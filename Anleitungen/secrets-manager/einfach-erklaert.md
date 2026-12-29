[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# Secrets Manager einfach erklärt

**Dienst:** Secrets Manager, KMS · **Stichwörter:** secrets manager, kms, einfach erklärt, überblick, passwort speichern, verschlüsseln, welcher dienst, unbekannte aufgabe

## Ziel
Secrets Manager ist ein Tresor für Passwörter. KMS macht die Schlüssel, mit denen AWS Daten verschlüsselt.

## Wörter
| Wort | Heisst |
|---|---|
| Secret | ein Fach im Tresor |
| Rotation | Passwort wechselt automatisch |
| KMS-Key | Schlüssel zum Verschlüsseln |
| Alias | Name eines Keys |
| Key Policy | wer den Key benutzen darf |
| ARN | eindeutiger Name in AWS |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Passwort nicht im Code | [Secret anlegen](secret-anlegen-und-lesen.md) |
| RDS-Passwort automatisch | [RDS macht es selbst](rds-masterpasswort-von-secrets-manager-verwalten.md) |
| eigenes Secret wechseln | [Rotation mit Lambda](rotation-mit-lambda-fuer-rds-secret.md) |
| Lambda liest Passwort | [Lambda](aufgaben/lambda-liest-secret.md) |
| Container liest Passwort | [ECS](secret-in-ecs-task.md) |
| Server liest Passwort | [EC2](secret-auf-ec2-lesen.md) |
| Passwort in einer Vorlage | [CloudFormation](secret-in-cloudformation-verwenden.md) |
| ohne Internet lesen | [Endpoint](zugriff-ueber-vpc-endpoint.md) |
| auch in zweiter Region | [Replikation](secret-in-zweite-region-replizieren.md) |
| anderes Konto liest | [Resource Policy](resource-policy-anderes-konto.md) |
| einfache Einstellung | [Parameter Store](../ssm-parameter-store/string-und-securestring-anlegen-und-lesen.md) |
| «mit eigenem Schlüssel» | [KMS-Key](../kms/eigenen-key-mit-alias-und-rotation.md) |
| wer darf den Schlüssel benutzen | [Key Policy](../kms/key-policy-anpassen.md) |

## Neue Aufgabe? So gehst du vor
1. Secret anlegen, eigenen Key nur wenn verlangt.
2. Wer liest? Dieser Rolle `secretsmanager:GetSecretValue` geben.
3. Eigener Key? Dazu `kms:Decrypt`.
4. Privates Netz? Endpoint oder NAT Gateway.

## Prüfen
Die Anwendung liest das Secret. Im Code steht nur sein Name.

## Typische Fehler
- Lesen geht nicht → [Fehlersuche](fehlersuche-secret-nicht-lesbar.md).
- Falscher Key → AWS wählt `aws/secretsmanager` vor, eigenen Key selbst wählen.
- Name besetzt → Secret [wartet auf die Löschung](secret-loeschen-und-wiederherstellen.md).
