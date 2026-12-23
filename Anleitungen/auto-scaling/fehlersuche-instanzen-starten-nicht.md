[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Auto Scaling Group startet keine Instanzen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** instanz startet nicht, launch failed, activity history, describe-scaling-activities, StatusMessage, insufficient capacity, security group does not exist, Client.InternalError, You are not authorized to use launch template, suspended processes

## Ziel
Herausfinden, warum `web-asg` keine Instanzen startet oder sie gleich wieder beendet.

## Voraussetzungen
- Auto Scaling Group `web-asg` mit Launch Template `web-lt`.

## Der Reihe nach prüfen
**1. Fehlermeldung lesen.** Konsole: Gruppe → Tab **Activity** → **Activity history**.
```bash
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 5 \
  --query 'Activities[].[StartTime,StatusCode,Description,StatusMessage]' --output text
```

| Meldung | Behebung |
|---|---|
| `The security group … does not exist` | Neue Template-Version mit Security Group aus der richtigen VPC |
| `The key pair … does not exist` | Key Pair aus dem Template entfernen oder anlegen |
| `… is not supported in your requested Availability Zone` | Anderer Typ oder andere Subnetze |
| `We currently do not have sufficient … capacity` | Warten, mehr AZs oder andere Typen |
| `There is no Spot capacity available` | Mehr Typen, mehr AZs oder On-Demand |
| `… instance(s) are already running` | Limit erreicht: Service Quotas erhöhen oder weniger Instanzen |
| `Client.InternalError: Client error on launch` | EBS mit eigenem KMS-Key: Key Policy muss `AWSServiceRoleForAutoScaling` erlauben |
| `Lifecycle Action … was abandoned` | [Lifecycle Hook](lifecycle-hook-beim-starten.md) prüfen |

**2. Keine Aktivität da?** Grösse und angehaltene Prozesse prüfen.
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].{Min:MinSize,Desired:DesiredCapacity,Max:MaxSize,Angehalten:SuspendedProcesses[].ProcessName,Subnetze:VPCZoneIdentifier,Version:LaunchTemplate.Version}'
```
Desired muss grösser als 0 sein. Steht `Launch` unter `Angehalten`:
```bash
aws autoscaling resume-processes --auto-scaling-group-name web-asg
```

**3. Launch Template einzeln testen.** `--dry-run` startet nichts.
```bash
SUBNET_ID=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].VPCZoneIdentifier' --output text | cut -d, -f1)
aws ec2 run-instances --launch-template 'LaunchTemplateName=web-lt,Version=$Latest' \
  --subnet-id "$SUBNET_ID" --dry-run
```
`DryRunOperation` → in Ordnung. `UnauthorizedOperation` → Dir fehlt ein Recht, oft `iam:PassRole` für die Instanz-Rolle.

**4. Instanzen starten, verschwinden aber wieder?** In der Activity history steht der Grund bei `Cause`:
- EC2 Health Check → jemand hat die Instanz gestoppt oder beendet, oder ihr Status Check schlägt fehl.
- ELB Health Check → Webseite antwortet nicht: [Health Check prüfen](../elb/health-check-einstellen-und-fehler-finden.md).

**5. Instanzen laufen, aber die Anwendung fehlt?** [User-Data-Fehler finden](../ec2/user-data-fehler-finden.md).

## Prüfen, ob es geht
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId,LifecycleState,HealthStatus]' --output text
```
Erwartet: so viele Zeilen wie Desired, alle `InService` und `Healthy`.

## Typische Fehler
- Template korrigiert, Fehler bleibt → Gruppe nutzt die alte Version, [Version wechseln](launch-template-version-wechseln.md).
- `You are not authorized to use launch template` → `ec2:RunInstances`, `ec2:CreateTags` oder `iam:PassRole` fehlt: [PassRole-Policy](../../Policy/iam/iam-passrole.md).
- Nach dem Beheben passiert nichts → etwas warten, dann Schritt 1 wiederholen.

## Aufräumen
Nichts angelegt.

## Mehr dazu
- [AWS: Instanzen starten nicht](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ts-as-instancelaunchfailure.html)
- [AWS: Fehler bei Launch Templates](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ts-as-launch-template.html)
- [AWS: Prozesse anhalten und fortsetzen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-suspend-resume-processes.html)
