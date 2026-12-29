[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Network ACL für ein Subnetz anlegen

**Dienst:** VPC · **Stichwörter:** network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren

## Ziel
Eine Network ACL ist die Firewall für ein ganzes Subnetz. Sie kann auch sperren (**Deny**), eine Security Group nicht. Sie braucht Regeln für hin **und** zurück.

## Schritte in der Konsole
1. VPC → **Network ACLs** → **Create network ACL** → `firma-public-nacl`, VPC wählen → erstellen.
2. **Inbound rules** → **Edit inbound rules** → Tabelle eintragen → **Save changes**.
3. **Outbound rules** → **Edit outbound rules** → Nummern 100, 110 und 120 eintragen → **Save changes**.
4. **Subnet associations** → **Edit subnet associations** → öffentliche Subnetze ankreuzen → speichern.

| Nr. | Typ | Port | Quelle / Ziel | |
|---|---|---|---|---|
| 90 | All traffic | alle | `203.0.113.0/24` | Deny |
| 100 | HTTP | 80 | `0.0.0.0/0` | Allow |
| 110 | HTTPS | 443 | `0.0.0.0/0` | Allow |
| 120 | Custom TCP | 1024-65535 | `0.0.0.0/0` | Allow |

Die kleinste passende Nummer gewinnt. Nr. 120 lässt die Antworten durch.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| niemand sperren | Nr. 90 weglassen |
| eine IP sperren | Nr. 90 mit `203.0.113.5/32` |
| SSH erlauben | eingehend Port 22 dazu |

## Prüfen
`http://ÖFFENTLICHE-IP` eines Webservers im Subnetz lädt.

## Typische Fehler
- Nichts geht mehr → Regeln fehlen, oft ausgehend 1024-65535. Eine neue ACL sperrt alles.
- `dnf install` hängt → eingehend 1024-65535 fehlt.
- Sperre wirkt nicht → kleinere Nummer als die Allow-Regel geben.

## Aufräumen
Subnetze der Standard-ACL zuordnen, dann die eigene löschen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [Security Groups](security-groups-mit-sg-referenz.md) · [AWS-Doku](https://docs.aws.amazon.com/vpc/latest/userguide/create-network-acl.html)
