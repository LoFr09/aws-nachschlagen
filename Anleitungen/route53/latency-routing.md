[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Latency Routing: Benutzer zur schnellsten Region

**Dienst:** Route 53 · **Stichwörter:** route53, latency, latency routing, latenz, region, schnellste region, multi region, setidentifier, zwei regionen, alb, alias, evaluatetargethealth, invalidchangebatch

## Ziel
Die Anwendung läuft in `eu-central-1` und `us-east-1`. Jeder Benutzer landet in der Region mit der kleinsten Latenz.

## Voraussetzungen
- Hosted Zone: [Hosted Zone und A-Record](hosted-zone-und-a-record.md).
- In jeder Region ein Load Balancer `webshop-alb`: [ALB anlegen](../elb/alb-mit-target-group-anlegen.md).
- Kein einfacher A-Record `www` vorhanden.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com` → **Create record**.
2. Record name `www`, Type **A**, **Alias** einschalten.
3. **Alias to Application and Classic Load Balancer** → `eu-central-1` → ALB wählen.
4. Routing policy **Latency**, Region `eu-central-1`, **Evaluate target health** an, Record ID `frankfurt`.
5. **Add another record** → dasselbe mit Region `us-east-1`, Record ID `virginia`.
6. **Create records**.

## Schritte mit der CLI
```bash
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}

# DNS-Name und Zonen-ID der beiden Load Balancer
read EU_DNS EU_ZONE < <(aws elbv2 describe-load-balancers --names webshop-alb --region eu-central-1 \
  --query 'LoadBalancers[0].[DNSName,CanonicalHostedZoneId]' --output text)
read US_DNS US_ZONE < <(aws elbv2 describe-load-balancers --names webshop-alb --region us-east-1 \
  --query 'LoadBalancers[0].[DNSName,CanonicalHostedZoneId]' --output text)

cat > latency.json <<EOF
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com", "Type": "A",
        "SetIdentifier": "frankfurt", "Region": "eu-central-1",
        "AliasTarget": { "HostedZoneId": "$EU_ZONE", "DNSName": "$EU_DNS", "EvaluateTargetHealth": true }
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com", "Type": "A",
        "SetIdentifier": "virginia", "Region": "us-east-1",
        "AliasTarget": { "HostedZoneId": "$US_ZONE", "DNSName": "$US_DNS", "EvaluateTargetHealth": true }
      }
    }
  ]
}
EOF
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://latency.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```
Ohne Load Balancer: statt `AliasTarget` die Zeilen `"TTL": 60` und `"ResourceRecords": [ { "Value": "203.0.113.10" } ]`.

## Prüfen, ob es geht
```bash
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query 'ResourceRecordSets[?Region].[Name,Region,SetIdentifier]' --output table

# Antwort von deinem Standort aus
NS=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
dig +short @$NS www.example.com
dig +short $EU_DNS
```
Erwartet: zwei Zeilen in der Tabelle. Von der Schweiz aus sind die IPs der beiden `dig` normalerweise gleich (Frankfurt).

Zweite Region testen: `dig` in der CloudShell in `us-east-1` ausführen.

## Typische Fehler
- `InvalidChangeBatch` → schon ein einfacher Record mit gleichem Namen vorhanden, oder zweimal dieselbe Region. Pro Region ist nur ein Record erlaubt.
- Benutzer landen in der falschen Region → bei `Region` steht nicht die Region des Load Balancers.
- Region ausgefallen, Verkehr geht weiter dorthin → `EvaluateTargetHealth` steht auf `false` oder der Health Check fehlt.
- Benutzer landet nicht in der geografisch nächsten Region → normal, es zählt die Latenz. Feste Zuordnung: [Geolocation Routing](geolocation-routing.md).

## Aufräumen
```bash
sed 's/"UPSERT"/"DELETE"/' latency.json > latency-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://latency-delete.json
```
Danach die Load Balancer in beiden Regionen löschen. Sie kosten laufend.

## Mehr dazu
- AWS: [Latency Routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html)
- [Failover Routing](health-check-und-failover-routing.md)
- [Policy: DNS-Einträge ändern](../../Policy/route53/route53-eintraege-aendern.md)
