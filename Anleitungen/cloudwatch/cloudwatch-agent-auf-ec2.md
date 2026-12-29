[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudWatch Agent auf EC2 installieren (RAM, Disk, Logdateien)

**Dienst:** CloudWatch, EC2 · **Stichwörter:** cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023

## Ziel
AWS zeigt von sich aus keinen Arbeitsspeicher (RAM) und keine Disk-Belegung. Der Agent ist ein Programm auf der Instanz, das diese Werte und Logdateien an CloudWatch schickt.

## Voraussetzungen
Instanz mit Amazon Linux und Internet, Zugang mit [Session Manager](../ssm/session-manager-statt-ssh.md).

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **AWS service** → **EC2**.
2. `CloudWatchAgentServerPolicy` und `AmazonSSMManagedInstanceCore` anhaken → Name `webshop-cwagent-rolle` → **Create role**.
3. EC2 → Instanz → **Actions** → **Security** → **Modify IAM role** → Rolle wählen → **Update IAM role**.
4. Auf der Instanz ausführen, Pfad der Logdatei anpassen:
   ```bash
   sudo yum install -y amazon-cloudwatch-agent
   cd /opt/aws/amazon-cloudwatch-agent
   sudo tee etc/webshop.json > /dev/null <<'EOF'
   {
     "metrics": {
       "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
       "metrics_collected": {
         "mem": { "measurement": ["mem_used_percent"] },
         "disk": { "measurement": ["used_percent"], "resources": ["*"] }
       }
     },
     "logs": { "logs_collected": { "files": { "collect_list": [{
       "file_path": "/var/log/webshop/app.log",
       "log_group_name": "webshop-app",
       "log_stream_name": "{instance_id}"
     }] } } }
   }
   EOF
   sudo bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s \
     -c file:/opt/aws/amazon-cloudwatch-agent/etc/webshop.json
   ```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur RAM und Disk | Teil `logs` und das Komma davor weglassen |
| Nur Logs | Teil `metrics` weglassen |
| Alarm bei wenig RAM | [Alarm](alarm-mit-sns.md) auf `CWAgent` → `mem_used_percent` |

## Prüfen
Nach einigen Minuten: CloudWatch → **Metrics** → **All metrics** → `CWAgent` zeigt `mem_used_percent`. Unter **Log groups** steht `webshop-app`.

## Typische Fehler
- Keine Werte → `/opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log` lesen.
- `AccessDenied` im Log → Rolle oder Policy fehlt.
- Timeout im Log → kein Internet. [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md) einrichten.
- Änderung wirkt nicht → letzten Befehl nochmals ausführen.

## Aufräumen
Instanz, dann Rolle und Log Group löschen. Die Instanz kostet laufend.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · AWS: [Installation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/manual-installation.html), [Fehler](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/troubleshooting-CloudWatch-Agent.html)
