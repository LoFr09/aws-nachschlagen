[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Private Hosted Zone in mehreren VPCs nutzen

**Dienst:** Route 53 · **Stichwörter:** route53, private hosted zone, privat gehostete zone, mehrere vpcs, vpc verknüpfen, associate-vpc-with-hosted-zone, anderes konto, cross account, create-vpc-association-authorization, notauthorizedexception, interner name, nxdomain

## Ziel
Die Zone `firma.internal` löst in `vpc-a` und in `vpc-b` auf. Variante: `vpc-b` gehört einem anderen Konto.

Die Verknüpfung bringt nur die Namen. Für die Verbindung selbst braucht es [VPC Peering](../vpc/vpc-peering-einrichten.md) oder ein [Transit Gateway](../vpc/transit-gateway-zwei-vpcs.md).

## Voraussetzungen
In beiden VPCs sind **DNS hostnames** und **DNS resolution** an: [DNS-Einstellungen](../vpc/dns-einstellungen-und-dhcp-options.md).

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → **Create hosted zone** → `firma.internal`, **Private hosted zone**, Region `eu-central-1`, `vpc-a` → **Create hosted zone**.
2. Zone in der Liste markieren (runder Knopf) → **Edit**.
3. **Add VPC** → Region und `vpc-b` wählen → **Save changes**.

Ein fremdes Konto geht nicht in der Konsole, nur mit der CLI.

## Schritte mit der CLI
```bash
VPC_A=vpc-0aaaaaaaaaaaaaaaa    # deine Werte
VPC_B=vpc-0bbbbbbbbbbbbbbbb

# 1. Zone mit der ersten VPC
PZONE_ID=$(aws route53 create-hosted-zone --name firma.internal \
  --caller-reference "pzone-$(date +%s)" \
  --vpc VPCRegion=eu-central-1,VPCId=$VPC_A \
  --query HostedZone.Id --output text)
PZONE_ID=${PZONE_ID##*/}

# 2. Zweite VPC im gleichen Konto dazu
aws route53 associate-vpc-with-hosted-zone --hosted-zone-id $PZONE_ID \
  --vpc VPCRegion=eu-central-1,VPCId=$VPC_B

# 3. Testeintrag
cat > db.json <<'EOF'
{ "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
  "Name": "db.firma.internal", "Type": "A", "TTL": 60,
  "ResourceRecords": [ { "Value": "10.0.11.25" } ] } } ] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $PZONE_ID --change-batch file://db.json
```

### VPC in einem anderen Konto
Statt Schritt 2. Profil `konto-a` besitzt die Zone, Profil `konto-b` besitzt die VPC.
```bash
# Konto A erlaubt die Verknüpfung
aws route53 create-vpc-association-authorization --hosted-zone-id $PZONE_ID \
  --vpc VPCRegion=eu-central-1,VPCId=$VPC_B --profile konto-a

# Konto B verknüpft
aws route53 associate-vpc-with-hosted-zone --hosted-zone-id $PZONE_ID \
  --vpc VPCRegion=eu-central-1,VPCId=$VPC_B --profile konto-b

# Konto A nimmt die Erlaubnis zurück, die Verknüpfung bleibt
aws route53 delete-vpc-association-authorization --hosted-zone-id $PZONE_ID \
  --vpc VPCRegion=eu-central-1,VPCId=$VPC_B --profile konto-a
```

## Prüfen, ob es geht
```bash
aws route53 get-hosted-zone --id $PZONE_ID --query VPCs
```
Erwartet: beide VPCs.

Auf einer Instanz in `vpc-b`:
```bash
getent hosts db.firma.internal
```
Erwartet: `10.0.11.25`. (`test-dns-answer` geht nur mit öffentlichen Zonen.)

## Typische Fehler
- Name löst in `vpc-b` nicht auf → DNS hostnames oder DNS resolution ist dort aus.
- Name löst auf, Verbindung geht nicht → Peering, Route oder Security Group fehlt.
- `NotAuthorizedException` → Konto A hat `create-vpc-association-authorization` noch nicht ausgeführt.
- `ConflictingDomainExists` → die VPC hängt schon an einer anderen Zone mit gleichem Namen.
- Öffentliche Namen unter derselben Domain lösen in der VPC nicht mehr auf → die private Zone gewinnt. Fehlende Einträge auch dort anlegen.

## Aufräumen
```bash
sed 's/"UPSERT"/"DELETE"/' db.json > db-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $PZONE_ID --change-batch file://db-delete.json
aws route53 disassociate-vpc-from-hosted-zone --hosted-zone-id $PZONE_ID \
  --vpc VPCRegion=eu-central-1,VPCId=$VPC_B
aws route53 delete-hosted-zone --id $PZONE_ID
```

## Mehr dazu
- AWS: [Weitere VPCs verknüpfen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-associate-vpcs.html)
- AWS: [VPC aus anderem Konto](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-associate-vpcs-different-accounts.html)
- [Interne DNS-Namen, ganzer Ablauf](../ablaeufe/interne-dns-namen-route53.md)
