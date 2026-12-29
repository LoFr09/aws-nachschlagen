[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm mit Metric Math (z. B. Fehlerquote in Prozent)

**Dienst:** CloudWatch, Lambda, SNS · **Stichwörter:** metric math, expression, fehlerquote, error rate, prozent, put-metric-alarm, metrics, ReturnData, errors / invocations

## Ziel
Metric Math rechnet mit Messwerten. Beispiel: Alarm, wenn über 5 % der Aufrufe von `report-schreiber` (Lambda) fehlschlagen.

## Voraussetzungen
- Die Funktion wurde schon aufgerufen.
- [SNS-Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md) `app-alarm` (verschickt die Mail).

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric**.
2. **Lambda** → **By Function Name** → `Errors` und `Invocations` von `report-schreiber` ankreuzen.
3. Reiter **Graphed metrics**: bei beiden **Statistic** `Sum`, **Period** `5 minutes`.
4. **Id** ändern: `Errors` → `fehler`, `Invocations` → `aufrufe`.
5. **Add math** → **Start with an empty expression**.
6. `100 * fehler / aufrufe` eintragen → **Apply**.
7. Häkchen bei `fehler` und `aufrufe` **entfernen**. Nur die Rechnung bleibt angehakt.
8. **Select metric**.
9. **Greater** als `5`.
10. **Additional configuration** → **Treat missing data as good** → **Next**.
11. Topic `app-alarm` → **Next** → Name `lambda-fehlerquote` → **Next** → **Create alarm**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Fehlerquote am Load Balancer | `HTTPCode_Target_5XX_Count` und `RequestCount` |
| Zwei Werte zusammenzählen | `a + b` |
| Erst ab 20 Aufrufen rechnen | `IF(aufrufe > 20, 100 * fehler / aufrufe, 0)` |

## Prüfen
Die Grafik im Alarm zeigt Prozent. Schlägt ein Aufruf fehl, kommt eine Mail.

## Typische Fehler
- Alarm lässt sich nicht anlegen → es ist mehr als eine Zeile angehakt.
- `Id` wird abgelehnt → mit einem Kleinbuchstaben beginnen.
- `Insufficient data` → keine Aufrufe, Schritt 10 prüfen.

## Aufräumen
Alarm anhaken → **Actions** → **Delete**.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Composite Alarm](composite-alarm.md) · [AWS: Metric Math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create-alarm-on-metric-math-expression.html)
