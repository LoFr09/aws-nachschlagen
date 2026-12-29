[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudWatch Logs Insights: Logs abfragen

**Dienst:** CloudWatch Logs · **Stichwörter:** cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results

## Ziel
Logs Insights ist die Suche für Logs. Du findest Fehler und zählst sie.

## Voraussetzungen
Log Group (Ordner für Logs) mit Einträgen, z. B. `/aws/lambda/report-schreiber`.

## Schritte in der Konsole
1. CloudWatch → **Logs** → **Logs Insights**.
2. Log Group auswählen.
3. Zeitraum oben rechts setzen, z. B. `1h`.
4. Abfrage einfügen → **Run query**:
   ```text
   fields @timestamp, @message
   | filter @message like /ERROR/
   | sort @timestamp desc
   | limit 20
   ```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Neueste Einträge | Zeile mit `filter` weglassen |
| Anderes Wort suchen | `ERROR` ersetzen |
| Fehler pro 5 Minuten zählen | Abfrage 1 unten |
| Langsame Lambda-Aufrufe über 1 Sekunde | Abfrage 2 unten |
| Als Grafik zeigen | Reiter **Visualization**, dann **Add to dashboard** |

Abfrage 1:
```text
filter @message like /ERROR/
| stats count(*) as anzahl by bin(5m)
```
Abfrage 2:
```text
fields @timestamp, @requestId, @duration
| filter @type = "REPORT" and @duration > 1000
| sort @duration desc
```
Durchschnitt statt Liste: `| stats avg(@duration), max(@duration) by bin(5m)`.

## Prüfen
Unten steht eine Tabelle mit Zeit und Text.

## Typische Fehler
- Keine Ergebnisse → Zeitraum grösser wählen, Log Group und Region prüfen.
- `ERROR` findet nichts → Gross- und Kleinschreibung zählt. Zuerst die neuesten Einträge ansehen und das Wort abschreiben.
- `@duration` leer → gibt es nur in Lambda-Logs.

## Aufräumen
Nichts, es wurde nur gelesen. Jede Abfrage kostet nach durchsuchter Menge.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Policy: Logs lesen](../../Policy/cloudwatch/logs-lesen.md) · [AWS: Beispiele](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html)
