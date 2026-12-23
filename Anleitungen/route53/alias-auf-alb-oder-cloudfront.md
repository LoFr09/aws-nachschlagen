[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alias-Record auf Load Balancer oder CloudFront setzen

**Dienst:** Route 53 · **Stichwörter:** route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns

## Ziel

`www.example.com` (oder die Zone selbst, `example.com`) zeigt per Alias-Record auf einen Application Load Balancer oder eine CloudFront-Distribution.

## Voraussetzungen

- Hosted Zone: [hosted-zone-und-a-record.md](hosted-zone-und-a-record.md).
- Ein laufender ALB mit Scheme **internet-facing** oder eine CloudFront-Distribution.
- CloudFront: Der Name (`www.example.com`) muss in der Distribution als alternativer Domainname eingetragen sein, und dafür braucht es ein passendes ACM-Zertifikat in `us-east-1`. Sonst antwortet CloudFront für diesen Namen nicht.

Warum Alias statt CNAME: Ein Alias-Record geht auch auf dem Zonennamen selbst (`example.com`), ein CNAME nicht. Ein Alias zeigt auf die AWS-Ressource und folgt ihr, wenn sich ihre IPs ändern.

## Schritte in der Konsole

1. Route 53, Hosted Zone öffnen, **Create record**.
2. Record name: `www` (oder leer lassen für `example.com` selbst).
3. Record type: **A**.
4. Schalter **Alias** einschalten.
5. Route traffic to:
   - Load Balancer: «Alias to Application and Classic Load Balancer», Region `eu-central-1`, dann den ALB wählen.
   - CloudFront: «Alias to CloudFront distribution», dann die Distribution wählen.
6. **Evaluate target health**: beim ALB auf **Yes**, wenn der Record bei einem kaputten ALB nicht mehr antworten soll (wichtig bei Failover). Bei CloudFront geht das nicht.
7. Routing policy: **Simple routing**. **Create records**.

## Schritte mit der CLI

```bash
# ZONE_ID aus der Hosted-Zone-Anleitung

# --- Variante ALB: DNS-Name und Hosted-Zone-ID des ALB holen ---
read ALB_DNS ALB_ZONE < <(aws elbv2 describe-load-balancers --names webshop-alb --region eu-central-1 \
  --query 'LoadBalancers[0].[DNSName,CanonicalHostedZoneId]' --output text)

cat > alias-alb.json <<EOF
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "$ALB_ZONE",
          "DNSName": "$ALB_DNS",
          "EvaluateTargetHealth": true
        }
      }
    }
  ]
}
EOF
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://alias-alb.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID

# --- Variante CloudFront: HostedZoneId ist immer Z2FDTNDATAQYW2 ---
# Distributionen auflisten und die richtige Domain (d....cloudfront.net) ablesen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Aliases.Items[0]]' --output table
CF_DNS=d111111abcdef8.cloudfront.net    # Wert aus der Tabelle einsetzen

cat > alias-cf.json <<EOF
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z2FDTNDATAQYW2",
          "DNSName": "$CF_DNS",
          "EvaluateTargetHealth": false
        }
      }
    }
  ]
}
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://alias-cf.json
```

Wichtig: Beim Alias kein `TTL` und keine `ResourceRecords` angeben. Das Heredoc oben hat kein `'EOF'` in Anführungszeichen, damit die Variablen eingesetzt werden.

## Prüfen, ob es geht

```bash
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Type=='A'].[Name,AliasTarget.DNSName,AliasTarget.EvaluateTargetHealth]" --output table
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID --record-name www.example.com --record-type A
```
Erwartet: der Alias zeigt auf den DNS-Namen des ALB bzw. der Distribution. `test-dns-answer` gibt `NOERROR` und IP-Adressen zurück.

Wenn die Zone im Internet delegiert ist: `curl -I http://www.example.com` liefert die Antwort des Webservers.

## Typische Fehler

- Alias-Ziel lässt sich in der Konsole nicht auswählen → falsche Region beim ALB gewählt, oder Record type ist nicht **A** (bzw. **AAAA**).
- `InvalidChangeBatch` mit Hinweis auf das Alias-Ziel → falsche `HostedZoneId`: Beim ALB ist es die `CanonicalHostedZoneId` des ALB, nicht die ID deiner eigenen Zone. Bei CloudFront immer `Z2FDTNDATAQYW2`.
- Fehler bei CloudFront mit `EvaluateTargetHealth: true` → bei CloudFront nicht erlaubt → `false`.
- Alias auf einen ALB mit Scheme `internal` → Name löst auf private IPs auf, aus dem Internet nicht erreichbar. Das Scheme lässt sich nicht ändern, nur ALB neu bauen.
- CloudFront liefert Fehler für `www.example.com` → Name nicht als alternativer Domainname in der Distribution eingetragen.
- Private Hosted Zone und CloudFront → Alias auf CloudFront ist in einer privaten Zone nicht möglich.
- Es gibt schon einen CNAME mit demselben Namen → zuerst den CNAME löschen.

## Aufräumen

1. Alias-Record löschen: gleiche JSON-Datei mit `"Action": "DELETE"`.
2. Danach ALB bzw. Distribution löschen (erst den Record, dann das Ziel, sonst zeigt der Record ins Leere).

```bash
sed 's/"UPSERT"/"DELETE"/' alias-alb.json > alias-alb-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://alias-alb-delete.json
```

## Passende Policys

- [../../Policy/route53/route53-eintraege-aendern.md](../../Policy/route53/route53-eintraege-aendern.md)
- [../../Policy/acm/acm-zertifikat.md](../../Policy/acm/acm-zertifikat.md)
- [../../Policy/cloudfront/cloudfront-invalidation.md](../../Policy/cloudfront/cloudfront-invalidation.md)
