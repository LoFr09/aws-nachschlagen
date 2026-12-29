[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bastion Host einrichten (SSH-Sprung in private Subnetze)

**Dienst:** VPC · **Stichwörter:** vpc, bastion, bastion host, jump host, sprungserver, ssh, proxyjump, privates subnetz, private instanz, key pair, security group, port 22, permission denied publickey, connection timed out

## Ziel
Ein Bastion Host ist ein kleiner Sprungserver im öffentlichen Subnetz. Über ihn kommst du mit SSH (Fernzugriff auf Linux) auf private Instanzen.

Verlangt die Aufgabe keinen Bastion Host, nimm [Session Manager](../ssm/session-manager-statt-ssh.md). Der braucht kein offenes SSH.

## Voraussetzungen
Eine [VPC mit Subnetzen](eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. EC2 → **Key Pairs** → **Create key pair** → `bastion-key`, **ED25519**, **.pem**.
2. **Security Groups** → **Create security group** → `bastion-sg`, VPC `firma-vpc`. Inbound: **SSH**, Source **My IP**.
3. Zweite Gruppe `privat-sg`, gleiche VPC. Inbound: **SSH**, Source **Custom** → `bastion-sg`.
4. **Launch instance** → `bastion`, Amazon Linux 2023, Key `bastion-key`.
5. Network settings → **Edit** → `firma-public-a`, **Auto-assign public IP: Enable**, `bastion-sg` → **Launch instance**.
6. Zweite Instanz `privat-1`, gleicher Key, `firma-private-a`, **Auto-assign public IP: Disable**, `privat-sg` → **Launch instance**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «nur vom Büro 203.0.113.0/24» | Source bei `bastion-sg` |
| Ubuntu | Benutzer `ubuntu` statt `ec2-user` |

## Prüfen
Auf deinem PC, im Ordner mit dem Key. Beide IPs ersetzen:
```bash
chmod 400 bastion-key.pem
eval "$(ssh-agent)"
ssh-add bastion-key.pem
ssh -J ec2-user@203.0.113.10 ec2-user@10.0.11.10 hostname
```
Zuerst die IP des Bastion, dann die private. Erwartet: der Name der privaten Instanz.

## Typische Fehler
- Timeout zum Bastion → deine IP hat gewechselt, oder die Route zum Internet Gateway fehlt.
- Timeout zur privaten Instanz → `privat-sg` erlaubt SSH nicht von `bastion-sg`.
- `Permission denied (publickey)` → `ssh-add` vergessen, falscher Key oder falscher Benutzer.

## Aufräumen
Beide Instanzen beenden (sie kosten laufend). Dann `privat-sg`, `bastion-sg` und den Key löschen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [Instanz nicht erreichbar](fehlersuche-instanz-nicht-erreichbar.md) · [AWS: Mit SSH verbinden](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
