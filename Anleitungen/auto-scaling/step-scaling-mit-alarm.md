[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Step Scaling mit eigenen CloudWatch-Alarmen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** step scaling, stufenweise skalieren, scaling policy, cloudwatch alarm, StepScaling, step adjustments, MetricIntervalLowerBound, execute-policy, scale out, scale in

## Ziel
Die Gruppe `web-asg` skaliert in Stufen: ab 60 % CPU eine Instanz mehr, ab 80 % zwei mehr, bis 30 % eine weniger. Ist keine Stufung verlangt, nimm das einfachere [Target Tracking](target-tracking-cpu.md).

## Voraussetzungen
- Auto Scaling Group `web-asg` mit Min 1, Max 4: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)

## Schritte in der Konsole
**Alarm für viel Last:**
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric**.
2. **EC2** → **By Auto Scaling Group** → `web-asg`, `CPUUtilization` → **Select metric**.
3. **Period** 5 Minuten, **Static**, **Greater/Equal** `60` → **Next**.
4. Notification mit **Remove** entfernen → **Next**.
5. Name `web-cpu-hoch` → **Next** → **Create alarm**.

**Policy für mehr Instanzen:**

6. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Automatic scaling** → **Create dynamic scaling policy**.
7. **Policy type** Step scaling, Name `cpu-hoch`, Alarm `web-cpu-hoch`.
8. **Take the action:** Add `1` capacity units von 60 bis 80.
9. **Add step:** Add `2` ab 80. **Instance warmup** `120` → **Create**.

**Weniger Instanzen:**

10. Schritte 1 bis 5 wiederholen: **Lower/Equal** `30`, Name `web-cpu-tief`.
11. Schritte 6 bis 8 wiederholen: Name `cpu-tief`, Alarm `web-cpu-tief`, Remove `1` → **Create**.

## Schritte mit der CLI
Die Grenzen der Stufen zählen **ab dem Schwellwert des Alarms**: Bei Alarm 60 heisst 20 also 80 %.
```bash
# 1. Policy für mehr Instanzen
OUT_ARN=$(aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu-hoch --policy-type StepScaling \
  --adjustment-type ChangeInCapacity --metric-aggregation-type Average \
  --estimated-instance-warmup 120 \
  --step-adjustments \
    MetricIntervalLowerBound=0,MetricIntervalUpperBound=20,ScalingAdjustment=1 \
    MetricIntervalLowerBound=20,ScalingAdjustment=2 \
  --query PolicyARN --output text)

# 2. Policy für weniger Instanzen
IN_ARN=$(aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu-tief --policy-type StepScaling \
  --adjustment-type ChangeInCapacity --metric-aggregation-type Average \
  --step-adjustments MetricIntervalUpperBound=0,ScalingAdjustment=-1 \
  --query PolicyARN --output text)

# 3. Alarme, die die Policys auslösen
aws cloudwatch put-metric-alarm --alarm-name web-cpu-hoch \
  --namespace AWS/EC2 --metric-name CPUUtilization --statistic Average \
  --dimensions Name=AutoScalingGroupName,Value=web-asg \
  --period 300 --evaluation-periods 1 --threshold 60 \
  --comparison-operator GreaterThanOrEqualToThreshold --alarm-actions "$OUT_ARN"
aws cloudwatch put-metric-alarm --alarm-name web-cpu-tief \
  --namespace AWS/EC2 --metric-name CPUUtilization --statistic Average \
  --dimensions Name=AutoScalingGroupName,Value=web-asg \
  --period 300 --evaluation-periods 1 --threshold 30 \
  --comparison-operator LessThanOrEqualToThreshold --alarm-actions "$IN_ARN"
```

## Prüfen, ob es geht
Policy ohne echte Last auslösen, mit gespielten 85 %:
```bash
aws autoscaling execute-policy --auto-scaling-group-name web-asg \
  --policy-name cpu-hoch --metric-value 85 --breach-threshold 60
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].[MinSize,DesiredCapacity,MaxSize]' --output text
```
Erwartet: Desired ist um 2 gestiegen, höchstens bis Max. Ohne Last baut `cpu-tief` später wieder ab. Test mit echter Last: [skalierung-mit-last-testen.md](skalierung-mit-last-testen.md).

## Typische Fehler
- Alarm auf `ALARM`, nichts passiert → `--alarm-actions` mit der Policy-ARN setzen.
- Desired steigt nicht → Max erhöhen.
- Fehler zu den Stufen → Obergrenze einer Stufe = Untergrenze der nächsten, letzte Stufe ohne Obergrenze.
- Stufe greift zu spät → in der CLI den Abstand zum Schwellwert eintragen, nicht die Prozente.
- Gruppe geht dauernd rauf und runter → Schwellen weiter auseinander setzen.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names web-cpu-hoch web-cpu-tief
aws autoscaling delete-policy --auto-scaling-group-name web-asg --policy-name cpu-hoch
aws autoscaling delete-policy --auto-scaling-group-name web-asg --policy-name cpu-tief
```

## Mehr dazu
- [AWS: Step Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)
- [AWS: Policy für Scale-out anlegen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/step-scaling-create-scale-out-policy.html)
- [Policy: CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md)
