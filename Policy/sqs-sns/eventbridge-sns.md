# EventBridge SNS

**Stichwörter:** sns, eventbridge, regel, publish, topic policy, EventBridge darf Nachrichten schicken (SNS)

## Wofür

Eine EventBridge-Regel darf an ein Topic senden.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "events.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:REGION:KONTO-ID:TOPIC"
    }
  ]
}
```

## Darauf achten

Die Konsole ergänzt das, wenn du das Topic als Ziel der Regel wählst.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, SNS-Topic `alarm-meldungen`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "events.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:eu-central-1:111122223333:alarm-meldungen"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
