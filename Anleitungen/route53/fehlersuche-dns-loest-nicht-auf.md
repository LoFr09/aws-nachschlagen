[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: DNS-Name löst nicht auf

**Dienst:** Route 53 · **Stichwörter:** route53, fehlersuche, dns, nxdomain, servfail, name or service not known, could not resolve host, falsche ip, alte ip, dig, nslookup, name server, private hosted zone, ttl, cache

## Ziel
Finden, warum ein Name nicht zur richtigen Adresse führt.

## Was siehst du?
Auf dem PC: `nslookup www.example.com`

| Antwort | Heisst | Weiter bei |
|---|---|---|
| `NXDOMAIN` | Name gibt es nicht | 1 |
| leer, kein Fehler | dieser Typ fehlt | 1 |
| `SERVFAIL` | Verweis oder DNSSEC (Signatur) kaputt | 2 |
| falsche IP | alte Antwort oder falsche Zone | 2, dann 3 |

## Der Reihe nach prüfen
**Öffentliche Zone**
1. **Eintrag richtig?** Zone → **Test record** → Name und Typ → **Get response**. Falsch → Eintrag korrigieren. Oft steht er doppelt: `www.example.com.example.com`.
2. **Name Server gleich?** `nslookup -type=NS example.com` mit **Hosted zone details** vergleichen. Verschieden → [ändern](domain-extern-registriert-nameserver-umstellen.md). Bei `SERVFAIL` dort den DS-Record prüfen.
3. **Nur alt?** Stimmt **Test record**, warte die TTL (Merkzeit in Sekunden) ab.

**Private Zone**

4. **Fragst du aus der VPC?** Auf einer Instanz: `getent hosts NAME`. Vom PC geht es nie.
5. **VPC verknüpft?** Zone → **Hosted zone details**. Fehlt sie: [verknüpfen](private-hosted-zone-mehrere-vpcs.md).
6. **DNS an?** VPC → **DNS resolution** und **DNS hostnames** müssen an sein: [Einschalten](../vpc/dns-einstellungen-und-dhcp-options.md).
7. **Eigener DNS-Server im DHCP Option Set?** Er kennt die Zone nicht.

## Prüfen
`nslookup` zeigt die richtige IP. Seite lädt trotzdem nicht: [Instanz nicht erreichbar](../vpc/fehlersuche-instanz-nicht-erreichbar.md).

## Typische Fehler
- Zwei gleiche Zonen → Eintrag steht in der falschen.
- Zone neu angelegt → beim Registrar stehen alte Name Server.
- Private und öffentliche Zone gleich benannt → in der VPC zählt nur die private.

## Aufräumen
Nichts.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS-Doku](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-domain-unavailable.html)
