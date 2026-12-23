[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Security Group für einen Webserver ohne SSH anlegen

**Dienst:** EC2 · **Stichwörter:** security group, sg, port 80, port 443, kein ssh, port 22, inbound, eingehend, firewall, source group, alb, webserver

## Ziel
Eine eigene Security Group in der richtigen VPC, die eingehend nur HTTP (und bei Bedarf HTTPS) erlaubt. Port 22 bleibt zu, der Zugriff auf die Instanz läuft über Session Manager.

## Voraussetzungen
- Eine VPC: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)

## Schritte in der Konsole
1. EC2 → Network & Security → **Security Groups** → **Create security group**.
2. **Security group name:** `web-sg`, **Description:** `HTTP fuer Webserver`.
3. **VPC:** die eigene VPC wählen. Nicht übersehen, sonst landet die Gruppe in der Default-VPC und taucht später nicht auf.
4. **Inbound rules** → **Add rule**: Type `HTTP`, Source `Anywhere-IPv4` (`0.0.0.0/0`).
5. Keine Regel für SSH anlegen.
6. **Outbound rules** so lassen (alles erlaubt). Die Instanz braucht ausgehend Port 443 für `dnf` und für Session Manager.
7. **Create security group**.

Steht die Instanz hinter einem ALB, baust du zwei Gruppen: `alb-sg` (eingehend 80 und 443 von `0.0.0.0/0`) und `web-sg` (eingehend 80 nur von `alb-sg`). In der Regel von `web-sg` wählst du dann als Source die Security Group `alb-sg` statt einer IP.

## Schritte mit der CLI
```bash
# VPC-ID über den Namen holen
VPC_ID=$(aws ec2 describe-vpcs --filters "Name=tag:Name,Values=firma-vpc" \
  --query 'Vpcs[0].VpcId' --output text)

# Variante A: Einzelner Webserver, direkt aus dem Internet erreichbar
WEB_SG=$(aws ec2 create-security-group --group-name web-sg \
  --description "HTTP fuer Webserver" --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=web-sg}]' \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

# Variante B: Webserver hinter einem ALB
ALB_SG=$(aws ec2 create-security-group --group-name alb-sg \
  --description "HTTP und HTTPS fuer ALB" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" --protocol tcp --port 80  --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" --protocol tcp --port 443 --cidr 0.0.0.0/0

WEB_SG=$(aws ec2 create-security-group --group-name web-sg \
  --description "HTTP nur vom ALB" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
# Quelle ist die ALB-Security-Group, nicht eine IP
aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 80 --source-group "$ALB_SG"
```

## Prüfen, ob es geht
```bash
# Alle eingehenden Regeln der Gruppe
aws ec2 describe-security-group-rules \
  --filters "Name=group-id,Values=$WEB_SG" \
  --query 'SecurityGroupRules[?IsEgress==`false`].[FromPort,ToPort,CidrIpv4,ReferencedGroupInfo.GroupId]' \
  --output table
```
Erwartet: nur Port 80 (und beim ALB 443), kein Port 22. Prüfe auch, dass `VpcId` der Gruppe deine VPC ist:
```bash
aws ec2 describe-security-groups --group-ids "$WEB_SG" --query 'SecurityGroups[0].VpcId' --output text
```

## Typische Fehler
- Browser lädt endlos (Timeout) → Port 80 fehlt in der Security Group oder die Instanz hat die falsche Gruppe → Regel ergänzen, Gruppe an der Instanz prüfen.
- Gruppe erscheint nicht in der Auswahl beim Instanzstart → sie liegt in einer anderen VPC → in der richtigen VPC neu anlegen.
- Instanz hat `launch-wizard-1` oder `default` statt `web-sg` → im Assistenten «Select existing security group» übersehen, oder im Launch Template keine Gruppe eingetragen → Gruppe an der Instanz ändern (Actions → Security → Change security groups) bzw. Template neu versionieren.
- `default`-Gruppe der VPC erlaubt eingehend nur Verkehr aus sich selbst → nie für den Webserver verwenden.

## Aufräumen
Erst alle Instanzen, Load Balancer und Launch-Template-Nutzer löschen, die die Gruppe verwenden. Dann zuerst `web-sg` (sie verweist auf `alb-sg`), danach `alb-sg`:
```bash
aws ec2 delete-security-group --group-id "$WEB_SG"
aws ec2 delete-security-group --group-id "$ALB_SG"
```

## Passende Policys
- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
