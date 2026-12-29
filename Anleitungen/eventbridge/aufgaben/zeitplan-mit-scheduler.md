[Startseite](../../../README.md) · [EventBridge und Scheduler](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Funktion zu einer festen Zeit starten (EventBridge Scheduler)

**Dienst:** EventBridge · **Stichwörter:** eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window

## Aufgabe
Die Funktion `report-schreiber` soll jeden Werktag um 06:30 Schweizer Zeit laufen. Dazu kommt ein einmaliger Lauf an einem bestimmten Tag.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

«Schweizer Zeit» heisst: Scheduler, denn er kennt Zeitzonen.

**Jeden Werktag:**
1. EventBridge → **Scheduler** → **Schedules** → **Create schedule**, Name `report-werktags`.
2. **Recurring schedule** → **Cron-based schedule**: `30 6 ? * MON-FRI *`, Zeitzone `Europe/Zurich`.
3. **Flexible time window** auf **Off** → **Next**.
4. **Templated targets** → **AWS Lambda Invoke** → `report-schreiber` → **Next**.
5. **Create new role for this schedule** → **Next** → **Create schedule**.

**Einmal:** dasselbe mit Name `report-einmal`, **One-time schedule**, Datum und Zeit. Bei **Action after schedule completion** **DELETE** wählen.

Verlangt die Aufgabe eine eigene Rolle: Sie vertraut `scheduler.amazonaws.com`, **nicht** `events.amazonaws.com`, und darf `lambda:InvokeFunction`. Vorlagen: [Vertrauen](../ec2-abends-stoppen-morgens-starten.md), [Recht](../../../Policy/lambda/lambda-aufrufen-duerfen.md).

</details>

## Prüfen
Zeitplan auf `rate(1 minute)` stellen. Nach zwei Minuten steht im Log der Funktion ein Aufruf. Danach zurückstellen.

## Wenn es nicht geht
- Rolle kann nicht übernommen werden → falscher Dienst im Vertrauen.
- Ausdruck abgelehnt → bei Tag oder Wochentag muss ein `?` stehen.
- Falsche Stunde → Zeitzone steht auf UTC.

## Aufräumen
Zeitpläne und Rolle löschen.

Quelle: [AWS: Arten von Zeitplänen](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
