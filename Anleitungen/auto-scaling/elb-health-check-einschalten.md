[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ELB Health Check in der Auto Scaling Group einschalten

**Dienst:** EC2 Auto Scaling · **Stichwörter:** health check type, elb health check, health-check-type ELB, grace period, unhealthy instanz ersetzen, webserver abgestürzt, selbstheilung

## Ziel
Die Gruppe `web-asg` ersetzt eine Instanz auch dann, wenn nur der Webserver abgestürzt ist. Ohne diese Einstellung zählt nur, ob die Maschine läuft.

## Voraussetzungen
- `web-asg` hängt an der Target Group `web-tg`: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)
- Alle Ziele sind `healthy`. Sonst ersetzt die Gruppe sofort alles.

## Schritte in der Konsole
1. EC2 → **Target Groups** → `web-tg` → Tab **Targets**: alle `healthy`?
2. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Details**.
3. **Health checks** → **Edit**.
4. **Turn on Elastic Load Balancing health checks** ankreuzen.
5. **Health check grace period** (Schonzeit nach dem Start) `300`. Sie muss länger sein, als das User-Data-Skript braucht.
6. **Update**.

## Schritte mit der CLI
```bash
TG_ARN=$(aws elbv2 describe-target-groups --names web-tg \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Alle Ziele healthy?
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output text

# Einschalten
aws autoscaling update-auto-scaling-group --auto-scaling-group-name web-asg \
  --health-check-type ELB --health-check-grace-period 300
```

## Prüfen, ob es geht
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].[HealthCheckType,HealthCheckGracePeriod]' --output text
```
Erwartet: `ELB 300`.

Test: Webserver auf einer Instanz stoppen (Instanz braucht SSM).
```bash
EINE_ID=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId' --output text)
aws ssm send-command --instance-ids "$EINE_ID" --document-name AWS-RunShellScript \
  --parameters 'commands=["systemctl stop httpd"]'
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 3 \
  --query 'Activities[].[StatusCode,Description,Cause]' --output text
```
Erwartet nach einigen Minuten: «Terminating EC2 instance», `Cause` nennt den Health Check des ELB, danach startet eine neue Instanz.

## Typische Fehler
- Instanzen werden endlos ersetzt → Gruppe zurück auf `EC2` stellen und [Ursache finden](../elb/health-check-einstellen-und-fehler-finden.md).
- Neue Instanzen sterben kurz nach dem Start → Grace Period erhöhen.
- Kaputte Instanz bleibt → Grace Period abwarten, `HealthCheckType` prüfen.
- Instanz verschwindet, bevor du sie untersuchst → vorher auf [Standby](instanz-schutz-und-standby.md) setzen.

## Aufräumen
```bash
aws autoscaling update-auto-scaling-group --auto-scaling-group-name web-asg \
  --health-check-type EC2
```

## Mehr dazu
- [AWS: Load Balancer anhängen und Health Checks einschalten](https://docs.aws.amazon.com/autoscaling/ec2/userguide/attach-load-balancer-asg.html)
- [AWS: Grace Period](https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-check-grace-period.html)
