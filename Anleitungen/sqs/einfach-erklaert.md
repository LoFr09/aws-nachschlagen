[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# SQS einfach erklärt

**Dienst:** SQS · **Stichwörter:** sqs, queue, warteschlange, einfach erklärt, überblick, entkoppeln, decouple, puffer, standard oder fifo, sqs oder sns, unbekannte aufgabe

## Ziel
SQS ist ein Briefkasten zwischen zwei Programmen. Eines wirft Nachrichten ein, das andere holt sie ab, wenn es Zeit hat.

## Wörter
| Wort | Heisst |
|---|---|
| Queue | der Briefkasten |
| Standard / FIFO | schnell / feste Reihenfolge |
| Polling | nachschauen, ob etwas da ist |
| Visibility Timeout | so lange ist eine abgeholte Nachricht versteckt |
| Dead-Letter Queue (DLQ) | Kasten für kaputte Nachrichten |
| Queue Policy | wer einwerfen und abholen darf |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| «Entkoppeln», «Lastspitzen abfangen» | [Standard-Queue](queue-mit-dead-letter-queue.md) |
| Reihenfolge, keine Doppelten | [FIFO](fifo-queue-anlegen.md) |
| Fehlerhafte zur Seite legen | [DLQ](queue-mit-dead-letter-queue.md) |
| Aus der DLQ zurückholen | [Redrive](dlq-redrive-zurueckschieben.md) |
| Doppelt verarbeitet | [Visibility Timeout](visibility-timeout-richtig-setzen.md) |
| Viele leere Abfragen | [Long Polling](long-polling-einschalten.md) |
| Erst in 5 Minuten zustellen | [Delay](delay-queue-und-message-timer.md) |
| Funktion soll starten | [Lambda-Trigger](../lambda/sqs-trigger.md) |
| Server arbeiten ab | [Worker](python-worker-auf-ec2.md), [Skalierung](../auto-scaling/skalierung-nach-queue-laenge.md) |
| S3 oder SNS schreibt hinein | [Queue Policy](queue-policy-fuer-sns-und-s3.md) |
| Eine Nachricht an mehrere Empfänger | [SNS davor](../sns/fanout-an-zwei-queues.md) |
| Eigener Schlüssel | [SSE-KMS](verschluesselung-sse-sqs-und-kms.md) |

## Neue Aufgabe? So gehst du vor
1. Wer schreibt, wer holt ab?
2. Zählt die Reihenfolge? Ja: FIFO, später nicht änderbar.
3. DLQ zuerst anlegen, dann die Haupt-Queue.
4. AWS-Dienst schreibt? Queue Policy setzen.
5. Visibility Timeout länger als die Arbeit.

## Prüfen
Queue → **Send and receive messages**: senden, dann **Poll for messages**.

## Typische Fehler
- Queue bleibt leer → Queue Policy fehlt.
- Nachricht kommt wieder → Empfänger löscht sie nicht.
- Sonst → [Fehlersuche](fehlersuche-nachrichten-verschwinden-oder-doppelt.md).
