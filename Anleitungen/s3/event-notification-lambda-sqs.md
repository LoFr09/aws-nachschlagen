[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Event Notification an Lambda oder SQS einrichten

**Dienst:** S3 · **Stichwörter:** s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration

## Ziel
Kommt eine neue Datei in den Bucket, startet eine Lambda-Funktion oder es landet eine Nachricht in einer SQS-Queue (Warteschlange).

## Voraussetzungen
- [Bucket](bucket-privat-versioning-verschluesselung.md) `firma-reports`.
- Funktion oder Standard-Queue in **derselben Region**.

## Schritte in der Konsole
1. **Nur bei SQS zuerst:** SQS → `report-eingang` → **Edit** → **Access policy** → Text unten → **Save**.
2. S3 → Bucket → **Properties** → **Event Notifications** → **Create event notification**.
3. Name `neue-reports`, Prefix (Ordner) `eingang/`, Suffix (Endung) `.csv`.
4. **All object create events** anhaken.
5. Destination: **Lambda Function** → `report-schreiber` oder **SQS Queue** → `report-eingang`.
6. **Save changes**. Bei Lambda setzt die Konsole das Recht selbst.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "s3.amazonaws.com" },
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:eu-central-1:111122223333:report-eingang",
    "Condition": {
      "ArnLike": { "aws:SourceArn": "arn:aws:s3:::firma-reports" },
      "StringEquals": { "aws:SourceAccount": "111122223333" }
    }
  }]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Mail bei neuer Datei | **SNS Topic**, vorher [diese Policy](../../Policy/sqs-sns/sns-topic-policy-s3.md) |
| beim Löschen | bei Event types die Remove-Events |
| FIFO-Queue | nur über [EventBridge](../eventbridge/s3-events-ueber-eventbridge.md) |

## Prüfen
Datei `eingang/test.csv` hochladen. Lambda: **Monitor** → **View CloudWatch logs** zeigt einen neuen Eintrag. SQS: **Send and receive messages** → **Poll for messages** zeigt eine Nachricht.

## Typische Fehler
- Destination nicht validiert → Policy der Queue fehlt.
- Funktion meldet AccessDenied → ihre Rolle darf nicht lesen: [Policy](../../Policy/lambda/lambda-s3-lesen.md). Bei KMS auch `kms:Decrypt`.
- Queue mit eigenem KMS-Key bleibt leer → Key Policy: `s3.amazonaws.com` braucht `kms:GenerateDataKey` und `kms:Decrypt`.
- Endlosschleife → Ergebnis in einen anderen Ordner schreiben.

## Aufräumen
Notification löschen, dann Funktion oder Queue.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Python: Datei lesen](../../Policy/lambda/python-s3-get.md) · [AWS: einschalten](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-event-notifications.html)
