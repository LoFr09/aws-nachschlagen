[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auto Scaling Group mit Launch Template hinter einem ALB

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung

## Ziel
Eine Auto Scaling Group (z. B. Minimum 1, Maximum 4, gewünscht 2) über zwei Availability Zones, die ihre Instanzen aus dem Launch Template startet, selbst in der Target Group des ALB registriert und kaputte Instanzen anhand des ELB-Health-Checks ersetzt.

## Voraussetzungen
Von unten nach oben bauen und nach jedem Schritt prüfen:
1. Netz: zwei öffentliche Subnetze in zwei AZs, Internet Gateway, Route `0.0.0.0/0`, **automatische öffentliche IP** an beiden Subnetzen (oder im Launch Template): [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
2. Security Groups `alb-sg` und `web-sg`: [../ec2/security-group-webserver-ohne-ssh.md](../ec2/security-group-webserver-ohne-ssh.md)
3. Launch Template `web-lt` **mit** Security Group, Instance Profile, IMDSv2 und User Data, die die Instance-ID in `index.html` schreibt: [../ec2/launch-template-anlegen.md](../ec2/launch-template-anlegen.md)
4. Eine Testinstanz aus dem Template zeigt im Browser ihre ID. Erst dann weiter.
5. ALB mit Target Group `web-tg` und Listener, aber **ohne** registrierte Instanzen: [../elb/alb-mit-target-group-anlegen.md](../elb/alb-mit-target-group-anlegen.md)

## Schritte in der Konsole
1. EC2 → Auto Scaling → **Auto Scaling Groups** → **Create Auto Scaling group**.
2. **Name:** `web-asg`. **Launch template:** `web-lt`, Version `Latest` oder `Default` → **Next**.
3. **Network:** eigene VPC, unter **Availability Zones and subnets** beide öffentlichen Subnetze wählen → **Next**.
4. **Load balancing:** «Attach to an existing load balancer» → aus den Target Groups `web-tg` wählen.
5. **Health checks:** Elastic Load Balancing health checks einschalten. **Health check grace period:** z. B. `300` Sekunden, damit User Data fertig wird. Gruppenmetriken in CloudWatch einschalten (Monitoring) → **Next**.
6. **Group size:** Desired `2`, Min `1`, Max `4`. **Scaling:** hier «No scaling policies» oder direkt Target Tracking, siehe [target-tracking-cpu.md](target-tracking-cpu.md) → **Next**.
7. Notifications überspringen, Tag `Name` = `web-asg` (wird an die Instanzen weitergegeben) → **Create Auto Scaling group**.

## Schritte mit der CLI
```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --launch-template "LaunchTemplateName=web-lt,Version=\$Latest" \
  --min-size 1 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$PUB_A,$PUB_B" \
  --target-group-arns "$TG_ARN" \
  --health-check-type ELB --health-check-grace-period 300 \
  --tags "Key=Name,Value=web-asg,PropagateAtLaunch=true"

# Gruppenmetriken (GroupInServiceInstances usw.) nach CloudWatch schicken.
# Ohne diesen Schritt gibt es diese Metriken nicht.
aws autoscaling enable-metrics-collection --auto-scaling-group-name web-asg \
  --granularity "1Minute"
```
`--vpc-zone-identifier` ist **ein** Text mit Komma, ohne Leerzeichen. `\$Latest` ist geschützt, damit die Shell `$Latest` nicht ersetzt.

Nachträglich an die Target Group hängen oder Health-Check-Typ ändern:
```bash
aws autoscaling attach-traffic-sources --auto-scaling-group-name web-asg \
  --traffic-sources "Identifier=$TG_ARN,Type=elbv2"
aws autoscaling update-auto-scaling-group --auto-scaling-group-name web-asg \
  --health-check-type ELB --health-check-grace-period 300
```

## Prüfen, ob es geht
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].{Min:MinSize,Max:MaxSize,Desired:DesiredCapacity,HC:HealthCheckType,Subnets:VPCZoneIdentifier,TG:TargetGroupARNs,Instanzen:Instances[].[InstanceId,AvailabilityZone,LifecycleState,HealthStatus]}'

aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output text

for i in 1 2 3 4 5 6; do curl -s "http://$ALB_DNS" | grep -o 'i-[0-9a-f]*'; done
```
Erwartet: zwei Instanzen `InService` in **zwei verschiedenen AZs**, `HC` = `ELB`, beide Ziele `healthy`, beim Aufruf zwei verschiedene Instance-IDs.

Selbstheilung testen: eine Instanz beenden. Die Gruppe startet nach kurzer Zeit eine neue.
```bash
EINE_ID=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId' --output text)
aws ec2 terminate-instances --instance-ids "$EINE_ID"
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 3 \
  --query 'Activities[].[StatusCode,Description]' --output text
```

## Typische Fehler
- ALB-Assistent verlangt ein zweites Subnet → ASG steht nur in einer AZ → beide Subnetze in `--vpc-zone-identifier`.
- Instanzen starten, Webserver fehlt → keine öffentliche IP (und kein NAT Gateway), `dnf install` scheitert → Public IP im Subnet oder Template einschalten, Instanzen ersetzen lassen.
- Seite lädt endlos → Instanzen in der `default`-Security-Group, weil das Launch Template keine Gruppe hat → neue Template-Version mit `web-sg`, dann [instance-refresh.md](instance-refresh.md).
- Ziele `unhealthy` mit 403 → User Data schreibt die Instance-ID nicht nach `/var/www/html/index.html`.
- Instanzen werden immer wieder ersetzt → ELB-Health-Check schlägt fehl, oder Grace Period zu kurz → Ursache in [../elb/health-check-einstellen-und-fehler-finden.md](../elb/health-check-einstellen-und-fehler-finden.md) suchen.
- Kaputter Webserver wird nicht ersetzt → Health-Check-Typ steht auf `EC2` → auf `ELB` stellen.
- Scaling Policy auf Gruppenmetriken reagiert nie → Gruppenmetriken nicht aktiviert → `enable-metrics-collection`.
- Fehler zur Launch Configuration → Launch Configurations sind abgekündigt → immer Launch Template.

## Aufräumen
Reihenfolge: ASG (beendet ihre Instanzen) → ALB → Target Group → Launch Template → Security Groups → Rolle.
```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name web-asg --force-delete
# Warten, bis die Gruppe weg ist (leere Liste)
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[].Status' --output text
```
`--force-delete` beendet die Instanzen mit. Ohne die Option musst du die Gruppe zuerst auf 0 setzen (`update-auto-scaling-group --min-size 0 --max-size 0 --desired-capacity 0`). Danach ALB und Target Group wie in [../elb/alb-mit-target-group-anlegen.md](../elb/alb-mit-target-group-anlegen.md).

## Passende Policys
- [../../Policy/grundlagen/service-linked-rollen.md](../../Policy/grundlagen/service-linked-rollen.md)
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
- [../../Policy/cloudwatch/cloudwatch-alarme.md](../../Policy/cloudwatch/cloudwatch-alarme.md)
