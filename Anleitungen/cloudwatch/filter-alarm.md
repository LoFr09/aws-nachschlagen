[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Filter Alarm

## Ziel
Ein Alarm geht los, wenn dein Metrikfilter zu viel zählt.

## Voraussetzungen
Der [Metrikfilter](metrik-beispiele.md) ist gespeichert.

## Schritte in der Konsole
1. CloudWatch → **Protokollverwaltung** → deine Log-Gruppe → Reiter **Metrikfilter** (Metric filters).
2. Filter ankreuzen → **Alarm erstellen** (Create alarm).
3. Die Felder ausfüllen. Beispiel: «3 oder mehr in 10 Minuten».

| Feld | Frag dich | Beispiel |
|---|---|---|
| Statistik (Statistic) | Zähle ich etwas? | **Summe** (Sum) |
| Zeitraum (Period) | In wie vielen Minuten? | 10 Minuten |
| Bedingung | «oder mehr»? | Grösser/Gleich (Greater/Equal) |
| Schwellenwert (Threshold) | Ab welcher Zahl? | `3` |
| Fehlende Daten (Missing data) | Ist nichts zu sehen gut? | «als gut behandeln» (good) |

Die fehlenden Daten findest du unter **Zusätzliche Konfiguration** (Additional configuration).

4. Benachrichtigung: Die Aufgabe will keine? Dann entfernen. Sonst [Alarm Mail](alarm-mail.md).
5. Namen genau aus der Aufgabe abschreiben → erstellen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Nimm |
|---|---|
| 5 **oder mehr** | Grösser/Gleich `5` |
| **mehr als** 5 | Grösser `5` |
| «soll `OK` zeigen, wenn nichts passiert» | fehlende Daten als gut behandeln |

## Prüfen
Nach einigen Minuten steht beim Alarm `OK`.

## Typische Fehler
- Durchschnitt (Average) statt Summe → der Alarm geht nie los.
- `Insufficient data` bleibt → fehlende Daten sind nicht auf «gut» gestellt.
- Metrik fehlt in der Auswahl → Alarm direkt beim Filter erstellen, wie oben.

## Aufräumen
Zuerst den Alarm löschen, dann den Filter.

## Mehr dazu
[Filtermuster bauen](filtermuster-bauen.md) · [Alarm Mail](alarm-mail.md) · [AWS: Alarme](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)

---

**Dienst:** CloudWatch · **Stichwörter:** alarm, metrikfilter, metric filter, summe, sum, period, threshold, schwellenwert, missing data, not breaching, insufficient data, fehlgeschlagene anmeldungen
