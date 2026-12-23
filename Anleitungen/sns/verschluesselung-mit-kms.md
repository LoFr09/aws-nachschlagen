[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# SNS-Topic mit KMS verschlüsseln

**Dienst:** SNS, KMS · **Stichwörter:** sns, kms, verschlüsselung, encryption, sse, KmsMasterKeyId, alias/aws/sns, KMSAccessDeniedException, kms:GenerateDataKey, alarm kommt nicht an

## Ziel
`geheim-topic` ist mit einem eigenen KMS-Key verschlüsselt. CloudWatch, EventBridge und S3 können weiterhin senden.

## Voraussetzungen
Senden AWS-Dienste an das Topic, brauchst du einen eigenen Key, `alias/aws/sns` reicht nicht. Ein eigener Key kostet laufend.

## Schritte in der Konsole
1. KMS → **Customer managed keys** → **Create key** → **Symmetric** → Alias `sns-key`.
2. Bei der Key Policy das Statement `DiensteDuerfenSenden` von unten ergänzen → **Finish**.
3. SNS → Topic → **Edit** → **Encryption** aufklappen.
4. **Encryption** einschalten und `sns-key` wählen → **Save changes**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Key Policy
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
      "Principal": {
        "Service": ["cloudwatch.amazonaws.com", "events.amazonaws.com", "s3.amazonaws.com"]
      },
      "Action": ["kms:GenerateDataKey*", "kms:Decrypt"],
      "Resource": "*"
    }
  ]
}
EOF

# 2. Key und Alias
KEY_ARN=$(aws kms create-key --policy file://key-policy.json \
  --query KeyMetadata.Arn --output text)
aws kms create-alias --alias-name alias/sns-key --target-key-id "$KEY_ARN"

# 3. Topic mit Key anlegen
TOPIC_ARN=$(aws sns create-topic --name geheim-topic \
  --attributes KmsMasterKeyId=alias/sns-key --query TopicArn --output text)
```
Bestehendes Topic umstellen:
```bash
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name KmsMasterKeyId --attribute-value alias/sns-key
```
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

## Prüfen, ob es geht
```bash
aws sns get-topic-attributes --topic-arn "$TOPIC_ARN" \
  --query Attributes.KmsMasterKeyId --output text
aws sns publish --topic-arn "$TOPIC_ARN" --message test
```
Erwartet: `alias/sns-key` und eine `MessageId`.

## Typische Fehler
- Senden scheitert mit einem KMS-Zugriffsfehler → der Rolle fehlen die KMS-Rechte oben.
- Alarm oder Regel sendet, nichts kommt an → Dienst fehlt in der Key Policy oder in der [Topic Policy](topic-policy-fuer-aws-dienste.md).
- Queue mit eigenem Key bekommt nichts → deren Key Policy braucht `sns.amazonaws.com` → [Queue verschlüsseln](../sqs/verschluesselung-sse-sqs-und-kms.md).

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws kms delete-alias --alias-name alias/sns-key
aws kms schedule-key-deletion --key-id "$KEY_ARN" --pending-window-in-days 7
rm -f key-policy.json
```

## Mehr dazu
- [AWS: Key Management für SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-key-management.html)
- [AWS: Verschlüsselung einschalten](https://docs.aws.amazon.com/sns/latest/dg/sns-enable-encryption-for-topic.html)
- [Key Policy für einen Dienst](../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md)
