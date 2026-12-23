[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Health Check anlegen und Failover-Routing (Primary/Secondary) einrichten

**Dienst:** Route 53 · **Stichwörter:** route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks

## Ziel

`www.example.com` zeigt normal auf den primären Standort. Fällt dessen Health Check aus, antwortet Route 53 mit dem sekundären Standort.

## Voraussetzungen

- Hosted Zone: [hosted-zone-und-a-record.md](hosted-zone-und-a-record.md).
- Zwei Ziele, die dasselbe liefern, z. B. zwei Webserver mit öffentlicher IP oder zwei ALBs in zwei Regionen ([alias-auf-alb-oder-cloudfront.md](alias-auf-alb-oder-cloudfront.md)).
- **Achtung Beispiel-IPs:** `203.0.113.10` (primär) und `203.0.113.20` (sekundär) sind Doku-Adressen und hier nur Platzhalter. Route 53 prüft laut CLI-Hilfe keine Adressen aus lokalen, privaten oder reservierten Bereichen (dazu gehört auch `203.0.113.0/24`). Setz die echten öffentlichen IPs deiner Ziele ein. Die CLI-Hilfe empfiehlt bei EC2 eine Elastic IP, damit sich die Adresse nicht ändert.
- Die Health Checker von Route 53 kommen aus dem Internet. Die Security Group des primären Ziels muss sie auf dem geprüften Port hereinlassen. Ihre Adressbereiche stehen in `ip-ranges.json` unter `"service": "ROUTE53_HEALTHCHECKS"`. Quelle: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-ip-addresses.html> (abgerufen am 04.12.2026). In einer Übung reicht oft schon Port 80 aus `0.0.0.0/0`, wenn der Webserver ohnehin öffentlich ist.

So verhält sich Failover laut CLI-Hilfe zu `change-resource-record-sets`: Ist Primary healthy, kommt Primary. Ist Primary unhealthy und Secondary healthy, kommt Secondary. Hat Secondary keinen Health Check, kommt Secondary immer dann, wenn Primary unhealthy ist. Bei Alias-Records mit Failover muss `EvaluateTargetHealth` auf `true` stehen.

## Schritte in der Konsole

Health Check:

1. Route 53, **Health checks**, **Create health check**.
2. Name `firma-primary-hc`. What to monitor: **Endpoint**.
3. Endpoint per IP-Adresse (`203.0.113.10`) oder per Domainname angeben. Protocol **HTTP**, Port `80`, Path `/` (oder eine eigene Prüfseite, z. B. `/health`).
4. In den erweiterten Einstellungen Request interval und Failure threshold nur ändern, wenn die Aufgabe es verlangt.
5. Benachrichtigung (Alarm) nur, wenn verlangt. **Create health check**.
6. Warten, bis der Status **Healthy** ist.

Failover-Records:

7. Hosted Zone öffnen, **Create record**.
8. Record name `www`, Type **A**, Value `203.0.113.10`, TTL z. B. `60`.
9. Routing policy: **Failover**. Failover record type: **Primary**. Health check: `firma-primary-hc`. Record ID: `primary`.
10. **Add another record** (oder einen zweiten Record anlegen): Record name `www`, Type **A**, Value `203.0.113.20`, Routing policy **Failover**, Failover record type **Secondary**, Record ID `secondary`.
11. **Create records**.

Bei ALBs als Ziel: statt Value den Schalter **Alias** einschalten, ALB wählen und **Evaluate target health** auf **Yes**.

## Schritte mit der CLI

```bash
# ZONE_ID aus der Hosted-Zone-Anleitung

# 1. Health Check auf den primären Webserver
HC_ID=$(aws route53 create-health-check --caller-reference "hc-$(date +%s)" \
  --health-check-config IPAddress=203.0.113.10,Port=80,Type=HTTP,ResourcePath=/,RequestInterval=30,FailureThreshold=3 \
  --query HealthCheck.Id --output text)

# 2. Zwei Failover-Records mit gleichem Namen und Typ, unterschiedlicher SetIdentifier
cat > failover.json <<EOF
{
  "Comment": "Failover www",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "SetIdentifier": "primary",
        "Failover": "PRIMARY",
        "TTL": 60,
        "ResourceRecords": [ { "Value": "203.0.113.10" } ],
        "HealthCheckId": "$HC_ID"
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "SetIdentifier": "secondary",
        "Failover": "SECONDARY",
        "TTL": 60,
        "ResourceRecords": [ { "Value": "203.0.113.20" } ]
      }
    }
  ]
}
EOF
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://failover.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```

Variante mit ALBs (Alias): In beiden Records statt `TTL` und `ResourceRecords` einen Block `AliasTarget` mit `HostedZoneId` (die `CanonicalHostedZoneId` des jeweiligen ALB), `DNSName` und `"EvaluateTargetHealth": true` eintragen. `HealthCheckId` ist dann optional.

Der Record-Name darf nicht zusätzlich als einfacher (Simple) Record mit demselben Typ existieren. Einen vorhandenen Simple-Record `www` A also zuerst löschen.

## Prüfen, ob es geht

```bash
# Status des Health Checks aus Sicht der einzelnen Prüfstandorte
aws route53 get-health-check-status --health-check-id $HC_ID \
  --query 'HealthCheckObservations[].[Region,StatusReport.Status]' --output table

# Beide Failover-Records vorhanden?
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Failover].[Name,Failover,SetIdentifier,HealthCheckId]" --output table

# Welche IP liefert Route 53 gerade?
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID --record-name www.example.com --record-type A
```
Erwartet: die Prüfstandorte melden Erfolg (in der Konsole steht beim Health Check **Healthy**), zwei Records `PRIMARY` und `SECONDARY`, `test-dns-answer` liefert die primäre IP.

Failover-Test: Webserver auf dem primären Ziel stoppen (`sudo systemctl stop httpd`) oder Port 80 in seiner SG schliessen. Nach einigen Prüfintervallen wird der Health Check **Unhealthy**, und `test-dns-answer` liefert die sekundäre IP. Danach Dienst wieder starten.

## Typische Fehler

- Health Check bleibt **Unhealthy**, obwohl der Server im Browser geht → SG oder NACL lässt die Health Checker nicht herein → Port für die Bereiche `ROUTE53_HEALTHCHECKS` öffnen.
- Health Check auf eine private oder reservierte IP (auch die Doku-Adressen `203.0.113.x`) → wird nicht geprüft → öffentliche IP oder Domainnamen des Ziels nehmen.
- Health Check meldet Fehler, Webserver läuft → Startseite fehlt und der Server antwortet 403 oder 404. Gesund ist nur ein Status von 200 bis unter 400.
- `InvalidChangeBatch` → beide Records brauchen denselben Namen und Typ, aber unterschiedliche `SetIdentifier`, oder es gibt schon einen Simple-Record mit diesem Namen.
- Failover passiert nie → Primary hat keinen `HealthCheckId` und (bei Alias) `EvaluateTargetHealth` steht auf `false`.
- Schaltet erst nach langer Zeit um → TTL hoch gesetzt, Clients halten die alte Antwort. Für Failover eine kurze TTL nehmen.
- Type nach dem Anlegen ändern → geht nicht, laut CLI-Hilfe sind `Type` und `RequestInterval` fix. Health Check löschen und neu anlegen.

## Aufräumen

1. Beide Failover-Records löschen (gleiche JSON-Datei, Action `DELETE`).
2. Health Check löschen. Route 53 verhindert das Löschen nicht, auch wenn noch ein Record darauf verweist. Dann wird das Failover-Verhalten unberechenbar, darum zuerst die Records.
3. Falls nicht mehr gebraucht: Hosted Zone löschen, siehe [hosted-zone-und-a-record.md](hosted-zone-und-a-record.md).

```bash
sed 's/"UPSERT"/"DELETE"/' failover.json > failover-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://failover-delete.json
aws route53 delete-health-check --health-check-id $HC_ID
```

## Passende Policys

- [../../Policy/route53/route53-eintraege-aendern.md](../../Policy/route53/route53-eintraege-aendern.md)
- [../../Policy/cloudwatch/cloudwatch-alarme.md](../../Policy/cloudwatch/cloudwatch-alarme.md)
