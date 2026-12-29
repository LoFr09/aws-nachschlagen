[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SNS Fan-out: ein Topic an zwei SQS-Queues

**Dienst:** SNS, SQS · **Stichwörter:** sns, sqs, fan-out, fanout, topic an queue, subscription sqs, queue policy, sqs:SendMessage, aws:SourceArn, raw message delivery, zwei queues, publish

## Ziel
Eine Nachricht geht an ein Topic (Verteiler) und landet in **beiden** Queues `lager-queue` und `rechnung-queue`. Das heisst Fan-out.

## Schritte in der Konsole
1. SNS → **Topics** → **Create topic** → **Standard**, Name `bestellungen-topic` → **Create topic**.
2. SQS → **Create queue** → **Standard**, Name `lager-queue` → **Create queue**.
3. In der Queue **Subscribe to Amazon SNS topic** → `bestellungen-topic` → **Save**.
4. Schritte 2 und 3 für `rechnung-queue` wiederholen.

**Merke:** Die SQS-Konsole setzt das Recht zum Schreiben selbst. In der SNS-Konsole musst du die [Queue Policy](../sqs/queue-policy-fuer-sns-und-s3.md) selbst eintragen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Jede Queue bekommt nur ihre Art | [Filter Policy](filter-policy-auf-nachrichteninhalt.md) am Abo |
| Nur der reine Text soll ankommen | [Raw Message Delivery](raw-message-delivery.md) |
| Reihenfolge zählt | alles als [FIFO](fifo-topic-mit-fifo-queue.md) |
| Datei in S3 soll an beide | S3 → Event notification → Destination **SNS topic**, dazu [Topic Policy](topic-policy-fuer-aws-dienste.md) |

## Prüfen
1. Topic → **Publish message** mit `{"bestellung": "A-100"}`.
2. In beiden Queues **Send and receive messages** → **Poll for messages**: Die Nachricht ist in beiden.

## Typische Fehler
- Senden klappt, Queues leer → Queue → Reiter **Access policy**: `sns.amazonaws.com` und die ARN des Topics müssen dort stehen.
- Nur eine Queue bekommt etwas → zweites Abo fehlt.
- Lambda an der Queue findet den Inhalt nicht → er steckt im Feld `Message`. Raw einschalten.
- Queue mit KMS-Key → [Key Policy](../sqs/verschluesselung-sse-sqs-und-kms.md) muss SNS erlauben.

## Aufräumen
Abos löschen, dann Topic, dann beide Queues.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Policy: veröffentlichen](../../Policy/sqs-sns/sns-veroeffentlichen.md) · [Policy: Queue lesen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
