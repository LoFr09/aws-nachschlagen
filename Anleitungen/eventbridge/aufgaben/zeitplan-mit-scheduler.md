[Startseite](../../../README.md) · [EventBridge und Scheduler](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Funktion zu einer festen Zeit starten (EventBridge Scheduler)

**Dienst:** EventBridge · **Stichwörter:** eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window

## Aufgabe

Die Funktion `report-schreiber` soll jeden Werktag um 06:30 Schweizer Zeit laufen. Dazu kommt ein einmaliger Lauf an einem bestimmten Tag.

## Lösung

1. **IAM-Rolle für den Scheduler.** Vertrauen für `scheduler.amazonaws.com`, **nicht** `events.amazonaws.com`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "scheduler.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

   Recht dazu: `lambda:InvokeFunction` auf die Funktion. Vorlage: [Lambda aufrufen dürfen](../../../Policy/lambda/lambda-aufrufen-duerfen.md). Die Konsole kann die Rolle auch selbst anlegen.
2. **EventBridge > Scheduler > Zeitplan erstellen:** wiederkehrend, Cron, Zeitzone `Europe/Zurich`, flexibles Zeitfenster **aus**, Ziel Lambda, Rolle wählen.

```bash
ZIEL='{"Arn":"arn:aws:lambda:eu-central-1:111122223333:function:report-schreiber","RoleArn":"arn:aws:iam::111122223333:role/scheduler-rolle"}'

aws scheduler create-schedule --name report-werktags \
  --schedule-expression "cron(30 6 ? * MON-FRI *)" \
  --schedule-expression-timezone "Europe/Zurich" \
  --flexible-time-window Mode=OFF --target "$ZIEL"

aws scheduler create-schedule --name report-einmal \
  --schedule-expression "at(2027-03-01T09:00:00)" \
  --schedule-expression-timezone "Europe/Zurich" \
  --flexible-time-window Mode=OFF --action-after-completion DELETE --target "$ZIEL"
```

| Was | Ausdruck |
|---|---|
| alle 5 Minuten | `rate(5 minutes)` |
| werktags 06:30 | `cron(30 6 ? * MON-FRI *)` |
| einmal | `at(2027-03-01T09:00:00)` |

## Prüfen

Zum Testen `rate(1 minute)` einstellen, nach zwei Minuten die Logs der Funktion ansehen, danach zurückstellen.

## Wenn es nicht geht

- Rolle kann nicht übernommen werden → falscher Dienst im Vertrauen.
- Läuft nie → bei Cron muss Tag **oder** Wochentag ein `?` sein.
- Läuft zur falschen Stunde → Zeitzone fehlt, dann gilt UTC.

## Aufräumen

Zeitpläne und Rolle löschen.

Quelle: <https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html>
