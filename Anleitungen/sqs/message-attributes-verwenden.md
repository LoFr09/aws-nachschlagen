[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Message Attributes mitsenden und lesen

**Dienst:** SQS · **Stichwörter:** sqs, message attributes, metadaten, DataType, StringValue, message-attribute-names, messageAttributes, stringValue, attribut fehlt

## Ziel
Message Attributes sind Etiketten an der Nachricht, z. B. `typ` = `bestellung`. Der Empfänger muss dafür den Text nicht öffnen.

Attribute sind nicht verschlüsselt. Schreibe keine Passwörter hinein.

## Schritte in der Konsole
1. SQS → Queue → **Send and receive messages**.
2. Message body: `A-100`.
3. **Message attributes** aufklappen: Name `typ`, Type **String**, Value `bestellung`.
4. **Add new attribute**: Name `menge`, Type **Number**, Value `3`.
5. **Send message**.

In einer Lambda mit SQS-Trigger liest du sie so. Auch Zahlen stehen in `stringValue`:
```python
def lambda_handler(event, context):
    for record in event["Records"]:
        attribute = record["messageAttributes"]
        print(record["body"], attribute["typ"]["stringValue"], attribute["menge"]["stringValue"])
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Eigenes Python-Programm holt ab | `receive_message(..., MessageAttributeNames=["All"])` |
| Nur bestimmte Nachrichten zustellen | SNS davor mit [Filter Policy](../sns/filter-policy-auf-nachrichteninhalt.md) |

## Prüfen
**Poll for messages** → Nachricht anklicken → Reiter **Attributes**: Beide Werte stehen dort.

## Typische Fehler
- Attribute fehlen im Programm → `MessageAttributeNames=["All"]` vergessen.
- Senden abgelehnt → Wert ist leer oder der Typ fehlt.
- Attribute von SNS fehlen → sie stecken im Text unter `MessageAttributes`. [Raw Message Delivery](../sns/raw-message-delivery.md) einschalten.

## Aufräumen
Testnachricht löschen.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Lambda mit SQS-Trigger](../lambda/sqs-trigger.md) · [AWS: Message Metadata](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-metadata.html)
