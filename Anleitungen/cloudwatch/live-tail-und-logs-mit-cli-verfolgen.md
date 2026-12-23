[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Logs live mitlesen (Live Tail und CLI)

**Dienst:** CloudWatch Logs · **Stichwörter:** live tail, logs tail, follow, aws logs tail, start-live-tail, filter-log-events, echtzeit, mitlesen, fehler suchen, filter pattern

## Ziel
Neue Log-Zeilen sofort sehen, während du testest.

## Voraussetzungen
- Log Group mit Logs, z. B. `/aws/lambda/report-schreiber`.
- **Live Tail** kostet pro Minute. `aws logs tail` ist kein Live Tail und genügt meistens.

## Schritte in der Konsole
1. CloudWatch → **Logs** → **Live tail**.
2. **Select log groups:** bis zu 10 Log Groups.
3. **Add filter patterns:** z. B. `ERROR` (optional).
4. **Apply filters**. Die Sitzung startet.
5. Fertig: **Stop**. Sonst läuft sie weiter und kostet.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
LOG_GROUP=/aws/lambda/report-schreiber

# Log Group suchen
aws logs describe-log-groups --log-group-name-prefix /aws/ \
  --query 'logGroups[].logGroupName' --output text | tr '\t' '\n'

# Letzte 10 Minuten zeigen und weiter mitlesen (Ende mit Ctrl+C)
aws logs tail $LOG_GROUP --since 10m --follow --format short

# Nur Fehler
aws logs tail $LOG_GROUP --since 1h --filter-pattern ERROR

# Mehrere Wörter: eines davon genügt
aws logs tail $LOG_GROUP --since 1h --filter-pattern '?ERROR ?Exception ?"timed out"'

# Feld in JSON-Logs
aws logs tail $LOG_GROUP --since 1h --filter-pattern '{ $.level = "ERROR" }'
```
Live Tail in der CLI, für mehrere Log Groups:
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
aws logs start-live-tail \
  --log-group-identifiers arn:aws:logs:$AWS_REGION:$KONTO:log-group:$LOG_GROUP \
  --log-event-filter-pattern ERROR
```

## Prüfen, ob es geht
In einem zweiten Terminal etwas auslösen:
```bash
aws lambda invoke --function-name report-schreiber \
  --cli-binary-format raw-in-base64-out --payload '{}' antwort.json
```
Erwartet: im ersten Terminal erscheinen `START`, deine Ausgaben, `END` und `REPORT`.

## Typische Fehler
- `ResourceNotFoundException` → Log Group falsch geschrieben oder die Funktion lief noch nie.
- `start-live-tail` lehnt die ARN ab → `:*` am Ende weglassen.
- Es kommt nichts → Muster beachtet Gross- und Kleinschreibung. Zuerst ohne Filter versuchen.
- Muster mit `$` geht nicht → einfache Anführungszeichen verwenden.
- Log Group fehlt ganz → der Rolle der Funktion fehlen `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`.

## Aufräumen
Live Tail mit **Stop** oder Ctrl+C beenden. Sonst nichts, es wurde nur gelesen.

## Mehr dazu
- AWS: [Live Tail](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatchLogs_LiveTail.html)
- [Logs Insights](logs-insights-abfrage.md) (für Suchen über längere Zeit)
- [Policy: Logs lesen](../../Policy/cloudwatch/logs-lesen.md)
