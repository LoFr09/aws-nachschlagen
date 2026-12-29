[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Regel löst nicht aus

**Dienst:** EventBridge · **Stichwörter:** eventbridge, fehlersuche, regel löst nicht aus, rule not triggered, failedinvocations, matchedevents, triggeredrules, target wird nicht aufgerufen, event kommt nicht an, disabled, test-event-pattern

## Ziel
Finden, was klemmt: das Event, das Muster oder das Recht am Ziel.

## Der Reihe nach prüfen
1. **Event buses** → Bus → **Rules** → Regel öffnen. Ist sie **Enabled**, und liegt sie auf dem richtigen Bus?
2. In der Regel den Reiter **Monitoring** öffnen und vergleichen:

| Was du siehst | Heisst | Beheben |
|---|---|---|
| Regel ist **Disabled** | ausgeschaltet | **Enable** |
| `TriggeredRules` leer | Event fehlt oder Muster passt nicht | Schritt 3 |
| `FailedInvocations` über 0 | Ziel darf nicht gestartet werden | Schritt 4 |
| `Invocations` ohne Fehler | EventBridge ist in Ordnung | Logs des Ziels lesen |

3. **Event ansehen:** zweite Regel nur mit `source`, die [in CloudWatch Logs schreibt](regel-schreibt-in-cloudwatch-logs.md). Event mit dem Muster vergleichen, in der [Sandbox testen](event-pattern-filter-varianten.md).
4. **Recht setzen:** Regel → **Edit** → Ziel entfernen, neu hinzufügen, speichern. Die Konsole setzt dabei das Recht.

| Ziel | Braucht |
|---|---|
| Lambda, SNS, SQS, Logs | Policy am Ziel mit `events.amazonaws.com` |
| Step Functions, ECS, API Destination, anderer Bus | Rolle am Ziel, die `events.amazonaws.com` vertraut |

## Prüfen
Ereignis nochmals auslösen. `Invocations` steigt, `FailedInvocations` nicht.

## Typische Fehler
- AWS-Events auf eigenem Bus → sie kommen nur auf `default`.
- Events von IAM oder Route 53 fehlen → die gibt es nur in `us-east-1`.
- S3-Events fehlen → am Bucket [EventBridge einschalten](s3-events-ueber-eventbridge.md).
- Falsche Stunde → Regeln rechnen in UTC. Der [Scheduler](regel-mit-zeitplan.md) kennt Zeitzonen.

## Aufräumen
Zweite Regel und Log Group aus Schritt 3 löschen.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Lambda-Recht](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md) · [AWS: Fehlersuche](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-troubleshooting.html) · [AWS: Metriken](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-monitoring.html)
