[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Domain bei einem anderen Registrar: Name Server auf Route 53 umstellen

**Dienst:** Route 53 · **Stichwörter:** route53, registrar, domain extern, name server, nameserver umstellen, ns, zonendatei importieren, zone file, bind, dnssec, ds record, servfail, dns umzug, whois

## Ziel
Die Domain bleibt beim Registrar (Firma, die sie verkauft hat). Die Einträge verwaltet neu Route 53.

## Voraussetzungen
- Zugang beim Registrar.
- Liste aller heutigen DNS-Einträge oder die Zonendatei (Export davon).
- Domain in Betrieb: zuerst [TTL senken](ttl-vor-umzug-senken.md).

## Schritte in der Konsole
1. Beim Registrar: Ist **DNSSEC** (Schutz-Signatur) an? Dann DS-Record entfernen und dessen TTL abwarten.
2. Route 53 → **Create hosted zone** → `example.com`, **Public hosted zone** → **Create hosted zone**.
3. Zone → **Import zone file** → Zonendatei einfügen → **Import**. Ohne Datei: jeden Eintrag mit **Create record** anlegen.
4. Mit der alten Liste vergleichen, besonders MX und TXT (Mail).
5. **Hosted zone details** → die vier **Name servers** kopieren.
6. Beim Registrar die alten Name Server notieren, dann durch die vier neuen ersetzen.
7. Alte Zone noch mindestens zwei Tage stehen lassen.

## Prüfen
**Vorher**: **Test record** zeigt für jeden Eintrag den alten Wert.

**Nachher**, auf einem PC:
```bash
nslookup -type=NS example.com
```
Erwartet: vier Server mit `awsdns` im Namen. Das dauert bis zu zwei Tage.

## Typische Fehler
- Domain ist weg, `SERVFAIL` → DS-Record steht noch beim Registrar.
- Mails kommen nicht → MX oder TXT vergessen.
- `mail.example.com.example.com` → in der Zonendatei fehlt der Punkt am Ende des Namens.
- Import schlägt fehl → ein Eintrag besteht schon.

## Aufräumen
Zuerst beim Registrar die alten Name Server eintragen und zwei Tage warten. Dann Einträge und Zone löschen. Sonst ist die Domain offline. Die Zone kostet pro Monat.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [DNS löst nicht auf](fehlersuche-dns-loest-nicht-auf.md) · [AWS: DNS umziehen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html)
