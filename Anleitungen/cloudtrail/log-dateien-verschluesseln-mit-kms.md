[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Trail-Logs mit eigenem KMS-Key verschlüsseln

**Dienst:** CloudTrail, KMS · **Stichwörter:** sse-kms, kms key, key policy, update-trail, kms-key-id, GenerateDataKey, InsufficientEncryptionPolicyException, logs verschlüsseln

## Ziel
Die Logs des Trails (dauerhafte Aufzeichnung) mit einem eigenen Schlüssel (KMS-Key) verschlüsseln.

## Voraussetzungen
- [Trail](trail-fuer-alle-regionen.md) `konto-trail` läuft.
- Der Key muss in derselben Region liegen wie der Bucket. Er kostet laufend.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **General details** auf **Edit**.
3. **Log file SSE-KMS encryption:** **Enabled**.
4. **New** wählen, **AWS KMS alias** `cloudtrail-logs`. Die Rechte am Key setzt CloudTrail selbst.
5. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Vorhandener Key | **Existing** wählen, beide Blöcke unten in die [Key Policy](../kms/key-policy-anpassen.md) einfügen |
| Jemand soll die Logs lesen | `s3:GetObject` auf den Bucket und `kms:Decrypt` auf den Key geben |

```json
{
  "Sid": "CloudTrailVerschluesselt",
  "Effect": "Allow",
  "Principal": { "Service": "cloudtrail.amazonaws.com" },
  "Action": "kms:GenerateDataKey*",
  "Resource": "*",
  "Condition": {
    "StringEquals": { "aws:SourceArn": "arn:aws:cloudtrail:eu-central-1:111122223333:trail/konto-trail" },
    "StringLike": { "kms:EncryptionContext:aws:cloudtrail:arn": "arn:aws:cloudtrail:*:111122223333:trail/*" }
  }
}
```
```json
{
  "Sid": "CloudTrailPrueftKey",
  "Effect": "Allow",
  "Principal": { "Service": "cloudtrail.amazonaws.com" },
  "Action": ["kms:DescribeKey", "kms:Decrypt"],
  "Resource": "*"
}
```

## Prüfen
Nach etwa 10 Minuten die neuste Datei im Bucket öffnen. Unter **Properties** steht bei der Verschlüsselung der eigene Key.

## Typische Fehler
- `InsufficientEncryptionPolicyException` → Trail-Name, Konto oder Region in der Key Policy falsch.
- `KmsKeyNotFoundException` → Key liegt in einer anderen Region als der Bucket.
- `AccessDenied` beim Lesen → `kms:Decrypt` fehlt.
- Alte Dateien ohne Key → normal, nur neue bekommen ihn.

## Aufräumen
Zuerst im Trail die Verschlüsselung ausschalten, dann den Key zum Löschen vormerken. Danach sind die alten Logs **nicht mehr lesbar**.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Policy: KMS-Key nutzen](../../Policy/secrets-ssm-kms/kms-key-nutzen.md) · [AWS: Key Policy](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/create-kms-key-policy-for-cloudtrail.html)
