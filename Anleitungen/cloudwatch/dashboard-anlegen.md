[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# CloudWatch-Dashboard anlegen

**Dienst:** CloudWatch · **Stichwörter:** cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard

## Ziel
Dashboard `webshop-uebersicht` mit drei Widgets: Aufrufe und Fehler von `report-schreiber`, die eigene Metrik `OffeneBestellungen` und ein Textfeld.

## Voraussetzungen
Die Metriken existieren schon (Funktion aufgerufen, eigene Metrik gesendet: [Eigene Metrik senden](eigene-metrik-senden.md)).

## Schritte in der Konsole
1. CloudWatch → **Dashboards** → **Create dashboard** → Name `webshop-uebersicht` → **Create dashboard**.
2. Widget-Typ wählen, z. B. **Line** → Datenquelle **Metrics** → Next.
3. **Lambda** → **By Function Name** → `report-schreiber` / `Invocations` und `Errors` anhaken. Im Tab **Graphed metrics** Statistik `Sum` → **Create widget**.
4. **Add widget** → **Number** oder **Line** → Namespace `Webshop` → `OffeneBestellungen` → **Create widget**.
5. **Add widget** → **Text** → Markdown eintragen → **Create widget**.
6. Oben **Save**. Ohne Save gehen die Widgets verloren.

Tipp: Fertiges Dashboard → **Actions** → **View/edit source** zeigt das JSON. So kannst du ein Konsolen-Dashboard in die CLI übernehmen.

## Schritte mit der CLI
```bash
REGION=eu-central-1

# 1. Dashboard-Body als Datei. x/y/width/height: Raster mit 24 Einheiten Breite.
cat > dashboard.json <<'EOF'
{
  "widgets": [
    {
      "type": "metric",
      "x": 0, "y": 0, "width": 12, "height": 6,
      "properties": {
        "title": "report-schreiber Aufrufe und Fehler",
        "region": "eu-central-1",
        "stat": "Sum",
        "period": 300,
        "view": "timeSeries",
        "metrics": [
          ["AWS/Lambda", "Invocations", "FunctionName", "report-schreiber"],
          ["AWS/Lambda", "Errors", "FunctionName", "report-schreiber"]
        ]
      }
    },
    {
      "type": "metric",
      "x": 12, "y": 0, "width": 12, "height": 6,
      "properties": {
        "title": "Offene Bestellungen",
        "region": "eu-central-1",
        "stat": "Maximum",
        "period": 60,
        "metrics": [
          ["Webshop", "OffeneBestellungen", "Umgebung", "prod"]
        ]
      }
    },
    {
      "type": "text",
      "x": 0, "y": 6, "width": 24, "height": 2,
      "properties": {
        "markdown": "## Webshop\nAufrufe, Fehler und offene Bestellungen"
      }
    }
  ]
}
EOF
python3 -m json.tool dashboard.json > /dev/null && echo "JSON ok"

# 2. Anlegen (oder überschreiben, wenn es den Namen schon gibt)
aws cloudwatch put-dashboard \
  --dashboard-name webshop-uebersicht \
  --dashboard-body file://dashboard.json
```
Aufbau einer Metrik-Zeile: `[Namespace, Metrikname, Dimensionsname, Dimensionswert]`. Mehrere Dimensionen hängen paarweise hinten an.

Alarm als Widget (Alarm-ARN einsetzen):
```json
{
  "type": "alarm",
  "x": 0, "y": 8, "width": 12, "height": 3,
  "properties": {
    "title": "Alarme",
    "alarms": ["arn:aws:cloudwatch:eu-central-1:111122223333:alarm:report-schreiber-fehler"]
  }
}
```

## Prüfen, ob es geht
```bash
aws cloudwatch put-dashboard --dashboard-name webshop-uebersicht --dashboard-body file://dashboard.json
aws cloudwatch get-dashboard --dashboard-name webshop-uebersicht --query DashboardName
```
Erwartet bei `put-dashboard`: `"DashboardValidationMessages": []`. Stehen dort Meldungen, ist ein Widget fehlerhaft. In der Konsole unter **Dashboards** erscheint `webshop-uebersicht` mit Kurven.

## Typische Fehler
- Fehlermeldung beim `put-dashboard` → JSON ungültig → `python3 -m json.tool dashboard.json`.
- Widget leer → `region` fehlt oder falsch, Dimension falsch geschrieben, oder Metrik hat im gewählten Zeitraum keine Daten.
- Konsole: Widgets weg nach Neuladen → **Save** vergessen.
- `put-dashboard` überschreibt das ganze Dashboard → Änderungen immer in der vollständigen Datei machen, nicht nur ein Widget schicken.

## Aufräumen
```bash
aws cloudwatch delete-dashboards --dashboard-names webshop-uebersicht
```

## Passende Policys
- [CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md)
- [CloudWatch-Metriken schreiben](../../Policy/cloudwatch/cloudwatch-metriken-schreiben.md)
