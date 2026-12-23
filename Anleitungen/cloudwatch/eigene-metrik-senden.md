[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene Metrik an CloudWatch senden (Custom Metric)

**Dienst:** CloudWatch · **Stichwörter:** cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken

## Ziel
Eine eigene Metrik `OffeneBestellungen` im Namespace `Webshop` mit der Dimension `Umgebung=prod` senden und in CloudWatch sehen.

## Voraussetzungen
Recht `cloudwatch:PutMetricData` (für Benutzer, EC2-Rolle oder Lambda-Rolle). Namespace frei wählbar, aber **nicht** mit `AWS/` beginnen.

## Schritte in der Konsole
Senden geht in der Konsole nicht, nur per CLI, SDK oder Agent. Ansehen:
1. CloudWatch → **Metrics** → **All metrics**.
2. Im Tab **Browse** den Namespace `Webshop` (unter **Custom namespaces**) → Dimension `Umgebung` → Metrik `OffeneBestellungen` anhaken.
3. Im Tab **Graphed metrics** Statistik und Period einstellen.

Eine neue Metrik kann bis zu 15 Minuten brauchen, bis sie in der Liste auftaucht.

## Schritte mit der CLI
```bash
# 1. Einzelwert senden. Dimensionen hier im Format Name=Wert
aws cloudwatch put-metric-data \
  --namespace Webshop \
  --metric-name OffeneBestellungen \
  --dimensions Umgebung=prod \
  --unit Count \
  --value 7

# 2. Mehrere Werte für eine Kurve (z. B. 5 Werte, 1 pro Minute)
for WERT in 3 5 9 12 4; do
  aws cloudwatch put-metric-data --namespace Webshop --metric-name OffeneBestellungen \
    --dimensions Umgebung=prod --unit Count --value $WERT
  sleep 60
done
```

Aus Python (z. B. in Lambda), die Rolle braucht `cloudwatch:PutMetricData`:
```python
import boto3

cloudwatch = boto3.client("cloudwatch")


def lambda_handler(event, context):
    cloudwatch.put_metric_data(
        Namespace="Webshop",
        MetricData=[
            {
                "MetricName": "OffeneBestellungen",
                "Dimensions": [{"Name": "Umgebung", "Value": "prod"}],
                "Unit": "Count",
                "Value": 7,
            }
        ],
    )
    return {"gesendet": True}
```

## Prüfen, ob es geht
```bash
aws cloudwatch list-metrics --namespace Webshop

aws cloudwatch get-metric-statistics \
  --namespace Webshop \
  --metric-name OffeneBestellungen \
  --dimensions Name=Umgebung,Value=prod \
  --start-time $(date -u -d '-1 hour' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Maximum Sum
```
Erwartet: `list-metrics` zeigt die Metrik mit Dimension `Umgebung`/`prod`. `get-metric-statistics` liefert `Datapoints`. Leere Liste direkt nach dem Senden: ein paar Minuten warten.

## Typische Fehler
- Metrik taucht nicht auf → Region anders als in der Konsole, oder es dauert noch (bis 15 Minuten in der Liste).
- `get-metric-statistics` leer, `list-metrics` zeigt die Metrik → Dimensionen müssen **genau** gleich angegeben werden wie beim Senden (alle Dimensionen, gleiche Schreibweise).
- Dimension-Format verwechselt → `put-metric-data --dimensions` nimmt `Umgebung=prod`, `get-metric-statistics` und `put-metric-alarm --dimensions` nehmen `Name=Umgebung,Value=prod`.
- Einheit falsch (z. B. Prozentwert als `Count`) → später passt der Alarm nicht. Einheit bewusst wählen: `Count`, `Percent`, `Seconds`, `Bytes`.
- `AccessDenied` aus EC2 oder Lambda → der Rolle fehlt `cloudwatch:PutMetricData`.

## Aufräumen
Eigene Metriken lassen sich nicht löschen. Sie verschwinden von selbst, wenn keine Daten mehr kommen.

## Passende Policys
- [CloudWatch-Metriken schreiben](../../Policy/cloudwatch/cloudwatch-metriken-schreiben.md)
- [CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md)
