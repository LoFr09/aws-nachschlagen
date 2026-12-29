[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Interne Namen in der VPC mit Route 53 (A-Record und CNAME)

**Dienst:** Route 53, VPC · **Stichwörter:** route 53, private hosted zone, privat gehostete zone, interner name, a record, cname, zweiter name, ttl, dig, nslookup, enablednshostnames, enablednssupport, vpc dns, nxdomain

## Ziel
Server in deiner VPC (eigenes Netz) finden sich über Namen statt IPs. `web.intern.example` zeigt auf eine Instanz, `app.intern.example` ist ein zweiter Name dafür. Von aussen gibt es beide nicht.

- **A-Record:** Name → IP-Adresse.
- **CNAME:** Name → anderer Name.

## Schritte
1. **VPC > Aktionen > VPC-Einstellungen bearbeiten:** DNS-Auflösung **und** DNS-Hostnamen einschalten.
2. Instanz in dieser VPC starten, private IP notieren. Rolle mit `AmazonSSMManagedInstanceCore` anhängen, damit du dich zum Testen verbinden kannst.
3. **Route 53 > Gehostete Zonen > Erstellen:** Name `intern.example`, Typ **privat**, Region und VPC wählen.
4. **A-Record:** Name `web`, Wert = private IP, TTL `60` (Merkzeit in Sekunden).
5. **CNAME:** Name `app`, Wert = `web.intern.example`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Name für eine Datenbank (RDS) | CNAME auf ihren Endpunkt |
| Name für einen Load Balancer | A-Record mit **Alias** |
| zweite VPC soll die Namen auch kennen | [Private Zone in mehreren VPCs](../route53/private-hosted-zone-mehrere-vpcs.md) |
| Name für alle im Internet | [öffentliche Zone](../route53/hosted-zone-und-a-record.md) |

## Prüfen
Auf der Instanz mit Session Manager:
```bash
getent hosts web.intern.example
getent hosts app.intern.example
```
Erwartet: beide Male die private IP. Auf deinem PC zeigt `nslookup web.intern.example` dagegen `NXDOMAIN` (Name gibt es nicht). Das ist richtig so.

## Typische Fehler
- Keine Antwort in der VPC → eine DNS-Einstellung ist aus, oder die Zone hängt an der falschen VPC.
- Name steht doppelt → im Feld nur `web` eintragen.
- CNAME mit IP → geht nicht, er braucht einen Namen.
- Alte IP kommt noch → TTL abwarten.

## Aufräumen
Eigene Einträge löschen (NS und SOA bleiben), dann Zone, dann Instanz. Eine Zone kostet pro Monat, auch leer.

## Mehr dazu
[Route 53 einfach erklärt](../route53/einfach-erklaert.md) · [DNS löst nicht auf](../route53/fehlersuche-dns-loest-nicht-auf.md)
