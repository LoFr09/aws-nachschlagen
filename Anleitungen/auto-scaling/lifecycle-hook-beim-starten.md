[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Lifecycle Hook: Instanz erst nach fertigem Setup in Betrieb nehmen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** lifecycle hook, EC2_INSTANCE_LAUNCHING, Pending:Wait, complete-lifecycle-action, heartbeat timeout, CONTINUE, ABANDON, user data, put-lifecycle-hook, bootstrap

## Ziel
Ein Lifecycle Hook ist ein Wartepunkt. Ein neuer Server (Instanz) bekommt erst Arbeit, wenn sein Startskript «fertig» meldet. Scheitert es, wird er ersetzt.

## Voraussetzungen
- [Zwei öffentliche Subnetze](../vpc/eigene-vpc-mit-subnetzen-anlegen.md), automatische öffentliche IP an
- [Security Group `web-sg`](../ec2/security-group-webserver-ohne-ssh.md) (Firewall)

**Policy** (Recht für «fertig melden»), Kontonummer ersetzen:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "autoscaling:CompleteLifecycleAction",
      "Resource": "arn:aws:autoscaling:eu-central-1:111122223333:autoScalingGroup:*:autoScalingGroupName/hook-asg"
    }
  ]
}
```
**User Data** (Startskript):
```bash
#!/bin/bash
ERGEBNIS=ABANDON
# Deine Installation. Klappt sie, wird CONTINUE gemeldet
dnf install -y httpd && systemctl enable --now httpd && ERGEBNIS=CONTINUE

TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
# Melden, bei Fehler nochmals versuchen
for i in $(seq 30); do
  aws autoscaling complete-lifecycle-action --region eu-central-1 \
    --auto-scaling-group-name hook-asg --lifecycle-hook-name setup-fertig \
    --instance-id "$ID" --lifecycle-action-result "$ERGEBNIS" && break
  sleep 10
done
```

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON**: Policy einfügen, Name `hook-policy`.
2. IAM → **Roles** → **Create role** → **AWS service** → **EC2** → `hook-policy`, Name `hook-ec2-rolle`.
3. EC2 → **Launch Templates** → **Create launch template**: `hook-lt`, Amazon Linux 2023, `t3.micro`, `web-sg`.
4. **Advanced details:** Instance profile `hook-ec2-rolle`, **V2 only**, User Data → **Create launch template**.
5. **Auto Scaling Groups** → **Create Auto Scaling group**: `hook-asg`, `hook-lt`, beide Subnetze, Desired `0`, Min `0`, Max `2`.
6. Tab **Instance management** → **Create lifecycle hook**: `setup-fertig`, **Instance launch**, Heartbeat timeout `600`, Default result **ABANDON** → **Create**.
7. Tab **Details** → **Group details** → **Edit**: Desired `1` → **Update**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ohne Meldung trotzdem starten | Default result **CONTINUE** |
| Installation dauert 20 Minuten | Heartbeat timeout `1500` |

## Prüfen
Tab **Instance management**: zuerst `Pending:Wait`, dann `InService`.

## Typische Fehler
- Bleibt in `Pending:Wait` → Kontonummer, Gruppen- und Hook-Name prüfen.
- Server werden endlos ersetzt → [Startskript prüfen](../ec2/user-data-fehler-finden.md).

## Aufräumen
Gruppe löschen (Server kosten), dann Launch Template, Rolle, Policy.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Hook mit User Data](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-lifecycle-hook-instance-metadata.html)
