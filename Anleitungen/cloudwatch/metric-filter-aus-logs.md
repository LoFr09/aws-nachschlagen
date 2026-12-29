[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Metric Filter: aus Log-Zeilen eine Metrik machen

**Dienst:** CloudWatch Logs, CloudWatch · **Stichwörter:** metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events

## Ziel
Ein Metric Filter zählt Wörter im Log. Jede Zeile mit `ERROR` gibt 1. Auf diese Zahl (Metrik) kannst du einen Alarm setzen.

## Voraussetzungen
Log Group (Ordner für Logs), z. B. `/aws/lambda/report-schreiber`. Der Filter zählt **nur neue** Zeilen.

## Schritte in der Konsole
1. CloudWatch → **Log groups** → `/aws/lambda/report-schreiber`.
2. **Actions** → **Create metric filter**.
3. **Filter pattern** `ERROR` → **Next**.
4. **Filter name** `report-schreiber-fehler-filter`, **Metric namespace** `Webshop`, **Metric name** `Fehleranzahl`.
5. **Metric value** `1`, **Default value** `0` → **Next** → **Create metric filter**.
6. Reiter **Metric filters** → Filter anhaken → **Create alarm**.
7. **Statistic** `Sum`, **Greater/Equal** `1`. Weiter wie bei [Alarm mit SNS](alarm-mit-sns.md) ab Schritt 5.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Filter pattern |
|---|---|
| Mehrere Wörter hintereinander | `"Task timed out"` |
| Eines von zwei Wörtern | `?ERROR ?Exception` |
| Feld in JSON-Logs | `{ $.level = "error" }` |
| Zahl aus dem Log übernehmen | `{ $.size = * }`, **Metric value** `$.size` |

## Prüfen
1. In der Funktion `print("ERROR Test")` einbauen und sie testen.
2. Nach einigen Minuten: **Metrics** → **All metrics** → `Webshop` → `Fehleranzahl` zeigt 1.

## Typische Fehler
- Metrik fehlt → seit dem Anlegen kam keine passende Zeile.
- Filter trifft nichts → `Error` ist nicht `ERROR`.
- Default value geht nicht → bei gesetzten Dimensionen (Unterteilungen) weglassen.

## Aufräumen
Zuerst den Alarm, dann den Filter löschen. Die Metrik verschwindet von selbst.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Policy: Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md) · [AWS: Metric Filter](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html)
