[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudWatch Logs Insights: Logs abfragen

**Dienst:** CloudWatch Logs · **Stichwörter:** cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results

## Ziel
In der Log Group `/aws/lambda/report-schreiber` gezielt suchen: letzte Einträge, Fehler zählen, Laufzeiten auswerten.

## Voraussetzungen
Log Group mit Einträgen, z. B. nach [Test-Event und Logs prüfen](../lambda/test-event-und-logs-pruefen.md).

## Schritte in der Konsole
1. CloudWatch → **Logs** → **Logs Insights**.
2. Log Group `/aws/lambda/report-schreiber` auswählen.
3. Zeitraum oben rechts setzen (z. B. 1h).
4. Abfrage ins Feld schreiben → **Run query**.
5. Ergebnis als Tabelle, bei `stats ... by bin(...)` auch als Grafik im Tab **Visualization**. Mit **Add to dashboard** landet sie auf einem Dashboard.

## Abfragen zum Kopieren
Die 25 neuesten Einträge:
```
fields @timestamp, @message
| sort @timestamp desc
| limit 25
```

Nur Zeilen mit ERROR (`/.../` ist ein regulärer Ausdruck):
```
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

Fehler pro 5 Minuten zählen:
```
filter @message like /ERROR/
| stats count(*) as anzahl by bin(5m)
```

Lambda: Dauer pro 5 Minuten (Zeilen vom Typ REPORT, `@duration` in Millisekunden):
```
filter @type = "REPORT"
| stats avg(@duration), max(@duration), min(@duration) by bin(5m)
```

Lambda: langsame Aufrufe über 1 Sekunde:
```
fields @timestamp, @requestId, @duration
| filter @type = "REPORT" and @duration > 1000
| sort @timestamp desc
| limit 20
```

## Schritte mit der CLI
```bash
LOG_GROUP=/aws/lambda/report-schreiber

# 1. Abfrage starten. Zeiten in Sekunden seit 1970 (epoch). Hier: letzte Stunde.
QUERY_ID=$(aws logs start-query \
  --log-group-name $LOG_GROUP \
  --start-time $(date -u -d '-1 hour' +%s) \
  --end-time $(date -u +%s) \
  --query-string 'fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20' \
  --query queryId --output text)

# 2. Ergebnis holen. Steht "status": "Running", nach ein paar Sekunden nochmals.
aws logs get-query-results --query-id $QUERY_ID
```

## Prüfen, ob es geht
`get-query-results` zeigt `"status": "Complete"` und unter `results` die Zeilen. Leeres `results` bei `Complete`: im Zeitraum gab es keine passenden Einträge.

## Typische Fehler
- Keine Ergebnisse → Zeitraum zu kurz oder falsche Log Group oder Region.
- `ERROR` findet nichts, obwohl Fehler im Log stehen → Gross-/Kleinschreibung zählt, im Log steht z. B. `Error` → zuerst die neuesten 25 Einträge ansehen und das Muster daraus abschreiben.
- CLI-Abfrage liefert nichts oder einen Fehler zur Zeit → Zeiten müssen Sekunden seit 1970 sein → `date +%s` gibt Sekunden.
- Lambda-Felder `@duration`, `@type` leer → Abfrage auf einer Log Group, die keine Lambda-Logs enthält.

## Aufräumen
Nichts. Abfragen legen keine Ressourcen an. Nur mit **Save** gespeicherte Abfragen bleiben stehen.

Quelle Beispielabfragen: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html> (abgerufen 04.12.2026).

## Passende Policys
- [Logs lesen](../../Policy/cloudwatch/logs-lesen.md)
