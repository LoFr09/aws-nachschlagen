[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Domain bei einem anderen Registrar: Name Server auf Route 53 umstellen

**Dienst:** Route 53 · **Stichwörter:** route53, registrar, domain extern, name server, nameserver umstellen, ns, zonendatei importieren, zone file, bind, dnssec, ds record, servfail, dns umzug, whois

## Ziel
Die Domain bleibt beim bisherigen Registrar. Das DNS führt neu Route 53.

## Voraussetzungen
- Zugang zur Verwaltung beim Registrar.
- Liste oder Zonendatei aller heutigen DNS-Einträge.
- Domain schon in Betrieb: zuerst [TTL senken](ttl-vor-umzug-senken.md).

## Schritte in der Konsole
1. Beim Registrar prüfen, ob **DNSSEC** an ist. Wenn ja: DS-Record entfernen und warten, bis seine TTL abgelaufen ist.
2. Route 53 → **Create hosted zone** → `example.com`, **Public hosted zone** → **Create hosted zone**.
3. Zone öffnen → **Import zone file** → Inhalt der Zonendatei einfügen → **Import**. Ohne Zonendatei: Einträge einzeln mit **Create record** anlegen.
4. Alle Einträge mit der alten Liste vergleichen, besonders MX und TXT (Mail).
5. **Hosted zone details** öffnen → die vier **Name servers** kopieren.
6. Beim Registrar die alten Name Server notieren (für den Rückweg).
7. Beim Registrar die alten Name Server durch die vier von Route 53 ersetzen.
8. Alte Zone beim bisherigen Anbieter noch mindestens zwei Tage stehen lassen.

## Schritte mit der CLI
```bash
# 1. Zone anlegen
ZONE_ID=$(aws route53 create-hosted-zone --name example.com \
  --caller-reference "umzug-$(date +%s)" --query HostedZone.Id --output text)
ZONE_ID=${ZONE_ID##*/}

# 2. Einträge anlegen (Beispiel: Webseite und Mail)
cat > records.json <<'EOF'
{
  "Changes": [
    { "Action": "UPSERT", "ResourceRecordSet": {
      "Name": "www.example.com", "Type": "A", "TTL": 300,
      "ResourceRecords": [ { "Value": "203.0.113.10" } ] } },
    { "Action": "UPSERT", "ResourceRecordSet": {
      "Name": "example.com", "Type": "MX", "TTL": 300,
      "ResourceRecords": [ { "Value": "10 mail.example.com" } ] } },
    { "Action": "UPSERT", "ResourceRecordSet": {
      "Name": "mail.example.com", "Type": "A", "TTL": 300,
      "ResourceRecords": [ { "Value": "203.0.113.20" } ] } }
  ]
}
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://records.json

# 3. Diese vier Server beim Registrar eintragen
aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers' --output text
```
Der Eintrag beim Registrar geschieht auf dessen Webseite.

## Prüfen, ob es geht
**Vor** der Umstellung alte und neue Antwort vergleichen:
```bash
NS=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
for N in "www.example.com A" "example.com MX" "mail.example.com A"; do
  echo "$N"
  echo "  heute: $(dig +short $N)"
  echo "  neu:   $(dig +short @$NS $N)"
done
```
Erwartet: beide Zeilen sind gleich.

**Nach** der Umstellung:
```bash
dig +short NS example.com
```
Erwartet: die vier Server von Route 53 (`ns-….awsdns-….`). Das kann bis zu zwei Tage dauern.

## Typische Fehler
- Domain ist nach der Umstellung weg (`SERVFAIL`) → DS-Record von DNSSEC steht noch beim Registrar. Entfernen.
- Webseite geht, Mails kommen nicht mehr → MX- oder TXT-Einträge vergessen.
- Eintrag heisst `mail.example.com.example.com` → in der Zonendatei fehlt der Punkt am Ende des Namens.
- Name Server stimmen nicht → es gibt zwei Zonen mit gleichem Namen. Server der richtigen Zone nehmen.
- Import schlägt fehl → ein Eintrag besteht schon in der Zone. Dann wird nichts importiert.

## Aufräumen
Nur beim Zurückbauen. Reihenfolge einhalten, sonst ist die Domain offline:
1. Beim Registrar die alten Name Server wieder eintragen.
2. Zwei Tage warten.
3. Einträge und Zone löschen:
```bash
sed 's/"UPSERT"/"DELETE"/' records.json > records-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://records-delete.json
aws route53 delete-hosted-zone --id $ZONE_ID
```

## Mehr dazu
- AWS: [DNS einer Domain in Betrieb umziehen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html)
- AWS: [Zonendatei importieren](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-creating-import.html)
- [DNS löst nicht auf](fehlersuche-dns-loest-nicht-auf.md)
