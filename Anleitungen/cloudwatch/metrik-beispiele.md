[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Metrik Beispiele

## Ziel
Ein **Metrikfilter** liest die Logs mit und macht aus passenden Zeilen eine Kurve (Metrik).

Beispiel: ein Laden mit Filialen.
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
5. Metrikwert, Standardwert und Dimension eintragen:

| Feld in AWS | Frag dich | Eintragen |
|---|---|---|
| Metrikwert | **Wie oft?** | `1` |
| Metrikwert | **Wie viel?** | `$.` und das Feld mit der Zahl |
| Feldname | Wie heisst die Dimension in der Aufgabe? | dieses Wort |
| Feldwert | Wo steht das in der Logzeile? | `$.` und das Wort links |

## Beispiel 1: Zählen, wie oft
Wie oft gab es einen Umtausch?
```
Filtermuster:  { $.typ = "umtausch" }
Metrikwert:    1
Standardwert:  0
```

## Beispiel 2: Zusammenzählen, wie viel
Wie viel Geld kam herein?
```
Filtermuster:  { $.typ = "verkauf" }
Metrikwert:    $.franken
```

## Beispiel 3: Pro Filiale
Eine Dimension heisst «pro was?».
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
Nur neue Zeilen zählen. Nach Minuten: **Metriken** → dein Namespace.

## Typische Fehler
- 0 Treffer → Feld oder Wert falsch geschrieben, auch gross und klein.
- Feldwert `$.Zug` → falsch, richtig ist `$.laden`.
- Zu viele Treffer → das Feld nehmen, nicht nur ein Wort.

## Aufräumen
Filter löschen.

## Mehr dazu
[Ein Wort zählen, mit Alarm](wort-zaehlen.md) · [In Logs suchen](logs-durchsuchen.md) · [AWS: Metric Filter](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntaxForMetricFilters.html)

---

**Dienst:** CloudWatch Logs, CloudWatch · **Stichwörter:** metrikfilter, metric filter, filtermuster, filter pattern, metrikwert, metric value, standardwert, default value, dimension, namespace, json log, summe, zählen, pro shop, beispiele, protokollgruppe, Metriken aus Logs erstellen (viele Beispiele)
