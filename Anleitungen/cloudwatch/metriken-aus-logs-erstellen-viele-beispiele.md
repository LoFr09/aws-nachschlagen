[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Metriken aus Logs erstellen (viele Beispiele)

## Ziel
Eine App schreibt Zeilen in ein Logbuch. Ein **Metrikfilter** liest mit und schreibt bei jeder passenden Zeile eine Zahl auf. Daraus entsteht eine Kurve (Metrik).

Die Beispiele sind von einem Laden mit mehreren Filialen:
```
{"typ": "verkauf", "laden": "Zug", "franken": 12, "modus": "echt"}
{"typ": "umtausch", "laden": "Bern", "franken": 8, "modus": "echt"}
```
Links vom Doppelpunkt steht das **Feld**, rechts der **Wert**. Den Weg zu einem Feld schreibst du so: `$.` und das Wort **links**, also `$.laden`.

## Schritte in der Konsole
1. CloudWatch → **Protokollverwaltung** → Log-Gruppe öffnen → Metrikfilter erstellen.
2. Bei **Testmuster** einen Log-Stream wählen und echte Zeilen lesen.
3. **Filtermuster** selbst eintippen → **Testmuster**. Richtige Zeilen? → **Weiter**.
4. Namespace und Metrikname genau aus der Aufgabe abschreiben.
5. Metrikwert, Standardwert und Dimension eintragen.

## Beispiel 1: Zählen, wie oft
Wie viele Umtausche gibt es? Jede Zeile ist ein Strich, also 1.
```
Filtermuster:  { $.typ = "umtausch" }
Metrikwert:    1
Standardwert:  0
```

## Beispiel 2: Zusammenzählen, wie viel
Wie viel Geld kam herein? Die Zahl steht in der Zeile, also gibst du den Weg an.
```
Filtermuster:  { $.typ = "verkauf" }
Metrikwert:    $.franken
```

## Beispiel 3: Pro Filiale
Dimension heisst «pro was?». Hier darf kein Standardwert stehen.
```
Filtermuster:  { $.typ = "verkauf" }
Metrikwert:    $.franken
Standardwert:  leer
Feldname:      Laden
Feldwert:      $.laden
```

## Andere Werte in der Aufgabe?
Das Filtermuster sagt, **welche** Zeilen zählen:
```
Beides muss stimmen    { $.typ = "verkauf" && $.modus = "echt" }
Eines von beiden       { $.typ = "umtausch" || $.typ = "diebstahl" }
Alles ausser           { $.typ = "verkauf" && $.modus != "test" }
Grösser als            { $.franken > 100 }
Feld in einem Feld     { $.kunde.land = "CH" }
```
Die Zeilen sind normaler Text, ohne `{ }`:
```
Ein Wort               ERROR
Mehrere Wörter         "timed out"
Eines von beiden       ?ERROR ?WARN
```
Zugriffe auf eine Webseite, `10.0.0.6 tom [Zeit] "GET /kasse" 503 90`. Jeder Teil bekommt einen Namen:
```
Fehler 500 bis 599     [ip, name, zeit, anfrage, status = 5*, bytes]
```

## Prüfen
Der Filter zählt nur neue Zeilen. Nach einigen Minuten: **Metriken** → dein Namespace.

## Typische Fehler
- 0 Treffer → Feld oder Wert steht so nicht in der Zeile. Gross und klein zählt.
- Feldwert `$.Zug` → falsch, das ist der Wert. Richtig ist `$.laden`.
- Zu viele Treffer → nur ein Wort gesucht. Es kommt auch in Notizen vor, nimm das Feld.

## Aufräumen
Filter löschen. Die Metrik verschwindet von selbst.

## Mehr dazu
[Ein Wort zählen, mit Alarm](ein-wort-in-den-logs-zaehlen-metric-filter.md) · [In Logs suchen](in-logs-suchen-logs-insights.md) · [AWS: Metric Filter](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntaxForMetricFilters.html)

---

**Dienst:** CloudWatch Logs, CloudWatch · **Stichwörter:** metrikfilter, metric filter, filtermuster, filter pattern, metrikwert, metric value, standardwert, default value, dimension, namespace, json log, summe, zählen, pro shop, beispiele, protokollgruppe
