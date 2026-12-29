[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudWatch-Dashboard anlegen

**Dienst:** CloudWatch · **Stichwörter:** cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard

## Ziel
Ein Dashboard zeigt Kurven, Zahlen und Texte auf einer Seite. Jedes Feld darauf heisst Widget. Beispiel: Aufrufe und Fehler der Funktion `report-schreiber`.

## Voraussetzungen
Die Messwerte (Metriken) gibt es schon. Rufe die Funktion einmal auf.

## Schritte in der Konsole
1. CloudWatch → **Dashboards** → **Create dashboard**.
2. Name `webshop-uebersicht` → **Create dashboard**.
3. **Line** → Datenquelle **Metrics** → **Next**.
4. **Lambda** → **By Function Name** → bei `report-schreiber` `Invocations` und `Errors` anhaken.
5. Reiter **Graphed metrics** → **Statistic** `Sum` → **Create widget**.
6. Oben **Save**. Ohne Save ist alles weg.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur die aktuelle Zahl zeigen | **Add widget** → **Number** |
| Überschrift oder Erklärung | **Add widget** → **Text** |
| Eigene Metrik | **Add widget** → dein Namespace, z. B. `Webshop` |
| Alarm anzeigen | **Alarms** → Alarm anhaken → **Add to Dashboard** |
| Ergebnis einer Log-Suche | [Logs Insights](logs-insights-abfrage.md) → **Add to dashboard** |
| Dashboard aus JSON übernehmen | **Actions** → **View/edit source** |

## Prüfen
Seite neu laden. Das Dashboard steht in der Liste und zeigt Kurven.

## Typische Fehler
- Widget leer → Zeitraum oben rechts grösser wählen.
- Immer noch leer → falsche Region oder die Metrik hat keine Werte.
- Widgets weg nach dem Neuladen → **Save** vergessen.

## Aufräumen
Dashboard in der Liste unter **Dashboards** löschen.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Eigene Metrik senden](eigene-metrik-senden.md) · [Policy: Metriken schreiben](../../Policy/cloudwatch/cloudwatch-metriken-schreiben.md)
