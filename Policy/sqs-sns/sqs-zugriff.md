# SQS Zugriff

**Stichwörter:** sqs, sendmessage, receivemessage, deletemessage, queue, warteschlange, Darf Nachrichten senden und abholen (SQS)

## Wofür

Produzent und Verbraucher einer Queue.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Senden",
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:REGION:KONTO-ID:QUEUE"
    },
    {
      "Sid": "Abholen",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource": "arn:aws:sqs:REGION:KONTO-ID:QUEUE"
    }
  ]
}
```

## Darauf achten

Wer nur sendet, bekommt nur das erste Statement.

## Beispiel ausgefüllt

Nur `bestell-queue`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, SQS-Queue `bestell-queue`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Senden",
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestell-queue"
    },
    {
      "Sid": "Abholen",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ChangeMessageVisibility"
      ],
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestell-queue"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
