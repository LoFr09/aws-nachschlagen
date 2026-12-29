[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Long Polling einschalten

**Dienst:** SQS · **Stichwörter:** sqs, long polling, short polling, ReceiveMessageWaitTimeSeconds, WaitTimeSeconds, receive message wait time, leere antworten, NumberOfEmptyReceives, kosten senken

## Ziel
Long Polling heisst: Der Empfänger wartet bis zu 20 Sekunden auf eine Nachricht, statt sofort eine leere Antwort zu bekommen. Das spart Aufrufe und damit Geld.

## Schritte in der Konsole
1. SQS → Queue wählen → **Edit**.
2. **Receive message wait time** auf `20` Sekunden setzen. Mehr geht nicht.
3. **Save**.

Bei einer neuen Queue steht dasselbe Feld unter **Create queue**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «zu viele leere Antworten», «Kosten senken» | Wert über `0`, am besten `20` |
| «Short Polling» | Wert `0` |
| Nur ein Programm soll warten | im Code `WaitTimeSeconds=20`, siehe [Worker](python-worker-auf-ec2.md) |

## Prüfen
Queue öffnen → Details: **Receive message wait time** zeigt 20 Sekunden. Es kann bis 60 Sekunden dauern, bis es wirkt.

## Typische Fehler
- Antwort kommt sofort leer → das Programm setzt selbst `WaitTimeSeconds=0`, und das gilt vor der Queue. Im Code entfernen.
- Programm bricht mit Timeout ab → seine eigene Wartezeit für HTTP ist kürzer als 20 Sekunden. Erhöhen.

## Aufräumen
Nichts. Testqueue löschen: Queue wählen → **Delete**.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Nachrichten senden und empfangen](nachrichten-senden-empfangen-loeschen.md) · [AWS: Short und Long Polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html)
