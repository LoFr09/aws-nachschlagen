[Startseite](../../../README.md) · [VPC](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC planen, wenn nur die Anzahl Hosts gegeben ist

**Dienst:** VPC · **Stichwörter:** cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https

## Aufgabe
Baue drei Subnetze (Teilnetze) in drei Zonen für mindestens 40, 100 und 200 Hosts. Die Bereiche wählst du selbst und verschwendest wenig. Alle haben Internet über die Haupt-Route-Table. Eine Network ACL (Firewall des Subnetzes) lässt nur HTTP, HTTPS und Antworten herein.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

**1. Grösse ablesen.** AWS behält in jedem Subnetz 5 Adressen. Nimm die kleinste Zeile, die reicht.

| Maske | Adressen | nutzbar |
|---|---|---|
| /28 | 16 | 11 |
| /27 | 32 | 27 |
| /26 | 64 | 59 |
| /25 | 128 | 123 |
| /24 | 256 | 251 |
| /23 | 512 | 507 |
| /22 | 1024 | 1019 |

**2. Verteilen, das grösste zuerst.**

| Hosts | Subnetz | letzte Adresse |
|---|---|---|
| 200 | `10.0.0.0/24` | 10.0.0.255 |
| 100 | `10.0.1.0/25` | 10.0.1.127 |
| 40 | `10.0.1.128/26` | 10.0.1.191 |

VPC: `10.0.0.0/23`, denn 256 + 128 + 64 = 448 passt in 512.

**3. Bauen.**

1. VPC mit `10.0.0.0/23`, drei Subnetze in drei Zonen.
2. Internet Gateway (Tor zum Internet) erstellen und an die VPC anfügen.
3. Haupt-Route-Table: `0.0.0.0/0` zum Gateway. Subnetze ohne eigene Zuordnung nutzen sie automatisch.
4. [Network ACL anlegen](../network-acl-anlegen.md), ohne die Deny-Regel, und allen drei Subnetzen zuordnen.

</details>

## Prüfen
**Subnets**: Freie Adressen sind 251, 123 und 59. Eine Testinstanz mit Webserver antwortet auf Port 80, auf Port 22 nicht.

## Typische Fehler
- `CIDR conflicts with another subnet` → Bereiche überschneiden sich.
- `CIDR is invalid` → falsche Startadresse. Ein /26 beginnt bei .0, .64, .128 oder .192.
- `dnf` hängt → in der ACL fehlt ausgehend 80 und 443 oder eingehend 1024-65535.

## Aufräumen
Instanzen beenden, dann VPC löschen. Der Rest geht mit.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/cloud-networking/>
