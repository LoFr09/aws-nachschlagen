[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Ablauf eines Zertifikats mit CloudWatch überwachen

**Dienst:** ACM, CloudWatch, SNS · **Stichwörter:** acm, ablauf, expiry, DaysToExpiry, AWS/CertificateManager, alarm, sns, mail, zertifikat läuft ab, put-metric-alarm, INSUFFICIENT_DATA

## Ziel
Du bekommst eine Mail, wenn ein Zertifikat weniger als 30 Tage gültig ist. Der Alarm gilt für **ein** Zertifikat. Für alle: [EventBridge](ablauf-event-mit-eventbridge-melden.md).

## Voraussetzungen
Zertifikat mit Status **Issued**. Alles in derselben Region, bei CloudFront `us-east-1`.

## Schritte in der Konsole
1. SNS (verschickt Mails) → **Topics** → **Create topic** → **Standard**, Name `zertifikat-ablauf` → **Create topic**.
2. **Create subscription** → **Email**, deine Adresse → **Create subscription**.
3. Mail öffnen → **Confirm subscription**.
4. CloudWatch → **Alarms** → **Create alarm** → **Select metric** → **CertificateManager** → **DaysToExpiry** deines Zertifikats.
5. Statistic **Minimum**, Period **1 day**.
6. **Lower** than `30` → **Next**.
7. Topic `zertifikat-ablauf` → **Next** → Name `zertifikat-laeuft-ab` → **Create alarm**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 14 Tage vorher | `14` |
| an mehrere Personen | Schritt 2 pro Adresse |
| mehrere Zertifikate | pro Zertifikat ein Alarm |

## Prüfen
Nach einiger Zeit steht der Alarm auf **OK**. Mail testen: Schwelle kurz auf `400` stellen, dann kommt sie beim nächsten Messwert.

## Typische Fehler
- «Insufficient data» → der Wert kommt nur zweimal pro Tag. Warten.
- Metrik fehlt → falsche Region oder Zertifikat ganz neu.
- Keine Mail → in SNS muss **Confirmed** stehen.
- Alarm bei Amazon-Zertifikat → Erneuern klappt nicht. CNAME (DNS-Eintrag) und Verwendung prüfen.

## Aufräumen
Alarm löschen, dann das Topic.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Alarm mit SNS](../cloudwatch/alarm-mit-sns.md) · AWS: [Metriken](https://docs.aws.amazon.com/acm/latest/userguide/cloudwatch-metrics.html), [Erneuerung](https://docs.aws.amazon.com/acm/latest/userguide/dns-renewal-validation.html)
