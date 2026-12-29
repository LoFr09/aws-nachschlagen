[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nachrichten verzögert zustellen: Delay Queue und Message Timer

**Dienst:** SQS · **Stichwörter:** sqs, delay queue, message timer, DelaySeconds, delivery delay, verzögert, später zustellen, 15 minuten, ApproximateNumberOfMessagesDelayed

## Ziel
Eine neue Nachricht ist erst nach einer Wartezeit sichtbar. Das geht für die ganze Queue (Delay Queue) oder für eine einzelne Nachricht (Message Timer).

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `erinnerung-queue`.
2. **Delivery delay** auf `60` Sekunden setzen.
3. **Create queue**.

Nur eine Nachricht verzögern: Queue → **Send and receive messages** → bei der Nachricht **Delivery delay** setzen → **Send message**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Queue besteht schon | Queue → **Edit** → **Delivery delay** |
| 5 Minuten später | `5` Minuten |
| Mehr als 15 Minuten | geht hier nicht, nimm den [EventBridge Scheduler](../eventbridge/scheduler-einmal-mit-zeitzone.md) |
| FIFO-Queue | nur für die ganze Queue, nicht pro Nachricht |

## Prüfen
1. Nachricht senden → sofort **Poll for messages**: Es kommt nichts.
2. Nach 60 Sekunden nochmals: Die Nachricht ist da.

## Typische Fehler
- Nachricht scheint verloren → sie wartet noch. Verzögerung abwarten.
- Verzögerung mit dem Visibility Timeout verwechselt → Delay wirkt **vor** dem ersten Abholen, das [Visibility Timeout](visibility-timeout-richtig-setzen.md) danach.

## Aufräumen
Queue wählen → **Delete**.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [AWS: Delay Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html) · [AWS: Message Timers](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-timers.html)
