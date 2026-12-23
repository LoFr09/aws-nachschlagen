[Startseite](../../../README.md) · [CloudWatch](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Mail bekommen, wenn eine Lambda-Funktion Fehler hat

**Dienst:** CloudWatch · **Stichwörter:** alarm, lambda errors, fehler, sns, mail, metrik, summe, treat missing data, fehlende daten, insufficient data, überwachung

## Aufgabe

Der Betrieb will eine Mail, sobald die Funktion `report-schreiber` innerhalb von 5 Minuten mindestens einen Fehler hat. Läuft die Funktion nicht, soll kein Alarm kommen.

## Lösung

1. **SNS:** Standard-Thema mit E-Mail-Abo, Mail bestätigen.
2. **CloudWatch > Alarm erstellen:** Metrik Lambda > Nach Funktionsname > `Errors`.
3. Statistik **Summe**, Zeitraum 5 Minuten, **grösser/gleich 1**.
   *Warum Summe:* Du willst Fehler zählen. Der Durchschnitt wäre eine Fehlerquote.
4. Fehlende Daten als **gut** behandeln (nicht überschreitend).
   *Warum:* Ohne Aufrufe gibt es keine Werte. Sonst steht der Alarm auf «Unzureichende Daten».
5. Aktion: bei Alarm an das SNS-Thema.

```bash
aws cloudwatch put-metric-alarm --alarm-name report-schreiber-fehler \
  --namespace AWS/Lambda --metric-name Errors \
  --dimensions Name=FunctionName,Value=report-schreiber \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:eu-central-1:111122223333:betrieb-alarm
```

## Prüfen

Funktion mit einem Test aufrufen, der abstürzt (im Code kurz `raise Exception("Test")`). Nach einigen Minuten steht der Alarm auf «Alarm» und die Mail ist da. Code zurückstellen.

## Wenn es nicht geht

- Kein Alarm, obwohl die Funktion «500» antwortet → die Funktion fängt den Fehler selbst ab. Für Lambda ist das ein Erfolg. Dann braucht es einen [Metric Filter auf die Logs](../metric-filter-aus-logs.md).
- Keine Mail → Abo nicht bestätigt.

## Aufräumen

Alarm, Abo, Thema.
