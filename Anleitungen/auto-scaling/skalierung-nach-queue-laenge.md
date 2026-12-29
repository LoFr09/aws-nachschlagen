[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Worker nach Länge der SQS-Queue skalieren

**Dienst:** EC2 Auto Scaling · **Stichwörter:** sqs, queue länge, backlog per instance, worker skalieren, ApproximateNumberOfMessagesVisible, GroupInServiceInstances, metric math, customized metric, target tracking

## Ziel
In einer Queue (Warteschlange) liegen Aufträge. Stauen sie sich, kommen mehr Server dazu. Ziel: etwa 10 wartende Nachrichten pro Server.

## Voraussetzungen
- [Queue `bestellungen-queue`](../sqs/queue-mit-dead-letter-queue.md)
- [Auto Scaling Group `worker-asg`](asg-ohne-load-balancer.md) (Server-Gruppe), Min mindestens `1`, Max `4`
- [Programm](../sqs/python-worker-auf-ec2.md), das Nachrichten holt und löscht

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → `worker-asg` → Tab **Monitoring** → **Auto Scaling group metrics collection** → **Enable**.
2. Diese Regel beschreibt AWS nur für die Kommandozeile. Oben in der Konsole **CloudShell** öffnen und einfügen:
```bash
cat > regel.json <<'EOJ'
{
  "TargetValue": 10,
  "CustomizedMetricSpecification": {
    "Metrics": [
      { "Id": "m1", "ReturnData": false, "MetricStat": { "Stat": "Sum", "Metric": {
        "Namespace": "AWS/SQS", "MetricName": "ApproximateNumberOfMessagesVisible",
        "Dimensions": [ { "Name": "QueueName", "Value": "bestellungen-queue" } ] } } },
      { "Id": "m2", "ReturnData": false, "MetricStat": { "Stat": "Average", "Metric": {
        "Namespace": "AWS/AutoScaling", "MetricName": "GroupInServiceInstances",
        "Dimensions": [ { "Name": "AutoScalingGroupName", "Value": "worker-asg" } ] } } },
      { "Id": "e1", "Expression": "m1 / m2", "ReturnData": true }
    ]
  }
}
EOJ
aws autoscaling put-scaling-policy --auto-scaling-group-name worker-asg \
  --policy-name queue-10 --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://regel.json
```
3. Tab **Automatic scaling**: Die Policy `queue-10` ist da.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderer Name | `bestellungen-queue` oder `worker-asg` ersetzen |
| «höchstens 100 s warten, 10 s pro Nachricht» | 100 geteilt durch 10 = `TargetValue` 10 |

## Prüfen
1. SQS → Queue → **Send and receive messages**: mehr als 10 Nachrichten pro Server senden. Dafür das Programm kurz stoppen.
2. Nach einigen Minuten steigt Desired.

## Typische Fehler
- Alarm zeigt `Insufficient data` → Schritt 1 fehlt.
- Nichts passiert → Queue-Name prüfen (nicht die URL), Min mindestens `1`.
- Queue bleibt voll → Das Programm läuft nicht oder löscht nicht.
- Server wird mitten in der Arbeit beendet → [Schutz setzen](instanz-schutz-und-standby.md).

## Aufräumen
Policy und Testnachrichten löschen, Desired zurückstellen (Server kosten).

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Skalieren nach SQS](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-target-tracking-metric-math.html)
