[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Subdomain an eine eigene Hosted Zone delegieren

**Dienst:** Route 53 · **Stichwörter:** route53, subdomain, delegieren, delegation, ns record, name server, eigene zone, anderes konto, dev.example.com, nxdomain, hosted zone, parent zone

## Ziel
`dev.example.com` bekommt eine eigene Hosted Zone, z. B. in einem anderen Konto. Die Hauptzone `example.com` verweist mit einem NS-Record darauf.

## Voraussetzungen
Die Zone `example.com` besteht und ist beim Registrar eingetragen: [Hosted Zone und A-Record](hosted-zone-und-a-record.md).

## Schritte in der Konsole
1. Im Konto für die Subdomain: Route 53 → **Create hosted zone** → `dev.example.com`, **Public hosted zone** → **Create hosted zone**.
2. In der neuen Zone den **NS**-Record öffnen und die vier Name Server kopieren.
3. Im Konto der Hauptzone: Zone `example.com` → **Create record**.
4. Record name `dev`, Type **NS**, Value: die vier Name Server, einer pro Zeile, TTL `300`.
5. Routing policy **Simple** → **Create records**.
6. Einträge wie `app.dev.example.com` ab jetzt nur in der Zone `dev.example.com` anlegen.

## Schritte mit der CLI
Zwei Konten: bei Schritt 1 und 3 `--profile konto-dev`, bei Schritt 2 `--profile konto-main` anhängen.
```bash
# 1. Zone für die Subdomain
DEV_ZONE=$(aws route53 create-hosted-zone --name dev.example.com \
  --caller-reference "dev-$(date +%s)" --query HostedZone.Id --output text)
DEV_ZONE=${DEV_ZONE##*/}
NS_JSON=$(aws route53 get-hosted-zone --id $DEV_ZONE \
  --query 'DelegationSet.NameServers[].{Value:@}' --output json)
echo "$NS_JSON"

# 2. NS-Record in der Hauptzone
MAIN_ZONE=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
MAIN_ZONE=${MAIN_ZONE##*/}
cat > delegation.json <<EOF
{ "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
  "Name": "dev.example.com", "Type": "NS", "TTL": 300,
  "ResourceRecords": $NS_JSON } } ] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $MAIN_ZONE \
  --change-batch file://delegation.json

# 3. Testeintrag in der neuen Zone
cat > app.json <<'EOF'
{ "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
  "Name": "app.dev.example.com", "Type": "A", "TTL": 300,
  "ResourceRecords": [ { "Value": "203.0.113.10" } ] } } ] }
EOF
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $DEV_ZONE \
  --change-batch file://app.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```

## Prüfen, ob es geht
```bash
# Hauptzone verweist auf die neue Zone
MAIN_NS=$(aws route53 get-hosted-zone --id $MAIN_ZONE --query 'DelegationSet.NameServers[0]' --output text)
dig +noall +authority @$MAIN_NS dev.example.com NS

# Neue Zone antwortet
DEV_NS=$(aws route53 get-hosted-zone --id $DEV_ZONE --query 'DelegationSet.NameServers[0]' --output text)
dig +short @$DEV_NS app.dev.example.com

# Ganzer Weg übers Internet (nur wenn example.com wirklich dir gehört)
dig +short app.dev.example.com
```
Erwartet: zuerst die vier Name Server der neuen Zone, danach `203.0.113.10`.

## Typische Fehler
- `NXDOMAIN` übers Internet, direkt geht es → NS-Record fehlt oder steht mit falschen Servern in der Hauptzone.
- Name Server passen nicht → die neue Zone wurde gelöscht und neu angelegt. Dann hat sie andere Server, NS-Record anpassen.
- Mal so, mal anders → gleiche Einträge stehen in beiden Zonen. In der Hauptzone alles unter `dev.example.com` löschen, ausser dem NS-Record.

## Aufräumen
Zuerst die Delegation, dann die Zone:
```bash
sed 's/"UPSERT"/"DELETE"/' delegation.json > delegation-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $MAIN_ZONE \
  --change-batch file://delegation-delete.json
sed 's/"UPSERT"/"DELETE"/' app.json > app-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $DEV_ZONE \
  --change-batch file://app-delete.json
aws route53 delete-hosted-zone --id $DEV_ZONE
```

## Mehr dazu
- AWS: [Verkehr für Subdomains](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-routing-traffic-for-subdomains.html)
- [Domain extern registriert](domain-extern-registriert-nameserver-umstellen.md)
- [Policy: DNS-Einträge ändern](../../Policy/route53/route53-eintraege-aendern.md)
