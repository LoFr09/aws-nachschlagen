[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Mail oder Nachricht von SNS kommt nicht an

**Dienst:** SNS · **Stichwörter:** sns, fehlersuche, mail kommt nicht, PendingConfirmation, alarm ohne mail, NumberOfNotificationsFailed, NumberOfNotificationsFilteredOut, queue leer, lambda startet nicht, kms, AuthorizationError

## Ziel
Die Stelle finden, an der die Nachricht hängen bleibt.

## Voraussetzungen
Name des Topics. Setze ihn hier ein:
```bash
TOPIC=betrieb-topic
KONTO=$(aws sts get-caller-identity --query Account --output text)
TOPIC_ARN=arn:aws:sns:eu-central-1:$KONTO:$TOPIC
```

## Der Reihe nach prüfen
**1. Ist das Abo bestätigt?**
```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].[Protocol,Endpoint,SubscriptionArn]' --output table
```
`PendingConfirmation` → Link in der Mail anklicken, auch im Spam suchen. Unbestätigte Abos verschwinden nach 48 Stunden, dann neu anlegen.

**2. Von Hand senden**
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --message "handtest"
```
- Kommt an → der Absender ist das Problem, weiter bei 3.
- Kommt nicht an → die Zustellung ist das Problem, weiter bei 4.

**3. Darf der AWS-Dienst senden?**
```bash
aws sns get-topic-attributes --topic-arn "$TOPIC_ARN" \
  --query 'Attributes.[Policy,KmsMasterKeyId]' --output text
```
- EventBridge oder S3 fehlt in der Policy → [Topic Policy](topic-policy-fuer-aws-dienste.md).
- `KmsMasterKeyId` ist `alias/aws/sns` → AWS-Dienste können nicht senden → [eigener Key](verschluesselung-mit-kms.md).

**4. Verworfen oder fehlgeschlagen?**
```bash
for M in NumberOfMessagesPublished NumberOfNotificationsDelivered \
  NumberOfNotificationsFailed NumberOfNotificationsFilteredOut; do
  echo "$M"
  aws cloudwatch get-metric-statistics --namespace AWS/SNS --metric-name $M \
    --dimensions Name=TopicName,Value=$TOPIC \
    --start-time "$(date -u -d '1 hour ago' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
    --period 3600 --statistics Sum --query 'Datapoints[].Sum' --output text
done
```
- `FilteredOut` steigt → die Filter Policy passt nicht → [Filter Policy](filter-policy-auf-nachrichteninhalt.md).
- `Failed` steigt → weiter bei 5.

**5. Darf SNS ins Ziel?**

| Ziel | Prüfen |
|---|---|
| SQS | Queue Policy erlaubt `sns.amazonaws.com` mit dieser Topic-ARN |
| SQS mit KMS | Key Policy erlaubt `sns.amazonaws.com` |
| Lambda | `aws lambda get-policy` zeigt `sns.amazonaws.com` |
| HTTPS | öffentliches Zertifikat, Antwort innert 15 Sekunden |
| SMS | Nummer in der Sandbox geprüft, Monatslimit nicht erreicht |

**6. Grund noch unklar?** [Zustellung protokollieren](zustellung-protokollieren.md) einschalten und nochmals senden. Für E-Mail gibt es dieses Log nicht.

## Prüfen, ob es geht
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --subject "Test" --message "Test nach Korrektur"
```
Erwartet: eine `MessageId`, und die Nachricht kommt beim Ziel an.

## Typische Fehler
- Alarm löst aus, Mail fehlt → im Alarm ist kein oder ein anderes Topic eingetragen → Alarm → Tab **History**.
- Früher kam die Mail, jetzt nicht → jemand hat **Unsubscribe** angeklickt → neu abonnieren.
- Adresse hat einmal gebounct → SNS sperrt sie 7 Tage → andere Adresse nehmen.

## Aufräumen
Nichts, es wurden nur Testnachrichten gesendet.

## Mehr dazu
- [AWS: E-Mail-Abos](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)
- [AWS: Metriken von SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-monitoring-using-cloudwatch.html)
- [AWS: DLQ und Fehlerarten](https://docs.aws.amazon.com/sns/latest/dg/sns-dead-letter-queues.html)
- [Topic mit E-Mail-Abo](topic-mit-email-abo.md)
