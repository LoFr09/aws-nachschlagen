[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Queue aus einem anderen Konto benutzen

**Dienst:** SQS, IAM · **Stichwörter:** sqs, cross-account, anderes konto, queue policy, principal, AccessDenied, sqs:SendMessage, get-queue-url, queue-owner-aws-account-id

## Ziel
Die Rolle `bestell-sender` im Konto `444455556666` (B) sendet in `partner-queue` im Konto `111122223333` (A).

## Voraussetzungen
- `jq` ist installiert.
- CLI-Profil `konto-a` und `konto-b`, je mit Adminrechten im jeweiligen Konto.
- Beide Seiten müssen erlauben: Queue Policy in A **und** IAM-Policy in B.

## Schritte in der Konsole
1. Konto B: IAM → **Roles** → **Create role** → **AWS account** → **This account** → Name `bestell-sender`.
2. Konto B: Rolle öffnen → **Add permissions** → **Create inline policy** → JSON aus Schritt 2 einfügen.
3. Konto A: SQS → **Create queue** → Name `partner-queue`.
4. Konto A: Bei **Access policy** auf **Advanced** stellen und das JSON aus Schritt 4 einfügen → **Create queue**.

## Schritte mit der CLI
```bash
KONTO_A=111122223333
KONTO_B=444455556666
QUEUE_ARN=arn:aws:sqs:eu-central-1:$KONTO_A:partner-queue

# 1. Konto B: Rolle anlegen
cat > trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO_B:root" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --profile konto-b --role-name bestell-sender \
  --assume-role-policy-document file://trust.json
sleep 10   # SQS lehnt die Policy in Schritt 4 ab, solange es die Rolle nicht gibt

# 2. Konto B: Rolle darf in die fremde Queue senden
cat > sender-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "sqs:SendMessage", "Resource": "$QUEUE_ARN" }
  ]
}
EOF
aws iam put-role-policy --profile konto-b --role-name bestell-sender \
  --policy-name partner-queue-senden --policy-document file://sender-policy.json

# 3. Konto A: Queue anlegen
QUEUE_URL=$(aws sqs create-queue --profile konto-a --region eu-central-1 \
  --queue-name partner-queue --query QueueUrl --output text)

# 4. Konto A: Queue Policy lässt genau diese Rolle zu
cat > queue-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KontoBDarfSenden",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO_B:role/bestell-sender" },
      "Action": "sqs:SendMessage",
      "Resource": "$QUEUE_ARN"
    }
  ]
}
EOF
jq -n --rawfile p queue-policy.json '{Policy: $p}' > queue-attribute.json
aws sqs set-queue-attributes --profile konto-a --region eu-central-1 \
  --queue-url "$QUEUE_URL" --attributes file://queue-attribute.json
```

## Prüfen, ob es geht
```bash
# Profil, das die Rolle in Konto B annimmt
aws configure set profile.sender.role_arn "arn:aws:iam::$KONTO_B:role/bestell-sender"
aws configure set profile.sender.source_profile konto-b

aws sqs send-message --profile sender --region eu-central-1 \
  --queue-url "$QUEUE_URL" --message-body "aus-konto-b"
aws sqs receive-message --profile konto-a --region eu-central-1 \
  --queue-url "$QUEUE_URL" --wait-time-seconds 10 --query 'Messages[0].Body'
```
Erwartet: Senden gibt eine `MessageId`, in Konto A steht `"aus-konto-b"`.

## Typische Fehler
- `AccessDenied` beim Senden → eine der zwei Policys fehlt → Queue Policy in A und IAM-Policy in B prüfen.
- Queue nicht gefunden → nur der Name statt der vollen URL benutzt → URL mit der Kontonummer von A nehmen.
- Queue mit `alias/aws/sqs` verschlüsselt → geht nicht kontoübergreifend → SSE-SQS oder eigener Key mit Rechten für Konto B.

## Aufräumen
```bash
aws sqs delete-queue --profile konto-a --region eu-central-1 --queue-url "$QUEUE_URL"
aws iam delete-role-policy --profile konto-b --role-name bestell-sender \
  --policy-name partner-queue-senden
aws iam delete-role --profile konto-b --role-name bestell-sender
rm -f trust.json sender-policy.json queue-policy.json queue-attribute.json
```
Das Profil `sender` von Hand aus `~/.aws/config` löschen.

## Mehr dazu
- [AWS: Beispiele für SQS-Policys](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-basic-examples-of-sqs-policies.html)
- [AWS: AccessDenied bei SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/troubleshooting-access-denied.html)
- [Rolle für anderes Konto](../iam/rolle-fuer-anderes-konto.md)
- [Policy: SQS senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
