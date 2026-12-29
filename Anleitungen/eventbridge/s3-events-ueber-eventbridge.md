[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# S3: Mail bei Hochladen und Löschen über EventBridge

**Dienst:** EventBridge, S3, SNS · **Stichwörter:** eventbridge, s3, object created, object deleted, upload, löschen, hochladen, event notification, eventbridgeconfiguration, mail, sns, prefix, suffix, dateigrösse

## Ziel
Du bekommst eine Mail, sobald im Bucket (Ablage in S3) unter `rechnungen/` eine Datei hochgeladen oder gelöscht wird.

## Voraussetzungen
Topic `s3-meldung` mit bestätigter Mail: [Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md).

## Schritte in der Konsole
1. S3 → Bucket → **Properties** → **Event notifications** → **Amazon EventBridge** → **Edit** → **On** → **Save changes**.
2. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
3. Name `s3-rechnungen`, **Rule with an event pattern** → **Next**.
4. **Custom pattern (JSON editor)**, einfügen, Bucketnamen anpassen → **Next**.
   ```json
   {
     "source": ["aws.s3"],
     "detail-type": ["Object Created", "Object Deleted"],
     "detail": {
       "bucket": { "name": ["rechnungen-111122223333"] },
       "object": { "key": [{ "prefix": "rechnungen/" }] }
     }
   }
   ```
5. **AWS service** → **SNS topic** → `s3-meldung` → **Next** bis **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur hochladen | `"Object Deleted"` weglassen |
| Ganzer Bucket | die Zeile mit `object` weglassen |
| Nur PDF | `"key": [{ "suffix": ".pdf" }]` |
| Nur über 1 MB | in `object`: `"size": [{ "numeric": [">", 1048576] }]` |
| Mail soll lesbar sein | [Input Transformer](input-transformer-lesbare-nachricht.md) |

## Prüfen
Etwa 5 Minuten warten. Datei nach `rechnungen/` hochladen, dann löschen: Es kommen zwei Mails.

## Typische Fehler
- Nichts kommt → EventBridge am Bucket ist aus oder noch keine 5 Minuten an.
- Regel trifft nie → es heisst `Object Created`, nicht `ObjectCreated:Put`.
- Regel löst aus, keine Mail → Abo nicht bestätigt oder [Topic Policy](../sns/topic-policy-fuer-aws-dienste.md) fehlt.
- Endlosschleife → das Ziel schreibt in denselben Ordner. Anderen Ordner nehmen.

## Aufräumen
Regel, Topic und Bucket löschen.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [AWS: EventBridge für S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-event-notifications-eventbridge.html) · [AWS: Alle S3-Ereignisse](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ev-mapping-troubleshooting.html)
