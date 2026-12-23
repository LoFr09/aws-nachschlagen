[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Managed Prefix List in Security Group und Route Table verwenden

**Dienst:** VPC · **Stichwörter:** vpc, prefix list, managed prefix list, pl-, ip-liste, security group, cloudfront origin-facing, com.amazonaws.global.cloudfront.origin-facing, max entries, rulespersecuritygrouplimitexceeded, create-managed-prefix-list

## Ziel
Mehrere IP-Bereiche stehen in einer Liste `buero-netze`. Die Security Group verweist auf die Liste. Änderst du die Liste, gilt das überall sofort.

Zweiter Fall: eine fertige Liste von AWS benutzen, z. B. «nur CloudFront darf auf den Load Balancer».

## Voraussetzungen
Eine Security Group, z. B. aus [Security Group für Webserver](../ec2/security-group-webserver-ohne-ssh.md).

## Schritte in der Konsole
1. VPC → **Managed prefix lists** → **Create prefix list**.
2. Name `buero-netze`, **Max entries** `5`, **Address family** IPv4. Max entries klein halten: die Security Group zählt immer die volle Zahl als Regeln.
3. **Add new entry** → `203.0.113.0/24`, Beschreibung `Buero 1`. Nochmals → `198.51.100.0/24`, `Buero 2`.
4. **Create prefix list**.
5. EC2 → **Security Groups** → deine Gruppe → **Edit inbound rules** → **Add rule** → **HTTPS**, Source **Custom** → im Feld `pl-` tippen → `buero-netze` wählen → **Save rules**.

Liste von AWS: in Schritt 5 `com.amazonaws.global.cloudfront.origin-facing` wählen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
SG_ID=sg-0123456789abcdef0    # deine Security Group

# 1. Liste anlegen
PL_ID=$(aws ec2 create-managed-prefix-list --prefix-list-name buero-netze \
  --address-family IPv4 --max-entries 5 \
  --entries Cidr=203.0.113.0/24,Description=Buero-1 Cidr=198.51.100.0/24,Description=Buero-2 \
  --query PrefixList.PrefixListId --output text)
sleep 10

# 2. In der Security Group verwenden
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --ip-permissions "IpProtocol=tcp,FromPort=443,ToPort=443,PrefixListIds=[{PrefixListId=$PL_ID}]"
```

Eintrag später ergänzen (die aktuelle Version muss mitgegeben werden):
```bash
VERSION=$(aws ec2 describe-managed-prefix-lists --prefix-list-ids $PL_ID \
  --query 'PrefixLists[0].Version' --output text)
aws ec2 modify-managed-prefix-list --prefix-list-id $PL_ID --current-version $VERSION \
  --add-entries Cidr=192.0.2.0/24,Description=Buero-3
```

In einer Route Table, z. B. alle Büronetze über ein Transit Gateway:
```bash
RT_ID=rtb-0123456789abcdef0
TGW_ID=tgw-0123456789abcdef0
aws ec2 create-route --route-table-id $RT_ID \
  --destination-prefix-list-id $PL_ID --transit-gateway-id $TGW_ID
```

Liste von AWS für CloudFront:
```bash
CF_PL=$(aws ec2 describe-managed-prefix-lists \
  --filters Name=prefix-list-name,Values=com.amazonaws.global.cloudfront.origin-facing \
  --query 'PrefixLists[0].PrefixListId' --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,PrefixListIds=[{PrefixListId=$CF_PL}]"
```

## Prüfen, ob es geht
```bash
aws ec2 get-managed-prefix-list-entries --prefix-list-id $PL_ID --output table
aws ec2 get-managed-prefix-list-associations --prefix-list-id $PL_ID --output table
```
Erwartet: alle Einträge, und darunter deine Security Group als Verwender.

## Typische Fehler
- Regel wird abgelehnt (`RulesPerSecurityGroupLimitExceeded`) → Standard sind 60 Regeln pro Security Group. Die CloudFront-Liste zählt allein 55. Eigene Security Group dafür anlegen.
- `create-route` mit der CloudFront-Liste scheitert → Standard sind 50 Routen pro Route Table, die Liste zählt 55.
- Neuer Eintrag passt nicht → Max entries ist voll. **Actions** → **Resize prefix list**.
- IPv6-Adresse wird abgelehnt → eine Liste ist entweder IPv4 oder IPv6.
- Liste in anderer Region nicht da → sie gilt nur in ihrer Region.

## Aufräumen
Zuerst alle Verweise entfernen, dann die Liste. Listen von AWS lassen sich nicht löschen.
```bash
aws ec2 delete-route --route-table-id $RT_ID --destination-prefix-list-id $PL_ID   # falls angelegt
aws ec2 revoke-security-group-ingress --group-id $SG_ID \
  --ip-permissions "IpProtocol=tcp,FromPort=443,ToPort=443,PrefixListIds=[{PrefixListId=$PL_ID}]"
aws ec2 revoke-security-group-ingress --group-id $SG_ID \
  --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,PrefixListIds=[{PrefixListId=$CF_PL}]"
aws ec2 delete-managed-prefix-list --prefix-list-id $PL_ID
```

## Mehr dazu
- AWS: [Eigene Prefix Lists](https://docs.aws.amazon.com/vpc/latest/userguide/work-with-cust-managed-prefix-lists.html)
- AWS: [Prefix Lists von AWS](https://docs.aws.amazon.com/vpc/latest/userguide/working-with-aws-managed-prefix-lists.html)
- [CloudFront vor dem Load Balancer](../cloudfront/distribution-vor-alb.md)
