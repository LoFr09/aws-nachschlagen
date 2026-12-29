[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Standard-Queue mit Dead-Letter Queue (maxReceiveCount)

**Dienst:** SQS · **Stichwörter:** sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention

## Ziel
Klappt eine Nachricht mehrmals nicht, kommt sie in eine zweite Queue (DLQ). So blockiert sie nichts und geht nicht verloren.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `bestellungen-dlq`, Retention period `14` Tage → **Create queue**.
2. Nochmals **Create queue** → **Standard**, Name `bestellungen-queue`.
3. **Visibility timeout** `60` Sekunden. Mit Lambda: sechsmal das Timeout der Funktion.
4. **Dead-letter queue** → **Enabled** → `bestellungen-dlq`, **Maximum receives** `3`.
5. **Create queue**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «nach 5 Versuchen» | **Maximum receives** `5` |
| Reihenfolge zählt | beide Queues als **FIFO**, Namen enden auf `.fifo` |
| Queue besteht schon | Queue → **Edit** → **Dead-letter queue** |

## Prüfen
Queue öffnen → Reiter **Dead-letter queue**: Dort stehen `bestellungen-dlq` und `3`.

## Typische Fehler
- DLQ nicht wählbar → beide müssen vom selben Typ, im selben Konto und in derselben Region sein.
- Nachricht verschwindet aus der DLQ → Retention der DLQ länger machen als die der Haupt-Queue.

## Aufräumen
Zuerst `bestellungen-queue` löschen, dann `bestellungen-dlq`.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Lambda mit SQS-Trigger](../lambda/sqs-trigger.md) · [Policy: senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
