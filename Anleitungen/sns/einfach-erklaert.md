[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# SNS einfach erklärt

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
| Mail bei Alarm oder Ereignis | [Mail verschicken (Topic mit E-Mail)](mail-verschicken-topic-mit-e-mail.md) |
| SMS senden | [SMS schicken](sms-schicken.md) |
| Mehrere Empfänger | [Eine Nachricht an zwei Queues (Fan-out)](eine-nachricht-an-zwei-queues-fan-out.md) |
| Funktion starten | [Nachricht startet eine Funktion (Lambda)](nachricht-startet-eine-funktion-lambda.md) |
| Webhook | [Nachricht an eine Webadresse schicken (HTTPS)](nachricht-an-eine-webadresse-schicken-https.md) |
| Jeder bekommt nur seine Art | [Nur passende Nachrichten bekommen (Filter)](nur-passende-nachrichten-bekommen-filter.md) |
| Reihenfolge, keine Doppelten | [Nachrichten in fester Reihenfolge (FIFO)](nachrichten-in-fester-reihenfolge-fifo.md) |
| Nichts darf verloren gehen | [Nicht zugestellte Nachrichten aufheben (DLQ)](nicht-zugestellte-nachrichten-aufheben-dlq.md) oder Queue |
| S3, CloudWatch, EventBridge sendet | [AWS-Dienste dürfen Nachrichten schicken (Topic Policy)](aws-dienste-duerfen-nachrichten-schicken-topic-policy.md) |
| Verschlüsselt | [Nachrichten verschlüsseln (KMS)](nachrichten-verschluesseln-kms.md) |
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
- Sonst → [Fehlersuche](hilfe-mail-oder-nachricht-kommt-nicht-an.md).

---

**Dienst:** SNS · **Stichwörter:** sns, topic, verteiler, einfach erklärt, überblick, benachrichtigung, publish subscribe, pub/sub, fan-out, mail, sms, sns oder sqs, unbekannte aufgabe
