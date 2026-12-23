[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudWatch-Alarm mit SNS-Benachrichtigung

**Dienst:** CloudWatch, SNS · **Stichwörter:** cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state

## Ziel
Zwei typische Alarme mit Mail über das Topic `bestellungen-alarm`:
- CPU einer EC2-Instanz über 70 % (Durchschnitt über 5 Minuten, 2-mal hintereinander).
- Fehler der Funktion `report-schreiber`: mindestens 1 Fehler in 5 Minuten.

## Voraussetzungen
- SNS-Topic mit bestätigtem E-Mail-Abo: [Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md).
- Die Metrik existiert (Instanz läuft bzw. Funktion wurde schon aufgerufen).

Vor dem Anlegen die drei Dinge klären, an denen Alarme am häufigsten scheitern:
| Frage | CPU-Alarm | Fehler-Alarm |
|---|---|---|
| Statistik | `Average` | `Sum` (Anzahl). `Average` wäre der Anteil fehlerhafter Aufrufe |
| Einheit des Schwellwerts | Prozent als Zahl: `70`, nicht `0.7` | Anzahl: `1` |
| Metrik und Dimension | `AWS/EC2`, `CPUUtilization`, `InstanceId` | `AWS/Lambda`, `Errors`, `FunctionName` |

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric**.
2. CPU: **EC2** → **Per-Instance Metrics** → Zeile mit der Instance ID und `CPUUtilization` anhaken → **Select metric**.
   Fehler: **Lambda** → **By Function Name** → `report-schreiber` / `Errors`.
3. **Statistic** (`Average` bzw. `Sum`) und **Period** `5 minutes` prüfen. Der Name im Feld Metric name bleibt die Metrik, nicht der Alarmname.
4. Conditions: **Static**, CPU **Greater** `70`, Fehler **Greater/Equal** `1`. Unter **Additional configuration** die Datapoints to alarm (z. B. `2 out of 2`) und **Missing data treatment**.
5. Next → Notification: Alarm state trigger **In alarm**, **Select an existing SNS topic** → `bestellungen-alarm`.
6. Next → Alarm name `report-schreiber-fehler` bzw. `webshop-cpu-hoch` → **Create alarm**.

## Schritte mit der CLI
```bash
TOPIC_ARN=$(aws sns create-topic --name bestellungen-alarm --query TopicArn --output text)
INSTANZ_ID=i-0123456789abcdef0   # eigene Instance ID eintragen

# 1. CPU > 70 % im Durchschnitt, 2 Perioden à 5 Minuten
aws cloudwatch put-metric-alarm \
  --alarm-name webshop-cpu-hoch \
  --alarm-description "CPU ueber 70 Prozent" \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANZ_ID \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 70 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions $TOPIC_ARN \
  --unit Percent

# 2. Mindestens 1 Lambda-Fehler in 5 Minuten. Keine Daten = kein Fehler.
aws cloudwatch put-metric-alarm \
  --alarm-name report-schreiber-fehler \
  --namespace AWS/Lambda \
  --metric-name Errors \
  --dimensions Name=FunctionName,Value=report-schreiber \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions $TOPIC_ARN
```
Auch beim Zurückkehren auf OK benachrichtigen: zusätzlich `--ok-actions $TOPIC_ARN`.

Alarm auf eine eigene Metrik: gleiche Befehle mit `--namespace Webshop --metric-name OffeneBestellungen --dimensions Name=Umgebung,Value=prod` (siehe [Eigene Metrik senden](eigene-metrik-senden.md)). Die Dimensionen müssen genau zu denen beim Senden passen.

## Prüfen, ob es geht
```bash
aws cloudwatch describe-alarms --alarm-names webshop-cpu-hoch report-schreiber-fehler \
  --query 'MetricAlarms[].{Name:AlarmName,Status:StateValue,Statistik:Statistic,Schwelle:Threshold,Aktion:AlarmActions}'

# Benachrichtigung testen, ohne echte Last: Zustand von Hand setzen
aws cloudwatch set-alarm-state \
  --alarm-name report-schreiber-fehler \
  --state-value ALARM \
  --state-reason "Test von Hand"
```
Erwartet: Status `OK` oder `INSUFFICIENT_DATA`, nach `set-alarm-state` kommt eine Mail. Bei der nächsten Auswertung setzt CloudWatch den Zustand wieder nach den echten Daten.

## Typische Fehler
- Alarm bleibt `INSUFFICIENT_DATA` → Dimension falsch (andere Instance ID, Tippfehler im Funktionsnamen) oder Metrik hat noch keine Daten → im Metrik-Browser prüfen, ob es genau diese Kombination gibt.
- Schwellwert `0.7` statt `70` → CPU ist in Prozent als Zahl 0–100.
- Fehler-Alarm mit `Average` → misst den Anteil, nicht die Anzahl → `Sum`.
- Alarmname ins Feld Metric name geschrieben → Metrik gibt es nicht, Alarm bleibt ohne Daten.
- Einheit falsch (`--unit` passt nicht zur Metrik, z. B. GiB statt Bytes) → Alarm sieht keine Daten → `--unit` weglassen oder die Einheit der Metrik nehmen.
- Alarm geht auf ALARM, keine Mail → Abo nicht bestätigt, oder `--alarm-actions` fehlt.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names webshop-cpu-hoch report-schreiber-fehler
```
Dann Topic: [Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md).

## Passende Policys
- [CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md)
- [SNS veröffentlichen](../../Policy/sqs-sns/sns-veroeffentlichen.md)
