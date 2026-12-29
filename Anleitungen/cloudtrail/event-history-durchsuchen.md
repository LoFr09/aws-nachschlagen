[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Event History durchsuchen: wer hat was gemacht?

**Dienst:** CloudTrail · **Stichwörter:** event history, ereignisverlauf, lookup-events, 90 tage, wer hat, username, eventname, resourcename, read only, zeitraum, csv, throttling

## Ziel
Herausfinden, wer etwas gemacht hat, wann und von welcher IP. Die Event History ist immer an und zeigt die letzten 90 Tage.

## Schritte in der Konsole
1. Region oben rechts wählen. Für IAM: `us-east-1`.
2. CloudTrail → **Event history**.
3. Filter **Read only** auf **Event name** umstellen, Wert z. B. `TerminateInstances`.
4. Zeitraum einstellen.
5. Event anklicken. Im **Event record** stehen `userIdentity` (wer), `sourceIPAddress` (IP) und `errorCode` (Fehler).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Filter |
|---|---|
| Was hat Anna gemacht? | **User name** = `anna` |
| Was geschah mit dieser Instanz? | **Resource name** = Instance ID |
| Wer hat einen Port geöffnet? | **Event name** = `AuthorizeSecurityGroupIngress` |
| Wer hat sich angemeldet? | **Event name** = `ConsoleLogin` |
| Auch Lesen anzeigen | **Read only** mit **X** entfernen |
| Als Datei abgeben | **Download events** → **Download as CSV** |

## Prüfen
Einen Tag an einer Instanz setzen und einige Minuten warten. Suche `CreateTags`: Dein Name steht dort.

## Typische Fehler
- Nichts gefunden → falsche Region oder falsch geschrieben. `RunInstances` ist nicht `runinstances`.
- Zwei Filter gehen nicht → nur einer plus Zeitraum. Den Rest in der CSV-Datei suchen.
- Dateien in S3 und Lambda-Aufrufe fehlen → dafür braucht es [Data Events](data-events-fuer-s3.md).
- Älter als 90 Tage → nur mit [Trail](trail-fuer-alle-regionen.md).

## Aufräumen
Nichts, es wurde nur gelesen.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Aufgabe: Wer hat das gelöscht?](aufgaben/wer-hat-das-geloescht.md) · [AWS: Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-console.html)
