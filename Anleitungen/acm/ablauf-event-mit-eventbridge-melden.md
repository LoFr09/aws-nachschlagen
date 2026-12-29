[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Ablauf aller Zertifikate mit EventBridge melden

**Dienst:** ACM, EventBridge, SNS · **Stichwörter:** acm, eventbridge, ACM Certificate Approaching Expiration, ACM Certificate Expired, Renewal Action Required, aws.acm, DaysBeforeExpiry, put-account-configuration, sns, mail, ablauf

## Ziel
Du bekommst eine Mail für **jedes** Zertifikat der Region, das bald abläuft. ACM meldet das täglich: importierte ab 45 Tagen vorher, öffentliche ab 30.

## Voraussetzungen
Alles in der Region der Zertifikate. Für CloudFront nochmals in `us-east-1`.

## Schritte in der Konsole
1. SNS (verschickt Mails) → **Create topic** → **Standard**, Name `acm-meldungen` → **Create topic**.
2. **Create subscription** → **Email**, deine Adresse → **Create subscription** → Link in der Mail anklicken.
3. EventBridge (reagiert auf Ereignisse) → **Rules** → **Create rule** → Name `acm-ablauf`, Event bus **default**, **Rule with an event pattern** → **Next**.
4. **Custom pattern (JSON editor)** → Text einfügen → **Next**.
5. **AWS service** → **SNS topic** → `acm-meldungen` → **Next** → **Next**.
6. **Create rule**. Die Rechte setzt die Konsole.

```json
{
  "source": ["aws.acm"],
  "detail-type": [
    "ACM Certificate Approaching Expiration",
    "ACM Certificate Expired",
    "ACM Certificate Renewal Action Required",
    "ACM Certificate Available"
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 60 Tage vorher | Certificate Manager → **Settings** → **Expiration events** |
| nur ein Zertifikat | [CloudWatch-Alarm](ablauf-ueberwachen-mit-cloudwatch.md) |
| nur Ablauf melden | Zeile mit `Available` weg, sie dient zum Testen |

## Prüfen
[Testzertifikat importieren](aufgaben/eigenes-zertifikat-importieren.md). Es kommt eine Mail mit `ACM Certificate Available`.

## Typische Fehler
- Keine Mail → Link in der Mail nicht angeklickt, oder die [Policy am Topic](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md) fehlt.
- Regel reagiert nicht → falsche Region.
- Kein `Expired` bei importierten → gibt es dort nicht.

## Aufräumen
Testzertifikat, Regel und Topic löschen. Geänderte Tage zurückstellen.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Regel mit Event Pattern](../eventbridge/regel-mit-event-pattern.md) · [AWS: ACM-Events](https://docs.aws.amazon.com/acm/latest/userguide/supported-events.html)
