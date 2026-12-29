[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudWatch-Alarm mit SNS-Benachrichtigung

**Dienst:** CloudWatch, SNS · **Stichwörter:** cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state

## Ziel
Ein Alarm überwacht einen Messwert (Metrik). Ist er zu hoch, schickt SNS (Dienst für Nachrichten) eine Mail. Beispiel: CPU über 70 %.

## Voraussetzungen
- [SNS-Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md) `bestellungen-alarm`, Abo bestätigt.
- Die Instanz läuft schon ein paar Minuten.

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric**.
2. **EC2** → **Per-Instance Metrics** → deine Instanz mit `CPUUtilization` anhaken → **Select metric**.
3. **Statistic** `Average`, **Period** `5 minutes`.
4. **Static**, **Greater**, `70` (Prozent, nicht `0.7`).
5. **Additional configuration** → **Datapoints to alarm** `2 out of 2` → **Next**.
6. **In alarm** → **Select an existing SNS topic** → `bestellungen-alarm` → **Next**.
7. Name `webshop-cpu-hoch` → **Next** → **Create alarm**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Fehler einer Lambda-Funktion | **Lambda** → **By Function Name** → `Errors`, `Sum`, **Greater/Equal** `1` |
| Load Balancer liefert Fehler | **ApplicationELB**, `HTTPCode_Target_5XX_Count`, `Sum` |
| «Keine Daten ist in Ordnung» | **Missing data treatment** → **Treat missing data as good** |
| Auch melden, wenn es wieder gut ist | zweite Notification mit **OK** |

## Prüfen
Alarm öffnen → **Actions** → **Edit** → Grenze auf `0` stellen und speichern. Nach einigen Minuten kommt eine Mail. Danach zurückstellen.

## Typische Fehler
- `Insufficient data` → falsche Instanz gewählt oder noch keine Werte.
- Fehler zählen mit `Average` → `Sum` nehmen.
- Keine Mail → Abo nicht bestätigt.

## Aufräumen
Alarm anhaken → **Actions** → **Delete**. Dann das Topic.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Policy: Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md) · [Policy: SNS](../../Policy/sqs-sns/sns-veroeffentlichen.md)
