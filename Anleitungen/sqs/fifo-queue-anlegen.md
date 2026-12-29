[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# FIFO-Queue anlegen: Reihenfolge und keine Duplikate

**Dienst:** SQS · **Stichwörter:** sqs, fifo, .fifo, reihenfolge, duplikate, message group id, deduplication id, content-based deduplication, exactly-once, MissingParameter

## Ziel
Eine FIFO-Queue liefert Nachrichten in der Reihenfolge, in der sie gesendet wurden. Doppelte lässt sie weg. FIFO heisst: Wer zuerst kommt, ist zuerst dran.

## Schritte in der Konsole
1. SQS → **Create queue**.
2. Type **FIFO** wählen.
3. Name `bestellungen.fifo`. Die Endung `.fifo` ist Pflicht.
4. **Content-based deduplication** einschalten. Dann erkennt SQS gleiche Texte selbst.
5. **Create queue**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Reihenfolge pro Kunde | beim Senden **Message group ID** = Kundennummer |
| Reihenfolge für alles | immer dieselbe **Message group ID** |
| Gleicher Text darf zweimal kommen | beim Senden eigene **Message deduplication ID** mitgeben |
| Mit Dead-Letter Queue | auch diese muss **FIFO** sein, siehe [Anleitung](queue-mit-dead-letter-queue.md) |

## Prüfen
1. Queue → **Send and receive messages**.
2. Mit **Message group ID** `kunde-1` senden: `schritt-1`, `schritt-2`, nochmals `schritt-1`.
3. **Poll for messages**: Es kommen nur zwei Nachrichten, `schritt-1` einmal.

## Typische Fehler
- Senden scheitert → **Message group ID** fehlt.
- Zweite Nachricht mit gleichem Text fehlt → innert 5 Minuten gilt sie als doppelt. Eigene Deduplication ID setzen.
- Nächste Nachricht kommt nicht → eine frühere derselben Gruppe ist noch in Arbeit. Löschen oder warten.
- Standard in FIFO umwandeln → geht nicht, neu anlegen.

## Aufräumen
Queue wählen → **Delete**.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [FIFO-Topic mit FIFO-Queue](../sns/fifo-topic-mit-fifo-queue.md) · [AWS: FIFO-Queue anlegen](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/creating-sqs-fifo-queues.html) · [AWS: Zustelllogik](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html)
