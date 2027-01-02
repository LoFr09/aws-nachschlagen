[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Metrik Beispiele

## Ziel
Aus Logzeilen wird eine Zahl, die du als Kurve siehst.

## Zuerst: die Logzeile lesen
```
{"aktion": "einfahrt", "parkhaus": "Nord", "franken": 6}
```
Links vom Doppelpunkt steht das **Feld**, rechts der **Wert**.
`$.parkhaus` heisst: «Nimm, was bei `parkhaus` steht.» Nach `$.` kommt immer das Wort **links**.

## Schritte in der Konsole
1. CloudWatch → **Protokollverwaltung** → Log-Gruppe öffnen → Metrikfilter erstellen.
2. **Filtermuster** eintippen → **Testmuster** → **Weiter**.
3. Die Felder ausfüllen:

| Feld in AWS | Frag dich | Eintragen |
|---|---|---|
| Filtermuster | Welche Zeilen zählen? | `{ $.aktion = "einfahrt" }` |
| Metrikwert | **Wie oft?** | `1` |
| Metrikwert | **Wie viel?** | `$.franken` |
| Standardwert | 0 statt Lücke? | `0`, mit Dimension leer |
| Feldname | Wie heisst die Dimension in der Aufgabe? | `Parkhaus` |
| Feldwert | Wo steht das in der Zeile? | `$.parkhaus` |

Namespace und Metrikname schreibst du aus der Aufgabe ab.

## Beispiel 1: Wie oft fährt jemand ein?
```
Filtermuster:  { $.aktion = "einfahrt" }
Metrikwert:    1
Standardwert:  0
```

## Beispiel 2: Wie viel Geld pro Parkhaus?
«Pro» heisst: Es braucht eine Dimension.
```
Filtermuster:  { $.aktion = "einfahrt" }
Metrikwert:    $.franken
Standardwert:  leer
Feldname:      Parkhaus
Feldwert:      $.parkhaus
```

## Andere Filtermuster
```
Beides muss stimmen    { $.aktion = "einfahrt" && $.parkhaus = "Nord" }
Eines von beiden       { $.aktion = "einfahrt" || $.aktion = "ausfahrt" }
Alles ausser           { $.aktion != "test" }
Grösser als            { $.franken > 100 }
Feld in einem Feld     { $.kunde.land = "CH" }
Text ohne { }          ERROR
Mehrere Wörter         "timed out"
Eines von beiden       ?ERROR ?WARN
Webseite, Fehler 5xx   [ip, name, zeit, anfrage, status = 5*, bytes]
```

## Prüfen
Nur neue Zeilen zählen. Nach einigen Minuten: **Metriken** → dein Namespace.

## Typische Fehler
- 0 Treffer → Wort genau aus der Logzeile abschreiben, nicht den Namen der Metrik.
- `$.Nord` → falsch, das ist der Wert. Richtig ist `$.parkhaus`.
- Summe zu klein → beim Metrikwert steht `1` statt `$.franken`.

## Aufräumen
Filter löschen.

## Mehr dazu
[Filtermuster bauen](filtermuster-bauen.md) · [Filter Alarm](filter-alarm.md) · [Wort zählen](wort-zaehlen.md) · [Logs durchsuchen](logs-durchsuchen.md) · [AWS: Metric Filter](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntaxForMetricFilters.html)

---

**Dienst:** CloudWatch Logs, CloudWatch · **Stichwörter:** metrikfilter, metric filter, filtermuster, filter pattern, metrikwert, metric value, standardwert, default value, dimension, namespace, json log, summe, zählen, pro shop, beispiele, protokollgruppe, Metriken aus Logs erstellen (viele Beispiele)
