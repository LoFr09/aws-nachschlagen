[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Windows-Instanz starten und mit RDP verbinden

**Dienst:** EC2 · **Stichwörter:** windows server, rdp, remote desktop, port 3389, administrator passwort, get-password-data, key pair rsa, mstsc, remmina, decrypt password

## Ziel
Einen Windows-Server starten und dich mit RDP (Bildschirm aus der Ferne) anmelden.

## Voraussetzungen
- [VPC mit öffentlichem Subnet](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) (Netz mit Weg ins Internet)
- RDP-Programm: `mstsc` (Windows), Windows App (macOS), Remmina (Linux)

## Schritte in der Konsole
1. EC2 → **Instances** → **Launch instances**, Name `win-1`.
2. **Application and OS Images:** Windows → Windows Server 2022 Base.
3. **Instance type:** `t3.medium`.
4. **Create new key pair:** `win-key`, Typ **RSA**, Format `.pem` → **Create key pair**. Die Datei behalten.
5. **Network settings** → **Edit**: `firma-vpc`, `firma-public-a`, Auto-assign public IP **Enable**.
6. **Create security group** (Firewall): Typ **RDP**, Source **My IP**. Nie `0.0.0.0/0`.
7. **Launch instance**. Einige Minuten warten, bis die Status Checks bestanden sind.
8. `win-1` markieren → **Connect** → Tab **RDP client** → **Get password**.
9. **Upload private key file** → `win-key.pem` → **Decrypt password** → kopieren.
10. **Download remote desktop file** → öffnen → Passwort eingeben → Warnung bestätigen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ohne offenen Port | [Port-Forwarding](../ssm/port-forwarding-zur-instanz.md) |
| ganzes Büro | Source **Custom**, z. B. `203.0.113.0/24` |

## Prüfen
Der Windows-Desktop erscheint.

## Typische Fehler
- Timeout → Port 3389 von deiner **aktuellen** IP erlauben. Die Instanz braucht eine öffentliche IP.
- Passwort noch nicht da → Einige Minuten warten.
- Entschlüsseln geht nicht → Falsche `.pem`-Datei.
- Anmeldung abgelehnt → Benutzer `Administrator`, Passwort ohne Leerzeichen.

## Aufräumen
Instanz beenden (sie kostet, solange sie läuft), dann Security Group und Key Pair löschen.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: Mit RDP verbinden](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-rdp.html) · [AWS: RDP-Probleme](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/troubleshoot-connect-windows-instance.html)
