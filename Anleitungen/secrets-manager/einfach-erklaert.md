[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Secrets Manager einfach erklärt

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
| Passwort nicht im Code | [Passwort speichern](passwort-speichern.md) |
| RDS-Passwort automatisch | [RDS Passwort](rds-passwort.md) |
| eigenes Secret wechseln | [Rotation](rotation.md) |
| Lambda liest Passwort | [Lambda Passwort](aufgaben/lambda-passwort.md) |
| Container liest Passwort | [ECS Passwort](ecs-passwort.md) |
| Server liest Passwort | [EC2 Passwort](ec2-passwort.md) |
| Passwort in einer Vorlage | [Mit Vorlage](mit-vorlage.md) |
| ohne Internet lesen | [Ohne Internet](ohne-internet.md) |
| auch in zweiter Region | [Zweite Region](zweite-region.md) |
| anderes Konto liest | [Anderes Konto](anderes-konto.md) |
| einfache Einstellung | [Wert speichern](../parameter-store/wert-speichern.md) |
| «mit eigenem Schlüssel» | [Schlüssel erstellen](../kms/schluessel-erstellen.md) |
| wer darf den Schlüssel benutzen | [Key Policy](../kms/key-policy.md) |

## Neue Aufgabe? So gehst du vor
1. Secret anlegen, eigenen Key nur wenn verlangt.
2. Wer liest? Dieser Rolle `secretsmanager:GetSecretValue` geben.
3. Eigener Key? Dazu `kms:Decrypt`.
4. Privates Netz? Endpoint oder NAT Gateway.

## Prüfen
Die Anwendung liest das Secret. Im Code steht nur sein Name.

## Typische Fehler
- Lesen geht nicht → [Fehlersuche](hilfe-passwort.md).
- Falscher Key → AWS wählt `aws/secretsmanager` vor, eigenen Key selbst wählen.
- Name besetzt → Secret [wartet auf die Löschung](passwort-loeschen.md).

---

**Dienst:** Secrets Manager, KMS · **Stichwörter:** secrets manager, kms, einfach erklärt, überblick, passwort speichern, verschlüsseln, welcher dienst, unbekannte aufgabe
