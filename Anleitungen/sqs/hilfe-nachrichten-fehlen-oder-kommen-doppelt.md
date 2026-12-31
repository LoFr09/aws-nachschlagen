[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Nachrichten fehlen oder kommen doppelt

## Ziel
Nachrichten kommen nicht an oder werden zweimal verarbeitet. Du findest heraus, warum.

## Zuerst: die Zahlen ansehen
SQS → deine Queue (Warteschlange) öffnen. In den Details stehen drei Zahlen. Welcher Fall passt?

## Fall 1: Nachrichten bleiben liegen
```
Messages available: über 0
```
**Das heisst:** Sie sind da, aber niemand holt sie ab.

**Das machst du:** Den Empfänger prüfen. Bei Lambda: Tab **Lambda triggers**, dann das Log der Funktion.

## Fall 2: Abgeholt, aber nicht fertig
```
Messages in flight: über 0
```
**Das heisst:** Jemand hat sie geholt, aber noch nicht gelöscht.

**Das machst du:** Kurz warten. Bleibt es so, muss der Code die Nachricht nach der Arbeit löschen.

## Fall 3: Es kommt nichts an
```
alle Zahlen 0, unter Monitoring nichts gesendet
```
**Das heisst:** Der Absender darf nicht in die Queue schreiben oder schickt an die falsche.

**Das machst du:** [Queue Policy](sns-und-s3-duerfen-in-die-queue-schreiben.md), Adresse und Region prüfen.

## Fall 4: Nachrichten verschwinden
```
alle Zahlen 0, aber es wurde gesendet
```
**Das heisst:** Jemand anderes holt sie ab, oder sie sind abgelaufen (Standard: 4 Tage).

**Das machst du:** Tab **Lambda triggers** ansehen. Aufbewahren verlängern: **Edit** → **Message retention period**, höchstens 14 Tage.

## Fall 5: Nachricht kommt doppelt
```
Receive count: über 1
```
**Das heisst:** Der Empfänger war zu langsam oder hat sie nicht gelöscht. Darum kam sie nochmals.

**Das machst du:** [Visibility Timeout erhöhen](nachricht-wird-doppelt-verarbeitet-visibility-timeout.md). Die Zahl siehst du unter **Poll for messages**. Steht dort `1`, schickt der Absender zweimal: [FIFO-Queue](queue-mit-fester-reihenfolge-fifo.md) nehmen.

## Seltener
- Nachricht liegt in der DLQ (Ablage für Fehler): Fehler beheben, dann [nochmals versuchen](kaputte-nachrichten-nochmals-versuchen-redrive.md).
- **Messages delayed** über 0: Sie [wartet noch](nachrichten-spaeter-zustellen-delay.md).
- Antwort manchmal leer: [Long Polling](auf-nachrichten-warten-statt-dauernd-fragen-long-polling.md) einschalten.
- Bei FIFO kommt nichts: Eine Nachricht der gleichen Gruppe ist noch in Arbeit.

## Prüfen
Testnachricht senden. Sie steht genau einmal im Log des Empfängers.

## Typische Fehler
- Nachsehen in der Konsole zählt auch als Abholen.
- **Purge** löscht alles, das geht nicht zurück.

## Aufräumen
Nichts nötig.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [AWS: Nachrichten kommen nicht](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/troubleshooting-messages-not-returned-ReceiveMessage.html) · [AWS: AccessDenied](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/troubleshooting-access-denied.html)

---

**Dienst:** SQS · **Stichwörter:** sqs, fehlersuche, nachricht weg, nachricht verschwindet, doppelt, leere antwort, in flight, retention, duplikat, receive count, queue leer, AccessDenied
