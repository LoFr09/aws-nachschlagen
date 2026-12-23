[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Target Tracking Scaling Policy auf CPU-Auslastung

**Dienst:** EC2 Auto Scaling · **Stichwörter:** target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm

## Ziel
Die Auto Scaling Group hält die durchschnittliche CPU-Auslastung bei einem Zielwert, z. B. 50 %. Steigt sie darüber, kommen Instanzen dazu, sinkt sie darunter, fallen welche weg (bis zum Minimum).

## Voraussetzungen
- Auto Scaling Group mit Min kleiner Max: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Automatic scaling**.
2. **Dynamic scaling policies** → **Create dynamic scaling policy**.
3. **Policy type:** Target tracking scaling. **Scaling policy name:** `cpu-50`.
4. **Metric type:** Average CPU utilization. **Target value:** `50`.
5. **Instance warmup:** optional, z. B. `120` Sekunden.
6. Scale-in nicht abschalten, ausser die Aufgabe verlangt es → **Create**.

## Schritte mit der CLI
```bash
cat > cpu-50.json <<'EOF'
{
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ASGAverageCPUUtilization"
  },
  "TargetValue": 50.0
}
EOF

aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-asg \
  --policy-name cpu-50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://cpu-50.json \
  --estimated-instance-warmup 120
```
Soll die Gruppe nur hoch, nie runter skalieren, kommt `"DisableScaleIn": true` ins JSON.

## Prüfen, ob es geht
```bash
aws autoscaling describe-policies --auto-scaling-group-name web-asg \
  --query 'ScalingPolicies[].{Name:PolicyName,Typ:PolicyType,Ziel:TargetTrackingConfiguration.TargetValue,Alarme:Alarms[].AlarmName}'
```
Erwartet: Typ `TargetTrackingScaling`, Ziel `50.0` und zwei Alarme, deren Namen mit `TargetTracking-web-asg-AlarmHigh-` und `TargetTracking-web-asg-AlarmLow-` beginnen.

```bash
aws cloudwatch describe-alarms --alarm-name-prefix TargetTracking-web-asg \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output text
```
Ohne Last kann `AlarmLow` auf `ALARM` stehen (CPU unter Ziel), `AlarmHigh` auf `OK`. Das ist normal. Ob die Policy wirklich skaliert, testest du mit Last: [skalierung-mit-last-testen.md](skalierung-mit-last-testen.md).

## Typische Fehler
- Keine Alarme zu sehen → Policy auf der falschen Gruppe oder Typ nicht `TargetTrackingScaling` → `describe-policies` prüfen.
- Alarm-Werte von Hand geändert, Verhalten danach seltsam → AWS verwaltet diese Alarme selbst. Nicht bearbeiten oder löschen, stattdessen die Policy ändern.
- Gruppe skaliert nicht über eine Zahl hinaus → `MaxSize` erreicht → Max erhöhen.
- Gruppe skaliert nie unter eine Zahl → `MinSize` → so gewollt.
- Alarm steht auf `INSUFFICIENT_DATA` → noch keine Messwerte, z. B. direkt nach dem Anlegen → einige Minuten warten.
- Policy auf einer eigenen, berechneten Metrik skaliert nicht von 0 Instanzen hoch → bei 0 Instanzen ist der Wert undefiniert → Min mindestens 1.

## Aufräumen
```bash
aws autoscaling delete-policy --auto-scaling-group-name web-asg --policy-name cpu-50
```
Danach prüfen, ob die Alarme weg sind: `aws cloudwatch describe-alarms --alarm-name-prefix TargetTracking-web-asg`. Bleiben welche übrig, nachdem die Policy weg ist, löschst du sie mit `aws cloudwatch delete-alarms --alarm-names <name>`. Beim Löschen der ganzen Gruppe verschwinden auch ihre Policys.

## Passende Policys
- [../../Policy/cloudwatch/cloudwatch-alarme.md](../../Policy/cloudwatch/cloudwatch-alarme.md)
- [../../Policy/grundlagen/service-linked-rollen.md](../../Policy/grundlagen/service-linked-rollen.md)
