[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudWatch Agent auf EC2 installieren (RAM, Disk, Logdateien)

**Dienst:** CloudWatch, EC2 · **Stichwörter:** cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023

## Ziel
Auf einer Amazon-Linux-Instanz den CloudWatch Agent installieren. Er schickt RAM- und Disk-Auslastung (die liefert EC2 von sich aus nicht) und eine Logdatei an CloudWatch.

## Voraussetzungen
- Laufende Instanz mit Amazon Linux 2023 oder Amazon Linux 2.
- Shell auf der Instanz, z. B. über [Session Manager](../ssm/session-manager-statt-ssh.md).
- Instanz erreicht die CloudWatch-Endpunkte: öffentliche IP, NAT Gateway ([NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md)) oder VPC Endpoints.
- Rolle an der Instanz mit `CloudWatchAgentServerPolicy`: [Rolle für EC2 mit Instance Profile](../iam/rolle-fuer-ec2-mit-instance-profile.md).

## Schritte in der Konsole
1. IAM → Roles → **Create role** → **AWS service**, Use case **EC2** → Policy `CloudWatchAgentServerPolicy` (für Session Manager zusätzlich `AmazonSSMManagedInstanceCore`) → Name `webshop-cwagent-rolle` → **Create role**.
2. EC2 → Instanz markieren → **Actions** → **Security** → **Modify IAM role** → `webshop-cwagent-rolle` → **Update IAM role**.
3. Auf der Instanz die Befehle aus dem Abschnitt «Auf der Instanz» ausführen. Statt eigener Datei geht auch der Assistent: `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard`. Er speichert `config.json` in `/opt/aws/amazon-cloudwatch-agent/bin/`.
4. Ansehen: CloudWatch → **Metrics** → **All metrics** → Namespace `CWAgent`. Logs: **Log groups** → `webshop-app`.

## Schritte mit der CLI
Rolle und Instance Profile (auf deinem Rechner):
```bash
INSTANZ_ID=i-0123456789abcdef0   # eigene Instance ID

cat > vertrauen-ec2.json <<'EOF'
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
python3 -m json.tool vertrauen-ec2.json > /dev/null && echo "JSON ok"

aws iam create-role --role-name webshop-cwagent-rolle \
  --assume-role-policy-document file://vertrauen-ec2.json
aws iam attach-role-policy --role-name webshop-cwagent-rolle \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy

# Instance Profile = Hülle, mit der eine Rolle an eine Instanz kommt
aws iam create-instance-profile --instance-profile-name webshop-cwagent-profil
aws iam add-role-to-instance-profile --instance-profile-name webshop-cwagent-profil \
  --role-name webshop-cwagent-rolle
aws ec2 associate-iam-instance-profile --instance-id $INSTANZ_ID \
  --iam-instance-profile Name=webshop-cwagent-profil
```

Auf der Instanz:
```bash
# 1. Installieren (Paket gibt es in Amazon Linux 2023 und Amazon Linux 2)
sudo yum install -y amazon-cloudwatch-agent

# 2. Konfiguration schreiben: RAM und Disk in Prozent, eine Logdatei
sudo tee /opt/aws/amazon-cloudwatch-agent/etc/webshop-agent.json > /dev/null <<'EOF'
{
  "agent": {
    "metrics_collection_interval": 60
  },
  "metrics": {
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}"
    },
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent"]
      },
      "disk": {
        "measurement": ["used_percent"],
        "resources": ["*"]
      }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/webshop/app.log",
            "log_group_name": "webshop-app",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
EOF
python3 -m json.tool /opt/aws/amazon-cloudwatch-agent/etc/webshop-agent.json > /dev/null && echo "JSON ok"

# 3. Konfiguration laden und Agent starten
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/webshop-agent.json

# 4. Status
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status
```
`/var/log/webshop/app.log` durch den Pfad der echten Logdatei ersetzen. Konfiguration geändert: Schritt 3 nochmals ausführen.

## Prüfen, ob es geht
Auf der Instanz: `status` zeigt `"status": "running"`.

Von deinem Rechner (nach ein paar Minuten):
```bash
aws cloudwatch list-metrics --namespace CWAgent \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --query 'Metrics[].MetricName'
aws logs describe-log-groups --log-group-name-prefix webshop-app
aws logs tail webshop-app --since 10m
```
Erwartet: `mem_used_percent` und `disk_used_percent`, Log Group `webshop-app` mit einem Stream pro Instanz.

Alarm auf RAM: wie in [Alarm mit SNS](alarm-mit-sns.md) mit `--namespace CWAgent --metric-name mem_used_percent --dimensions Name=InstanceId,Value=<ID>`.

## Typische Fehler
- Agent läuft nicht → Konfigurationsfehler → `/opt/aws/amazon-cloudwatch-agent/logs/configuration-validation.log` lesen.
- Agent läuft, aber keine Metriken → im falschen Namespace gesucht (Standard ist `CWAgent`) oder falsche Region → Log `/opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log` lesen.
- `AccessDenied` im Agent-Log → Rolle fehlt an der Instanz oder ohne `CloudWatchAgentServerPolicy`.
- Timeout zu `monitoring.eu-central-1.amazonaws.com` im Agent-Log → Instanz im privaten Subnetz ohne NAT oder VPC Endpoint. Test: `curl -v https://monitoring.eu-central-1.amazonaws.com` (eine Antwort, auch 403, heisst: erreichbar).
- Konfiguration geändert, nichts passiert → nicht mit `-a fetch-config` neu geladen.
- Alarm auf `disk_used_percent` bleibt ohne Daten → die Disk-Metrik hat neben `InstanceId` weitere Dimensionen → im Metrik-Browser die genaue Kombination ablesen und alle Dimensionen im Alarm angeben.

## Aufräumen
```bash
# Auf der Instanz
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a stop

# Auf deinem Rechner: Rolle lösen, Profil und Rolle löschen, Log Group löschen
ASSOC_ID=$(aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values=i-0123456789abcdef0 \
  --query 'IamInstanceProfileAssociations[0].AssociationId' --output text)
aws ec2 disassociate-iam-instance-profile --association-id $ASSOC_ID
aws iam remove-role-from-instance-profile --instance-profile-name webshop-cwagent-profil \
  --role-name webshop-cwagent-rolle
aws iam delete-instance-profile --instance-profile-name webshop-cwagent-profil
aws iam detach-role-policy --role-name webshop-cwagent-rolle \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws iam delete-role --role-name webshop-cwagent-rolle
aws logs delete-log-group --log-group-name webshop-app
```

Quellen (abgerufen 04.12.2026): <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/manual-installation.html>, <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/troubleshooting-CloudWatch-Agent.html>, <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file-wizard.html>

## Passende Policys
- [Vertrauen für EC2](../../Policy/vertrauen/trust-ec2.md)
- [CloudWatch-Metriken schreiben](../../Policy/cloudwatch/cloudwatch-metriken-schreiben.md)
- [Log-Retention setzen](../../Policy/cloudwatch/logs-retention-setzen.md)
- [Session Manager für EC2](../../Policy/ec2/ec2-ssm-session-manager.md)
