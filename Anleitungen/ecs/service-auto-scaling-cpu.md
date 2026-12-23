[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service Auto Scaling auf CPU einrichten (Target Tracking)

**Dienst:** ECS · **Stichwörter:** ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy

## Ziel

Der Service `webshop-api` skaliert zwischen 2 und 4 Tasks. Ziel ist eine durchschnittliche CPU-Auslastung von 50 Prozent.

## Voraussetzungen

- Laufender Service, siehe [service-hinter-alb-zwei-az.md](service-hinter-alb-zwei-az.md).
- ECS-Service-Scaling läuft über **Application Auto Scaling**, nicht über die EC2 Auto Scaling Groups und nicht über die Scaling-Pläne von «AWS Auto Scaling».

## Schritte in der Konsole

1. ECS-Konsole, Cluster `webshop-cluster`, Service `webshop-api`, **Update service**.
2. Bereich Service auto scaling öffnen und einschalten.
3. Minimum `2`, Maximum `4`.
4. Scaling policy: Policy type **Target tracking**, Name z. B. `cpu50`, Metrik `ECSServiceAverageCPUUtilization`, Zielwert `50`.
5. **Update**.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
RES=service/webshop-cluster/webshop-api

# 1. Service als skalierbares Ziel registrieren (Min/Max)
aws application-autoscaling register-scalable-target --service-namespace ecs \
  --resource-id $RES --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 2 --max-capacity 4

# 2. Target-Tracking-Policy auf CPU 50 %
cat > cpu50.json <<'EOF'
{
  "TargetValue": 50.0,
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
  },
  "ScaleOutCooldown": 60,
  "ScaleInCooldown": 60
}
EOF
aws application-autoscaling put-scaling-policy --service-namespace ecs \
  --resource-id $RES --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu50 --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration file://cpu50.json
```

Die Policy legt selbst zwei CloudWatch-Alarme an (`TargetTracking-service/...-AlarmHigh-...` und `...-AlarmLow-...`). Diese nicht von Hand ändern oder löschen.

## Prüfen, ob es geht

```bash
aws application-autoscaling describe-scalable-targets --service-namespace ecs --resource-ids $RES \
  --query 'ScalableTargets[0].{Min:MinCapacity,Max:MaxCapacity}'

aws application-autoscaling describe-scaling-policies --service-namespace ecs --resource-id $RES \
  --query 'ScalingPolicies[].{Name:PolicyName,Metrik:TargetTrackingScalingPolicyConfiguration.PredefinedMetricSpecification.PredefinedMetricType,Ziel:TargetTrackingScalingPolicyConfiguration.TargetValue}'

# Was hat das Scaling getan?
aws application-autoscaling describe-scaling-activities --service-namespace ecs --resource-id $RES \
  --query 'ScalingActivities[].[StartTime,StatusCode,Description]' --output table
```

Erwartet: Min 2, Max 4, eine Policy mit `ECSServiceAverageCPUUtilization` und Ziel 50.

## Typische Fehler

- Resource ID falsch → Format ist genau `service/<cluster>/<service>` → Cluster- und Service-Namen prüfen.
- In «AWS Auto Scaling» / Scaling-Pläne gesucht, Meldung «No scalable resources» → falsche Stelle → am Service selbst oder mit `application-autoscaling` einrichten.
- `put-scaling-policy` scheitert, weil kein skalierbares Ziel existiert → zuerst `register-scalable-target`.
- Es skaliert nicht herunter, während ein Deployment läuft → Application Auto Scaling setzt Scale-in während ECS-Deployments aus. Nach dem Deployment abwarten.

## Aufräumen

1. `aws application-autoscaling deregister-scalable-target --service-namespace ecs --resource-id $RES --scalable-dimension ecs:service:DesiredCount` (löscht auch die zugehörigen Scaling Policys; die Alarme einer Target-Tracking-Policy entfernt Auto Scaling mit der Policy).
2. Danach Service löschen, siehe [service-hinter-alb-zwei-az.md](service-hinter-alb-zwei-az.md).

## Passende Policys

- [CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md)
- [ECS Service deployen](../../Policy/ecs/ecs-service-deployen.md)
