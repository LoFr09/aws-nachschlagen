[Startseite](../../../README.md) · [CloudWatch](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Mail bekommen, wenn eine Lambda-Funktion Fehler hat

**Dienst:** CloudWatch · **Stichwörter:** alarm, lambda errors, fehler, sns, mail, metrik, summe, treat missing data, fehlende daten, insufficient data, überwachung

## Aufgabe

Der Betrieb will eine Mail, sobald die Funktion `report-schreiber` innerhalb von 5 Minuten mindestens einen Fehler hat. Läuft die Funktion nicht, soll kein Alarm kommen.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. **SNS** (Dienst für Nachrichten): Standard-Thema mit E-Mail-Abo anlegen, Mail bestätigen.
2. **CloudWatch > Alarm erstellen:** Metrik Lambda > Nach Funktionsname > `Errors`.
3. Statistik **Summe**, Zeitraum 5 Minuten, **grösser/gleich 1**. Summe zählt die Fehler.
4. Fehlende Daten als **gut** behandeln. Ohne Aufrufe gibt es keine Werte, und das ist hier in Ordnung.
5. Aktion: bei Alarm an das SNS-Thema.
6. Name `report-schreiber-fehler` und erstellen.

Genauer: [Alarm mit SNS](../alarm-mit-sns.md)

</details>

## Prüfen

Im Code kurz `raise Exception("Test")` einbauen und die Funktion testen. Nach einigen Minuten steht der Alarm auf «Alarm» und die Mail ist da. Code zurückstellen.

## Wenn es nicht geht

- Kein Alarm, obwohl die Funktion «500» antwortet → sie fängt den Fehler selbst ab. Für Lambda ist das ein Erfolg. Nimm einen [Metric Filter auf die Logs](../metric-filter-aus-logs.md).
- Keine Mail → Abo nicht bestätigt.

## Aufräumen

Alarm, Abo, Thema löschen.
