[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Python-Worker auf EC2, der eine Queue abarbeitet

**Dienst:** SQS, EC2, IAM · **Stichwörter:** sqs, ec2, worker, python, boto3, systemd, user data, consumer, instance profile, long polling, Unable to locate credentials

## Ziel
Eine EC2-Instanz holt laufend Nachrichten aus `worker-queue`, verarbeitet und löscht sie.

## Voraussetzungen
Default VPC in `eu-central-1` (sonst Subnetz und Security Group angeben). Die Instanz kostet laufend.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard** → Name `worker-queue` → **Create queue**.
2. IAM → **Roles** → **Create role** → **AWS service** → **EC2** → Policy `AmazonSSMManagedInstanceCore` → Name `sqs-worker-rolle`.
3. Rolle öffnen → **Add permissions** → **Create inline policy** → `worker-policy.json` aus Schritt 2 der CLI, mit deiner Queue-ARN.
4. EC2 → **Launch instances** → Amazon Linux 2023, `t3.micro`, ohne Key Pair.
5. **Advanced details** → IAM instance profile `sqs-worker-rolle`.
6. **User data**: alles von `#!/bin/bash` bis `systemctl enable --now worker` aus Schritt 4 der CLI einfügen.
7. Darin `$QUEUE_URL` durch deine Queue-URL ersetzen → **Launch instance**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Queue anlegen
QUEUE_URL=$(aws sqs create-queue --queue-name worker-queue \
  --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 2. Rolle mit Rechten auf genau diese Queue
cat > trust-ec2.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
cat > worker-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage"],
      "Resource": "$QUEUE_ARN"
    }
  ]
}
EOF
aws iam create-role --role-name sqs-worker-rolle \
  --assume-role-policy-document file://trust-ec2.json
aws iam put-role-policy --role-name sqs-worker-rolle \
  --policy-name queue-lesen --policy-document file://worker-policy.json
aws iam attach-role-policy --role-name sqs-worker-rolle \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# 3. Instance Profile
aws iam create-instance-profile --instance-profile-name sqs-worker-rolle
aws iam add-role-to-instance-profile \
  --instance-profile-name sqs-worker-rolle --role-name sqs-worker-rolle
sleep 15

# 4. User Data: Worker und systemd-Dienst
cat > userdata.sh <<EOF
#!/bin/bash
dnf install -y python3-boto3
cat > /opt/worker.py <<'PY'
import boto3

QUEUE_URL = "$QUEUE_URL"
sqs = boto3.client("sqs", region_name="eu-central-1")

while True:
    antwort = sqs.receive_message(
        QueueUrl=QUEUE_URL, MaxNumberOfMessages=10, WaitTimeSeconds=20)
    for nachricht in antwort.get("Messages", []):
        # Hier kommt deine Verarbeitung hin, erst danach löschen
        print("verarbeitet:", nachricht["Body"], flush=True)
        sqs.delete_message(
            QueueUrl=QUEUE_URL, ReceiptHandle=nachricht["ReceiptHandle"])
PY
cat > /etc/systemd/system/worker.service <<'UNIT'
[Unit]
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/python3 /opt/worker.py
Restart=always
RestartSec=5
DynamicUser=yes

[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now worker
EOF

# 5. Instanz starten
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)
INSTANCE_ID=$(aws ec2 run-instances --image-id "$AMI_ID" --instance-type t3.micro \
  --iam-instance-profile Name=sqs-worker-rolle \
  --metadata-options HttpTokens=required \
  --user-data file://userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=sqs-worker}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
```

## Prüfen, ob es geht
```bash
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "auftrag-1"
sleep 5
BEFEHL_ID=$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["journalctl -u worker -n 20"]' \
  --query Command.CommandId --output text)
sleep 5
aws ssm get-command-invocation --command-id "$BEFEHL_ID" --instance-id "$INSTANCE_ID" \
  --query StandardOutputContent --output text
```
Erwartet: Zeile `verarbeitet: auftrag-1`.

## Typische Fehler
- `Unable to locate credentials` im Log → Instance Profile fehlt an der Instanz.
- `AccessDenied` → Queue-ARN in der Policy stimmt nicht.
- Dienst fehlt → User Data ist gescheitert → `/var/log/cloud-init-output.log` lesen.
- Zeitüberschreitung im privaten Subnetz → NAT Gateway oder Interface Endpoint für SQS nötig (beide kosten laufend).

## Aufräumen
```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws iam remove-role-from-instance-profile \
  --instance-profile-name sqs-worker-rolle --role-name sqs-worker-rolle
aws iam delete-instance-profile --instance-profile-name sqs-worker-rolle
aws iam detach-role-policy --role-name sqs-worker-rolle \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role-policy --role-name sqs-worker-rolle --policy-name queue-lesen
aws iam delete-role --role-name sqs-worker-rolle
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f trust-ec2.json worker-policy.json userdata.sh
```

## Mehr dazu
- [AWS: Nachrichten empfangen und löschen](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-using-receive-delete-message.html)
- [Skalierung nach Queue-Länge](../auto-scaling/skalierung-nach-queue-laenge.md)
- [Run Command ausführen](../ssm/run-command-ausfuehren.md)
