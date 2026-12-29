[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# CloudWatch einfach erklärt

**Dienst:** CloudWatch · **Stichwörter:** cloudwatch, einfach erklärt, überblick, welcher alarm, monitoring, unbekannte aufgabe

## Ziel
CloudWatch ist das Armaturenbrett im Auto. Es zeigt Messwerte, schreibt mit und warnt dich.

## Wörter
| Wort | Heisst |
|---|---|
| Metrik | ein Messwert über die Zeit |
| Dimension | wovon der Wert ist, z. B. welche Instanz |
| Alarm | meldet, wenn ein Wert zu hoch oder zu tief ist |
| Log Group | der Ordner für Logs (Textzeilen einer App) |


## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Mail bei hoher CPU oder bei Fehlern | [Alarm mit SNS](alarm-mit-sns.md) |
| Mehr als 5 % Fehler | [Metric Math](alarm-mit-metric-math.md) |
| Nur wenn zwei Dinge zutreffen | [Composite Alarm](composite-alarm.md) |
| Ungewöhnlich, keine feste Grenze | [Anomaly Detection](anomaly-detection-alarm.md) |
| Hängende Instanz selbst neu starten | [Alarm mit Reboot](alarm-startet-instanz-neu.md) |
| Arbeitsspeicher oder Disk einer Instanz | [CloudWatch Agent](cloudwatch-agent-auf-ec2.md) |
| Zahl aus der eigenen App | [Eigene Metrik](eigene-metrik-senden.md) |
| Wort `ERROR` im Log zählen | [Metric Filter](metric-filter-aus-logs.md) |
| Log-Zeile sofort verarbeiten | [Subscription Filter](subscription-filter-an-lambda.md) |
| In Logs suchen | [Logs Insights](logs-insights-abfrage.md) |
| Logs nach 30 Tagen löschen | [Retention](log-group-mit-retention-und-kms.md) |
| Alles auf einer Seite sehen | [Dashboard](dashboard-anlegen.md) |
| Ist die Webseite erreichbar? | [Canary](synthetics-canary-fuer-webseite.md) |


## Neue Aufgabe? So gehst du vor
1. Geht es um eine Zahl (Metrik) oder um Text (Log)?
2. Aufschreiben: Welche Grenze, wie lange, wer bekommt die Meldung?
3. Anzahl zählen → `Sum`. Auslastung → `Average`.

## Prüfen
**Alarms** → **All alarms**: Der Alarm steht auf `OK` oder `In alarm`.

## Typische Fehler
- `Insufficient data` → falsche Dimension oder noch keine Werte.
- Keine Mail → Link in der Bestätigungsmail anklicken.
