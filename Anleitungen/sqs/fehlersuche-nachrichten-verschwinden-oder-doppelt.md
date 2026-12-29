[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Nachrichten verschwinden oder kommen doppelt

**Dienst:** SQS · **Stichwörter:** sqs, fehlersuche, nachricht weg, nachricht verschwindet, doppelt, leere antwort, in flight, retention, duplikat, receive count, queue leer, AccessDenied

## Ziel
Herausfinden, warum Nachrichten fehlen oder doppelt verarbeitet werden.

## Der Reihe nach prüfen
SQS → deine Queue öffnen, die drei Zahlen in den Details ansehen.

| Was du siehst | Heisst | Beheben |
|---|---|---|
| Messages available über 0 | niemand holt ab | Empfänger prüfen |
| Messages in flight über 0 | abgeholt, nicht gelöscht | warten oder im Code löschen |
| Messages delayed über 0 | Nachricht wartet noch | [Delivery delay](delay-queue-und-message-timer.md) abwarten |
| Alles 0, im Reiter **Monitoring** nichts gesendet | nie angekommen | [Queue Policy](queue-policy-fuer-sns-und-s3.md), Rechte und Region des Senders |
| Alles 0, aber gesendet | jemand holt sie weg | Reiter **Lambda triggers** ansehen |
| Nachricht in der DLQ | zu oft gescheitert | Fehler beheben, dann [Redrive](dlq-redrive-zurueckschieben.md) |
| Nachricht war alt | abgelaufen, Standard 4 Tage | **Edit** → **Message retention period**, höchstens 14 Tage |
| Antwort manchmal leer | Short Polling | [Long Polling](long-polling-einschalten.md) |

**Kommt sie doppelt?** **Poll for messages** → Spalte **Receive count**:
- Über 1: Empfänger löscht nicht, oder das [Visibility Timeout](visibility-timeout-richtig-setzen.md) ist zu kurz.
- Genau 1: Der Sender schickt zweimal. Nimm eine [FIFO-Queue](fifo-queue-anlegen.md).

## Prüfen
Testnachricht senden. Sie steht genau einmal im Log des Empfängers.

## Typische Fehler
- In der Konsole nachgesehen → auch das zählt als Versuch und kann sie in die DLQ schieben.
- FIFO liefert nichts → eine Nachricht der Gruppe ist in Arbeit.
- Alles auf einmal weg → jemand hat **Purge** gedrückt. Nicht umkehrbar.

## Aufräumen
Nichts.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [AWS: Nachrichten kommen nicht](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/troubleshooting-messages-not-returned-ReceiveMessage.html) · [AWS: AccessDenied](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/troubleshooting-access-denied.html)
