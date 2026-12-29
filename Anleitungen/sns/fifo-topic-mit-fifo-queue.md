[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# FIFO-Topic mit FIFO-Queue

**Dienst:** SNS, SQS · **Stichwörter:** sns, sqs, fifo topic, .fifo, reihenfolge, message group id, deduplication, FifoTopic, ContentBasedDeduplication, InvalidParameter

## Ziel
Nachrichten kommen in der richtigen Reihenfolge und ohne Doppelte an. Dafür müssen Topic (Verteiler) und Queue (Warteschlange) beide vom Typ FIFO sein.

## Schritte in der Konsole
1. SNS → **Create topic** → **FIFO** → Name `preise.fifo`. Die Endung `.fifo` ist Pflicht.
2. **Content-based message deduplication** einschalten → **Create topic**.
3. SQS → **Create queue** → **FIFO** → Name `preise-queue.fifo`.
4. **Content-based deduplication** einschalten → **Create queue**.
5. In der Queue **Subscribe to Amazon SNS topic** → `preise.fifo` → **Save**.

Die SQS-Konsole setzt das Recht zum Schreiben selbst.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Reihenfolge pro Artikel | beim Senden **Message group ID** = Artikelnummer |
| Mehrere Empfänger | Schritte 3 bis 5 pro Queue wiederholen |
| Lambda soll starten | Lambda an die Queue hängen: [SQS-Trigger](../lambda/sqs-trigger.md) |
| Mail, SMS, HTTPS | geht mit FIFO nicht, Standard-Topic nehmen |

## Prüfen
1. Topic → **Publish message** mit **Message group ID** `artikel-7`: `preis-1`, `preis-2`, nochmals `preis-1`.
2. Queue → **Poll for messages**: Es kommen zwei Nachrichten, `preis-1` nur einmal.

## Typische Fehler
- Anlegen scheitert → Name endet nicht auf `.fifo`.
- Senden scheitert → **Message group ID** fehlt.
- Queue bleibt leer → das Recht ist noch keine Minute alt. Mit neuem Text nochmals senden.

## Aufräumen
Abo, Topic und Queue löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [FIFO-Queue anlegen](../sqs/fifo-queue-anlegen.md) · [AWS: Zustellung bei FIFO](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-delivery.html) · [AWS: Deduplizierung](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-dedup.html)
