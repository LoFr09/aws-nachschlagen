[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Nachrichten senden, abholen, löschen

## Ziel
Eine Nachricht in eine Queue (Warteschlange) legen, abholen und löschen.

**Merke:** Abholen löscht nicht. Die Nachricht ist nur kurz versteckt (Visibility Timeout). Löscht sie niemand, kommt sie wieder.

## Voraussetzungen
Eine Queue, hier `bestellungen-queue`: [Queue anlegen](kaputte-nachrichten-aufheben-dead-letter-queue.md).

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
| Verarbeitung dauert länger | Queue → **Edit** → [Visibility timeout](nachricht-wird-doppelt-verarbeitet-visibility-timeout.md) |
| Nachricht mit Zusatzangaben | [Message Attributes](zusatzinfos-mitschicken-attributes.md) |
| Ein Programm soll abholen | [Lambda](../lambda/funktion-verarbeitet-nachrichten-aus-einer-queue-sqs.md) oder [Worker auf EC2](server-arbeitet-eine-queue-ab-python.md) |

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
[SQS einfach erklärt](einfach-erklaert.md) · [Policy: senden und empfangen](../../Policy/sqs-sns/darf-nachrichten-senden-und-abholen-sqs.md) · [Python: SQS verarbeiten](../../Policy/lambda/code-nachrichten-aus-queue-verarbeiten.md)

---

**Dienst:** SQS · **Stichwörter:** sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility
