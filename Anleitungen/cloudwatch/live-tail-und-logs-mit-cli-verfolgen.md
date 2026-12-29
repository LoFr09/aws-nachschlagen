[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Logs live mitlesen (Live Tail)

**Dienst:** CloudWatch Logs · **Stichwörter:** live tail, logs tail, follow, aws logs tail, start-live-tail, filter-log-events, echtzeit, mitlesen, fehler suchen, filter pattern

## Ziel
Live Tail zeigt neue Log-Zeilen sofort, während du testest.

## Voraussetzungen
Log Group (Ordner für Logs), z. B. `/aws/lambda/report-schreiber`. Live Tail kostet pro Minute.

## Schritte in der Konsole
1. CloudWatch → **Logs** → **Live tail**.
2. **Select log groups:** deine Log Group wählen, höchstens 10.
3. **Add filter patterns:** z. B. `ERROR`. Leer zeigt alles.
4. **Apply filters**. Es läuft.
5. In einem zweiten Browser-Tab etwas auslösen, z. B. die Funktion testen.
6. Fertig: **Stop**. Sonst kostet es weiter.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Filter |
|---|---|
| Eines von mehreren Wörtern | `?ERROR ?Exception` |
| Mehrere Wörter hintereinander | `"timed out"` |
| Feld in JSON-Logs | `{ $.level = "ERROR" }` |
| Ältere Logs durchsuchen | [Logs Insights](logs-insights-abfrage.md) |

## Prüfen
Bei Lambda ohne Filter erscheinen `START`, deine Ausgaben, `END` und `REPORT`.

## Typische Fehler
- Es kommt nichts → zuerst ohne Filter versuchen. Gross- und Kleinschreibung zählt.
- Log Group fehlt → die Funktion lief noch nie.
- Fehlt sie nach einem Lauf immer noch → der Rolle fehlen `logs:CreateLogGroup`, `logs:CreateLogStream` und `logs:PutLogEvents`.

## Aufräumen
Nur **Stop** drücken.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Policy: Logs lesen](../../Policy/cloudwatch/logs-lesen.md) · [AWS: Live Tail](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatchLogs_LiveTail.html)
