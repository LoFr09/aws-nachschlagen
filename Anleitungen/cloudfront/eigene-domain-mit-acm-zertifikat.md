[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Eigene Domain mit ACM-Zertifikat an die Distribution hängen

**Dienst:** CloudFront · **Stichwörter:** cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https

## Ziel
Die Distribution ist unter `https://shop.example.com` erreichbar, mit gültigem Zertifikat aus ACM.

## Voraussetzungen
- Laufende Distribution, siehe [distribution-vor-privatem-s3-mit-oac.md](distribution-vor-privatem-s3-mit-oac.md).
- Zertifikat für `shop.example.com` mit Status Issued **in `us-east-1`**, siehe [../acm/zertifikat-anfordern-dns-validierung.md](../acm/zertifikat-anfordern-dns-validierung.md). Ein Zertifikat aus `eu-central-1` kann CloudFront nicht benutzen.
- Öffentliche Hosted Zone `example.com` in Route 53.

## Schritte in der Konsole
Ablauf laut CloudFront-Doku (Stand Dezember 2026):
1. CloudFront → Distribution-ID öffnen → Tab General → Add a domain.
2. `shop.example.com` eintragen → Next.
3. TLS certificate: das vorhandene ACM-Zertifikat aus `us-east-1` wählen. Gibt es keines, bietet die Konsole an, eines zu erstellen; dann die angezeigten DNS-Einträge anlegen und Validate certificate.
4. Next → Add domains.
5. Warten, bis auf dem Tab General der Status Deployed zeigt.
6. Route 53 → Hosted zones → `example.com` → Create record:
   - Record name `shop`
   - Record type A – IPv4 address
   - Alias einschalten → Route traffic to: Alias to CloudFront distribution → deine Distribution wählen
   - Evaluate target health: No
   - Create records
7. Ist IPv6 an der Distribution eingeschaltet: denselben Eintrag nochmals mit Record type AAAA anlegen.

## Schritte mit der CLI
```bash
DIST_ID=E1234567890ABC          # deine Distribution-ID
DOMAIN=shop.example.com
ZONE_NAME=example.com
CERT_ARN='arn:aws:acm:us-east-1:111122223333:certificate/<id>'   # aus der ACM-Anleitung

# 1. Aktuelle Konfiguration und ETag holen
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > cfg.json

# 2. Alias und Zertifikat eintragen
python3 - "$DOMAIN" "$CERT_ARN" <<'EOF'
import json, sys
domain, cert = sys.argv[1:3]
c = json.load(open("cfg.json"))
c["Aliases"] = {"Quantity": 1, "Items": [domain]}
c["ViewerCertificate"] = {
    "ACMCertificateArn": cert,
    "SSLSupportMethod": "sni-only",
    "MinimumProtocolVersion": "TLSv1.2_2021"
}
json.dump(c, open("cfg.json", "w"), indent=2)
EOF
python3 -m json.tool cfg.json > /dev/null && echo "JSON ok"

# 3. Zurueckschreiben, ETag als --if-match
aws cloudfront update-distribution --id $DIST_ID --distribution-config file://cfg.json --if-match $ETAG
aws cloudfront wait distribution-deployed --id $DIST_ID

# 4. Alias-Eintrag in Route 53. Z2FDTNDATAQYW2 ist die feste Hosted-Zone-ID fuer CloudFront-Ziele
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID --query Distribution.DomainName --output text)
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name $ZONE_NAME --max-items 1 \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}

cat > alias.json <<EOF
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "$DOMAIN",
      "Type": "A",
      "AliasTarget": {
        "HostedZoneId": "Z2FDTNDATAQYW2",
        "DNSName": "$DIST_DOMAIN",
        "EvaluateTargetHealth": false
      }
    }
  }]
}
EOF
python3 -m json.tool alias.json > /dev/null && echo "JSON ok"
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://alias.json

# 5. Ist IPv6 an? Dann denselben Eintrag mit "Type": "AAAA"
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig.IsIPV6Enabled
```

## Prüfen, ob es geht
```bash
aws cloudfront get-distribution --id $DIST_ID \
  --query 'Distribution.[Status,DistributionConfig.Aliases.Items,DistributionConfig.ViewerCertificate.ACMCertificateArn]'
# erwartet: "Deployed", ["shop.example.com"], deine Zertifikats-ARN

dig +short shop.example.com
# erwartet: IP-Adressen (Alias loest direkt auf)

curl -s -o /dev/null -w '%{http_code}\n' https://shop.example.com/
# erwartet: 200, ohne Zertifikatsfehler
```

## Typische Fehler
- Zertifikat taucht nicht in der Auswahl auf → nicht in `us-east-1` angefordert oder noch nicht Issued → in `us-east-1` anfordern und validieren.
- Update wird abgelehnt, weil der Name nicht passt → das Zertifikat deckt `shop.example.com` nicht ab (z. B. nur `example.com`) → Zertifikat mit passendem Namen oder `*.example.com`.
- `update-distribution` scheitert mit einem ETag-Fehler → ETag veraltet oder fehlt → direkt vor dem Update neu holen.
- `dig` zeigt nichts → Alias-Eintrag in der falschen Hosted Zone oder Name vertippt → Zone und Record name prüfen.
- Alias lässt sich in Route 53 nicht auf die Distribution setzen → der Name steht nicht unter den Alternate domain names der Distribution → zuerst bei CloudFront eintragen, dann den DNS-Eintrag.
- Zertifikatswarnung im Browser → Aufruf über einen Namen, der nicht im Zertifikat steht.

## Aufräumen
1. Alias-Eintrag in Route 53 löschen (gleiche JSON-Datei mit `"Action": "DELETE"`).
2. Bei der Distribution Alias und Zertifikat entfernen oder gleich die ganze Distribution löschen (siehe [distribution-vor-privatem-s3-mit-oac.md](distribution-vor-privatem-s3-mit-oac.md)).
3. Erst danach das Zertifikat löschen, siehe [../acm/zertifikat-anfordern-dns-validierung.md](../acm/zertifikat-anfordern-dns-validierung.md).

## Passende Policys
- [../../Policy/acm/acm-zertifikat.md](../../Policy/acm/acm-zertifikat.md)
- [../../Policy/route53/route53-eintraege-aendern.md](../../Policy/route53/route53-eintraege-aendern.md)
