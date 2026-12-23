[Startseite](../../../README.md) · [EC2 Auto Scaling](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Zu festen Zeiten mehr Instanzen laufen lassen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** geplante aktion, scheduled action, scheduled scaling, uhrzeit, büroöffnungszeiten, nachts herunterfahren, cron, zeitzone, kosten sparen

## Aufgabe

Eine Anwendung braucht werktags ab 07:00 vier Instanzen, ab 19:00 reicht eine. Die Zeiten gelten in Schweizer Zeit, auch nach der Zeitumstellung.

## Lösung

**Konsole:** EC2 > Auto-Scaling-Gruppen > Gruppe > Tab **Automatische Skalierung** > Geplante Aktionen. Zwei Aktionen anlegen, Wiederholung als Cron, Zeitzone `Europe/Zurich`.

```bash
aws autoscaling put-scheduled-update-group-action --auto-scaling-group-name webshop-asg \
  --scheduled-action-name morgens --recurrence "0 7 * * 1-5" --time-zone "Europe/Zurich" \
  --min-size 2 --max-size 6 --desired-capacity 4
aws autoscaling put-scheduled-update-group-action --auto-scaling-group-name webshop-asg \
  --scheduled-action-name abends --recurrence "0 19 * * 1-5" --time-zone "Europe/Zurich" \
  --min-size 1 --max-size 2 --desired-capacity 1
```

*Achtung:* Hier hat Cron **fünf** Felder. Bei EventBridge sind es sechs.
*Warum die Zeitzone:* Ohne Angabe gilt UTC, das ist in der Schweiz 1 oder 2 Stunden daneben.

## Prüfen

```bash
aws autoscaling describe-scheduled-actions --auto-scaling-group-name webshop-asg \
  --query 'ScheduledUpdateGroupActions[].[ScheduledActionName,Recurrence,TimeZone,DesiredCapacity]' --output table
```

Zum Testen eine Aktion ein paar Minuten in die Zukunft legen und den Tab **Aktivität** ansehen.

## Wenn es nicht geht

- Läuft zur falschen Stunde → Zeitzone fehlt.
- Fehler beim Speichern → Desired muss zwischen Min und Max liegen.
- Zahl ändert sich gleich wieder → eine andere Skalierungsrichtlinie greift auch ein.

## Aufräumen

Geplante Aktionen löschen.
