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
| Passwort nicht im Code | [Passwort speichern und lesen (Secret)](passwort-speichern-und-lesen-secret.md) |
| RDS-Passwort automatisch | [AWS verwaltet das Datenbank-Passwort](aws-verwaltet-das-datenbank-passwort.md) |
| eigenes Secret wechseln | [Datenbank-Passwort automatisch wechseln (Rotation)](datenbank-passwort-automatisch-wechseln-rotation.md) |
| Lambda liest Passwort | [Funktion liest ein Passwort](aufgaben/funktion-liest-ein-passwort.md) |
| Container liest Passwort | [Container bekommt ein Passwort (ECS)](container-bekommt-ein-passwort-ecs.md) |
| Server liest Passwort | [Server liest ein Passwort (EC2)](server-liest-ein-passwort-ec2.md) |
| Passwort in einer Vorlage | [Passwort in einer Vorlage erzeugen (CloudFormation)](passwort-in-einer-vorlage-erzeugen-cloudformation.md) |
| ohne Internet lesen | [Passwort ohne Internet lesen (VPC Endpoint)](passwort-ohne-internet-lesen-vpc-endpoint.md) |
| auch in zweiter Region | [Passwort in zweite Region kopieren](passwort-in-zweite-region-kopieren.md) |
| anderes Konto liest | [Anderes Konto darf das Passwort lesen](anderes-konto-darf-das-passwort-lesen.md) |
| einfache Einstellung | [Wert speichern und lesen (Parameter Store)](../ssm-parameter-store/wert-speichern-und-lesen-parameter-store.md) |
| «mit eigenem Schlüssel» | [Eigenen Schlüssel zum Verschlüsseln erstellen (KMS)](../kms/eigenen-schluessel-zum-verschluesseln-erstellen-kms.md) |
| wer darf den Schlüssel benutzen | [Wer darf den Schlüssel benutzen? (Key Policy)](../kms/wer-darf-den-schluessel-benutzen-key-policy.md) |

## Neue Aufgabe? So gehst du vor
1. Secret anlegen, eigenen Key nur wenn verlangt.
2. Wer liest? Dieser Rolle `secretsmanager:GetSecretValue` geben.
3. Eigener Key? Dazu `kms:Decrypt`.
4. Privates Netz? Endpoint oder NAT Gateway.

## Prüfen
Die Anwendung liest das Secret. Im Code steht nur sein Name.

## Typische Fehler
- Lesen geht nicht → [Fehlersuche](hilfe-passwort-laesst-sich-nicht-lesen.md).
- Falscher Key → AWS wählt `aws/secretsmanager` vor, eigenen Key selbst wählen.
- Name besetzt → Secret [wartet auf die Löschung](passwort-loeschen-und-zurueckholen.md).

---

**Dienst:** Secrets Manager, KMS · **Stichwörter:** secrets manager, kms, einfach erklärt, überblick, passwort speichern, verschlüsseln, welcher dienst, unbekannte aufgabe
