[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Nicht zugestellte Ereignisse aufheben (DLQ)

## Ziel
Kann eine Regel ihr Ziel nicht erreichen, versucht sie es nochmals (Retry). Klappt es nie, landet das Event in der Dead-Letter Queue (DLQ), statt verloren zu gehen.

## Voraussetzungen
Eine [Regel](auf-ein-ereignis-reagieren-regel.md), hier `bestellung-mit-dlq` mit Ziel **SQS queue** `bestell-ziel`.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `regel-dlq` → **Create queue**.
2. EventBridge → **Event buses** → `default` → **Rules** → Regel öffnen. Beim Ziel **Edit**.
3. **Additional settings** aufklappen.
4. **Retry policy**: Maximum age `1` Stunde, Retry attempts `5`.
5. **Dead-letter queue** → **Select an Amazon SQS queue in the current AWS account** → `regel-dlq`.
6. **Next** bis zum Schluss und speichern.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nichts zum Retry | Standard: 24 Stunden, 185 Versuche |
| Mail, wenn ein Event scheitert | [Alarm](../sqs/alarm-wenn-die-queue-voll-wird.md) auf `regel-dlq` |
| DLQ für Zeitplan | im Scheduler unter **Retry policy and dead-letter queue (DLQ)** |

## Prüfen
Bei `bestell-ziel` in der **Access policy** das Recht für `events.amazonaws.com` entfernen. Passendes Event senden. Es liegt in `regel-dlq` mit dem Attribut `ERROR_CODE` = `NO_PERMISSIONS`. Danach das Recht zurückgeben.

## Typische Fehler
- DLQ leer, Event weg → der DLQ fehlt die Queue Policy. DLQ in der Regel neu auswählen.
- DLQ nicht wählbar → sie muss **Standard** sein und in derselben Region liegen.
- Kein Retry → normal, wenn Recht oder Ziel fehlt.
- DLQ mit eigenem KMS-Key → Key Policy braucht `kms:Decrypt` und `kms:GenerateDataKey` für `events.amazonaws.com`.

## Aufräumen
Regel löschen, dann beide Queues.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [AWS: DLQ für Regeln](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html) · [AWS: Retry](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html)

---

**Dienst:** EventBridge, SQS · **Stichwörter:** eventbridge, dlq, dead letter queue, retry, wiederholen, maximumretryattempts, maximumeventageinseconds, NO_PERMISSIONS, verlorene events, failedinvocations, zustellung fehlgeschlagen, Regel, Dead-Letter-Queue
