[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Queue verschlüsseln: SSE-SQS und SSE-KMS

**Dienst:** SQS, KMS · **Stichwörter:** sqs, verschlüsselung, encryption, sse-sqs, sse-kms, kms key, KmsMasterKeyId, SqsManagedSseEnabled, KMS.AccessDeniedException, kms:GenerateDataKey, kms:Decrypt, alias/aws/sqs

## Ziel
Queue `geheim-queue` ist mit einem eigenen KMS-Key verschlüsselt. SNS und S3 dürfen trotzdem hineinschreiben.

## Voraussetzungen
Wähle zuerst die Art:

| Verlangt ist | Nimm |
|---|---|
| nur «verschlüsselt» | SSE-SQS, ist bei neuen Queues schon an |
| eigener Key oder Zugriff durch AWS-Dienste mit KMS | SSE-KMS mit eigenem Key |

Der Key `alias/aws/sqs` reicht für SNS und S3 nicht. Ein eigener KMS-Key kostet laufend.

## Schritte in der Konsole
1. KMS → **Customer managed keys** → **Create key** → **Symmetric** → Alias `sqs-key`.
2. Auf der Seite mit der Key Policy das Statement `DiensteDuerfenSenden` von unten ergänzen → **Finish**.
3. SQS → Queue wählen → **Edit** → **Encryption** aufklappen.
4. **AWS Key Management Service key (SSE-KMS)** wählen.
5. Key `sqs-key` wählen → **Save**.

Für SSE-SQS wählst du in Schritt 4 **Amazon SQS key (SSE-SQS)**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Key Policy schreiben
cat > key-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KontoVerwaltetKey",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "DiensteDuerfenSenden",
      "Effect": "Allow",
      "Principal": { "Service": ["sns.amazonaws.com", "s3.amazonaws.com"] },
      "Action": ["kms:GenerateDataKey", "kms:Decrypt"],
      "Resource": "*"
    }
  ]
}
EOF

# 2. Key und Alias anlegen
KEY_ARN=$(aws kms create-key --policy file://key-policy.json \
  --query KeyMetadata.Arn --output text)
aws kms create-alias --alias-name alias/sqs-key --target-key-id "$KEY_ARN"

# 3. Queue mit diesem Key anlegen
QUEUE_URL=$(aws sqs create-queue --queue-name geheim-queue \
  --attributes KmsMasterKeyId=alias/sqs-key --query QueueUrl --output text)
```
Bestehende Queue umstellen:
```bash
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" \
  --attributes KmsMasterKeyId=alias/sqs-key
```
Rollen, die senden **und** empfangen, brauchen zusätzlich diese Rechte (Key-ARN einsetzen, zum Empfangen reicht `kms:Decrypt`):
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

## Prüfen, ob es geht
```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names KmsMasterKeyId SqsManagedSseEnabled
aws sqs send-message --queue-url "$QUEUE_URL" --message-body test
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10 --query 'Messages[0].Body'
```
Erwartet: `KmsMasterKeyId` ist `alias/sqs-key`, und `"test"` kommt zurück.

## Typische Fehler
- Senden scheitert mit einem KMS-Zugriffsfehler → der Rolle fehlen `kms:GenerateDataKey` und `kms:Decrypt`.
- SNS oder S3 liefern nichts mehr → Dienst fehlt in der Key Policy → Statement oben ergänzen.
- Alte Nachrichten sind nach einem Key-Wechsel unlesbar → alten Key behalten, bis die Queue leer ist.

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
aws kms delete-alias --alias-name alias/sqs-key
aws kms schedule-key-deletion --key-id "$KEY_ARN" --pending-window-in-days 7
rm -f key-policy.json
```

## Mehr dazu
- [AWS: Key Management für SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-key-management.html)
- [AWS: Encryption at rest](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-server-side-encryption.html)
- [Queue Policy für SNS und S3](queue-policy-fuer-sns-und-s3.md)
- [Key Policy anpassen](../kms/key-policy-anpassen.md)
