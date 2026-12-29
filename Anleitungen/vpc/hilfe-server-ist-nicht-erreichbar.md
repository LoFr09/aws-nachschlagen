[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Server ist nicht erreichbar

## Ziel
Finden, warum eine Instanz nicht antwortet, von aussen nach innen.

## Was siehst du?
| Symptom | Heisst | Weiter bei |
|---|---|---|
| Timeout, lädt ewig | Firewall oder Weg fehlt | 1 bis 5 |
| «Connection refused» | kein Dienst auf dem Port | 6 |
| 403 oder 404 | Webserver läuft, Datei fehlt | 6 |
| 502 oder 503 vom Load Balancer | Ziele krank oder keine da | [Health Check](../elb/hilfe-server-ist-unhealthy-health-check.md) |
| fehlt im Session Manager | Rolle oder Weg zu AWS fehlt | 7 |

## Der Reihe nach prüfen
1. **Läuft sie?** EC2 → Instanz: **Running**, Status checks bestanden.
2. **Öffentliche IP?** **Public IPv4 address** leer → Elastic IP zuweisen oder Instanz neu bauen.
3. **Security Group** (Firewall der Instanz)? Reiter **Security**: richtige Gruppe, Port offen, Quelle richtig?
4. **Route Table** (Wegweiser)? Reiter **Networking** → Subnetz → **Route table**: öffentlich `0.0.0.0/0` auf `igw-…`, privat auf `nat-…`.
5. **Network ACL** (Firewall des Subnetzes)? Port eingehend und `1024-65535` ausgehend erlaubt, kein Deny?
6. **Dienst?** Auf der Instanz `systemctl status httpd` und `ss -tlnp`. Bei 403 fehlt `/var/www/html/index.html`. Kein Zugang: **Actions** → **Monitor and troubleshoot** → **Get system log**.
7. **Session Manager?** Rolle mit `AmazonSSMManagedInstanceCore`, dazu NAT oder [Endpoints](s3-und-aws-dienste-ohne-internet-vpc-endpoints.md).

Unklar? [Reachability Analyzer](finden-was-die-verbindung-blockiert-reachability-analyzer.md) nennt das blockierende Teil.

## Prüfen
`http://ÖFFENTLICHE-IP` im Browser zeigt die Seite.

## Typische Fehler
- Webserver fehlt → beim ersten Start war kein Internet da. Netz richten, Instanz ersetzen.
- Privat ohne NAT → `dnf` geht dort nie: [Webserver ohne Internet](../ec2/webserver-ohne-internet-im-privaten-netz.md).

## Aufräumen
Testregeln wieder entfernen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [Policy: Session Manager](../../Policy/ec2/server-ist-ohne-ssh-erreichbar-session-manager.md)

---

**Dienst:** VPC · **Stichwörter:** fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer, Instanz, Prüfreihenfolge
