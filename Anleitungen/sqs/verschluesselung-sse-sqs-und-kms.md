[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Queue verschlüsseln: SSE-SQS und SSE-KMS

**Dienst:** SQS, KMS · **Stichwörter:** sqs, verschlüsselung, encryption, sse-sqs, sse-kms, kms key, KmsMasterKeyId, SqsManagedSseEnabled, KMS.AccessDeniedException, kms:GenerateDataKey, kms:Decrypt, alias/aws/sqs

## Ziel
Die Nachrichten in der Queue sind verschlüsselt. SNS und S3 dürfen trotzdem hineinschreiben.

| In der Aufgabe steht | Nimm |
|---|---|
| nur «verschlüsselt» | SSE-SQS, bei neuen Queues schon an |
| «eigener Key», «KMS», «Customer managed key» | SSE-KMS mit eigenem Key, siehe Schritte |

Ein eigener KMS-Key (Schlüssel in AWS) kostet laufend.

## Schritte in der Konsole
1. KMS → **Customer managed keys** → **Create key** → **Symmetric** → Alias `sqs-key`.
2. Auf der Seite mit der Key Policy bei `Statement` diesen Block ergänzen → **Finish**.
   ```json
   {
     "Sid": "DiensteDuerfenSenden",
     "Effect": "Allow",
     "Principal": { "Service": ["sns.amazonaws.com", "s3.amazonaws.com"] },
     "Action": ["kms:GenerateDataKey", "kms:Decrypt"],
     "Resource": "*"
   }
   ```
3. SQS → Queue wählen → **Edit** → **Encryption** aufklappen.
4. **AWS Key Management Service key (SSE-KMS)** wählen.
5. `sqs-key` wählen → **Save**.

Eine Rolle, die sendet und empfängt, braucht auch Rechte auf den Key:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["kms:GenerateDataKey", "kms:Decrypt"],
      "Resource": "arn:aws:kms:eu-central-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
    }
  ]
}
```

## Prüfen
1. Queue → Reiter **Encryption**: Dort steht dein Key.
2. Nachricht senden und abholen klappt.

## Typische Fehler
- KMS-Fehler beim Senden → der Rolle fehlen die Rechte oben. Nur empfangen braucht nur `kms:Decrypt`.
- SNS oder S3 liefern nichts mehr → Dienst fehlt in der Key Policy. Der Key `alias/aws/sqs` geht dafür nicht.
- Alte Nachrichten unlesbar → alten Key behalten, bis die Queue leer ist.

## Aufräumen
Zuerst Queue löschen. Dann KMS → Key → **Key actions** → **Schedule key deletion**, 7 Tage.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Key Policy anpassen](../kms/key-policy-anpassen.md) · [AWS: Keys für SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-key-management.html) · [AWS: Encryption at rest](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-server-side-encryption.html)
