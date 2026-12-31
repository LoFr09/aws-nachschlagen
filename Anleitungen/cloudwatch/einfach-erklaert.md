[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudWatch einfach erklärt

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
| Mail bei hoher CPU oder bei Fehlern | [Mail bei zu hohem Wert (Alarm)](mail-bei-zu-hohem-wert-alarm.md) |
| Mehr als 5 % Fehler | [Alarm ab einer Fehlerquote in Prozent (Metric Math)](alarm-ab-einer-fehlerquote-in-prozent-metric-math.md) |
| Nur wenn zwei Dinge zutreffen | [Nur melden, wenn zwei Alarme zutreffen (Composite Alarm)](nur-melden-wenn-zwei-alarme-zutreffen-composite-alarm.md) |
| Ungewöhnlich, keine feste Grenze | [Alarm bei ungewöhnlichen Werten (Anomaly Detection)](alarm-bei-ungewoehnlichen-werten-anomaly-detection.md) |
| Hängende Instanz selbst neu starten | [Hängenden Server automatisch neu starten](haengenden-server-automatisch-neu-starten.md) |
| Arbeitsspeicher oder Disk einer Instanz | [Speicher und Disk eines Servers messen (Agent)](speicher-und-disk-eines-servers-messen-agent.md) |
| Zahl aus der eigenen App | [Eigene Zahlen messen (Custom Metric)](eigene-zahlen-messen-custom-metric.md) |
| Wort `ERROR` im Log zählen | [Ein Wort in den Logs zählen (Metric Filter)](ein-wort-in-den-logs-zaehlen-metric-filter.md) |
| Zahlen aus Logs, zusammenzählen, pro Filiale | [Metriken aus Logs erstellen (viele Beispiele)](metriken-aus-logs-erstellen-viele-beispiele.md) |
| Log-Zeile sofort verarbeiten | [Neue Log-Zeilen sofort verarbeiten (Subscription Filter)](neue-log-zeilen-sofort-verarbeiten-subscription-filter.md) |
| In Logs suchen | [In Logs suchen (Logs Insights)](in-logs-suchen-logs-insights.md) |
| Logs nach 30 Tagen löschen | [Logs nach einer Zeit löschen (Retention)](logs-nach-einer-zeit-loeschen-retention.md) |
| Alles auf einer Seite sehen | [Alle Werte auf einer Seite (Dashboard)](alle-werte-auf-einer-seite-dashboard.md) |
| Ist die Webseite erreichbar? | [Prüfen, ob die Webseite erreichbar ist (Canary)](pruefen-ob-die-webseite-erreichbar-ist-canary.md) |


## Neue Aufgabe? So gehst du vor
1. Geht es um eine Zahl (Metrik) oder um Text (Log)?
2. Aufschreiben: Welche Grenze, wie lange, wer bekommt die Meldung?
3. Anzahl zählen → `Sum`. Auslastung → `Average`.

## Prüfen
**Alarms** → **All alarms**: Der Alarm steht auf `OK` oder `In alarm`.

## Typische Fehler
- `Insufficient data` → falsche Dimension oder noch keine Werte.
- Keine Mail → Link in der Bestätigungsmail anklicken.

---

**Dienst:** CloudWatch · **Stichwörter:** cloudwatch, einfach erklärt, überblick, welcher alarm, monitoring, unbekannte aufgabe
