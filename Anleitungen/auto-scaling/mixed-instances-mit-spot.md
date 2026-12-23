[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auto Scaling Group mit mehreren Instanztypen und Spot

**Dienst:** EC2 Auto Scaling · **Stichwörter:** mixed instances policy, spot instanzen, on-demand, kosten sparen, OnDemandBaseCapacity, OnDemandPercentageAboveBaseCapacity, price-capacity-optimized, capacity rebalancing, AWSServiceRoleForEC2Spot

## Ziel
Die Gruppe `spot-asg` läuft mit 1 festen On-Demand-Instanz. Alles darüber sind günstigere Spot-Instanzen (freie Kapazität, die AWS mit 2 Minuten Vorwarnung zurückholen kann).

## Voraussetzungen
- Launch Template `web-lt` **ohne** Spot-Einstellung: [../ec2/launch-template-anlegen.md](../ec2/launch-template-anlegen.md)
- Subnetze `firma-public-a` und `firma-public-b`: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → **Create Auto Scaling group**: `spot-asg`, Template `web-lt` → **Next**.
2. **Instance type requirements** → **Override launch template** → **Manually add instance types**.
3. `t3.micro`, `t3a.micro`, `t2.micro` hinzufügen.
4. **Instances distribution:** On-Demand `0` %, Spot `100` %. On-Demand base capacity einschliessen: `1`.
5. **Spot allocation strategy:** Price capacity optimized. **Capacity Rebalancing** einschalten.
6. **Network:** `firma-vpc`, beide öffentlichen Subnetze → **Next** → **Next**.
7. Desired `3`, Min `1`, Max `4` → **Skip to review** → **Create Auto Scaling group**.

## Schritte mit der CLI
```bash
PUB_A=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-public-a \
  --query 'Subnets[0].SubnetId' --output text)
PUB_B=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-public-b \
  --query 'Subnets[0].SubnetId' --output text)

# Rolle für Spot, nur nötig, wenn es sie noch nicht gibt
aws iam get-role --role-name AWSServiceRoleForEC2Spot > /dev/null 2>&1 || \
  aws iam create-service-linked-role --aws-service-name spot.amazonaws.com

# Gibt es die Typen in der Region?
aws ec2 describe-instance-type-offerings --location-type availability-zone \
  --filters Name=instance-type,Values=t3.micro,t3a.micro,t2.micro \
  --query 'InstanceTypeOfferings[].[InstanceType,Location]' --output text

cat > mixed.json <<'EOF'
{
  "LaunchTemplate": {
    "LaunchTemplateSpecification": {
      "LaunchTemplateName": "web-lt",
      "Version": "$Latest"
    },
    "Overrides": [
      { "InstanceType": "t3.micro" },
      { "InstanceType": "t3a.micro" },
      { "InstanceType": "t2.micro" }
    ]
  },
  "InstancesDistribution": {
    "OnDemandBaseCapacity": 1,
    "OnDemandPercentageAboveBaseCapacity": 0,
    "SpotAllocationStrategy": "price-capacity-optimized"
  }
}
EOF
aws autoscaling create-auto-scaling-group --auto-scaling-group-name spot-asg \
  --mixed-instances-policy file://mixed.json \
  --min-size 1 --max-size 4 --desired-capacity 3 \
  --vpc-zone-identifier "$PUB_A,$PUB_B" --capacity-rebalance \
  --tags Key=Name,Value=spot-asg,PropagateAtLaunch=true
```

## Prüfen, ob es geht
```bash
aws ec2 describe-instances \
  --filters Name=tag:aws:autoscaling:groupName,Values=spot-asg Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,InstanceLifecycle]' --output text
```
Erwartet: 3 Instanzen. Eine mit `None` (On-Demand), zwei mit `spot`.

## Typische Fehler
- `There is no Spot capacity available` → mehr Typen und mehr AZs angeben.
- Alles ist On-Demand → `OnDemandPercentageAboveBaseCapacity` auf 0 setzen (Standard ist 100).
- Fehler zur Rolle bei Spot → `AWSServiceRoleForEC2Spot` mit dem Befehl oben anlegen.
- Typ nicht verfügbar → Liste oben ansehen und Typ ersetzen.
- Instanz startet nicht → keine `t4g`-Typen (arm64) mit einem x86_64-AMI mischen.

## Aufräumen
```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name spot-asg --force-delete
```
Immer die Gruppe löschen. Einzeln beendete Instanzen startet sie neu.

## Mehr dazu
- [AWS: Mixed Instances Group von Hand anlegen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-mixed-instances-group-manual-instance-type-selection.html)
- [AWS: Überblick und Grenzen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/mixed-instances-groups-set-up-overview.html)
- [AWS: Rolle für Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/service-linked-roles-spot-instance-requests.html)
