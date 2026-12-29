[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# SNS-Topic mit KMS verschlüsseln

**Dienst:** SNS, KMS · **Stichwörter:** sns, kms, verschlüsselung, encryption, sse, KmsMasterKeyId, alias/aws/sns, KMSAccessDeniedException, kms:GenerateDataKey, alarm kommt nicht an

## Ziel
Das Topic (Verteiler) ist mit einem eigenen KMS-Key verschlüsselt, also mit einem Schlüssel in AWS. CloudWatch, EventBridge und S3 können weiter senden.

| In der Aufgabe steht | Nimm |
|---|---|
| nur «verschlüsselt», kein AWS-Dienst sendet | `alias/aws/sns` |
| AWS-Dienste senden, oder «eigener Key» | eigener Key, siehe Schritte. Er kostet laufend. |

## Schritte in der Konsole
1. KMS → **Customer managed keys** → **Create key** → **Symmetric** → Alias `sns-key`.
2. Bei der Key Policy unter `Statement` diesen Block ergänzen → **Finish**.
   ```json
   {
     "Sid": "DiensteDuerfenSenden",
     "Effect": "Allow",
     "Principal": {
       "Service": ["cloudwatch.amazonaws.com", "events.amazonaws.com", "s3.amazonaws.com"]
     },
     "Action": ["kms:GenerateDataKey*", "kms:Decrypt"],
     "Resource": "*"
   }
   ```
3. SNS → Topic → **Edit** → **Encryption** aufklappen.
4. **Encryption** einschalten und `sns-key` wählen → **Save changes**.

Eine Rolle, die an das Topic sendet, braucht:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:eu-central-1:111122223333:geheim-topic"
    },
    {
      "Effect": "Allow",
      "Action": ["kms:GenerateDataKey*", "kms:Decrypt"],
      "Resource": "arn:aws:kms:eu-central-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
    }
  ]
}
```

## Prüfen
1. Topic → Reiter **Encryption**: Dort steht dein Key.
2. **Publish message** klappt, und die Nachricht kommt an.

## Typische Fehler
- KMS-Fehler beim Senden → der Rolle fehlen die KMS-Rechte oben.
- Alarm oder Regel sendet, nichts kommt an → Dienst fehlt in der Key Policy oder in der [Topic Policy](topic-policy-fuer-aws-dienste.md).
- Queue mit eigenem Key bekommt nichts → [deren Key Policy](../sqs/verschluesselung-sse-sqs-und-kms.md) muss `sns.amazonaws.com` erlauben.

## Aufräumen
Zuerst Topic löschen. Dann KMS → Key → **Key actions** → **Schedule key deletion**, 7 Tage.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Key Policy für einen Dienst](../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md) · [AWS: Keys für SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-key-management.html) · [AWS: Einschalten](https://docs.aws.amazon.com/sns/latest/dg/sns-enable-encryption-for-topic.html)
