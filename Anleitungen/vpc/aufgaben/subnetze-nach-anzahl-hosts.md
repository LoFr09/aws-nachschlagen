[Startseite](../../../README.md) · [VPC](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# VPC planen, wenn nur die Anzahl Hosts gegeben ist

**Dienst:** VPC · **Stichwörter:** cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https

## Aufgabe

Drei Subnetze in drei Zonen sollen mindestens 40, 100 und 200 nutzbare Hosts haben. Die CIDRs musst du selbst wählen und wenig verschwenden. Alle haben Internet über die Haupt-Route-Table. Eine Network ACL lässt nur HTTP, HTTPS und Antworten herein.

## Lösung

**1. Grösse ablesen.** AWS reserviert in jedem Subnetz **5** Adressen, nicht 2 wie sonst üblich.

| Maske | Adressen | nutzbar in AWS |
|---|---|---|
| /28 | 16 | 11 |
| /27 | 32 | 27 |
| /26 | 64 | 59 |
| /25 | 128 | 123 |
| /24 | 256 | 251 |
| /23 | 512 | 507 |
| /22 | 1024 | 1019 |

Regel: die **kleinste** Zeile nehmen, deren nutzbare Zahl gross genug ist.

**2. Verteilen, das grösste zuerst.** So gibt es keine Überschneidungen:

| Bedarf | Subnetz | Bereich |
|---|---|---|
| 200 | `10.0.0.0/24` | 10.0.0.0 bis 10.0.0.255 |
| 100 | `10.0.1.0/25` | 10.0.1.0 bis 10.0.1.127 |
| 40 | `10.0.1.128/26` | 10.0.1.128 bis 10.0.1.191 |

VPC: `10.0.0.0/23` reicht, denn 256 + 128 + 64 = 448 Adressen passen in 512.

**3. Bauen**

1. VPC mit `10.0.0.0/23`, dann die drei Subnetze in drei verschiedenen Zonen.
2. Internet Gateway erstellen und anfügen.
3. In der **Haupt-Route-Table** Route `0.0.0.0/0` zum Gateway. Subnetze ohne eigene Zuordnung benutzen sie automatisch. Verlangt die Aufgabe eine Zuordnung, trage sie ausdrücklich ein.
4. **Network ACL** anlegen, Regeln wie in [Network ACL anlegen](../network-acl-anlegen.md), und allen drei Subnetzen zuordnen.
   *Warum 1024-65535:* Eine Network ACL merkt sich nichts. Antworten auf eigene Anfragen brauchen eine eigene Regel.

## Prüfen

```bash
aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-0123456789abcdef0 \
  --query 'Subnets[].[AvailabilityZone,CidrBlock,AvailableIpAddressCount]' --output table
# erwartet: 251, 123 und 59 freie Adressen
```

Eine Testinstanz antwortet auf Port 80, auf Port 22 nicht.

## Wenn es nicht geht

- `CIDR conflicts with another subnet` → Bereiche überschneiden sich, Tabelle oben prüfen.
- `CIDR is invalid` → Startadresse passt nicht zur Maske. Ein /26 beginnt nur bei .0, .64, .128 oder .192.
- `dnf` hängt → ausgehend 80 und 443 oder eingehend 1024-65535 fehlt in der ACL.

## Aufräumen

Instanzen, Subnetze, eigene ACL, Internet Gateway, VPC.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/cloud-networking/>
