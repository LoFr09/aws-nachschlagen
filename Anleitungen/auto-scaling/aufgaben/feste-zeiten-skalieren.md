[Startseite](../../../README.md) · [EC2 Auto Scaling](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Zu festen Zeiten mehr Instanzen laufen lassen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** geplante aktion, scheduled action, scheduled scaling, uhrzeit, büroöffnungszeiten, nachts herunterfahren, cron, zeitzone, kosten sparen

## Aufgabe
Eine Anwendung braucht werktags ab 07:00 vier Server (Instanzen), ab 19:00 reicht einer. Die Zeiten gelten in Schweizer Zeit, auch nach der Zeitumstellung.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. EC2 → Auto-Scaling-Gruppen → `webshop-asg` → Tab **Automatische Skalierung**.
2. **Geplante Aktionen** → geplante Aktion erstellen.
3. Name `morgens`, Desired `4`, Min `2`, Max `6`.
4. Wiederholung **Cron** (Zeitplan-Schreibweise): `0 7 * * 1-5`.
5. Zeitzone `Europe/Zurich` → erstellen.
6. Zweite Aktion: Name `abends`, Desired `1`, Min `1`, Max `2`, Cron `0 19 * * 1-5`, gleiche Zeitzone.

So liest du `0 7 * * 1-5`: Minute 0, Stunde 7, jeder Tag, jeder Monat, Montag bis Freitag. Hier sind es **fünf** Felder, bei EventBridge sechs.

</details>

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| am Wochenende aus | dritte Aktion: Desired `0`, Min `0`, Cron `0 20 * * 5` |
| nur einmal | Wiederholung **Einmal** mit Datum |
| jeden Tag um 06:30 | `30 6 * * *` |

## Prüfen
Zum Testen eine Aktion ein paar Minuten in die Zukunft legen. Im Tab **Aktivität** startet dann ein Server.

## Wenn es nicht geht
- Falsche Stunde → Zeitzone fehlt, dann gilt UTC.
- Fehler beim Speichern → Desired muss zwischen Min und Max liegen.
- Zahl ändert sich gleich wieder → Eine andere Skalierungsregel greift auch ein.

## Aufräumen
Geplante Aktionen löschen. Laufende Server kosten weiter.

## Mehr dazu
[Auto Scaling einfach erklärt](../einfach-erklaert.md) · [AWS: Geplante Skalierung](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html)
