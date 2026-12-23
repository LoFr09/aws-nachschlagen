[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: DNS-Name löst nicht auf

**Dienst:** Route 53 · **Stichwörter:** route53, fehlersuche, dns, nxdomain, servfail, name or service not known, could not resolve host, falsche ip, alte ip, dig, nslookup, name server, private hosted zone, ttl, cache

## Ziel
Finden, warum ein Name nicht oder falsch auflöst. Zuerst Teil 1. Bei einer privaten Zone danach Teil 2.

## Voraussetzungen
`dig` (Amazon Linux: `sudo dnf install -y bind-utils`) und Leserechte auf Route 53.

## Der Reihe nach prüfen

### Teil 1: Öffentliche Zone
**1. Was kommt zurück?**
```bash
NAME=www.example.com
dig $NAME | grep -E 'status|ANSWER:'
```

| Antwort | Heisst | Weiter bei |
|---|---|---|
| `NXDOMAIN` | Name gibt es nicht | 2 |
| `NOERROR`, `ANSWER: 0` | Name gibt es, dieser Typ nicht | 2 |
| `SERVFAIL` | Delegation oder DNSSEC kaputt | 3 |
| falsche IP | alter Cache oder falsche Zone | 3, dann 4 |

**2. Steht der Eintrag richtig in der Zone?**
```bash
aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[].[Name,Id,Config.PrivateZone]' --output table
ZONE_ID=Z0123456789ABCDEFGHIJ    # ID aus der Tabelle
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query 'ResourceRecordSets[].[Name,Type,TTL,ResourceRecords[0].Value,AliasTarget.DNSName]' --output table
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID --record-name $NAME --record-type A
```
Erwartet: `NOERROR` und die richtige IP. Sonst Eintrag korrigieren. Häufig: `www.example.com.example.com`, weil der ganze Name statt nur `www` eingetippt wurde.

**3. Zeigt die Domain auf diese Zone?**
```bash
dig +short NS example.com
aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers' --output text
```
Erwartet: beide Male dieselben vier Server. Sonst beim Registrar die Server dieser Zone eintragen: [Name Server umstellen](domain-extern-registriert-nameserver-umstellen.md). Bei `SERVFAIL` dort auch den DS-Record (DNSSEC) prüfen.

**4. Ist es nur der Cache?**
```bash
NS=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
dig +short @$NS $NAME     # direkt bei Route 53
dig +noall +answer $NAME  # über deinen DNS-Server
```
Erste Antwort neu, zweite alt → warten, bis die TTL (Zahl in der zweiten Ausgabe) abgelaufen ist.

### Teil 2: Private Zone in der VPC
**5. Fragst du aus der VPC?** Private Namen lösen nur in verknüpften VPCs auf, nie vom eigenen PC.

**6. Ist die VPC verknüpft?**
```bash
aws route53 get-hosted-zone --id $ZONE_ID --query VPCs
```
VPC fehlt → [Private Zone in mehreren VPCs](private-hosted-zone-mehrere-vpcs.md).

**7. Ist DNS in der VPC an?**
```bash
VPC_ID=vpc-0123456789abcdef0    # deine VPC
aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsSupport
aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsHostnames
```
Beide müssen `true` sein → [DNS-Einstellungen](../vpc/dns-einstellungen-und-dhcp-options.md).

**8. Fragt die Instanz den Amazon DNS?** Auf der Instanz:
```bash
dig +short @169.254.169.253 db.firma.internal
dig +short db.firma.internal
```
Nur die erste Antwort stimmt → das DHCP Option Set zeigt auf einen anderen DNS-Server.

## Prüfen, ob es geht
```bash
dig +short $NAME
```
Erwartet: die richtige IP. Öffnet die Seite trotzdem nicht, ist es kein DNS-Problem: [Instanz nicht erreichbar](../vpc/fehlersuche-instanz-nicht-erreichbar.md).

## Typische Fehler
- Zwei Zonen mit gleichem Namen → Einträge stehen in der falschen.
- Zone gelöscht und neu angelegt → neue Name Server, beim Registrar stehen noch die alten.
- Private und öffentliche Zone mit gleichem Namen → in der VPC zählt nur die private. Eintrag dort ergänzen.
- `dig` geht, Browser nicht → Browser oder Betriebssystem hat einen eigenen Cache. Neu starten.

## Aufräumen
Nichts, es wurde nur gelesen.

## Mehr dazu
- AWS: [Neue DNS-Einstellungen wirken nicht](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-new-dns-settings-not-in-effect.html)
- AWS: [Domain nicht erreichbar](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-domain-unavailable.html)
- [Query Logging einschalten](query-logging-einschalten.md)
