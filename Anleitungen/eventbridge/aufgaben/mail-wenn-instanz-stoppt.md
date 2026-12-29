[Startseite](../../../README.md) · [EventBridge und Scheduler](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Mail bekommen, wenn eine EC2-Instanz stoppt

**Dienst:** EventBridge · **Stichwörter:** event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung

## Aufgabe
Sobald eine Instanz gestoppt oder beendet wird, bekommt der Betrieb eine Mail.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

«Sobald etwas in AWS passiert» heisst: EventBridge-Regel. Mail heisst: SNS.

1. SNS → Topic vom Typ **Standard** mit Mail-Abo anlegen, Mail bestätigen: [Anleitung](../../sns/topic-mit-email-abo.md).
2. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
3. Name `instanz-gestoppt`, **Rule with an event pattern** → **Next**.
4. **Custom pattern (JSON editor)**, einfügen → **Next**.

   ```json
   {
     "source": ["aws.ec2"],
     "detail-type": ["EC2 Instance State-change Notification"],
     "detail": { "state": ["stopped", "terminated"] }
   }
   ```

5. **AWS service** → **SNS topic** → dein Topic → **Next** bis **Create rule**.

Nur eine Instanz? Unter `detail` ergänzen: `"instance-id": ["i-0123456789abcdef0"]`.
Lesbare Mail? [Input Transformer](../input-transformer-lesbare-nachricht.md)

</details>

## Prüfen
Eine Testinstanz stoppen. Die Mail kommt an.

## Wenn es nicht geht
- Regel löst aus, keine Mail → Abo nicht bestätigt, oder die [Topic Policy](../../../Policy/sqs-sns/sns-topic-policy-eventbridge.md) fehlt.
- Regel löst nie aus → Schreibweise im Muster, Region und Bus prüfen.

## Aufräumen
Regel löschen, dann Topic, dann Testinstanz.
