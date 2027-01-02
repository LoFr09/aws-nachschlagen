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
| Mail bei hoher CPU oder bei Fehlern | [Alarm Mail](alarm-mail.md) |
| Mehr als 5 % Fehler | [Fehlerquote](fehlerquote.md) |
| Nur wenn zwei Dinge zutreffen | [Zwei Alarme](zwei-alarme.md) |
| Ungewöhnlich, keine feste Grenze | [Ungewöhnliche Werte](ungewoehnliche-werte.md) |
| Hängende Instanz selbst neu starten | [Server neustarten](server-neustarten.md) |
| Arbeitsspeicher oder Disk einer Instanz | [Agent](agent.md) |
| Zahl aus der eigenen App | [Eigene Metrik](eigene-metrik.md) |
| Wort `ERROR` im Log zählen | [Wort zählen](wort-zaehlen.md) |
| Nur bestimmte Logzeilen zählen | [Filtermuster bauen](filtermuster-bauen.md) |
| Alarm, wenn der Filter zu viel zählt | [Filter Alarm](filter-alarm.md) |
| Zahlen aus Logs, zusammenzählen, pro Filiale | [Metrik Beispiele](metrik-beispiele.md) |
| Log-Zeile sofort verarbeiten | [Logs weiterleiten](logs-weiterleiten.md) |
| In Logs suchen | [Logs durchsuchen](logs-durchsuchen.md) |
| Logs nach 30 Tagen löschen | [Logs löschen](logs-loeschen.md) |
| Alles auf einer Seite sehen | [Dashboard](dashboard.md) |
| Ist die Webseite erreichbar? | [Webseite überwachen](webseite-ueberwachen.md) |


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
