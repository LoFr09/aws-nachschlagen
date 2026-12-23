[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# TTL vor einem Umzug senken

**Dienst:** Route 53 · **Stichwörter:** route53, ttl, time to live, umzug, migration, dns cache, neue ip, schnell umschalten, alte ip bleibt, 300, 60, 172800, ns ttl

## Ziel
`www.example.com` wechselt auf eine neue IP. Vorher wird die TTL gesenkt, damit der Wechsel nach einer Minute überall wirkt.

## Voraussetzungen
Ein bestehender A-Record: [Hosted Zone und A-Record](hosted-zone-und-a-record.md). Alias-Records haben keine eigene TTL, dort entfällt das Senken.

## Schritte in der Konsole
1. Route 53 → Zone `example.com` → Record `www` markieren → **Edit record**.
2. Aktuelle TTL notieren, z. B. `3600`.
3. TTL auf `60` setzen, Wert (IP) **nicht** ändern → **Save**.
4. So lange warten, wie die **alte** TTL war (hier 1 Stunde).
5. Record nochmals bearbeiten: neue IP eintragen, TTL `60` lassen → **Save**.
6. Neue IP testen. Alten Server noch laufen lassen.
7. Läuft alles: TTL wieder auf `3600` → **Save**.

## Schritte mit der CLI
```bash
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}

# Hilfsfunktion: setze <ip> <ttl>
setze() {
  cat > ttl.json <<EOF
{ "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
  "Name": "www.example.com", "Type": "A", "TTL": $2,
  "ResourceRecords": [ { "Value": "$1" } ] } } ] }
EOF
  aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://ttl.json
}

# 1. Heutigen Wert ansehen
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query 'ResourceRecordSets[?Name==`www.example.com.`].[Type,TTL,ResourceRecords[0].Value]' --output table

# 2. Gleiche IP, kurze TTL
setze 203.0.113.10 60
```
Alte TTL abwarten, erst dann weiter:
```bash
# 3. Neue IP
setze 203.0.113.20 60

# 4. Wenn alles läuft: TTL wieder hoch
setze 203.0.113.20 3600
```

## Prüfen, ob es geht
```bash
dig +noall +answer www.example.com
```
Erwartet nach Schritt 2: die Zahl vor `IN A` ist höchstens `60`. Nach Schritt 3 und einer Minute: die neue IP.

## Typische Fehler
- Benutzer landen noch auf dem alten Server → nach dem Senken nicht so lange gewartet, wie die alte TTL war.
- IP und TTL gleichzeitig geändert → die alte Antwort bleibt bis zur alten TTL im Cache. Zuerst nur die TTL.
- Name Server wechseln (nicht nur eine IP) → dann zählt die TTL des **NS**-Records, oft `172800` (zwei Tage). Bei altem und neuem Anbieter auf 60 bis 900 senken und zwei Tage warten.

## Aufräumen
TTL steht nach Schritt 4 wieder hoch. Den alten Server erst abschalten, wenn er keine Zugriffe mehr hat.

## Mehr dazu
- AWS: [Allgemeine Record-Werte, TTL](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-shared.html)
- AWS: [DNS einer Domain in Betrieb umziehen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html)
- [Name Server umstellen](domain-extern-registriert-nameserver-umstellen.md)
