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
| «Entkoppeln», «Lastspitzen abfangen» | [Kaputte Nachrichten aufheben (Dead-Letter Queue)](kaputte-nachrichten-aufheben-dead-letter-queue.md) |
| Reihenfolge, keine Doppelten | [Queue mit fester Reihenfolge (FIFO)](queue-mit-fester-reihenfolge-fifo.md) |
| Fehlerhafte zur Seite legen | [Kaputte Nachrichten aufheben (Dead-Letter Queue)](kaputte-nachrichten-aufheben-dead-letter-queue.md) |
| Aus der DLQ zurückholen | [Kaputte Nachrichten nochmals versuchen (Redrive)](kaputte-nachrichten-nochmals-versuchen-redrive.md) |
| Doppelt verarbeitet | [Nachricht wird doppelt verarbeitet (Visibility Timeout)](nachricht-wird-doppelt-verarbeitet-visibility-timeout.md) |
| Viele leere Abfragen | [Auf Nachrichten warten statt dauernd fragen (Long Polling)](auf-nachrichten-warten-statt-dauernd-fragen-long-polling.md) |
| Erst in 5 Minuten zustellen | [Nachrichten später zustellen (Delay)](nachrichten-spaeter-zustellen-delay.md) |
| Funktion soll starten | [Funktion verarbeitet Nachrichten aus einer Queue (SQS)](../lambda/funktion-verarbeitet-nachrichten-aus-einer-queue-sqs.md) |
| Server arbeiten ab | [Server arbeitet eine Queue ab (Python)](server-arbeitet-eine-queue-ab-python.md), [Mehr Server bei voller Queue](../auto-scaling/mehr-server-bei-voller-queue.md) |
| S3 oder SNS schreibt hinein | [SNS und S3 dürfen in die Queue schreiben](sns-und-s3-duerfen-in-die-queue-schreiben.md) |
| Eine Nachricht an mehrere Empfänger | [Eine Nachricht an zwei Queues (Fan-out)](../sns/eine-nachricht-an-zwei-queues-fan-out.md) |
| Eigener Schlüssel | [Queue verschlüsseln](queue-verschluesseln.md) |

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
- Sonst → [Fehlersuche](hilfe-nachrichten-fehlen-oder-kommen-doppelt.md).

---

**Dienst:** SQS · **Stichwörter:** sqs, queue, warteschlange, einfach erklärt, überblick, entkoppeln, decouple, puffer, standard oder fifo, sqs oder sns, unbekannte aufgabe
