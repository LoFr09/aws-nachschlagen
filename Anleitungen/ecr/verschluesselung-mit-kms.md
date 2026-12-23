[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Repository mit eigenem KMS-Key verschlüsseln

**Dienst:** ECR, KMS · **Stichwörter:** ecr, kms, verschlüsselung, encryption at rest, customer managed key, encryptionConfiguration, encryptionType, AES256, alias/aws/ecr, KmsException

## Ziel
Ein neues Repository `webshop-kms` ist mit deinem eigenen Key `alias/ecr-key` verschlüsselt.

## Voraussetzungen
- Die Verschlüsselung lässt sich **nur beim Anlegen** wählen, nicht nachträglich.
- Key und Repository in derselben Region.
- Ohne Angabe verschlüsselt ECR mit AES-256. Einen eigenen Key nur nehmen, wenn die Aufgabe es verlangt.

## Schritte in der Konsole
1. KMS → **Create key** → **Symmetric**, **Encrypt and decrypt** → Alias `ecr-key` → bis **Finish**.
2. ECR → **Create repository** → Name `webshop-kms`.
3. **Encryption configuration** → **AWS KMS**.
4. **Customer managed key (advanced)** → `ecr-key` wählen.
5. **Create**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Key mit Alias. Die Standard-Key-Policy reicht.
KEY_ARN=$(aws kms create-key --description "ECR webshop-kms" \
  --query KeyMetadata.Arn --output text)
aws kms create-alias --alias-name alias/ecr-key --target-key-id $KEY_ARN

# 2. Repository mit diesem Key
aws ecr create-repository --repository-name webshop-kms \
  --encryption-configuration encryptionType=KMS,kmsKey=$KEY_ARN
```
Nur «KMS» verlangt, kein eigener Key: `--encryption-configuration encryptionType=KMS`. Dann nimmt ECR den Key `aws/ecr`.

Bestehendes Repository: neues anlegen und Images hinüberkopieren, siehe [Image kopieren](image-aus-anderer-registry-kopieren.md).

## Prüfen, ob es geht
```bash
aws ecr describe-repositories --repository-names webshop-kms \
  --query 'repositories[0].encryptionConfiguration'
echo $KEY_ARN
```
Erwartet: `encryptionType` ist `KMS`, `kmsKey` ist die ARN deines Keys.

## Typische Fehler
- Anlegen scheitert am Key → aktiven Key aus `eu-central-1` nehmen.
- `AccessDenied` beim Anlegen → deinem Benutzer `kms:DescribeKey`, `kms:CreateGrant` und `kms:RetireGrant` geben.
- Pull und Push scheitern plötzlich → Key wieder aktivieren. Grants von ECR nie von Hand löschen.
- Bestehendes Repository lässt sich nicht umstellen → neu anlegen.

## Aufräumen
Ein eigener Key kostet laufend. Zuerst das Repository, dann den Key:
```bash
aws ecr delete-repository --repository-name webshop-kms --force
aws kms delete-alias --alias-name alias/ecr-key
aws kms schedule-key-deletion --key-id $KEY_ARN --pending-window-in-days 7
```
Nach dem Löschen des Keys ist alles, was damit verschlüsselt wurde, für immer unlesbar.

## Mehr dazu
- [AWS: Verschlüsselung in ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/encryption-at-rest.html)
- [KMS-Key mit Alias und Rotation](../kms/eigenen-key-mit-alias-und-rotation.md)
