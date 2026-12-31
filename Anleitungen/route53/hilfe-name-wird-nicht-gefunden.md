[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Name wird nicht gefunden

## Ziel
Ein Name führt nicht zur richtigen Adresse. Du findest heraus, warum.

## Zuerst: nachfragen
Auf dem PC eingeben: `nslookup www.example.com`. Dann unten suchen, was du siehst.

## Fall 1: Den Namen gibt es nicht
```
NXDOMAIN
```
**Das heisst:** Niemand kennt diesen Namen. Oder es kommt eine leere Antwort: Dann fehlt nur dieser Typ, zum Beispiel A.

**Das machst du:** Zone öffnen und den Eintrag suchen. Oft steht der Name doppelt: `www.example.com.example.com`. Dann nur `www` eintragen.

## Fall 2: Eintrag stimmt, geht trotzdem nicht
```
NXDOMAIN oder SERVFAIL
```
**Das heisst:** Die Domain fragt bei den falschen Servern nach.

**Das machst du:** `nslookup -type=NS example.com` eingeben. Die vier Namen müssen gleich sein wie in der Zone unter **Hosted zone details**. Sonst [Name Server ändern](gekaufte-domain-zu-aws-bringen-name-server.md). Bei `SERVFAIL` dort auch den DS-Record prüfen.

## Fall 3: Es kommt die alte Adresse
```
Address: <alte IP>
```
**Das heisst:** Dein PC hat sich die alte Antwort gemerkt.

**Das machst du:** In der Zone **Test record** anklicken. Stimmt die Antwort dort, nur warten, bis die TTL (Merkzeit in Sekunden) vorbei ist.

## Fall 4: Interner Name geht nicht
```
private Zone
```
**Das heisst:** Private Namen gehen nur im eigenen Netz (VPC), nie von deinem PC.

**Das machst du:** Auf einem Server im Netz testen: `getent hosts NAME`. Geht es dort auch nicht, die Zone mit dem Netz [verknüpfen](interne-namen-in-mehreren-netzen-private-hosted-zone.md) und in der VPC [DNS einschalten](../vpc/namen-im-netz-einschalten-dns.md).

## Prüfen
`nslookup` zeigt die richtige Adresse. Lädt die Seite trotzdem nicht: [Server ist nicht erreichbar](../vpc/hilfe-server-ist-nicht-erreichbar.md).

## Typische Fehler
- Es gibt zwei gleiche Zonen → Der Eintrag steht in der falschen.
- Private und öffentliche Zone heissen gleich → Im Netz zählt nur die private.
- Eigener DNS-Server im DHCP Option Set → Er kennt die private Zone nicht.

## Aufräumen
Nichts nötig.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS-Doku](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-domain-unavailable.html)

---

**Dienst:** Route 53 · **Stichwörter:** route53, fehlersuche, dns, nxdomain, servfail, name or service not known, could not resolve host, falsche ip, alte ip, dig, nslookup, name server, private hosted zone, ttl, cache, DNS-Name
