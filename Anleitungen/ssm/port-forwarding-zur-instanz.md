[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Port einer Instanz auf den eigenen PC holen (Port Forwarding)

**Dienst:** SSM Session Manager, EC2 · **Stichwörter:** port forwarding, tunnel, AWS-StartPortForwardingSession, localhost, private instanz, rdp, webserver ohne öffentliche ip, start-session, SessionManagerPlugin is not found

## Ziel
Der Webserver (Port 80) einer privaten Instanz ist auf dem eigenen PC unter `http://localhost:8080` erreichbar. Ohne offenen Port und ohne öffentliche IP.

## Voraussetzungen
- Instanz ist in SSM **Online**: [Session Manager statt SSH](session-manager-statt-ssh.md).
- AWS CLI und **Session Manager Plugin** auf dem PC.
- Auf eine RDS-Datenbank: [eigene Aufgabe](aufgaben/private-datenbank-vom-eigenen-pc.md).

## Schritte in der Konsole
Geht nur mit der CLI. Die Instance ID steht unter EC2 → **Instances**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID

# Webserver: Port 80 der Instanz auf localhost:8080
aws ssm start-session --target $INSTANZ \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["80"],"localPortNumber":["8080"]}'
```
Das Terminal bleibt belegt, solange der Tunnel läuft.

Windows mit Remote Desktop: `"portNumber":["3389"],"localPortNumber":["13389"]`, dann im RDP-Client `localhost:13389`.

Anderer Server im VPC (die Instanz leitet weiter):
```bash
aws ssm start-session --target $INSTANZ \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["10.0.20.15"],"portNumber":["80"],"localPortNumber":["8080"]}'
```

## Prüfen, ob es geht
Im ersten Terminal steht `Waiting for connections...`. In einem zweiten:
```bash
curl -I http://localhost:8080
```
Erwartet: `HTTP/1.1 200 OK`.

## Typische Fehler
- `SessionManagerPlugin is not found` → Plugin auf dem PC installieren.
- `TargetNotConnected` → Instanz ist nicht in SSM: [Fehlersuche](fehlersuche-instanz-erscheint-nicht.md).
- `Connection to destination port failed` → auf der Instanz läuft nichts auf diesem Port. Mit `sudo ss -tlnp` prüfen.
- Lokaler Port belegt → andere `localPortNumber` nehmen.
- Remote Host nicht erreichbar → dessen Security Group muss die Instanz hereinlassen.

## Aufräumen
Tunnel mit Ctrl+C beenden. Sonst wurde nichts angelegt.

## Mehr dazu
- AWS: [Session starten, auch mit Port Forwarding](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)
- [Policy: Session Manager für Benutzer](../../Policy/ec2/ssm-session-manager-benutzer.md)
