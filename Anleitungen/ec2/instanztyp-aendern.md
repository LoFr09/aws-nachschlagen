[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instanztyp einer EC2-Instanz ändern

**Dienst:** EC2 · **Stichwörter:** instanztyp ändern, resize, change instance type, vertikal skalieren, t3.micro, t3.small, stop start, modify-instance-attribute, architektur, x86_64, arm64

## Ziel
Die Instanz `web-1` von `t3.micro` auf `t3.small` ändern. Sie ist dabei kurz gestoppt.

## Voraussetzungen
- Eine laufende Instanz mit EBS-Root-Volume, Name-Tag `web-1`: [webserver-mit-user-data-und-imdsv2.md](webserver-mit-user-data-und-imdsv2.md)
- Der neue Typ hat dieselbe Architektur (Prozessorart x86_64 oder arm64).
- Die öffentliche IP ändert sich beim Stoppen. Soll sie bleiben: zuerst [Elastic IP zuweisen](elastic-ip-zuweisen.md).

## Schritte in der Konsole
1. EC2 → **Instances** → `web-1` markieren.
2. **Instance state** → **Stop instance** → **Stop**.
3. Warten, bis der Status `Stopped` ist.
4. **Actions** → **Instance settings** → **Change instance type**.
5. **Instance type** `t3.small` wählen → **Change**.
6. **Instance state** → **Start instance**.

## Schritte mit der CLI
```bash
NEUER_TYP=t3.small
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=web-1 Name=instance-state-name,Values=running,stopped \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

# Architektur vergleichen: muss in beiden Ausgaben gleich sein
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[InstanceType,Architecture]' --output text
aws ec2 describe-instance-types --instance-types "$NEUER_TYP" \
  --query 'InstanceTypes[0].ProcessorInfo.SupportedArchitectures' --output text

# Stoppen, ändern, starten
aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-stopped --instance-ids "$INSTANCE_ID"
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" \
  --instance-type "Value=$NEUER_TYP"
aws ec2 start-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
```

## Prüfen, ob es geht
```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[InstanceType,State.Name,PublicIpAddress]' --output text
```
Erwartet: `t3.small`, `running` und die (neue) öffentliche IP.

## Typische Fehler
- Menüpunkt grau oder CLI meldet einen Fehler → warten, bis die Instanz `stopped` ist.
- Webseite nach dem Start weg → neue öffentliche IP aufrufen.
- Gewünschter Typ fehlt in der Liste → andere Architektur, neue Instanz mit passendem AMI starten.
- Instanz wird beim Stoppen ersetzt → sie gehört zu einer Auto Scaling Group, dort die [Launch-Template-Version wechseln](../auto-scaling/launch-template-version-wechseln.md).
- Instanz startet mit dem neuen Typ nicht → alten Typ zurücksetzen.

## Aufräumen
Grössere Typen kosten mehr. Zurück zum alten Typ:
```bash
aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-stopped --instance-ids "$INSTANCE_ID"
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --instance-type "Value=t3.micro"
aws ec2 start-instances --instance-ids "$INSTANCE_ID"
```

## Mehr dazu
- [AWS: Instanztyp ändern](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html)
- [AWS: Welche Typen passen zusammen](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/resize-limitations.html)
- [EBS-Volume vergrössern](../ebs/volume-vergroessern.md)
