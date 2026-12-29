[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SQS: Nachricht senden, empfangen, löschen und Visibility Timeout

**Dienst:** SQS · **Stichwörter:** sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility

## Ziel
Eine Nachricht in eine Queue (Warteschlange) legen, abholen und löschen.

**Merke:** Abholen löscht nicht. Die Nachricht ist nur kurz versteckt (Visibility Timeout). Löscht sie niemand, kommt sie wieder.

## Voraussetzungen
Eine Queue, hier `bestellungen-queue`: [Queue anlegen](queue-mit-dead-letter-queue.md).

## Schritte in der Konsole
1. SQS → `bestellungen-queue` → **Send and receive messages**.
2. Message body: `{"bestellung": "A-100"}` → **Send message**.
3. Unten **Poll for messages**.
4. Nachricht anklicken: Du siehst Text und Details.
5. Nachricht anhaken → **Delete**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle Nachrichten löschen | Queue → **Purge**. Das lässt sich nicht rückgängig machen. |
| Verarbeitung dauert länger | Queue → **Edit** → [Visibility timeout](visibility-timeout-richtig-setzen.md) |
| Nachricht mit Zusatzangaben | [Message Attributes](message-attributes-verwenden.md) |
| Ein Programm soll abholen | [Lambda](../lambda/sqs-trigger.md) oder [Worker auf EC2](python-worker-auf-ec2.md) |

## Prüfen
Nach dem Löschen nochmals **Poll for messages**. Es kommt nichts mehr.

## Typische Fehler
- Nachricht kommt wieder → nicht gelöscht, Visibility Timeout ist abgelaufen.
- Nichts kommt → die Nachricht ist gerade versteckt oder ein anderer Empfänger hat sie geholt.
- Löschen geht nicht → frisch abholen und dann löschen.
- Nach **Purge** fehlen neue Nachrichten → 60 Sekunden warten, erst dann senden.

## Aufräumen
Testnachrichten löschen. Queue löschen: Queue wählen → **Delete**.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Policy: senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md) · [Python: SQS verarbeiten](../../Policy/lambda/python-sqs-verarbeiten.md)
