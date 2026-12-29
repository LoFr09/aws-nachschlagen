[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Eigene Zahlen messen (Custom Metric)

## Ziel
Eine Metrik ist ein Messwert über die Zeit. Hier schickt eine Lambda-Funktion eine eigene Zahl: 7 offene Bestellungen.

## Voraussetzungen
Lambda-Funktion mit Python: [Funktion anlegen](../lambda/funktion-erstellen-mit-rolle.md). Ihre Rolle braucht `cloudwatch:PutMetricData`: [Policy](../../Policy/cloudwatch/darf-eigene-messwerte-senden.md).

## Schritte in der Konsole
1. Lambda → Funktion öffnen → Reiter **Code** → Code einfügen:

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

def lambda_handler(event, context):
    cloudwatch.put_metric_data(
        Namespace="Webshop",
        MetricData=[{
            "MetricName": "OffeneBestellungen",
            "Dimensions": [{"Name": "Umgebung", "Value": "prod"}],
            "Unit": "Count",
            "Value": 7,
        }],
    )
```

2. **Deploy**.
3. Reiter **Test** → **Test**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Prozent, Sekunden, Bytes | `Unit`: `Percent`, `Seconds`, `Bytes` |
| Werte getrennt pro Filiale | andere `Dimensions` |
| Jede Minute senden | [Zeitplan für Lambda](../lambda/funktion-nach-zeitplan-starten.md) |
| Die Zahl steht schon im Log | [Metric Filter](ein-wort-in-den-logs-zaehlen-metric-filter.md) |
| Arbeitsspeicher einer Instanz | [CloudWatch Agent](speicher-und-disk-eines-servers-messen-agent.md) |

## Prüfen
CloudWatch → **Metrics** → **All metrics** → `Webshop` → `Umgebung` → `OffeneBestellungen` anhaken. Die Grafik zeigt 7. Neue Metriken erscheinen erst nach bis zu 15 Minuten.

## Typische Fehler
- `AccessDenied` → der Rolle fehlt `cloudwatch:PutMetricData`.
- Namespace wird abgelehnt → er darf nicht mit `AWS/` beginnen.
- Metrik fehlt → noch warten oder falsche Region.
- Alarm ohne Daten → im Alarm dieselbe Dimension wählen wie beim Senden.

## Aufräumen
Metriken kannst du nicht löschen, sie verschwinden von selbst. Funktion löschen, wenn du sie nicht mehr brauchst.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Alarm mit SNS](mail-bei-zu-hohem-wert-alarm.md) · [AWS: Eigene Metriken](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html)

---

**Dienst:** CloudWatch · **Stichwörter:** cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken
