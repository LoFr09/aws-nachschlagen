[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# SQS einfach erklärt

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
| «Entkoppeln», «Lastspitzen abfangen» | [Fehler Queue](fehler-queue.md) |
| Reihenfolge, keine Doppelten | [FIFO Queue](fifo-queue.md) |
| Fehlerhafte zur Seite legen | [Fehler Queue](fehler-queue.md) |
| Aus der DLQ zurückholen | [Redrive](redrive.md) |
| Doppelt verarbeitet | [Visibility Timeout](visibility-timeout.md) |
| Viele leere Abfragen | [Long Polling](long-polling.md) |
| Erst in 5 Minuten zustellen | [Verzögern](verzoegern.md) |
| Funktion soll starten | [SQS Auslöser](../lambda/sqs-ausloeser.md) |
| Server arbeiten ab | [Python Abholer](python-abholer.md), [Queue Skalierung](../auto-scaling/queue-skalierung.md) |
| S3 oder SNS schreibt hinein | [SNS & S3](sns-s3.md) |
| Eine Nachricht an mehrere Empfänger | [Zwei Queues](../sns/zwei-queues.md) |
| Eigener Schlüssel | [Verschlüsseln](verschluesseln.md) |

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
- Sonst → [Fehlersuche](hilfe-queue.md).

---

**Dienst:** SQS · **Stichwörter:** sqs, queue, warteschlange, einfach erklärt, überblick, entkoppeln, decouple, puffer, standard oder fifo, sqs oder sns, unbekannte aufgabe
