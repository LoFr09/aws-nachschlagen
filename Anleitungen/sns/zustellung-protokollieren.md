[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SNS-Zustellungen in CloudWatch Logs protokollieren

**Dienst:** SNS, CloudWatch, IAM · **Stichwörter:** sns, delivery status logging, zustellung protokollieren, SQSSuccessFeedbackRoleArn, SQSFailureFeedbackRoleArn, SuccessFeedbackSampleRate, log group sns, providerResponse

## Ziel
SNS schreibt für jede Zustellung in ein Log, ob sie geklappt hat und warum nicht. Das Log liegt in CloudWatch Logs (Sammelstelle für Logs).

## Voraussetzungen
Ein Topic mit Abo. Für E-Mail gibt es dieses Log nicht.

## Schritte in der Konsole
1. SNS → **Topics** → Topic → **Edit**.
2. **Delivery status logging** aufklappen.
3. **Amazon SQS** anhaken.
4. **Success sample rate** auf `100` setzen. Das heisst: 100 % der Erfolge aufschreiben.
5. **Create a new service role** → **Create new roles** → bestätigen.
6. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Lambda, HTTPS oder Firehose als Empfänger | in Schritt 3 dieses Ziel anhaken |
| Nur Fehler aufschreiben | **Success sample rate** `0` |
| Bestehende Rolle verwenden | in Schritt 5 **Use an existing service role** |

## Prüfen
1. Topic → **Publish message**.
2. CloudWatch → **Log groups** → Gruppe, die mit `sns/eu-central-1/` beginnt und den Topicnamen enthält.
3. Im neusten Eintrag steht `"status":"SUCCESS"` oder `"FAILURE"` mit Grund.

## Typische Fehler
- Keine Log Group da → es wurde noch nichts gesendet, oder die Rolle vertraut nicht `sns.amazonaws.com`.
- Nur Fehler im Log → **Success sample rate** steht auf 0.

## Aufräumen
Unter **Delivery status logging** den Haken entfernen. Dann Log Groups und die neuen Rollen löschen. Logs kosten nach Menge.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-mail-oder-nachricht-kommt-nicht.md) · [AWS: Delivery Status Logging](https://docs.aws.amazon.com/sns/latest/dg/topics-attrib.html) · [AWS: Rechte und Log Groups](https://docs.aws.amazon.com/sns/latest/dg/topics-attrib-prereq.html)
