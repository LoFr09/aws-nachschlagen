[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Interne Namen in der VPC mit Route 53 (A-Record und CNAME)

**Dienst:** Route 53, VPC · **Stichwörter:** route 53, private hosted zone, privat gehostete zone, interner name, a record, cname, zweiter name, ttl, dig, nslookup, enablednshostnames, enablednssupport, vpc dns, nxdomain

## Ziel

`web.intern.example` zeigt innerhalb der VPC auf eine Instanz, `app.intern.example` ist ein zweiter Name dafür. Von aussen gibt es beide nicht.

## So hängt es zusammen

- **A-Record:** Name zeigt auf eine IP-Adresse.
- **CNAME:** Name zeigt auf einen anderen **Namen**. Ändert die IP, passt du nur den A-Record an.
- **TTL:** so viele Sekunden darf die Antwort zwischengespeichert werden.

## Schritte

1. **VPC > Aktionen > VPC-Einstellungen bearbeiten:** DNS-Auflösung **und** DNS-Hostnamen einschalten. Private Zonen brauchen beides.
2. Instanz in der VPC starten, private IP notieren. Rolle mit `AmazonSSMManagedInstanceCore` anhängen, für den Test.
3. **Route 53 > Gehostete Zonen > Erstellen:** Name der Zone, Typ **privat**, Region und VPC wählen.
4. **A-Record:** Name `web`, Wert = private IP, TTL `60`.
5. **CNAME:** Name `app`, Wert = `web.intern.example`.

## Prüfen, ob es geht

Auf der Instanz (Session Manager):

```bash
dig web.intern.example
# erwartet: A mit der privaten IP, TTL höchstens 60
dig app.intern.example
# erwartet: CNAME auf web und dazu die gleiche IP
```

Auf dem eigenen PC: gleiche Abfrage, erwartet `NXDOMAIN` (Name gibt es nicht).

## Typische Fehler

- In der VPC kein Ergebnis → eine der zwei DNS-Einstellungen ist aus oder die Zone hängt an der falschen VPC.
- Name doppelt, z. B. `web.intern.example.intern.example` → im Feld nur `web` eintragen.
- CNAME mit IP-Adresse → geht nicht, ein CNAME braucht einen Namen.
- Alte IP kommt noch → TTL abwarten.

## Aufräumen

Records löschen (NS und SOA bleiben), Zone löschen, Instanz beenden. *Warum:* Eine Zone kostet pro Monat, auch wenn sie leer ist.

## Mehr dazu

- [Hosted Zone und A-Record, mit CLI](../route53/hosted-zone-und-a-record.md)
