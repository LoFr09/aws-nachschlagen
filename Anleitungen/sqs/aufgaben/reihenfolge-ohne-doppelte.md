[Startseite](../../../README.md) · [SQS](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Nachrichten in fester Reihenfolge und ohne Doppelte (FIFO)

**Dienst:** SQS · **Stichwörter:** fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht

## Aufgabe
Buchungen eines Kontos müssen in der richtigen Reihenfolge verarbeitet werden. Schickt die Anwendung dieselbe Nachricht aus Versehen zweimal, darf sie nur einmal ankommen.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

«Reihenfolge» und «nur einmal» heisst: FIFO-Queue.

1. SQS → **Create queue** → Type **FIFO**.
2. Name `buchungen.fifo`. Die Endung `.fifo` ist Pflicht.
3. **Content-based deduplication** einschalten. Gleicher Text innert 5 Minuten zählt nur einmal.
4. **Create queue**.
5. Beim Senden **Message group ID** = Kontonummer, z. B. `konto-1`. Die Reihenfolge gilt pro Gruppe.

Mehr dazu: [FIFO-Queue anlegen](../fifo-queue-anlegen.md)

</details>

## Prüfen
1. **Send and receive messages**, dreimal senden mit Gruppe `konto-1`: `Einzahlung 100`, `Einzahlung 100`, `Auszahlung 30`.
2. **Poll for messages**: Es sind 2 Nachrichten, zuerst die Einzahlung.

## Wenn es nicht geht
- Fehler beim Senden → **Message group ID** fehlt.
- Nächste Nachricht kommt nicht → die vorherige derselben Gruppe ist noch nicht gelöscht.
- Zweite echte Einzahlung über denselben Betrag fehlt → eigene **Message deduplication ID** mitgeben.
- Normale Queue umwandeln → geht nicht, neu erstellen.

## Aufräumen
Queue wählen → **Delete**.
