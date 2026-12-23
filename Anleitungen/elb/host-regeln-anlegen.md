[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ALB: Anfragen nach Hostname verteilen

**Dienst:** Elastic Load Balancing · **Stichwörter:** host-header, host regel, host based routing, subdomain, mehrere domains, ein load balancer, listener rule, create-rule, wildcard

## Ziel
`shop.example.com` geht an `shop-tg`, alle anderen Namen an die Standard-Gruppe.

## Voraussetzungen
- ALB `web-alb` mit Listener: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)
- Eine laufende Instanz mit Name-Tag `shop-1` auf Port 80. Ihre Security Group erlaubt Port 80 von `alb-sg`.
- Nur für echte Aufrufe: [DNS-Eintrag auf den ALB](../route53/alias-auf-alb-oder-cloudfront.md). Der Test unten geht ohne.

## Schritte in der Konsole
1. EC2 → **Target Groups** → **Create target group**: **Instances**, `shop-tg`, HTTP `80`, `firma-vpc` → **Next**.
2. `shop-1` markieren → **Include as pending below** → **Create target group**.
3. **Load Balancers** → `web-alb` → **Listeners and rules** → `HTTP:80` anklicken. Mit HTTPS stattdessen `HTTPS:443`.
4. **Add rule**, Name `shop`.
5. **Add condition** → **Host header** → `shop.example.com` → **Confirm**.
6. **Forward to target groups** → `shop-tg`.
7. **Priority** `20` → **Next** → **Add rule**.

## Schritte mit der CLI
```bash
PORT=80   # bei HTTPS: 443
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
SHOP_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=shop-1 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
LISTENER=$(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query "Listeners[?Port==\`$PORT\`].ListenerArn | [0]" --output text)

SHOP_TG=$(aws elbv2 create-target-group --name shop-tg --protocol HTTP --port 80 \
  --vpc-id "$VPC_ID" --target-type instance \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 register-targets --target-group-arn "$SHOP_TG" --targets Id="$SHOP_ID"

SHOP_RULE=$(aws elbv2 create-rule --listener-arn "$LISTENER" --priority 20 \
  --conditions Field=host-header,Values=shop.example.com \
  --actions Type=forward,TargetGroupArn="$SHOP_TG" \
  --query 'Rules[0].RuleArn' --output text)
```

## Prüfen, ob es geht
Ohne DNS, der Name wird mitgeschickt:
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
curl -s -H "Host: shop.example.com" "http://$ALB_DNS/"
curl -s "http://$ALB_DNS/"
```
Erwartet: zuerst die Shop-Seite, dann die normale Startseite. Mit HTTPS: `curl -sk -H "Host: shop.example.com" "https://$ALB_DNS/"`.

## Typische Fehler
- Regel wirkt nur bei HTTP → Regel auch beim Listener 443 anlegen.
- `*.example.com` trifft `example.com` nicht → beide Werte eintragen.
- Shop kommt nicht → eine Regel mit kleinerer Zahl passt zuerst, Priorität ändern.
- Zertifikatswarnung bei HTTPS → [weiteres Zertifikat hinzufügen](mehrere-zertifikate-mit-sni.md).
- 503 → `shop-tg` ist leer, Ziel registrieren.

## Aufräumen
```bash
aws elbv2 delete-rule --rule-arn "$SHOP_RULE"
aws elbv2 delete-target-group --target-group-arn "$SHOP_TG"
```

## Mehr dazu
- [AWS: Bedingungen für Regeln](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html)
- [AWS: Regel hinzufügen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/add-rule.html)
- [Nach Pfad verteilen](pfad-regeln-anlegen.md)
