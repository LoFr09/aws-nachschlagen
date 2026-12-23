[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm bei ungewöhnlichen Werten (Anomaly Detection)

**Dienst:** CloudWatch, SNS · **Stichwörter:** anomaly detection, anomalie, band, ANOMALY_DETECTION_BAND, put-anomaly-detector, LessThanLowerOrGreaterThanUpperThreshold, kein fester schwellwert

## Ziel
Alarm, wenn die CPU einer Instanz vom **üblichen Verlauf** abweicht. Ein fester Schwellwert ist nicht nötig.

## Voraussetzungen
- EC2-Instanz mit CPU-Daten. Gelernt wird aus bis zu 2 Wochen, mehr Daten sind genauer.
- SNS-Topic `app-alarm` mit bestätigtem Abo: [Topic mit E-Mail](../sns/topic-mit-email-abo.md).
- Zeit: Das Band erscheint erst nach bis zu 3 Stunden.

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm**.
2. **Select metric** → **EC2** → **Per-Instance Metrics** → `CPUUtilization` deiner Instanz → **Select metric**.
3. **Conditions** → **Anomaly detection**.
4. **Outside of the band** wählen.
5. **Anomaly detection threshold:** `2`. Eine grössere Zahl gibt weniger Alarme.
6. **Additional configuration** → **Datapoints to alarm** `2` out of `2`.
7. **Next** → Topic `app-alarm` → **Next**.
8. Name `cpu-ungewoehnlich` → **Next** → **Create alarm**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
INSTANZ=i-0123456789abcdef0   # eigene Instance ID
TOPIC_ARN=arn:aws:sns:$AWS_REGION:$KONTO:app-alarm

# 1. Modell anlegen
cat > modell.json <<EOF
{
  "Namespace": "AWS/EC2",
  "MetricName": "CPUUtilization",
  "Dimensions": [{ "Name": "InstanceId", "Value": "${INSTANZ}" }],
  "Stat": "Average"
}
EOF
aws cloudwatch put-anomaly-detector --single-metric-anomaly-detector file://modell.json

# 2. Alarm: Messwert m1 gegen Band ad1 (Breite 2)
cat > metriken.json <<EOF
[
  {
    "Id": "m1",
    "MetricStat": {
      "Metric": {
        "Namespace": "AWS/EC2",
        "MetricName": "CPUUtilization",
        "Dimensions": [{ "Name": "InstanceId", "Value": "${INSTANZ}" }]
      },
      "Period": 300,
      "Stat": "Average"
    },
    "ReturnData": true
  },
  {
    "Id": "ad1",
    "Expression": "ANOMALY_DETECTION_BAND(m1, 2)",
    "ReturnData": true
  }
]
EOF
aws cloudwatch put-metric-alarm --alarm-name cpu-ungewoehnlich \
  --metrics file://metriken.json --threshold-metric-id ad1 \
  --comparison-operator LessThanLowerOrGreaterThanUpperThreshold \
  --evaluation-periods 2 --alarm-actions $TOPIC_ARN
```
Nur nach oben melden: `GreaterThanUpperThreshold`.

## Prüfen, ob es geht
```bash
aws cloudwatch describe-anomaly-detectors --metric-name CPUUtilization \
  --query 'AnomalyDetectors[].StateValue'
aws cloudwatch describe-alarms --alarm-names cpu-ungewoehnlich \
  --query 'MetricAlarms[0].StateValue'
```
Erwartet: zuerst `PENDING_TRAINING`, später `TRAINED`, dann Alarm auf `OK`. In der Konsole zeigt die Grafik ein graues Band.

Auslösen: auf der Instanz mit `timeout 900 sha256sum /dev/zero` CPU-Last erzeugen.

## Typische Fehler
- Alarm bleibt `INSUFFICIENT_DATA` → Modell lernt noch oder die Metrik hat zu wenig Daten.
- `TRAINED_INSUFFICIENT_DATA` → Metrik läuft noch nicht lange genug.
- Zu viele Alarme → Band breiter machen (`3` statt `2`) oder mehr Perioden.
- Im Wettbewerb kein Ergebnis → bei neuen Instanzen besser [fester Schwellwert](alarm-mit-sns.md).

## Aufräumen
Zuerst den Alarm, sonst entsteht das Modell neu.
```bash
aws cloudwatch delete-alarms --alarm-names cpu-ungewoehnlich
aws cloudwatch delete-anomaly-detector --single-metric-anomaly-detector file://modell.json
```

## Mehr dazu
- AWS: [Alarm mit Anomaly Detection](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Anomaly_Detection_Alarm.html)
- [Alarm mit Metric Math](alarm-mit-metric-math.md)
