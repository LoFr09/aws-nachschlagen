[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service mit 2 Tasks in 2 AZ hinter einem ALB (Target Type ip)

**Dienst:** ECS · **Stichwörter:** ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener

## Ziel

Der Service `webshop-api` im Cluster `webshop-cluster` hält 2 Tasks am Laufen, je einen pro AZ. Ein internet-facing ALB `webshop-alb` verteilt HTTP auf Port 80 an die Tasks. Die Tasks nehmen nur Verkehr vom ALB an.

## Voraussetzungen

- VPC mit zwei öffentlichen Subnetzen in zwei AZ, siehe [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md). Hier der Weg ohne NAT: Tasks in den öffentlichen Subnetzen mit öffentlicher IP.
- Cluster und Task Definition, siehe [cluster-und-task-definition-fargate.md](cluster-und-task-definition-fargate.md). Container-Name `webshop`, Port 80.

## Schritte in der Konsole

1. **Security Groups** (EC2- oder VPC-Konsole):
   - `webshop-alb-sg`: Inbound HTTP 80 von `0.0.0.0/0`.
   - `webshop-task-sg`: Inbound HTTP 80, Quelle = Security Group `webshop-alb-sg` (nicht eine IP).
2. **Target Group** (EC2-Konsole, Target Groups, Create): Target type **IP addresses**, Name `webshop-tg`, Protokoll HTTP, Port 80, deine VPC, Health check path `/`. Keine Ziele registrieren, das macht ECS.
3. **Load Balancer**: Application Load Balancer, Name `webshop-alb`, Scheme **Internet-facing**, deine VPC, beide öffentlichen Subnetze, SG `webshop-alb-sg`, Listener HTTP 80 → forward an `webshop-tg`.
4. **Service** (ECS-Konsole, Cluster `webshop-cluster`, Services, Create):
   - Compute: Launch type FARGATE
   - Task definition family `webshop-api`, neueste Revision
   - Service name `webshop-api`, Desired tasks `2`
   - Networking: deine VPC, **beide** öffentlichen Subnetze, SG `webshop-task-sg` (Default-SG entfernen), Public IP **an**
   - Load balancing: Application Load Balancer, **bestehenden** ALB `webshop-alb` wählen, bestehenden Listener HTTP:80, **bestehende** Target Group `webshop-tg`, Container `webshop 80:80`
5. **Create**. Die Konsole baut den Service über einen CloudFormation-Stack. Den Status im Service unter Deployments und Events verfolgen.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
# Aus der VPC-Anleitung: VPC_ID, PUB_A, PUB_B

# 1. Security Groups
ALB_SG=$(aws ec2 create-security-group --group-name webshop-alb-sg \
  --description "ALB webshop" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0

TASK_SG=$(aws ec2 create-security-group --group-name webshop-task-sg \
  --description "Tasks webshop" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $TASK_SG --protocol tcp --port 80 --source-group $ALB_SG

# 2. Target Group mit Target Type ip (Fargate-Tasks haben eine eigene ENI mit IP)
TG_ARN=$(aws elbv2 create-target-group --name webshop-tg --protocol HTTP --port 80 \
  --vpc-id $VPC_ID --target-type ip --health-check-path / \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# 3. ALB internet-facing (Scheme lässt sich später nicht ändern)
ALB_ARN=$(aws elbv2 create-load-balancer --name webshop-alb --type application \
  --scheme internet-facing --subnets $PUB_A $PUB_B --security-groups $ALB_SG \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

# 4. Listener HTTP 80 -> Target Group
aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN

# 5. Service: 2 Tasks, beide Subnetze, öffentliche IP, an die Target Group gehängt
aws ecs create-service --cluster webshop-cluster --service-name webshop-api \
  --task-definition webshop-api --desired-count 2 --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$PUB_A,$PUB_B],securityGroups=[$TASK_SG],assignPublicIp=ENABLED}" \
  --load-balancers targetGroupArn=$TG_ARN,containerName=webshop,containerPort=80 \
  --health-check-grace-period-seconds 60

# 6. Warten, bis der Service stabil ist
aws ecs wait services-stable --cluster webshop-cluster --services webshop-api
```

## Prüfen, ob es geht

```bash
# Service: 2 laufen, 2 gewünscht
aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].{Running:runningCount,Desired:desiredCount,Status:status}'

# Targets healthy, je eines pro AZ
aws elbv2 describe-target-health --target-group-arn $TG_ARN \
  --query 'TargetHealthDescriptions[].{IP:Target.Id,AZ:Target.AvailabilityZone,State:TargetHealth.State}' --output table

# ALB: internet-facing, active, DNS-Name
aws elbv2 describe-load-balancers --names webshop-alb \
  --query 'LoadBalancers[0].{Scheme:Scheme,State:State.Code,DNS:DNSName}'

# Aufruf von aussen
curl -s http://$(aws elbv2 describe-load-balancers --names webshop-alb --query 'LoadBalancers[0].DNSName' --output text)/
```

Erwartet: Running 2, zwei Targets `healthy` in zwei verschiedenen AZ, Scheme `internet-facing`, und `curl` liefert deine Seite.

## Typische Fehler

- Target Group mit Target type `instance` angelegt → Fargate-Tasks lassen sich nicht registrieren → Target Group mit `ip` neu anlegen.
- ALB-DNS beginnt mit `internal-` und ist von aussen nicht erreichbar → Scheme `internal` gewählt → ALB löschen und mit `internet-facing` neu bauen.
- Tasks hängen beim Start oder stoppen mit Pull-Fehler → öffentliche Subnetze ohne `assignPublicIp=ENABLED` und ohne NAT → Public IP einschalten oder private Subnetze mit NAT nehmen.
- Targets `unhealthy` → Task-SG lässt Port 80 vom ALB nicht zu, oder Health-Check-Pfad liefert keinen 200er → SG-Regel mit Quelle ALB-SG prüfen, Pfad prüfen.
- Nur eine AZ belegt → nur ein Subnetz im Service angegeben → beide Subnetze angeben.
- In der Konsole entsteht eine zweite Target Group → «Create new» statt der bestehenden gewählt → bestehende Target Group auswählen.
- Service-Erstellung in der Konsole scheitert, danach blockiert ein CloudFormation-Stack den Namen → in CloudFormation den fehlgeschlagenen Stack löschen, dann neu erstellen.
- `TaskDefinition is inactive` → Task Definition fehlt oder deregistriert → zuerst registrieren.

## Aufräumen

1. Service löschen, `--force` erlaubt das auch ohne vorheriges Herunterskalieren auf 0: `aws ecs delete-service --cluster webshop-cluster --service webshop-api --force`
2. Warten: `aws ecs wait services-inactive --cluster webshop-cluster --services webshop-api`
3. Listener und ALB löschen (`aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN` löscht die Listener mit).
4. Target Group löschen: `aws elbv2 delete-target-group --target-group-arn $TG_ARN` (geht erst, wenn kein Listener mehr darauf zeigt).
5. Security Groups löschen: zuerst `webshop-task-sg`, dann `webshop-alb-sg` (`aws ec2 delete-security-group --group-id ...`). Die ENIs der Tasks müssen weg sein, sonst ist die SG noch in Benutzung.
6. Danach Cluster und Task Definition, siehe [cluster-und-task-definition-fargate.md](cluster-und-task-definition-fargate.md). Bei einem über die Konsole erstellten Service auch den CloudFormation-Stack prüfen.

## Passende Policys

- [ECS Task Execution Role](../../Policy/ecs/ecs-task-execution-role.md)
- [ECS Service deployen](../../Policy/ecs/ecs-service-deployen.md)
- [Security Groups in einer VPC](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
