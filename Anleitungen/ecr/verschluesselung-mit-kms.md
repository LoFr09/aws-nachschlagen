[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Repository mit eigenem KMS-Key verschlüsseln

**Dienst:** ECR, KMS · **Stichwörter:** ecr, kms, verschlüsselung, encryption at rest, customer managed key, encryptionConfiguration, encryptionType, AES256, alias/aws/ecr, KmsException

## Ziel
KMS verwaltet Schlüssel. Ein neues Repository `webshop-kms` wird mit deinem eigenen Schlüssel verschlüsselt.

## Voraussetzungen
Die Verschlüsselung wählst du **nur beim Anlegen**. Später geht es nicht mehr. Key und Repository liegen in derselben Region.

## Schritte in der Konsole
1. KMS → **Create key** → **Symmetric**, **Encrypt and decrypt**.
2. Alias (Name) `ecr-key` → weiter bis **Finish**.
3. ECR → **Create repository** → Name `webshop-kms`.
4. **Encryption configuration** → **AWS KMS**.
5. **Customer managed key (advanced)** → `ecr-key` wählen.
6. **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur «verschlüsselt» | nichts, ECR macht das immer (AES-256) |
| «Mit KMS», kein eigener Key | Schritte 1, 2 und 5 weglassen |
| Schlüssel jährlich wechseln | [Rotation](../kms/eigenen-key-mit-alias-und-rotation.md) |
| Bestehendes Repository | neues anlegen, [Images kopieren](image-aus-anderer-registry-kopieren.md) |

## Prüfen
Repository öffnen: Bei der Verschlüsselung stehen **AWS KMS** und dein Key.

## Typische Fehler
- Key nicht auswählbar → falsche Region, oder er ist deaktiviert.
- `AccessDenied` beim Anlegen → dein Benutzer braucht `kms:DescribeKey`, `kms:CreateGrant` und `kms:RetireGrant`.
- Push und Pull gehen plötzlich nicht mehr → Key wieder aktivieren. Grants (Freigaben) von ECR nie löschen.

## Aufräumen
Zuerst das Repository löschen, dann den Key (**Schedule key deletion**). Danach ist alles mit diesem Key für immer unlesbar. Ein eigener Key kostet laufend.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Verschlüsselung in ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/encryption-at-rest.html)
