[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Application Load Balancer mit Target Group und HTTP-Listener anlegen

**Dienst:** Elastic Load Balancing · **Stichwörter:** alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung

## Ziel
Ein öffentlicher ALB in zwei Availability Zones, der HTTP auf Port 80 an eine Target Group mit Webservern weiterleitet. Beim mehrmaligen Neuladen erscheinen verschiedene Instance-IDs.

## Voraussetzungen
- VPC mit **zwei öffentlichen Subnetzen in zwei verschiedenen AZs** (`10.0.1.0/24`, `10.0.2.0/24`): [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Zwei Security Groups: `alb-sg` (80 und 443 von überall) und `web-sg` (80 nur von `alb-sg`): [../ec2/security-group-webserver-ohne-ssh.md](../ec2/security-group-webserver-ohne-ssh.md)
- Webserver, die einzeln funktionieren: [../ec2/webserver-mit-user-data-und-imdsv2.md](../ec2/webserver-mit-user-data-und-imdsv2.md). Mit Auto Scaling registriert die Gruppe die Instanzen selbst: [../auto-scaling/asg-mit-launch-template-hinter-alb.md](../auto-scaling/asg-mit-launch-template-hinter-alb.md)

## Schritte in der Konsole
**Target Group zuerst:**
1. EC2 → Load Balancing → **Target Groups** → **Create target group**.
2. **Choose a target type:** Instances. **Name:** `web-tg`. **Protocol/Port:** HTTP 80. **VPC:** eigene VPC.
3. **Health checks:** Protocol HTTP, **Health check path** `/`.
4. **Next** → bei **Register targets** die Instanzen wählen → **Include as pending below** → **Create target group**. (Mit Auto Scaling hier niemanden registrieren.)

**Dann der Load Balancer:**
5. EC2 → **Load Balancers** → **Create load balancer** → **Application Load Balancer** → **Create**.
6. **Name:** `web-alb`. **Scheme:** Internet-facing. **IP address type:** IPv4.
7. **Network mapping:** eigene VPC, zwei AZs ankreuzen und je das **öffentliche** Subnet wählen.
8. **Security groups:** `default` entfernen, `alb-sg` wählen.
9. **Listeners and routing:** HTTP 80 → Default action Forward to `web-tg`.
10. **Create load balancer**. Warten, bis State `Active`. Den **DNS name** kopieren und mit `http://` aufrufen.

## Schritte mit der CLI
```bash
# Target Group
TG_ARN=$(aws elbv2 create-target-group --name web-tg \
  --protocol HTTP --port 80 --vpc-id "$VPC_ID" --target-type instance \
  --health-check-protocol HTTP --health-check-path / --matcher HttpCode=200 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Einzelne Instanzen registrieren (entfällt mit Auto Scaling Group)
aws elbv2 register-targets --target-group-arn "$TG_ARN" \
  --targets Id="$INSTANCE_A" Id="$INSTANCE_B"

# Load Balancer in zwei öffentlichen Subnetzen
ALB_ARN=$(aws elbv2 create-load-balancer --name web-alb \
  --type application --scheme internet-facing --ip-address-type ipv4 \
  --subnets "$PUB_A" "$PUB_B" --security-groups "$ALB_SG" \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
aws elbv2 wait load-balancer-available --load-balancer-arns "$ALB_ARN"

# Listener HTTP 80 → Target Group
LISTENER_HTTP=$(aws elbv2 create-listener --load-balancer-arn "$ALB_ARN" \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn="$TG_ARN" \
  --query 'Listeners[0].ListenerArn' --output text)

ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" \
  --query 'LoadBalancers[0].DNSName' --output text)
echo "http://$ALB_DNS"
```

## Prüfen, ob es geht
```bash
# Ziele gesund?
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason]' --output table

# Mehrmals aufrufen: es müssen verschiedene Instance-IDs erscheinen
for i in 1 2 3 4 5 6; do curl -s "http://$ALB_DNS" | grep -o 'i-[0-9a-f]*'; done
```
Erwartet: alle Ziele `healthy`, mindestens zwei verschiedene IDs. Die Instanzen direkt über ihre IP sind nicht erreichbar, wenn `web-sg` nur `alb-sg` als Quelle erlaubt. Das ist gewollt.

## Typische Fehler
- Assistent meldet, ein zweites Subnet fehle → ALB braucht Subnetze in mindestens zwei AZs. Oft liegt die Ursache in der Auto Scaling Group, die nur ein Subnet hat → beide Subnetze in VPC und ASG.
- DNS-Name beginnt mit `internal-` und ist von aussen nicht erreichbar → Scheme `internal` gewählt. Das lässt sich nicht ändern → ALB löschen und neu mit `internet-facing`.
- `502 Bad Gateway` oder `503` → keine Ziele registriert, Ziele nicht gesund oder sie antworten nicht → [health-check-einstellen-und-fehler-finden.md](health-check-einstellen-und-fehler-finden.md).
- Browser lädt endlos → `alb-sg` erlaubt Port 80 nicht oder ALB hat die `default`-Gruppe → Security Group am ALB prüfen.
- Ziele `unhealthy` mit `Target.Timeout` → `web-sg` erlaubt Port 80 nicht von `alb-sg`.
- Ziele `unhealthy` mit `Target.ResponseCodeMismatch` und Code 403 → Apache ohne `index.html`.
- Immer dieselbe Instance-ID → nur ein Ziel gesund, oder Browser-Cache → mit `curl` testen, Target Health prüfen.

## Aufräumen
Reihenfolge: Auto Scaling Group (falls vorhanden) → Load Balancer (löscht die Listener mit) → warten → Target Group → Security Groups.
```bash
aws elbv2 delete-load-balancer --load-balancer-arn "$ALB_ARN"
aws elbv2 wait load-balancers-deleted --load-balancer-arns "$ALB_ARN"
aws elbv2 delete-target-group --target-group-arn "$TG_ARN"
```
Die Security Group des ALB lässt sich erst löschen, wenn seine Netzwerkschnittstellen weg sind. Scheitert es, eine Minute warten und noch einmal.

## Passende Policys
- [../../Policy/grundlagen/service-linked-rollen.md](../../Policy/grundlagen/service-linked-rollen.md)
- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
