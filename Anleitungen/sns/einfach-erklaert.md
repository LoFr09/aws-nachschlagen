[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# SNS einfach erklärt

**Dienst:** SNS · **Stichwörter:** sns, topic, verteiler, einfach erklärt, überblick, benachrichtigung, publish subscribe, pub/sub, fan-out, mail, sms, sns oder sqs, unbekannte aufgabe

## Ziel
SNS ist ein Verteiler wie ein Gruppenchat. Einer schreibt hinein, alle Mitglieder bekommen es sofort. SNS hebt nichts auf, SQS schon.

## Wörter
| Wort | Heisst |
|---|---|
| Topic | der Gruppenchat |
| Subscription (Abo) | ein Mitglied: Mail, SMS, Queue, Lambda, HTTPS |
| Publish | eine Nachricht hineinschreiben |
| Topic Policy | wer hineinschreiben darf |
| Filter Policy | welche Nachrichten ein Abo bekommt |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Mail bei Alarm oder Ereignis | [Mail-Abo](topic-mit-email-abo.md) |
| SMS senden | [SMS](sms-senden-und-sandbox.md) |
| Mehrere Empfänger | [Fan-out](fanout-an-zwei-queues.md) |
| Funktion starten | [Lambda](lambda-als-abonnent.md) |
| Webhook | [HTTPS](https-endpunkt-abonnieren.md) |
| Jeder bekommt nur seine Art | [Filter](filter-policy-auf-nachrichteninhalt.md) |
| Reihenfolge, keine Doppelten | [FIFO](fifo-topic-mit-fifo-queue.md) |
| Nichts darf verloren gehen | [DLQ](dlq-fuer-ein-abo.md) oder Queue |
| S3, CloudWatch, EventBridge sendet | [Topic Policy](topic-policy-fuer-aws-dienste.md) |
| Verschlüsselt | [KMS](verschluesselung-mit-kms.md) |
| Schöne Mail an Kunden | nicht SNS, sondern SES (Maildienst) |
| Auf Ereignisse in AWS reagieren | [EventBridge](../eventbridge/einfach-erklaert.md) |

## Neue Aufgabe? So gehst du vor
1. Wer sendet? AWS-Dienst: Topic Policy. Lambda oder EC2: `sns:Publish` in der Rolle.
2. Wer empfängt? Pro Empfänger ein Abo.
3. Topic anlegen, Abos anlegen, Mail bestätigen.
4. Zuerst von Hand testen, dann den Absender anschliessen.

## Prüfen
Topic → **Publish message**. Jeder Empfänger hat die Nachricht.

## Typische Fehler
- Keine Mail → Abo nicht bestätigt.
- Von Hand geht es, vom Dienst nicht → Topic Policy fehlt.
- Queue leer → Abo in der SQS-Konsole anlegen, sie setzt das Recht.
- Sonst → [Fehlersuche](fehlersuche-mail-oder-nachricht-kommt-nicht.md).
