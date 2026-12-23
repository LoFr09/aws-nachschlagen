[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Metric Filter: aus Log-Zeilen eine Metrik machen

**Dienst:** CloudWatch Logs, CloudWatch · **Stichwörter:** metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events

## Ziel
Jede Log-Zeile mit `ERROR` in `/aws/lambda/report-schreiber` zählt als 1 in der Metrik `Fehleranzahl` (Namespace `Webshop`). Darauf lässt sich ein Alarm setzen.

## Voraussetzungen
Log Group existiert. Der Filter wirkt **nur auf neue** Log-Einträge, nicht rückwirkend. Zum Testen also nach dem Anlegen neue Fehlerzeilen erzeugen.

## Schritte in der Konsole
1. CloudWatch → **Log groups** → `/aws/lambda/report-schreiber` anklicken.
2. **Actions** → **Create metric filter** (oder Tab **Metric filters** → **Create metric filter**).
3. **Filter pattern** `ERROR`. Gross-/Kleinschreibung zählt. Mit **Test pattern** gegen Beispielzeilen prüfen → Next.
4. **Filter name** `report-schreiber-fehler-filter`, **Metric namespace** `Webshop`, **Metric name** `Fehleranzahl`, **Metric value** `1`, **Default value** `0` → Next → **Create metric filter**.
5. Alarm direkt aus dem Filter: Tab **Metric filters** → Filter anhaken → **Create alarm** (Statistik `Sum`).

## Schritte mit der CLI
```bash
LOG_GROUP=/aws/lambda/report-schreiber

# 1. Filter anlegen
aws logs put-metric-filter \
  --log-group-name $LOG_GROUP \
  --filter-name report-schreiber-fehler-filter \
  --filter-pattern 'ERROR' \
  --metric-transformations \
    metricName=Fehleranzahl,metricNamespace=Webshop,metricValue=1,defaultValue=0

# 2. Alarm: mindestens 1 Fehler in 5 Minuten (Sum!)
TOPIC_ARN=$(aws sns create-topic --name bestellungen-alarm --query TopicArn --output text)
aws cloudwatch put-metric-alarm \
  --alarm-name report-schreiber-log-fehler \
  --namespace Webshop \
  --metric-name Fehleranzahl \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions $TOPIC_ARN
```
Der Alarm hat **keine** `--dimensions`, weil der Filter keine Dimensionen setzt.

Weitere Filter Patterns:
| Muster | Trifft |
|---|---|
| `ERROR` | Zeilen, die `ERROR` enthalten |
| `"Task timed out"` | genau diese Wortfolge (mit Leerzeichen in Anführungszeichen) |
| `?ERROR ?Exception` | Zeilen mit `ERROR` **oder** `Exception` |
| `{ $.level = "error" }` | JSON-Logs mit Feld `level` = `error` |

## Prüfen, ob es geht
```bash
aws logs describe-metric-filters --log-group-name /aws/lambda/report-schreiber
```
Erwartet: Filter mit `filterPattern` `ERROR` und der Metrik.

Funktionstest: Funktion so aufrufen, dass sie `ERROR` ins Log schreibt (z. B. `print("ERROR Testfehler")`), ein paar Minuten warten, dann:
```bash
aws cloudwatch get-metric-statistics \
  --namespace Webshop --metric-name Fehleranzahl \
  --start-time $(date -u -d '-30 minutes' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 --statistics Sum
```
Erwartet: ein Datapoint mit `Sum` >= 1.

## Typische Fehler
- Metrik bleibt leer → seit dem Anlegen keine neue passende Zeile geschrieben (Filter wirkt nicht rückwirkend).
- Filter trifft nichts → Gross-/Kleinschreibung (`Error` ≠ `ERROR`) oder Wortfolge ohne Anführungszeichen.
- Alarm zeigt Durchschnitt statt Anzahl → Statistik `Sum` nehmen.
- Alarm `INSUFFICIENT_DATA` → im Alarm Dimensionen angegeben, die der Filter nicht hat, oder Namespace/Name anders geschrieben.
- Default value zusammen mit Dimensionen → geht nicht. Mit Dimensionen den Default value weglassen.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names report-schreiber-log-fehler
aws logs delete-metric-filter --log-group-name /aws/lambda/report-schreiber \
  --filter-name report-schreiber-fehler-filter
```
Zuerst Alarm, dann Filter. Die Metrik selbst lässt sich nicht löschen.

Quellen (abgerufen 04.12.2026): <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html>, <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CountOccurrencesExample.html>

## Passende Policys
- [Logs lesen](../../Policy/cloudwatch/logs-lesen.md)
- [CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md)
- [Log-Retention setzen](../../Policy/cloudwatch/logs-retention-setzen.md)
