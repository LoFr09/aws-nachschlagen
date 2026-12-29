[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Elastic IP anlegen und einer Instanz zuweisen

**Dienst:** EC2 · **Stichwörter:** elastic ip, eip, feste ip, statische ip, allocate-address, associate-address, release-address, öffentliche ip bleibt, kosten

## Ziel
Eine Elastic IP ist eine feste öffentliche Adresse. Sie bleibt gleich, auch wenn du die Instanz (virtueller Server) stoppst und wieder startest.

## Voraussetzungen
Eine Instanz in einem öffentlichen Subnetz (Netzteil mit Weg ins Internet): [Webserver starten](webserver-mit-user-data-und-imdsv2.md).

## Schritte in der Konsole
1. EC2 → Network & Security → **Elastic IPs** → **Allocate Elastic IP address**.
2. Alles lassen, Tag `Name` = `web-eip` → **Allocate**.
3. Adresse markieren → **Actions** → **Associate Elastic IP address**.
4. **Resource type:** Instance → `web-1` wählen → **Associate**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Name statt IP | [A-Eintrag](../route53/dns-eintraege-verstehen-und-eintragen.md) auf die Elastic IP setzen |
| feste IP für einen Load Balancer | [Network Load Balancer](../elb/network-load-balancer-tcp.md) |
| Adresse auf Ersatzserver umhängen | Schritte 3 und 4 mit der neuen Instanz wiederholen |

## Prüfen
1. EC2 → **Instances** → `web-1`: Bei **Public IPv4 address** steht die Elastic IP.
2. `http://` und die Adresse im Browser öffnen: Die Webseite kommt.

## Typische Fehler
- Webseite lädt endlos → Security Group (Firewall) braucht Port 80, die Route Table (Wegweiser) `0.0.0.0/0` zum Internet Gateway.
- Alte Adresse geht nicht mehr → Normal, die Elastic IP ersetzt sie.
- Keine neue Adresse möglich → Erlaubt sind normal 5 pro Region. Unbenutzte freigeben.

## Aufräumen
Eine Elastic IP kostet immer, auch unbenutzt.
1. **Actions** → **Disassociate Elastic IP address**.
2. **Actions** → **Release Elastic IP addresses**.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: Elastic IP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)
