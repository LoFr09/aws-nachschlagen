[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudFront vor einem Application Load Balancer

**Dienst:** CloudFront · **Stichwörter:** cloudfront, alb, load balancer, custom origin, distribution, prefix list, com.amazonaws.global.cloudfront.origin-facing, custom header, x-origin-verify, direkter zugriff sperren, cachingdisabled, allviewer, 502, 504

## Ziel
Benutzer gehen über `https://dxxxx.cloudfront.net` auf die Anwendung hinter dem ALB. Der ALB selbst lehnt direkte Aufrufe ab.

## Voraussetzungen
- ALB `webshop-alb` in `eu-central-1`, Scheme **internet-facing**, Listener HTTP Port 80: [ALB anlegen](../elb/alb-mit-target-group-anlegen.md).
- `jq` und `openssl` (in der CloudShell vorhanden).
- Der ALB kostet laufend, auch ohne Verkehr.

## Schritte in der Konsole
1. CloudFront → **Create distribution** → Name `webshop` → **Single website or app** → **Next**.
2. Origin type **Elastic Load Balancer** → `webshop-alb` wählen.
3. **Customize origin settings** → Protocol **HTTP only**.
4. Custom header: Name `X-Origin-Verify`, Wert ein langer Zufallstext.
5. Cache policy **CachingDisabled** (dynamische Seiten), Origin request policy **AllViewer**, Allowed methods mit POST → **Next**.
6. WAF nur, wenn verlangt (kostet) → **Next** → **Create distribution**.
7. EC2 → Security Group des ALB → **Edit inbound rules** → Regel mit `0.0.0.0/0` löschen → **HTTP**, Source `com.amazonaws.global.cloudfront.origin-facing` → **Save rules**.
8. EC2 → **Load Balancers** → `webshop-alb` → Listener `HTTP:80` → **Add rule** → **Add condition** → **HTTP header** `X-Origin-Verify` = Zufallstext.
9. **Forward to target groups** → deine Target Group → **Next** → Priority `1` → **Next** → **Create**.
10. Default-Regel markieren → **Actions** → **Edit rule** → **Return fixed response**, Code `403`, Text `Access denied` → **Save changes**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Angaben zum ALB
ALB_ARN=$(aws elbv2 describe-load-balancers --names webshop-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
ALB_DNS=$(aws elbv2 describe-load-balancers --names webshop-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
ALB_SG=$(aws elbv2 describe-load-balancers --names webshop-alb \
  --query 'LoadBalancers[0].SecurityGroups[0]' --output text)
LISTENER=$(aws elbv2 describe-listeners --load-balancer-arn $ALB_ARN \
  --query 'Listeners[?Port==`80`].ListenerArn' --output text)
TG_ARN=$(aws elbv2 describe-listeners --listener-arns $LISTENER \
  --query 'Listeners[0].DefaultActions[0].TargetGroupArn' --output text)
echo $TG_ARN    # Target Group der heutigen Default-Regel, darf nicht None sein
GEHEIM=$(openssl rand -hex 24)

# 2. Distribution. Policys: CachingDisabled und AllViewer (IDs aus der AWS-Doku)
cat > dist-alb.json <<EOF
{
  "CallerReference": "webshop-$(date +%s)",
  "Comment": "webshop vor ALB",
  "Enabled": true,
  "Origins": { "Quantity": 1, "Items": [ {
    "Id": "alb-webshop",
    "DomainName": "$ALB_DNS",
    "CustomHeaders": { "Quantity": 1, "Items": [
      { "HeaderName": "X-Origin-Verify", "HeaderValue": "$GEHEIM" } ] },
    "CustomOriginConfig": {
      "HTTPPort": 80, "HTTPSPort": 443, "OriginProtocolPolicy": "http-only" }
  } ] },
  "DefaultCacheBehavior": {
    "TargetOriginId": "alb-webshop",
    "ViewerProtocolPolicy": "redirect-to-https",
    "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
    "OriginRequestPolicyId": "216adef6-5c7f-47e4-b989-5492eafa07d3",
    "AllowedMethods": {
      "Quantity": 7, "Items": ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"],
      "CachedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"] } }
  }
}
EOF
DIST_ID=$(aws cloudfront create-distribution --distribution-config file://dist-alb.json \
  --query Distribution.Id --output text)
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)
aws cloudfront wait distribution-deployed --id $DIST_ID

# 3. ALB: nur Anfragen mit dem Header weiterleiten, sonst 403
#    Meldung PriorityInUse: andere Zahl bei --priority nehmen
RULE_ARN=$(aws elbv2 create-rule --listener-arn $LISTENER --priority 1 \
  --conditions "[{\"Field\":\"http-header\",\"HttpHeaderConfig\":{\"HttpHeaderName\":\"X-Origin-Verify\",\"Values\":[\"$GEHEIM\"]}}]" \
  --actions Type=forward,TargetGroupArn=$TG_ARN \
  --query 'Rules[0].RuleArn' --output text)
aws elbv2 modify-listener --listener-arn $LISTENER \
  --default-actions 'Type=fixed-response,FixedResponseConfig={StatusCode=403,ContentType=text/plain,MessageBody=Access denied}'

# 4. Security Group: nur noch CloudFront
CF_PL=$(aws ec2 describe-managed-prefix-lists \
  --filters Name=prefix-list-name,Values=com.amazonaws.global.cloudfront.origin-facing \
  --query 'PrefixLists[0].PrefixListId' --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG \
  --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,PrefixListIds=[{PrefixListId=$CF_PL}]"
aws ec2 revoke-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0
```

## Prüfen, ob es geht
```bash
curl -s -o /dev/null -w '%{http_code}\n' https://$DIST_DOMAIN/
curl -s -m 10 -o /dev/null -w '%{http_code}\n' http://$ALB_DNS/
```
Erwartet: `200` über CloudFront, `000` (Zeitüberschreitung) direkt auf den ALB.

## Typische Fehler
- `504` → Security Group des ALB lässt CloudFront nicht herein, oder der ALB ist `internal`.
- `502` → Protocol steht auf HTTPS, aber der ALB hat kein Zertifikat, das zum Namen passt. **HTTP only** nehmen.
- `403 Access denied` über CloudFront → Header-Wert in CloudFront und in der ALB-Regel ist verschieden.
- Security-Group-Regel wird abgelehnt → die Prefix List zählt als 55 Regeln, erlaubt sind normalerweise 60. Eigene Security Group nur dafür anlegen.
- Login oder Warenkorb geht nicht → Cookies kommen nicht an. Origin request policy **AllViewer** setzen.

## Aufräumen
```bash
# 1. ALB wieder normal
aws elbv2 modify-listener --listener-arn $LISTENER \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN
aws elbv2 delete-rule --rule-arn $RULE_ARN
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 revoke-security-group-ingress --group-id $ALB_SG \
  --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,PrefixListIds=[{PrefixListId=$CF_PL}]"

# 2. Distribution ausschalten, warten, löschen
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig \
  | jq '.Enabled = false' > aus.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG --distribution-config file://aus.json
aws cloudfront wait distribution-deployed --id $DIST_ID
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront delete-distribution --id $DIST_ID --if-match $ETAG
```
Danach den ALB löschen, falls er nur für die Übung war.

## Mehr dazu
- AWS: [Zugriff auf den ALB einschränken](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
- AWS: [VPC Origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) (ALB im privaten Subnetz)
- [Eigene Domain mit Zertifikat](eigene-domain-mit-acm-zertifikat.md)
- [403 und 504 finden](fehlersuche-403-und-504.md)
