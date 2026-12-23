[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Skalierung mit künstlicher CPU-Last testen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht

## Ziel
CPU-Last auf den Instanzen der Auto Scaling Group erzeugen und zusehen, wie die Target Tracking Policy Instanzen dazunimmt und nach dem Test wieder abbaut.

## Voraussetzungen
- Auto Scaling Group mit Target Tracking auf CPU: [target-tracking-cpu.md](target-tracking-cpu.md)
- Instanzen bei SSM `Online` (für Run Command): [../ssm/run-command-ausfuehren.md](../ssm/run-command-ausfuehren.md)
- Max der Gruppe grösser als Desired, sonst gibt es keinen Platz zum Skalieren.

Die Last machst du ohne Zusatzpaket mit `yes > /dev/null`: Ein `yes`-Prozess hält einen CPU-Kern voll beschäftigt. Pro Kern ein Prozess, nach 10 Minuten beendet `timeout` alles.

## Schritte in der Konsole
1. Systems Manager → **Run Command** → **Run command** → `AWS-RunShellScript`.
2. **Commands:**
   ```
   timeout 600 bash -c 'for i in $(seq $(nproc)); do yes > /dev/null & done; wait'
   ```
3. **Targets:** über Tag `Name` = `web-asg` → **Run**.
4. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Activity**: neue Einträge «Launching a new EC2 instance» erscheinen nach einigen Minuten.
5. Tab **Monitoring**: CPU-Auslastung steigt. CloudWatch → **Alarms**: `TargetTracking-web-asg-AlarmHigh-...` geht auf `In alarm`.
6. Nach dem Test (Last endet nach 10 Minuten) baut die Gruppe langsam wieder ab. Scale-in geht bewusst langsamer als Scale-out.

## Schritte mit der CLI
```bash
# Last-Befehl als Parameterdatei, damit die Anführungszeichen stimmen
cat > last.json <<'EOF'
{ "commands": [ "timeout 600 bash -c 'for i in $(seq $(nproc)); do yes > /dev/null & done; wait'" ] }
EOF

CMD_ID=$(aws ssm send-command \
  --targets "Key=tag:Name,Values=web-asg" \
  --document-name "AWS-RunShellScript" \
  --comment "CPU-Lasttest 10 Minuten" \
  --parameters file://last.json \
  --query Command.CommandId --output text)

# Was tut die Gruppe? (wiederholt aufrufen)
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 5 \
  --query 'Activities[].[StartTime,StatusCode,Description]' --output text

aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].[DesiredCapacity,length(Instances)]' --output text

# Alarmzustand
aws cloudwatch describe-alarms --alarm-name-prefix TargetTracking-web-asg \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output text

# CPU-Durchschnitt der Gruppe der letzten 30 Minuten
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=AutoScalingGroupName,Value=web-asg \
  --start-time "$(date -u -d '-30 min' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 --statistics Average --output table
```
Last vorzeitig stoppen: noch einmal Run Command mit `pkill yes`.

## Prüfen, ob es geht
- `describe-scaling-activities` zeigt Einträge, die mit «Launching a new EC2 instance» beginnen, und `StatusCode` `Successful`.
- `DesiredCapacity` steigt über den Startwert, höchstens bis Max.
- Nach dem Test sinkt `DesiredCapacity` wieder, bis zum Minimum oder bis die CPU am Ziel liegt.
- Die neuen Instanzen werden in der Target Group `healthy` und erscheinen beim Aufruf des ALB mit ihrer eigenen ID.

## Typische Fehler
- Nichts passiert in den ersten Minuten → EC2-Metriken kommen ohne Detailed Monitoring nur alle 5 Minuten → Geduld, oder im Launch Template `"Monitoring": {"Enabled": true}` setzen (kostet extra).
- Last läuft, CPU bleibt tief → Run Command hat die Instanzen nicht erreicht → `aws ssm list-command-invocations --command-id "$CMD_ID" --details` prüfen.
- Gruppe skaliert nicht trotz `AlarmHigh` im Alarm → `MaxSize` schon erreicht → Max erhöhen.
- Neue Instanzen starten und werden gleich wieder ersetzt → ELB-Health-Check scheitert (z. B. kein Internet für `dnf`) → [../elb/health-check-einstellen-und-fehler-finden.md](../elb/health-check-einstellen-und-fehler-finden.md).
- Neue Instanzen haben keine Last → Run Command erreicht nur Instanzen, die beim Senden schon da waren. Das ist gewollt, so sinkt der Durchschnitt.

## Aufräumen
Die Last endet nach 10 Minuten von selbst. Danach skaliert die Gruppe von allein zurück. Wenn es schnell gehen muss: `pkill yes` per Run Command und Desired von Hand setzen:
```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name web-asg --desired-capacity 2
```

## Passende Policys
- [../../Policy/secrets-ssm-kms/ssm-run-command.md](../../Policy/secrets-ssm-kms/ssm-run-command.md)
- [../../Policy/cloudwatch/cloudwatch-alarme.md](../../Policy/cloudwatch/cloudwatch-alarme.md)
