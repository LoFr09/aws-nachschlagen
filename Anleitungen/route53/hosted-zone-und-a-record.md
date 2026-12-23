[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Hosted Zone anlegen und A-Record eintragen (öffentlich und privat)

**Dienst:** Route 53 · **Stichwörter:** route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns

## Ziel

Eine Hosted Zone für eine Domain und darin ein A-Record, der einen Namen auf eine IP-Adresse zeigt. Variante öffentlich (aus dem Internet auflösbar) und privat (nur in einer VPC auflösbar).

## Voraussetzungen

- Öffentliche Zone: der Domainname. Damit die Zone im Internet wirkt, müssen beim Registrar die vier Name Server der Zone eingetragen sein. Ohne das existiert die Zone trotzdem, und du kannst sie mit `test-dns-answer` prüfen (siehe unten).
- Private Zone: eine VPC mit **DNS hostnames** und **DNS resolution** an, siehe [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Route 53 ist global. Die Region spielt nur bei der privaten Zone eine Rolle (Region der VPC).
- Eine Hosted Zone kostet pro Monat. Nur anlegen, wenn die Aufgabe es verlangt.

Beispielwerte: öffentliche Zone `example.com`, Name `www.example.com`, IP `203.0.113.10`. Private Zone `firma.internal`, Name `db.firma.internal`, IP `10.0.11.25`.

## Schritte in der Konsole

Hosted Zone:

1. Route 53, **Hosted zones**, **Create hosted zone**.
2. Domain name: `example.com` (bzw. `firma.internal`).
3. Type: **Public hosted zone** oder **Private hosted zone**.
4. Nur privat: Region `eu-central-1` und die VPC wählen.
5. **Create hosted zone**. Die Zone enthält danach einen NS- und einen SOA-Record. Diese nicht löschen.

A-Record:

6. In der Zone **Create record**.
7. Record name: `www` (der Rest `.example.com` steht schon daneben).
8. Record type: **A**.
9. Value: `203.0.113.10`. TTL: z. B. `300`.
10. Routing policy: **Simple routing**. **Create records**.

## Schritte mit der CLI

```bash
# --- Öffentliche Zone ---
# caller-reference muss bei jedem Aufruf einmalig sein, darum das Datum
ZONE_ID=$(aws route53 create-hosted-zone --name example.com \
  --caller-reference "zone-$(date +%s)" \
  --query HostedZone.Id --output text)
ZONE_ID=${ZONE_ID##*/}     # aus "/hostedzone/Z..." wird "Z..."

# Name Server anzeigen (diese beim Registrar eintragen)
aws route53 get-hosted-zone --id $ZONE_ID --query DelegationSet.NameServers

# --- Private Zone (statt der öffentlichen) ---
# PZONE_ID=$(aws route53 create-hosted-zone --name firma.internal \
#   --caller-reference "pzone-$(date +%s)" \
#   --vpc VPCRegion=eu-central-1,VPCId=$VPC_ID \
#   --query HostedZone.Id --output text)
# PZONE_ID=${PZONE_ID##*/}

# --- A-Record anlegen oder ändern (UPSERT = anlegen, sonst überschreiben) ---
cat > a-record.json <<'EOF'
{
  "Comment": "www auf den Webserver",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [ { "Value": "203.0.113.10" } ]
      }
    }
  ]
}
EOF
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://a-record.json --query ChangeInfo.Id --output text)

# Warten, bis die Änderung auf allen Route-53-Servern ist (Status INSYNC)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```

Weitere VPC an eine private Zone hängen: `aws route53 associate-vpc-with-hosted-zone --hosted-zone-id $PZONE_ID --vpc VPCRegion=eu-central-1,VPCId=<zweite-vpc-id>`.

## Prüfen, ob es geht

```bash
# Alle Records der Zone
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query 'ResourceRecordSets[].[Name,Type,TTL,ResourceRecords[0].Value]' --output table

# Antwort von Route 53 simulieren (geht auch ohne Eintrag beim Registrar)
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID --record-name www.example.com --record-type A
```
Erwartet: `ResponseCode` `NOERROR`, `RecordData` mit `203.0.113.10`.

Private Zone: auf einer Instanz in der VPC `dig db.firma.internal` oder `getent hosts db.firma.internal` liefert `10.0.11.25`. Von ausserhalb der VPC wird der Name nicht aufgelöst, das ist richtig so.

## Typische Fehler

- Fehler wegen `CallerReference` → dieselbe caller-reference zweimal benutzt, sie muss einmalig sein → neuen Wert nehmen.
- Record heisst `www.example.com.example.com` → in der Konsole den vollen Namen ins Feld **Record name** getippt → nur `www` eintragen.
- `InvalidChangeBatch` bei `CREATE` → Record existiert schon → `UPSERT` nehmen.
- `DELETE` scheitert → Name, Typ, TTL und Wert müssen genau dem bestehenden Record entsprechen → Werte aus `list-resource-record-sets` kopieren.
- Private Zone löst in der VPC nicht auf → Zone nicht mit dieser VPC verknüpft, oder DNS hostnames/DNS resolution der VPC aus.
- Öffentliche Zone löst im Internet nicht auf → Name Server beim Registrar nicht eingetragen. Mit `test-dns-answer` prüfen, ob wenigstens die Zone stimmt.
- Die Zonen-ID kommt als `/hostedzone/Z...` zurück → mit `${ZONE_ID##*/}` hast du immer die kurze Form `Z...`.

## Aufräumen

1. Alle eigenen Records löschen (Action `DELETE`, gleiche JSON-Datei wie oben, nur Action ändern). NS und SOA bleiben.
2. Hosted Zone löschen. Das geht nur, wenn nur noch NS und SOA drin sind.

```bash
sed 's/"UPSERT"/"DELETE"/' a-record.json > a-record-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://a-record-delete.json
aws route53 delete-hosted-zone --id $ZONE_ID
```

## Passende Policys

- [../../Policy/route53/route53-eintraege-aendern.md](../../Policy/route53/route53-eintraege-aendern.md)
