[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Geolocation Routing: Antwort nach Land oder Kontinent

**Dienst:** Route 53 · **Stichwörter:** route53, geolocation, geo routing, land, kontinent, countrycode, continentcode, default record, schweiz, ch, eu, sprache, test-dns-answer, edns0, noerror ohne antwort

## Ziel
- Benutzer aus der Schweiz → `203.0.113.10`
- Übriges Europa → `203.0.113.20`
- Alle anderen → `203.0.113.30` (Default)

## Voraussetzungen
- Hosted Zone: [Hosted Zone und A-Record](hosted-zone-und-a-record.md).
- Kein einfacher A-Record `www` vorhanden.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com` → **Create record**.
2. Record name `www`, Type **A**, Value `203.0.113.10`, TTL `60`.
3. Routing policy **Geolocation**, Location **Switzerland**, Record ID `schweiz`.
4. **Add another record** → Value `203.0.113.20`, Location **Europe**, Record ID `europa`.
5. **Add another record** → Value `203.0.113.30`, Location **Default**, Record ID `default`.
6. **Create records**.

## Schritte mit der CLI
```bash
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}

cat > geo.json <<'EOF'
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com", "Type": "A", "TTL": 60,
        "SetIdentifier": "schweiz", "GeoLocation": { "CountryCode": "CH" },
        "ResourceRecords": [ { "Value": "203.0.113.10" } ]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com", "Type": "A", "TTL": 60,
        "SetIdentifier": "europa", "GeoLocation": { "ContinentCode": "EU" },
        "ResourceRecords": [ { "Value": "203.0.113.20" } ]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com", "Type": "A", "TTL": 60,
        "SetIdentifier": "default", "GeoLocation": { "CountryCode": "*" },
        "ResourceRecords": [ { "Value": "203.0.113.30" } ]
      }
    }
  ]
}
EOF
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://geo.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```
Das kleinere Gebiet gewinnt: Schweiz vor Europa. `"CountryCode": "*"` ist der Default.

Kontinente: `AF`, `AN`, `AS`, `EU`, `OC`, `NA`, `SA`.

## Prüfen, ob es geht
```bash
# Anfrage simulieren. Eine öffentliche IP aus dem gewünschten Land einsetzen.
TEST_IP=$(curl -s https://checkip.amazonaws.com)    # deine eigene
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID \
  --record-name www.example.com --record-type A \
  --edns0-client-subnet-ip $TEST_IP --query RecordData
```
Erwartet: vom eigenen PC in der Schweiz `203.0.113.10`. In der CloudShell zählt deren IP, dort kommt je nach Region ein anderer Record.

## Typische Fehler
- Manche Benutzer bekommen keine Antwort → Default-Record fehlt.
- `InvalidChangeBatch` → einfacher Record `www` existiert noch, oder zweimal dasselbe Land.
- Falsches Land erkannt → der Benutzer hängt an einem DNS-Server oder VPN in einem anderen Land.
- Inhalte sollen gesperrt werden → DNS sperrt nicht sicher. Besser [Länder sperren mit CloudFront](../cloudfront/laender-sperren.md).

## Aufräumen
```bash
sed 's/"UPSERT"/"DELETE"/' geo.json > geo-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://geo-delete.json
```

## Mehr dazu
- AWS: [Geolocation Routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html)
- AWS: [Werte und Ländercodes](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-geo.html)
- [Latency Routing](latency-routing.md)
