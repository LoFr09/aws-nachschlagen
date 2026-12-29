[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Events archivieren und nochmals abspielen

**Dienst:** EventBridge · **Stichwörter:** eventbridge, archive, archiv, replay, nochmals abspielen, wiederholen, start-replay, create-archive, replay-name, retention, events verloren

## Ziel
Ein Archiv hebt Events auf. Mit einem Replay spielst du sie später nochmals ab, z. B. wenn ein Programm kaputt war.

## Voraussetzungen
Ein Bus (Kanal für Events) mit Regel, hier `webshop-bus`: [Eigener Event Bus](eigener-event-bus-und-events-senden.md). Das Archiv kostet, solange es Events speichert.

## Schritte in der Konsole
**Archiv anlegen:**
1. EventBridge → **Archives** → **Create archive**.
2. Name `shop-archiv`, Source `webshop-bus`, Aufbewahrung `7` Tage → **Next**.
3. Kein Filter → **Create archive**.

**Abspielen:**
1. Mindestens 10 Minuten nach dem letzten Event warten.
2. **Replays** → **Start new replay**.
3. Name `replay-1`, Source `shop-archiv`, **All rules**.
4. Start und Ende wählen, Zeitzone beachten → **Start replay**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Für immer aufbewahren | Aufbewahrung **Indefinite** |
| Nur Bestellungen archivieren | im Archiv ein [Event Pattern](event-pattern-filter-varianten.md) eintragen |
| Nur eine Regel soll es nochmals bekommen | im Replay **Specify rules** |
| Events von AWS-Diensten | Source `default` |

## Prüfen
**Replays** zeigt **Completed**. Das Ziel wurde nochmals gestartet. Das neue Event hat das Feld `replay-name`.

## Typische Fehler
- Replay ohne Events → zu früh gestartet oder Zeitraum falsch.
- Archiv zeigt 0 Events → die Anzeige kann bis 24 Stunden nachhinken. Trotzdem abspielen.
- Anderer Bus als Ziel → geht nicht, nur der ursprüngliche.
- Name vergeben → jeder Replay braucht einen neuen Namen.

## Aufräumen
Archiv löschen, dann Regel, dann Bus. Replays verschwinden nach 90 Tagen von selbst.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [AWS: Archiv anlegen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive-event.html) · [AWS: Abspielen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-replay-archived-event.html)
