# EventBridge startet

**Stichwörter:** lambda, eventbridge, zeitplan, schedule, cron, invokefunction, resource policy, EventBridge-Regel, EventBridge darf die Funktion starten

## Wofür

Eine EventBridge-Regel (z. B. täglicher Zeitplan) darf die Funktion aufrufen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "eventbridge",
      "Effect": "Allow",
      "Principal": {
        "Service": "events.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:REGION:KONTO-ID:function:FUNKTION",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:events:REGION:KONTO-ID:rule/REGEL"
        }
      }
    }
  ]
}
```

## Darauf achten

Legt die Konsole automatisch an, wenn du die Funktion als Ziel der Regel wählst.

```bash
aws lambda add-permission --function-name FUNKTION --statement-id eventbridge \
  --action lambda:InvokeFunction --principal events.amazonaws.com \
  --source-arn arn:aws:events:REGION:KONTO-ID:rule/REGEL
```

## Beispiel ausgefüllt

Nur Regel `taeglicher-report` darf `report-schreiber` starten.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`, EventBridge-Regel `taeglicher-report`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "eventbridge",
      "Effect": "Allow",
      "Principal": {
        "Service": "events.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:eu-central-1:111122223333:function:report-schreiber",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:events:eu-central-1:111122223333:rule/taeglicher-report"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
