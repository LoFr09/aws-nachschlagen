[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Python-Worker auf EC2, der eine Queue abarbeitet

**Dienst:** SQS, EC2, IAM · **Stichwörter:** sqs, ec2, worker, python, boto3, systemd, user data, consumer, instance profile, long polling, Unable to locate credentials

## Ziel
Ein Programm auf einer EC2-Instanz (virtueller Server) holt laufend Nachrichten aus `worker-queue`, verarbeitet sie und löscht sie.

## Voraussetzungen
Default VPC in `eu-central-1`. Die Instanz kostet laufend.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard** → Name `worker-queue` → **Create queue**. URL und ARN notieren.
2. IAM → **Roles** → **Create role** → **AWS service** → **EC2** → Policy `AmazonSSMManagedInstanceCore` → Name `sqs-worker-rolle`.
3. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON**, einfügen und speichern:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage"],
         "Resource": "arn:aws:sqs:eu-central-1:111122223333:worker-queue"
       }
     ]
   }
   ```
4. EC2 → **Launch instances** → Name `sqs-worker`, Amazon Linux 2023, `t3.micro`, ohne Key Pair.
5. **Advanced details** → IAM instance profile `sqs-worker-rolle`.
6. **User data**: alles einfügen, bei `QUEUE_URL` deine URL eintragen → **Launch instance**.
```bash
#!/bin/bash
dnf install -y python3-boto3
cat > /opt/worker.py <<'PY'
import boto3

QUEUE_URL = "https://sqs.eu-central-1.amazonaws.com/111122223333/worker-queue"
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
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Mehr Instanzen bei voller Queue | [Skalierung nach Queue-Länge](../auto-scaling/skalierung-nach-queue-laenge.md) |
| Ohne Server | [Lambda mit SQS-Trigger](../lambda/sqs-trigger.md) |
| Privates Subnetz | NAT Gateway oder Interface Endpoint für SQS, beide kosten laufend |

## Prüfen
1. In `worker-queue` die Nachricht `auftrag-1` senden.
2. EC2 → Instanz → **Connect** → **Session Manager** → **Connect**.
3. `sudo journalctl -u worker -n 20` zeigt `verarbeitet: auftrag-1`.

## Typische Fehler
- `Unable to locate credentials` → Rolle fehlt an der Instanz.
- `AccessDenied` → ARN der Queue in der Policy ist falsch.
- Dienst fehlt → `/var/log/cloud-init-output.log` lesen.

## Aufräumen
Instanz beenden (**Terminate**), dann Queue und Rolle löschen.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [AWS: Empfangen und löschen](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/step-receive-delete-message.html)
