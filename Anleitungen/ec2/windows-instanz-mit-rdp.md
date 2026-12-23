[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Windows-Instanz starten und mit RDP verbinden

**Dienst:** EC2 · **Stichwörter:** windows server, rdp, remote desktop, port 3389, administrator passwort, get-password-data, key pair rsa, mstsc, remmina, decrypt password

## Ziel
Einen Windows Server 2022 starten, das Administrator-Passwort mit dem Key Pair entschlüsseln und per Remote Desktop anmelden.

## Voraussetzungen
- VPC `firma-vpc` mit öffentlichem Subnetz `firma-public-a`: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- RDP-Programm: `mstsc` (Windows), Windows App (macOS) oder Remmina (Linux).

## Schritte in der Konsole
1. EC2 → **Instances** → **Launch instances**, Name `win-1`.
2. **Application and OS Images:** Windows → Windows Server 2022 Base.
3. **Instance type:** `t3.medium`.
4. **Create new key pair** → Name `win-key`, Typ **RSA** (ED25519 geht bei Windows nicht), Format `.pem` → **Create key pair**. Die Datei `win-key.pem` wird heruntergeladen.
5. **Network settings** → **Edit**: `firma-vpc`, `firma-public-a`, Auto-assign public IP **Enable**.
6. **Create security group**: Typ **RDP**, Source **My IP**. Nie `0.0.0.0/0`.
7. **Launch instance**.
8. Einige Minuten warten, bis unter **Instances** die Status Checks bestanden sind.
9. `win-1` markieren → **Connect** → Tab **RDP client** → **Get password**.
10. **Upload private key file** → `win-key.pem` → **Decrypt password** → Passwort kopieren.
11. **Download remote desktop file** → Datei öffnen → Passwort eingeben → Zertifikatswarnung bestätigen.

## Schritte mit der CLI
```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PUB_A=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-public-a \
  --query 'Subnets[0].SubnetId' --output text)
MEINE_IP=$(curl -s https://checkip.amazonaws.com)

# Key Pair (RSA)
aws ec2 create-key-pair --key-name win-key --key-type rsa --key-format pem \
  --query KeyMaterial --output text > win-key.pem
chmod 400 win-key.pem

# Security Group: RDP nur von deiner IP
WIN_SG=$(aws ec2 create-security-group --group-name win-sg \
  --description "RDP von meiner IP" --vpc-id "$VPC_ID" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$WIN_SG" \
  --protocol tcp --port 3389 --cidr "$MEINE_IP/32"

# Aktuelles Windows-AMI und Instanz
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-windows-latest/Windows_Server-2022-English-Full-Base \
  --query Parameter.Value --output text)
INSTANCE_ID=$(aws ec2 run-instances --image-id "$AMI_ID" --instance-type t3.medium \
  --key-name win-key --subnet-id "$PUB_A" --security-group-ids "$WIN_SG" \
  --associate-public-ip-address --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=win-1}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
aws ec2 wait password-data-available --instance-id "$INSTANCE_ID"

# Adresse anzeigen, Passwort entschlüsselt in eine Datei schreiben
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
(umask 077; aws ec2 get-password-data --instance-id "$INSTANCE_ID" \
  --priv-launch-key win-key.pem --query PasswordData --output text > win-passwort.txt)
```
Im RDP-Programm: Computer = öffentliche IP, Benutzer = `Administrator`, Passwort aus `win-passwort.txt`.

## Prüfen, ob es geht
Erwartet: Der Windows-Desktop erscheint.

## Typische Fehler
- Timeout bei RDP → Security Group muss Port 3389 von deiner aktuellen IP erlauben, Instanz braucht eine öffentliche IP.
- Passwort noch nicht verfügbar → einige Minuten warten.
- Entschlüsseln scheitert → `.pem`-Datei des Key Pairs nehmen, mit dem die Instanz gestartet wurde.
- Anmeldung abgelehnt → Benutzer muss `Administrator` sein, Passwort ohne Leerzeichen kopieren.

## Aufräumen
Die Instanz kostet, solange sie läuft.
```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws ec2 delete-security-group --group-id "$WIN_SG"
aws ec2 delete-key-pair --key-name win-key
rm -f win-key.pem win-passwort.txt
```

## Mehr dazu
- [AWS: Mit RDP verbinden](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-rdp.html)
- [AWS: RDP-Probleme lösen](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/troubleshoot-connect-windows-instance.html)
- [Port-Forwarding zur Instanz, RDP ohne offenen Port](../ssm/port-forwarding-zur-instanz.md)
