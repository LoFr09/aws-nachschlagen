[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Port einer Instanz auf den eigenen PC holen (Port Forwarding)

**Dienst:** SSM Session Manager, EC2 · **Stichwörter:** port forwarding, tunnel, AWS-StartPortForwardingSession, localhost, private instanz, rdp, webserver ohne öffentliche ip, start-session, SessionManagerPlugin is not found

## Ziel
Ein privater Server hat eine Webseite, die niemand von aussen sieht. Ein Tunnel holt sie auf deinen PC, unter `http://localhost:8080`.

## Voraussetzungen
- Die Instanz ist in Systems Manager **Online**: [Session Manager](session-manager-statt-ssh.md).
- Auf dem PC sind AWS CLI und **Session Manager Plugin** installiert.

## Schritte in der Konsole
Der Tunnel endet auf deinem PC, darum geht er nur per Befehl.

1. EC2 → **Instances** → Instance ID kopieren.
2. Auf dem PC ein Terminal öffnen, ID einsetzen und starten:
```bash
aws ssm start-session --region eu-central-1 --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["80"],"localPortNumber":["8080"]}'
```
3. Terminal offen lassen. Im Browser `http://localhost:8080` öffnen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Windows-Bildschirm (RDP) | Port `3389`, lokal `13389`, dann im RDP-Programm `localhost:13389` |
| Windows, ohne CLI | **Fleet Manager** → Instanz → **Node actions** → **Connect with Remote Desktop** |
| Datenbank RDS | [eigene Aufgabe](aufgaben/private-datenbank-vom-eigenen-pc.md) |

Anderer Server im selben Netz, die Instanz leitet weiter:
```bash
aws ssm start-session --region eu-central-1 --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["10.0.20.15"],"portNumber":["80"],"localPortNumber":["8080"]}'
```

## Prüfen
Im Terminal steht `Waiting for connections...`, im Browser kommt die Webseite.

## Typische Fehler
- `SessionManagerPlugin is not found` → Plugin auf dem PC installieren.
- `TargetNotConnected` → [Fehlersuche](fehlersuche-instanz-erscheint-nicht.md).
- `Connection to destination port failed` → auf der Instanz läuft nichts auf diesem Port.
- Anderer Server antwortet nicht → seine Security Group (Firewall) muss die Instanz hereinlassen.

## Aufräumen
Tunnel mit Ctrl+C beenden.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [Policy für Benutzer](../../Policy/ec2/ssm-session-manager-benutzer.md) · [AWS: Port Forwarding](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)
