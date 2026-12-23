[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Mit Session Manager auf eine Instanz statt SSH

**Dienst:** SSM · **Stichwörter:** session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages

## Ziel
Eine Shell auf der Instanz öffnen, ohne Port 22, ohne Key Pair und ohne öffentliche IP-Pflicht. Die Instanz meldet sich selbst bei Systems Manager.

## Voraussetzungen
Alle vier müssen stimmen:
1. **SSM Agent** auf der Instanz. Auf Amazon Linux 2023 ist er vorinstalliert.
2. **Instance Profile** mit der verwalteten Policy `AmazonSSMManagedInstanceCore`: [../iam/rolle-fuer-ec2-mit-instance-profile.md](../iam/rolle-fuer-ec2-mit-instance-profile.md)
3. **Ausgehend HTTPS (Port 443)** zu `ssm.eu-central-1.amazonaws.com`, `ssmmessages.eu-central-1.amazonaws.com` und `ec2messages.eu-central-1.amazonaws.com`. Das geht über öffentliche IP und Internet Gateway, über ein NAT Gateway ([../vpc/nat-gateway-fuer-private-subnetze.md](../vpc/nat-gateway-fuer-private-subnetze.md)) oder über Interface Endpoints für diese drei Dienste. Die Security Group braucht dafür **keine** eingehende Regel.
4. Für die CLI auf deinem Rechner: das **Session Manager Plugin** zusätzlich zur AWS CLI. In der Konsole brauchst du nichts.

## Schritte in der Konsole
1. EC2 → **Instances** → Instanz wählen → **Connect** → Tab **Session Manager** → **Connect**.
   Oder: Systems Manager → **Session Manager** → **Start session** → Instanz wählen → **Start session**.
2. Du bist als `ssm-user` angemeldet. Für Root-Befehle `sudo` benutzen.
3. Beenden mit `exit` oder **Terminate**.

Ist der Connect-Knopf ausgegraut oder die Instanz fehlt in der Liste: zuerst «Prüfen» unten.

## Schritte mit der CLI
```bash
# Ist die Instanz bei SSM angemeldet?
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --query 'InstanceInformationList[0].[InstanceId,PingStatus,AgentVersion]' --output text

# Sitzung öffnen (braucht das Session Manager Plugin lokal)
aws ssm start-session --target "$INSTANCE_ID"
```

Rolle an eine laufende Instanz nachträglich hängen, falls vergessen:
```bash
aws ec2 associate-iam-instance-profile --instance-id "$INSTANCE_ID" \
  --iam-instance-profile Name=web-ec2-rolle
```
Danach einige Minuten warten, bis der Agent die Rechte bemerkt und `Online` meldet.

## Prüfen, ob es geht
- `describe-instance-information` zeigt `PingStatus` = `Online`.
- In der Sitzung: `whoami` gibt `ssm-user`, `sudo systemctl status amazon-ssm-agent` zeigt `active (running)`.
- Security Group der Instanz hat keine Regel für Port 22.

## Typische Fehler
Gehe die vier Voraussetzungen der Reihe nach durch.
- Instanz fehlt in Session Manager → keine Rolle oder Rolle ohne `AmazonSSMManagedInstanceCore` → Instance Profile zuweisen, warten.
- Instanz fehlt trotz Rolle → kein Weg nach aussen auf Port 443: keine öffentliche IP, Route `0.0.0.0/0` fehlt, NAT Gateway noch nicht `Available` beim Start, oder Endpoints fehlen → Netz prüfen. Bei privaten Instanzen erst NAT Gateway fertig bauen, dann Instanz starten.
- `PingStatus` = `ConnectionLost` → Instanz gestoppt oder Netz unterbrochen.
- CLI meldet, dass das Session Manager Plugin fehlt → Plugin lokal installieren oder die Konsole benutzen.
- Rolle zu breit gewählt (z. B. alte Policy `AmazonEC2RoleforSSM` mit S3 auf `*`) → `AmazonSSMManagedInstanceCore` nehmen.

## Aufräumen
Sitzungen enden mit `exit`. Sonst nichts zu löschen. Rolle und Instance Profile wie in [../iam/rolle-fuer-ec2-mit-instance-profile.md](../iam/rolle-fuer-ec2-mit-instance-profile.md) löschen, wenn keine Instanz sie mehr braucht.

## Passende Policys
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
- [../../Policy/ec2/ssm-session-manager-benutzer.md](../../Policy/ec2/ssm-session-manager-benutzer.md)
- [../../Policy/vertrauen/trust-ec2.md](../../Policy/vertrauen/trust-ec2.md)
- [../../Policy/vpc/interface-endpoint-policy.md](../../Policy/vpc/interface-endpoint-policy.md)
