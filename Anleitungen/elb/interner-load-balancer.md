[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Internen Application Load Balancer anlegen

**Dienst:** Elastic Load Balancing · **Stichwörter:** internal load balancer, interner alb, scheme internal, private subnetze, backend, app tier, mehrschichtige architektur, nicht aus dem internet erreichbar

## Ziel
Der ALB `app-alb` verteilt Anfragen vom Webserver an die Anwendungsserver. Aus dem Internet ist er nicht erreichbar.

## Voraussetzungen
- VPC `firma-vpc` mit `firma-private-a` und `firma-private-b`: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Webserver mit Security Group `web-sg` und SSM-Zugang.
- Eine Anwendungsinstanz mit Name-Tag `app-1` in einem privaten Subnetz, antwortet auf Port 80: [../ec2/webserver-im-privaten-subnetz-ohne-internet.md](../ec2/webserver-im-privaten-subnetz-ohne-internet.md)

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group**: `app-alb-sg`, `firma-vpc`, eingehend HTTP 80, Source `web-sg`.
2. Security Group von `app-1` → **Edit inbound rules**: HTTP 80, Source `app-alb-sg`.
3. **Target Groups** → **Create target group**: **Instances**, `app-tg`, HTTP `80`, `firma-vpc` → **Next**.
4. `app-1` → **Include as pending below** → **Create target group**.
5. **Load Balancers** → **Create load balancer** → **Application Load Balancer** → **Create**.
6. Name `app-alb`, Scheme **Internal** (später nicht änderbar).
7. `firma-vpc`, `firma-private-a` und `firma-private-b`, Security Group `app-alb-sg`.
8. Listener HTTP `80` → `app-tg` → **Create load balancer**.

## Schritte mit der CLI
```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PRIV_A=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-private-a \
  --query 'Subnets[0].SubnetId' --output text)
PRIV_B=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-private-b \
  --query 'Subnets[0].SubnetId' --output text)
WEB_SG=$(aws ec2 describe-security-groups \
  --filters Name=group-name,Values=web-sg Name=vpc-id,Values="$VPC_ID" \
  --query 'SecurityGroups[0].GroupId' --output text)
read -r APP_ID APP_SG <<< "$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=app-1 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].[InstanceId,SecurityGroups[0].GroupId]' --output text)"

# Security Groups: web-sg → app-alb-sg → App
APP_ALB_SG=$(aws ec2 create-security-group --group-name app-alb-sg \
  --description "Interner ALB" --vpc-id "$VPC_ID" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$APP_ALB_SG" \
  --protocol tcp --port 80 --source-group "$WEB_SG"
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 80 --source-group "$APP_ALB_SG"

# Target Group
APP_TG=$(aws elbv2 create-target-group --name app-tg --protocol HTTP --port 80 \
  --vpc-id "$VPC_ID" --target-type instance \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 register-targets --target-group-arn "$APP_TG" --targets Id="$APP_ID"

# Interner ALB und Listener
APP_ALB=$(aws elbv2 create-load-balancer --name app-alb --type application \
  --scheme internal --subnets "$PRIV_A" "$PRIV_B" --security-groups "$APP_ALB_SG" \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
aws elbv2 wait load-balancer-available --load-balancer-arns "$APP_ALB"
aws elbv2 create-listener --load-balancer-arn "$APP_ALB" --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn="$APP_TG"
```

## Prüfen, ob es geht
```bash
aws elbv2 describe-target-health --target-group-arn "$APP_TG" \
  --query 'TargetHealthDescriptions[].TargetHealth.State' --output text
aws elbv2 describe-load-balancers --load-balancer-arns "$APP_ALB" \
  --query 'LoadBalancers[0].[Scheme,DNSName]' --output text
```
Erwartet: `healthy`, `internal` und ein DNS-Name mit `internal-` am Anfang.

Dann auf dem Webserver (Session Manager): `curl http://DNS-NAME/`. Erwartet: Antwort der Anwendung. Vom eigenen Rechner aus muss derselbe Aufruf scheitern.

## Typische Fehler
- Timeout vom Webserver → `app-alb-sg` muss `web-sg` erlauben.
- Ziel `unhealthy` → Security Group der App muss `app-alb-sg` erlauben.
- Aus Versehen Internet-facing → ALB löschen und neu anlegen.
- ALB lässt sich nicht anlegen → zweites Subnetz in einer anderen AZ wählen.

## Aufräumen
Der ALB kostet, solange er existiert.
```bash
aws elbv2 delete-load-balancer --load-balancer-arn "$APP_ALB"
aws elbv2 wait load-balancers-deleted --load-balancer-arns "$APP_ALB"
aws elbv2 delete-target-group --target-group-arn "$APP_TG"
aws ec2 revoke-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 80 --source-group "$APP_ALB_SG"
# Bei DependencyViolation kurz warten und wiederholen
aws ec2 delete-security-group --group-id "$APP_ALB_SG"
```

## Mehr dazu
- [AWS: Application Load Balancer anlegen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)
- [AWS: Internal und Internet-facing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)
- [Security Groups mit Referenz](../vpc/security-groups-mit-sg-referenz.md)
