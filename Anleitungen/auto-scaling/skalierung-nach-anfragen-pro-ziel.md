[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Skalieren nach Anfragen pro Instanz (ALBRequestCountPerTarget)

**Dienst:** EC2 Auto Scaling · **Stichwörter:** ALBRequestCountPerTarget, request count per target, anfragen pro ziel, target tracking, ResourceLabel, load balancer, scaling policy

## Ziel
`web-asg` hält etwa 100 Anfragen pro Instanz und Minute. Nimm das statt CPU, wenn die Anwendung wenig rechnet, aber viele Anfragen bekommt.

## Voraussetzungen
- `web-asg` hängt an `web-tg` hinter dem ALB `web-alb`, Max grösser als Desired: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Automatic scaling**.
2. **Create dynamic scaling policy**.
3. **Policy type:** Target tracking scaling, Name `anfragen-100`.
4. **Metric type:** Application Load Balancer request count per target.
5. **Target group:** `web-tg`.
6. **Target value:** `100`, **Instance warmup** `120` → **Create**.

## Schritte mit der CLI
```bash
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
TG_ARN=$(aws elbv2 describe-target-groups --names web-tg \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Label = Ende der ALB-ARN + "/" + Ende der Target-Group-ARN
LABEL="${ALB_ARN##*:loadbalancer/}/${TG_ARN##*:}"
echo "$LABEL"   # app/web-alb/…/targetgroup/web-tg/…

cat > anfragen.json <<EOF
{
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ALBRequestCountPerTarget",
    "ResourceLabel": "$LABEL"
  },
  "TargetValue": 100.0
}
EOF
aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name anfragen-100 --policy-type TargetTrackingScaling \
  --estimated-instance-warmup 120 \
  --target-tracking-configuration file://anfragen.json
```

## Prüfen, ob es geht
Etwa 10 Minuten lang Anfragen schicken:
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
ENDE=$((SECONDS + 600))
while [ $SECONDS -lt $ENDE ]; do curl -s -o /dev/null "http://$ALB_DNS/"; sleep 0.05; done
```
In einem zweiten Terminal:
```bash
aws cloudwatch describe-alarms --alarm-name-prefix TargetTracking-web-asg \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output text
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 3 \
  --query 'Activities[].[StatusCode,Description]' --output text
```
Erwartet: `AlarmHigh` geht auf `ALARM`, danach «Launching a new EC2 instance».

## Typische Fehler
- Fehler zum `ResourceLabel` → Ausgabe von `echo` mit dem Muster vergleichen, `web-tg` muss an `web-asg` hängen.
- Skaliert nicht → Max erhöhen oder Zielwert zum Testen senken.
- Skaliert ständig hoch → Zielwert erhöhen, er gilt pro Instanz und Minute.
- Gruppe fällt auf 0 → Min auf 1 setzen.

## Aufräumen
```bash
aws autoscaling delete-policy --auto-scaling-group-name web-asg --policy-name anfragen-100
```
Zusätzliche Instanzen kosten weiter, bis Desired wieder unten ist.

## Mehr dazu
- [AWS: Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [AWS: Beispiele für Scaling Policys](https://docs.aws.amazon.com/autoscaling/ec2/userguide/examples-scaling-policies.html)
- [Target Tracking auf CPU](target-tracking-cpu.md)
