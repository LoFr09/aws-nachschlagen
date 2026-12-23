[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Network Load Balancer für TCP anlegen

**Dienst:** Elastic Load Balancing · **Stichwörter:** network load balancer, nlb, tcp, layer 4, feste ip, elastic ip, cross-zone, client ip, create-load-balancer type network, target group tcp

## Ziel
Ein NLB nimmt TCP-Verbindungen auf Port 80 an und verteilt sie auf zwei Instanzen. Nimm ihn für TCP ohne HTTP oder wenn du feste IPs brauchst. Für Webseiten mit Pfad- oder Host-Regeln: [ALB](alb-mit-target-group-anlegen.md).

## Voraussetzungen
- VPC `firma-vpc` mit `firma-public-a` und `firma-public-b`: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Je eine Webserver-Instanz pro AZ mit Security Group `web-sg`, Name-Tags `web-1` und `web-2`: [../ec2/webserver-mit-user-data-und-imdsv2.md](../ec2/webserver-mit-user-data-und-imdsv2.md)

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group**: `nlb-sg`, `firma-vpc`, eingehend TCP 80 von `0.0.0.0/0`.
2. `web-sg` → **Edit inbound rules**: TCP 80, Source `nlb-sg`.
3. **Target Groups** → **Create target group**: **Instances**, Name `tcp-tg`, Protokoll **TCP**, Port `80`, `firma-vpc` → **Next**.
4. Beide Instanzen markieren → **Include as pending below** → **Create target group**.
5. **Load Balancers** → **Create load balancer** → **Network Load Balancer** → **Create**.
6. Name `tcp-nlb`, **Internet-facing**, `firma-vpc`, beide öffentlichen Subnetze.
7. **Security groups:** `nlb-sg`. Nicht weglassen, das geht später nicht mehr.
8. Listener **TCP** `80` → `tcp-tg` → **Create load balancer**.

## Schritte mit der CLI
```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PUB_A=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-public-a \
  --query 'Subnets[0].SubnetId' --output text)
PUB_B=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-public-b \
  --query 'Subnets[0].SubnetId' --output text)
WEB_SG=$(aws ec2 describe-security-groups \
  --filters Name=group-name,Values=web-sg Name=vpc-id,Values="$VPC_ID" \
  --query 'SecurityGroups[0].GroupId' --output text)
ID_1=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=web-1 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
ID_2=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=web-2 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

# Security Group des NLB, Instanzen erlauben nur den NLB
NLB_SG=$(aws ec2 create-security-group --group-name nlb-sg \
  --description "NLB TCP 80" --vpc-id "$VPC_ID" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$NLB_SG" \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 80 --source-group "$NLB_SG"

# Target Group
TG_ARN=$(aws elbv2 create-target-group --name tcp-tg --protocol TCP --port 80 \
  --vpc-id "$VPC_ID" --target-type instance --health-check-protocol TCP \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 register-targets --target-group-arn "$TG_ARN" --targets Id="$ID_1" Id="$ID_2"

# NLB und Listener
NLB_ARN=$(aws elbv2 create-load-balancer --name tcp-nlb --type network \
  --scheme internet-facing --subnets "$PUB_A" "$PUB_B" --security-groups "$NLB_SG" \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
aws elbv2 wait load-balancer-available --load-balancer-arns "$NLB_ARN"
aws elbv2 create-listener --load-balancer-arn "$NLB_ARN" --protocol TCP --port 80 \
  --default-actions Type=forward,TargetGroupArn="$TG_ARN"
```
**Nur wenn feste IPs verlangt sind:** vor dem NLB zwei Elastic IPs holen und bei `create-load-balancer` die Option `--subnets …` ersetzen.
```bash
EIP_A=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
EIP_B=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
# statt --subnets:
# --subnet-mappings SubnetId=$PUB_A,AllocationId=$EIP_A SubnetId=$PUB_B,AllocationId=$EIP_B
```

## Prüfen, ob es geht
```bash
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output text
NLB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$NLB_ARN" \
  --query 'LoadBalancers[0].DNSName' --output text)
curl -s "http://$NLB_DNS/"
```
Erwartet: beide Ziele `healthy`, dann die Startseite. Nach dem Anlegen dauert es einige Minuten.

## Typische Fehler
- Ziele `unhealthy` → `web-sg` muss `nlb-sg` erlauben.
- Security Group lässt sich nicht hinzufügen → NLB wurde ohne angelegt, neu anlegen.
- Ein Ziel bekommt viel mehr Anfragen → Cross-Zone einschalten: `aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$NLB_ARN" --attributes Key=load_balancing.cross_zone.enabled,Value=true`.
- Pfad-Regeln fehlen → NLB kennt kein HTTP, ALB nehmen.

## Aufräumen
Der NLB kostet, solange er existiert.
```bash
aws elbv2 delete-load-balancer --load-balancer-arn "$NLB_ARN"
aws elbv2 wait load-balancers-deleted --load-balancer-arns "$NLB_ARN"
aws elbv2 delete-target-group --target-group-arn "$TG_ARN"
aws ec2 revoke-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 80 --source-group "$NLB_SG"
# Bei DependencyViolation kurz warten und wiederholen
aws ec2 delete-security-group --group-id "$NLB_SG"
```
Elastic IPs kosten auch ohne NLB. Freigeben: `aws ec2 release-address --allocation-id "$EIP_A"`, ebenso `$EIP_B`.

## Mehr dazu
- [AWS: Network Load Balancer anlegen](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/create-network-load-balancer.html)
- [AWS: Security Groups beim NLB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-security-groups.html)
