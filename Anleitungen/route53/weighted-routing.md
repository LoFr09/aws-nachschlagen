[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Weighted Routing: Verkehr nach Prozent aufteilen

**Dienst:** Route 53 · **Stichwörter:** route53, weighted, weighted routing, gewichtet, gewicht, weight, setidentifier, prozent, canary, blue green, neue version testen, lastverteilung dns, invalidchangebatch, change-resource-record-sets

## Ziel
`www.example.com` geht zu 90 % auf Server A (`203.0.113.10`) und zu 10 % auf Server B (`203.0.113.20`).

## Voraussetzungen
- Hosted Zone: [Hosted Zone und A-Record](hosted-zone-und-a-record.md).
- Es gibt noch keinen einfachen A-Record `www`. Sonst zuerst löschen.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com` → **Create record**.
2. Record name `www`, Type **A**, Value `203.0.113.10`, TTL `60`.
3. Routing policy **Weighted**, Weight `90`, Record ID `server-a`.
4. **Add another record**.
5. Record name `www`, Type **A**, Value `203.0.113.20`, TTL `60`, **Weighted**, Weight `10`, Record ID `server-b`.
6. **Create records**.

Ziel ist ein Load Balancer: statt Value den Schalter **Alias** einschalten und den ALB wählen.

## Schritte mit der CLI
```bash
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}

cat > weighted.json <<'EOF'
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com", "Type": "A", "TTL": 60,
        "SetIdentifier": "server-a", "Weight": 90,
        "ResourceRecords": [ { "Value": "203.0.113.10" } ]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com", "Type": "A", "TTL": 60,
        "SetIdentifier": "server-b", "Weight": 10,
        "ResourceRecords": [ { "Value": "203.0.113.20" } ]
      }
    }
  ]
}
EOF
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://weighted.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```
Verteilung ändern: Zahlen bei `Weight` anpassen und den Befehl wiederholen. `0` heisst: kein Verkehr, solange ein anderer Record gesund ist.

## Prüfen, ob es geht
Direkt den Name Server fragen, ohne Cache dazwischen:
```bash
NS=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
for i in $(seq 100); do dig +short @$NS www.example.com A; done | sort | uniq -c
```
Erwartet: etwa 90-mal `203.0.113.10` und etwa 10-mal `203.0.113.20`.

## Typische Fehler
- `InvalidChangeBatch` → es gibt schon einen einfachen Record mit gleichem Namen und Typ. Zuerst löschen.
- Zweiter Record überschreibt den ersten → `SetIdentifier` muss verschieden sein.
- Browser zeigt immer denselben Server → der DNS-Cache hält die Antwort bis zum Ablauf der TTL. Mit `dig @$NS` testen.
- Kaputter Server bekommt weiter Verkehr → pro Record einen Health Check angeben: [Health Check](health-check-und-failover-routing.md).

## Aufräumen
```bash
sed 's/"UPSERT"/"DELETE"/' weighted.json > weighted-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://weighted-delete.json
```

## Mehr dazu
- AWS: [Weighted Routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-weighted.html)
- [Alias auf ALB oder CloudFront](alias-auf-alb-oder-cloudfront.md)
- [Policy: DNS-Einträge ändern](../../Policy/route53/route53-eintraege-aendern.md)
