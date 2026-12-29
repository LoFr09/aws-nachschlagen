[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Composite Alarm: nur melden, wenn zwei Alarme zutreffen

**Dienst:** CloudWatch, SNS · **Stichwörter:** composite alarm, zusammengesetzter alarm, alarm rule, AND, OR, NOT, put-composite-alarm, weniger fehlalarme, actions suppressor

## Ziel
Ein Composite Alarm schaut auf andere Alarme. Beispiel: Eine Mail kommt nur, wenn CPU **und** Netzwerk gleichzeitig hoch sind.

## Voraussetzungen
- [SNS-Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md) `app-alarm` (verschickt die Mail).
- Alles im selben Konto und in derselben Region.

## Schritte in der Konsole
1. Alarm `cpu-hoch` anlegen: `CPUUtilization`, `Average`, über `80` ([Anleitung](alarm-mit-sns.md)). Bei der Benachrichtigung **Remove** wählen.
2. Alarm `netz-hoch` gleich anlegen: `NetworkIn`, `Sum`, über `100000000` (Bytes).
3. CloudWatch → **Alarms** → **All alarms** → beide ankreuzen.
4. **Create composite alarm**.
5. Bedingung ersetzen:
   ```text
   ALARM("cpu-hoch") AND ALARM("netz-hoch")
   ```
6. **Next** → Topic `app-alarm` → **Next**.
7. Name `server-ueberlastet` → **Next** → **Create composite alarm**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Einer von beiden genügt | `ALARM("a") OR ALARM("b")` |
| Nicht während der Wartung | `ALARM("a") AND NOT ALARM("wartung")` |

## Prüfen
1. Bei `cpu-hoch` die Grenze auf `0` stellen: Der Composite Alarm bleibt auf `OK`.
2. Bei `netz-hoch` auch: Er wechselt auf `In alarm` und eine Mail kommt.
3. Beide Grenzen zurückstellen.

## Typische Fehler
- Trotzdem viele Mails → die Einzelalarme haben noch eine eigene Benachrichtigung.
- Fehler beim Anlegen → Alarmname in der Bedingung falsch geschrieben.
- EC2- oder Auto-Scaling-Aktion fehlt → die geht nur an normalen Alarmen.

## Aufräumen
Zuerst `server-ueberlastet` löschen, dann `cpu-hoch` und `netz-hoch`.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · AWS: [Composite Alarm](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html), [Alarme kombinieren](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-combining.html)
