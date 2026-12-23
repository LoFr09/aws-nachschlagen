[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Worker nach Länge der SQS-Queue skalieren

**Dienst:** EC2 Auto Scaling · **Stichwörter:** sqs, queue länge, backlog per instance, worker skalieren, ApproximateNumberOfMessagesVisible, GroupInServiceInstances, metric math, customized metric, target tracking

## Ziel
`worker-asg` bekommt mehr Instanzen, wenn sich in `bestellungen-queue` Nachrichten stauen. Ziel: höchstens etwa 10 wartende Nachrichten pro Instanz.

## Voraussetzungen
- Queue `bestellungen-queue`: [../sqs/queue-mit-dead-letter-queue.md](../sqs/queue-mit-dead-letter-queue.md)
- Auto Scaling Group `worker-asg` mit Min **mindestens 1**, Max 4: [asg-ohne-load-balancer.md](asg-ohne-load-balancer.md)
- Programm, das die Nachrichten holt und löscht: [../sqs/python-worker-auf-ec2.md](../sqs/python-worker-auf-ec2.md)

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → `worker-asg` → Tab **Monitoring** → **Auto Scaling group metrics collection** → **Enable**.
2. Policy mit der CLI anlegen (unten, Schritt 2).
3. Tab **Automatic scaling**: Die Policy `queue-10` ist da.

## Schritte mit der CLI
```bash
# 1. Gruppenmetriken einschalten, sonst fehlt die Zahl der Instanzen
aws autoscaling enable-metrics-collection --auto-scaling-group-name worker-asg \
  --granularity 1Minute

# 2. Policy: wartende Nachrichten / laufende Instanzen, Ziel 10
cat > queue-policy.json <<'EOF'
{
  "TargetValue": 10,
  "CustomizedMetricSpecification": {
    "Metrics": [
      {
        "Id": "m1",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/SQS",
            "MetricName": "ApproximateNumberOfMessagesVisible",
            "Dimensions": [ { "Name": "QueueName", "Value": "bestellungen-queue" } ]
          },
          "Stat": "Sum"
        },
        "ReturnData": false
      },
      {
        "Id": "m2",
        "MetricStat": {
          "Metric": {
            "Namespace": "AWS/AutoScaling",
            "MetricName": "GroupInServiceInstances",
            "Dimensions": [ { "Name": "AutoScalingGroupName", "Value": "worker-asg" } ]
          },
          "Stat": "Average"
        },
        "ReturnData": false
      },
      { "Id": "e1", "Expression": "m1 / m2", "ReturnData": true }
    ]
  }
}
EOF
aws autoscaling put-scaling-policy --auto-scaling-group-name worker-asg \
  --policy-name queue-10 --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://queue-policy.json
```
Zielwert = erlaubte Wartezeit / Zeit pro Nachricht, z. B. 100 s / 10 s = 10.

## Prüfen, ob es geht
100 Nachrichten senden. Leert der Worker die Queue zu schnell, mehr senden.
```bash
QUEUE_URL=$(aws sqs get-queue-url --queue-name bestellungen-queue --query QueueUrl --output text)
for i in $(seq 100); do
  aws sqs send-message --queue-url "$QUEUE_URL" --message-body "test $i" > /dev/null
done
aws cloudwatch describe-alarms --alarm-name-prefix TargetTracking-worker-asg \
  --query 'MetricAlarms[].[AlarmName,StateValue]' --output text
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names worker-asg \
  --query 'AutoScalingGroups[0].[DesiredCapacity,MaxSize]' --output text
```
Erwartet nach einigen Minuten: `AlarmHigh` auf `ALARM`, Desired steigt bis Max.

## Typische Fehler
- Alarm bleibt auf `INSUFFICIENT_DATA` → Gruppenmetriken einschalten (Schritt 1).
- Skaliert nicht von 0 hoch → Min auf 1 setzen, sonst wird durch 0 geteilt.
- Alarm reagiert nicht → bei `QueueName` nur den Namen eintragen, nicht die URL.
- Instanzen kommen, Queue bleibt voll → Worker läuft nicht oder löscht Nachrichten nicht.
- Instanz wird mitten in der Arbeit beendet → [Instanz-Schutz](instanz-schutz-und-standby.md) setzen.

## Aufräumen
```bash
aws autoscaling delete-policy --auto-scaling-group-name worker-asg --policy-name queue-10
# Löscht ALLE Nachrichten in der Queue
aws sqs purge-queue --queue-url "$QUEUE_URL"
# Zusätzliche Instanzen kosten: zurück auf den Startwert
aws autoscaling set-desired-capacity --auto-scaling-group-name worker-asg --desired-capacity 2
```

## Mehr dazu
- [AWS: Target Tracking mit Metric Math](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-target-tracking-metric-math.html)
- [AWS: Skalieren nach SQS](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-using-sqs-queue.html)
