[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Instanz erscheint nicht in Systems Manager

**Dienst:** SSM, EC2, IAM, VPC · **Stichwörter:** managed node, instanz fehlt, TargetNotConnected, connection lost, ssm agent offline, AmazonSSMManagedInstanceCore, ssmmessages, vpc endpoint, ssm-cli get-diagnostics

## Ziel
Eine Instanz fehlt in **Fleet Manager** oder Session Manager meldet `TargetNotConnected`. Danach ist sie **Online**.

## Voraussetzungen
Instance ID der Instanz, die fehlt.
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID
```

## Der Reihe nach prüfen
**1. Läuft die Instanz, und in dieser Region?**
```bash
aws ec2 describe-instances --instance-ids $INSTANZ \
  --query 'Reservations[0].Instances[0].[State.Name,IamInstanceProfile.Arn,SubnetId,VpcId]'
```
Erwartet: `running` und ein Instance Profile. Steht dort `null`, weiter mit 2.

**2. Hat die Instanz eine Rolle mit SSM-Rechten?**
```bash
PROFIL=$(aws ec2 describe-instances --instance-ids $INSTANZ \
  --query 'Reservations[0].Instances[0].IamInstanceProfile.Arn' --output text)
ROLLE=$(aws iam get-instance-profile --instance-profile-name ${PROFIL##*/} \
  --query 'InstanceProfile.Roles[0].RoleName' --output text)
aws iam list-attached-role-policies --role-name $ROLLE \
  --query 'AttachedPolicies[].PolicyName'
```
Fehlt `AmazonSSMManagedInstanceCore`:
```bash
aws iam attach-role-policy --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```
Gibt es gar kein Profil: [Rolle mit Instance Profile anlegen](../iam/rolle-fuer-ec2-mit-instance-profile.md) und zuweisen: EC2 → Instanz ankreuzen → **Actions** → **Security** → **Modify IAM role** → Rolle wählen → **Update IAM role**.

**3. Kommt die Instanz zu SSM? (Port 443 ausgehend)**
```bash
SUBNETZ=$(aws ec2 describe-instances --instance-ids $INSTANZ \
  --query 'Reservations[0].Instances[0].SubnetId' --output text)
VPC_ID=$(aws ec2 describe-instances --instance-ids $INSTANZ \
  --query 'Reservations[0].Instances[0].VpcId' --output text)

# Route ins Internet? (leer = Subnetz benutzt die Main Route Table)
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=$SUBNETZ \
  --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId]' --output table
# Oder Endpoints?
aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=$VPC_ID \
  --query 'VpcEndpoints[].[ServiceName,State,PrivateDnsEnabled]' --output table
```
Eines davon muss stimmen:
- `0.0.0.0/0` auf `igw-…` **und** die Instanz hat eine öffentliche IP.
- `0.0.0.0/0` auf `nat-…`.
- Endpoints für `ssm` und `ssmmessages`, mit Private DNS. Ihre Security Group erlaubt 443 von der Instanz: [Endpoints anlegen](../vpc/vpc-endpoints-s3-und-ssm.md).

Dazu: Security Group der Instanz erlaubt 443 **ausgehend**.

**4. Läuft der SSM Agent?** Ohne SSM kommst du per SSH oder EC2 Serial Console auf die Instanz:
```bash
sudo systemctl status amazon-ssm-agent
sudo systemctl enable --now amazon-ssm-agent
```
**5. Diagnose auf der Instanz**
```bash
sudo ssm-cli get-diagnostics --output table
sudo tail -30 /var/log/amazon/ssm/amazon-ssm-agent.log
```
Jede Zeile mit `Failed` nennt den Grund.

**6. Nach jeder Änderung an der Rolle:** Agent neu starten, sonst wartest du lange.
```bash
sudo systemctl restart amazon-ssm-agent
```
Kein Zugang zur Instanz: `aws ec2 reboot-instances --instance-ids $INSTANZ`.

## Prüfen, ob es geht
```bash
aws ssm describe-instance-information \
  --filters Key=InstanceIds,Values=$INSTANZ \
  --query 'InstanceInformationList[].[PingStatus,AgentVersion]'
```
Erwartet: `Online`.

## Typische Fehler
- Liste ist leer → Punkt 2 oder 3.
- `ConnectionLost` → war einmal da. Instanz gestoppt, Agent aus oder Netz geändert.
- Run Command geht, Session Manager nicht → Endpoint `ssmmessages` fehlt.
- Eigenes AMI oder Ubuntu Minimal → SSM Agent ist nicht installiert.
- Alles richtig, trotzdem nicht da → fünf Minuten warten, dann neu starten.

## Aufräumen
Nichts, ausser du hast Endpoints zum Testen angelegt. Interface Endpoints kosten laufend.

## Mehr dazu
- AWS: [Managed Nodes reparieren](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-troubleshooting-managed-nodes.html), [ssm-cli](https://docs.aws.amazon.com/systems-manager/latest/userguide/troubleshooting-managed-nodes-using-ssm-cli.html)
- [Session Manager statt SSH](session-manager-statt-ssh.md)
