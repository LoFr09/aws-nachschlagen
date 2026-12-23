[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CAA-Eintrag prüfen und setzen

**Dienst:** ACM, Route 53 · **Stichwörter:** caa, certification authority authorization, issue, issuewild, amazon.com, amazontrust.com, CAA error, one or more domain names have failed validation, dig, zertifikat failed

## Ziel
Ein CAA-Eintrag legt fest, welche CA Zertifikate ausstellen darf. Du prüfst, ob Amazon erlaubt ist, und trägst es ein. **Kein CAA-Eintrag ist auch gut**, dann darf jede CA.

## Voraussetzungen
Öffentliche Hosted Zone `example.com` in Route 53.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com`.
2. Nach Typ **CAA** suchen. Gibt es einen, diesen bearbeiten, sonst **Create record**.
3. **Record name** leer lassen, **Record type** `CAA`.
4. **Value**, eine Zeile pro Eintrag. Bestehende Zeilen stehen lassen:
```text
0 issue "amazon.com"
0 issuewild "amazon.com"
```
5. **Create records**, beim Bearbeiten **Save**.

## Schritte mit der CLI
```bash
# 1. Was gilt heute? Ohne Antwort beim Namen zählt der Eintrag der Domain darüber
dig +short CAA shop.example.com
dig +short CAA example.com

# 2. Bestehenden Eintrag sichern
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Type=='CAA']" > caa-alt.json
cat caa-alt.json

# 3. Setzen. UPSERT ersetzt den ganzen Eintrag:
#    andere erlaubte CAs aus caa-alt.json hier dazuschreiben
cat > caa.json <<'EOF'
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "example.com.",
        "Type": "CAA",
        "TTL": 300,
        "ResourceRecords": [
          { "Value": "0 issue \"amazon.com\"" },
          { "Value": "0 issuewild \"amazon.com\"" }
        ]
      }
    }
  ]
}
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://caa.json
```
Gültig für ACM ist einer dieser Werte: `amazon.com`, `amazontrust.com`, `awstrust.com`, `amazonaws.com`.

## Prüfen, ob es geht
```bash
dig +short CAA example.com
```
Erwartet: `0 issue "amazon.com"` und `0 issuewild "amazon.com"`. Danach ein Zertifikat [anfordern](zertifikat-anfordern-dns-validierung.md), es wird **Issued**.

## Typische Fehler
- Zertifikat scheitert mit «… Certification Authority Authorization (CAA) error» → Amazon fehlt im CAA → eintragen und Zertifikat **neu** anfordern.
- Nur Wildcard scheitert → es gibt ein `issuewild` ohne Amazon → Zeile ergänzen.
- Route 53 lehnt den Wert ab → Anführungszeichen fehlen → `0 issue "amazon.com"`.
- Andere CA kann nicht mehr ausstellen → beim UPSERT gelöscht → aus `caa-alt.json` zurückholen.

## Aufräumen
```bash
# Gab es vorher keinen CAA-Eintrag: wieder löschen
sed 's/UPSERT/DELETE/' caa.json > caa-weg.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://caa-weg.json
rm caa.json caa-weg.json caa-alt.json
```
Gab es vorher einen: mit den Werten aus `caa-alt.json` nochmals `UPSERT`.

## Mehr dazu
- [AWS: CAA für ACM einrichten](https://docs.aws.amazon.com/acm/latest/userguide/setup.html)
- [AWS: Probleme mit CAA](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-caa.html)
- [AWS: CAA-Format in Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
