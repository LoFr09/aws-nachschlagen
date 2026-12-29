[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm bei ungewöhnlichen Werten (Anomaly Detection)

**Dienst:** CloudWatch, SNS · **Stichwörter:** anomaly detection, anomalie, band, ANOMALY_DETECTION_BAND, put-anomaly-detector, LessThanLowerOrGreaterThanUpperThreshold, kein fester schwellwert

## Ziel
CloudWatch lernt, was normal ist. Der Alarm meldet, wenn die CPU davon abweicht. Du brauchst keine feste Grenze.

## Voraussetzungen
- Instanz, die schon länger läuft. Das Band (normaler Bereich) erscheint erst nach bis zu 3 Stunden.
- [SNS-Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md) `app-alarm` (verschickt die Mail).

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric**.
2. **EC2** → **Per-Instance Metrics** → `CPUUtilization` deiner Instanz → **Select metric**.
3. **Conditions** → **Anomaly detection**.
4. **Outside of the band** wählen.
5. **Anomaly detection threshold:** `2`.
6. **Additional configuration** → **Datapoints to alarm** `2` out of `2` → **Next**.
7. Topic `app-alarm` → **Next**.
8. Name `cpu-ungewoehnlich` → **Next** → **Create alarm**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur melden, wenn der Wert zu hoch ist | **Greater than the band** |
| Weniger Alarme | Threshold `3` statt `2` |
| Ergebnis wird sofort verlangt | [Feste Grenze](alarm-mit-sns.md) nehmen |

## Prüfen
Alarm öffnen: Die Grafik zeigt ein graues Band, der Alarm steht auf `OK`.

## Typische Fehler
- `Insufficient data` → CloudWatch lernt noch oder die Instanz ist zu neu.
- Zu viele Alarme → Band breiter machen.

## Aufräumen
Kostet laufend. Zuerst den Alarm löschen, sonst entsteht das gelernte Modell neu. Dann in **Metrics** die CPU wählen → **Graphed metrics** → `ANOMALY_DETECTION_BAND` → **Delete anomaly detection model**.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Metric Math](alarm-mit-metric-math.md) · [AWS: Anomaly Detection](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Anomaly_Detection_Alarm.html)
