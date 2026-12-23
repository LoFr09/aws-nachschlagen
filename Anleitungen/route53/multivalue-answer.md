[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Multivalue Answer: mehrere IPs, nur gesunde

**Dienst:** Route 53 · **Stichwörter:** route53, multivalue, multivalue answer, mehrere ips, health check, dns round robin, lastverteilung ohne load balancer, multivalueanswer, setidentifier, acht records

## Ziel
`www.example.com` liefert die IPs von drei Webservern. Fällt einer aus, verschwindet seine IP aus der Antwort.

Kein Ersatz für einen Load Balancer. Ist einer erlaubt, nimm den [ALB](../elb/alb-mit-target-group-anlegen.md).

## Voraussetzungen
- Hosted Zone: [Hosted Zone und A-Record](hosted-zone-und-a-record.md).
- Drei Webserver mit öffentlicher IP, Port 80 aus dem Internet offen.
- Die IPs unten sind Beispiele. Setze deine echten ein, sonst schlagen die Health Checks fehl.
- Kein einfacher A-Record `www` vorhanden.

## Schritte in der Konsole
1. Route 53 → **Health checks** → **Create health check** → Name `web-1`, **Endpoint**, IP des ersten Servers, HTTP, Port 80, Path `/`.
2. Dasselbe für `web-2` und `web-3`.
3. **Hosted zones** → `example.com` → **Create record**.
4. Record name `www`, Type **A**, Value: **eine** IP, TTL `60`.
5. Routing policy **Multivalue answer**, Health check `web-1`, Record ID `web-1`.
6. **Add another record** → dasselbe für `web-2` und `web-3`.
7. **Create records**.

## Schritte mit der CLI
```bash
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}

# Pro Server ein Health Check und ein Record
NR=0
AENDERUNGEN=""
HC_IDS=""
for IP in 203.0.113.10 203.0.113.20 203.0.113.30; do
  NR=$((NR+1))
  HC=$(aws route53 create-health-check --caller-reference "web-$NR-$(date +%s)" \
    --health-check-config IPAddress=$IP,Port=80,Type=HTTP,ResourcePath=/,RequestInterval=30,FailureThreshold=3 \
    --query HealthCheck.Id --output text)
  HC_IDS="$HC_IDS $HC"
  AENDERUNGEN="$AENDERUNGEN${AENDERUNGEN:+,}
  { \"Action\": \"UPSERT\", \"ResourceRecordSet\": {
      \"Name\": \"www.example.com\", \"Type\": \"A\", \"TTL\": 60,
      \"SetIdentifier\": \"web-$NR\", \"MultiValueAnswer\": true, \"HealthCheckId\": \"$HC\",
      \"ResourceRecords\": [ { \"Value\": \"$IP\" } ] } }"
done
echo "{ \"Changes\": [ $AENDERUNGEN ] }" > multi.json
python3 -m json.tool multi.json

CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://multi.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```

## Prüfen, ob es geht
```bash
NS=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
dig +short @$NS www.example.com
```
Erwartet: alle drei IPs.

Ausfall testen: auf einem Server `sudo systemctl stop httpd`. Nach etwa zwei Minuten fehlt seine IP in der Antwort.

## Typische Fehler
- Es kommen immer alle IPs, auch von kaputten Servern → Health Check am Record fehlt, oder alle sind ungesund. Dann liefert Route 53 trotzdem IPs.
- Alle Health Checks **Unhealthy** → Security Group lässt die Prüfer nicht herein: [Health Check](health-check-und-failover-routing.md).
- Mehrere IPs in einem Record → dann gilt ein Health Check für alle. Pro IP einen eigenen Record anlegen.
- Mehr als acht Server, nur acht IPs → acht ist das Maximum pro Antwort.

## Aufräumen
```bash
sed 's/"UPSERT"/"DELETE"/' multi.json > multi-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://multi-delete.json
for HC in $HC_IDS; do aws route53 delete-health-check --health-check-id $HC; done
```

## Mehr dazu
- AWS: [Multivalue Answer Routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-multivalue.html)
- [Weighted Routing](weighted-routing.md)
