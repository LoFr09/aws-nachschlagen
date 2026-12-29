[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Mail oder Nachricht von SNS kommt nicht an

**Dienst:** SNS · **Stichwörter:** sns, fehlersuche, mail kommt nicht, PendingConfirmation, alarm ohne mail, NumberOfNotificationsFailed, NumberOfNotificationsFilteredOut, queue leer, lambda startet nicht, kms, AuthorizationError

## Ziel
Die Stelle finden, an der die Nachricht hängen bleibt: beim Absender, im Topic oder beim Empfänger.

## Der Reihe nach prüfen
1. **Abo bestätigt?** SNS → Topic → **Subscriptions**. Bei **Pending confirmation** den Link in der Mail anklicken, auch im Spam suchen.
2. **Von Hand senden:** Topic → **Publish message**. Kommt es an, liegt es am Absender. Sonst am Empfänger.

| Woran es liegt | Nachsehen | Beheben |
|---|---|---|
| Absender ist ein AWS-Dienst | Topic → **Access policy** | [Dienst erlauben](topic-policy-fuer-aws-dienste.md) |
| Topic verschlüsselt mit `alias/aws/sns` | Topic → **Encryption** | [eigener Key](verschluesselung-mit-kms.md) |
| Absender ist Lambda oder EC2 | Rolle | `sns:Publish` ergänzen |
| Abo hat einen Filter | Abo → **Subscription filter policy** | [Filter anpassen](filter-policy-auf-nachrichteninhalt.md) |
| Empfänger SQS | Queue Policy, bei KMS die Key Policy | `sns.amazonaws.com` erlauben |
| Empfänger Lambda | **Configuration** → **Triggers** | SNS neu hinzufügen |
| Empfänger HTTPS | Zertifikat, Antwort innert 15 Sekunden | [Webhook](https-endpunkt-abonnieren.md) |
| Empfänger SMS | Nummer geprüft, Monatslimit | [Sandbox](sms-senden-und-sandbox.md) |

**Grund noch unklar?** [Zustellung protokollieren](zustellung-protokollieren.md) und nochmals senden. Für Mail geht das nicht.

## Prüfen
Nochmals **Publish message**. Die Nachricht kommt an.

## Typische Fehler
- Alarm löst aus, Mail fehlt → im Alarm ist kein oder ein anderes Topic eingetragen.
- Mail kam früher, jetzt nicht → jemand hat **Unsubscribe** angeklickt. Neu abonnieren.
- Adresse war einmal unzustellbar → SNS sperrt sie 7 Tage. Andere Adresse nehmen.

## Aufräumen
Nichts.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [AWS: E-Mail-Abos](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) · [AWS: Metriken](https://docs.aws.amazon.com/sns/latest/dg/sns-monitoring-using-cloudwatch.html) · [AWS: Fehlerarten](https://docs.aws.amazon.com/sns/latest/dg/sns-dead-letter-queues.html)
