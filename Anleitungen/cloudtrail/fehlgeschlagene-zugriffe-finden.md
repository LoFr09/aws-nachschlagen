[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Abgelehnte Zugriffe finden (AccessDenied)

**Dienst:** CloudTrail, CloudWatch Logs · **Stichwörter:** access denied, AccessDenied, UnauthorizedOperation, errorCode, errorMessage, decode-authorization-message, encoded authorization failure message, fehlende berechtigung, failed authentication

## Ziel
Herausfinden, welche Aufrufe abgelehnt wurden, von wem und welche Berechtigung fehlt.

## Voraussetzungen
Weg A braucht nichts. Weg B braucht [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md).

## Schritte in der Konsole
**Weg A: Event History**
1. CloudTrail → **Event history**.
2. Zahnrad → **Select visible columns** → **Error code** einschalten → **Confirm**.
3. Filter von **Read only** auf **User name** umstellen, Wert = Benutzer oder Rollen-Sitzung. Bei EC2 ist das die Instance ID.
4. Event mit Error code anklicken. `errorMessage` nennt Aktion und Ressource.

**Weg B: Logs Insights**
1. CloudWatch → **Logs Insights** → Log Group `cloudtrail-logs`.
2. Abfrage einfügen → **Run query**:
   ```text
   fields @timestamp, userIdentity.arn, eventSource, eventName, errorCode, errorMessage
   | filter errorCode like /AccessDenied|UnauthorizedOperation/
   | sort @timestamp desc
   | limit 50
   ```

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# Weg A: letzte Stunde, nur abgelehnte Aufrufe
aws cloudtrail lookup-events \
  --start-time $(date -u -d '-1 hour' +%Y-%m-%dT%H:%M:%SZ) --output json \
  | jq -r '.Events[].CloudTrailEvent | fromjson
      | select((.errorCode // "") | test("AccessDenied|UnauthorizedOperation"))
      | [.eventTime, .userIdentity.arn, .eventName, .errorMessage] | @tsv'

# Weg B: Logs Insights
ABFRAGE=$(aws logs start-query --log-group-name cloudtrail-logs \
  --start-time $(date -d '-1 hour' +%s) --end-time $(date +%s) \
  --query-string 'fields @timestamp, userIdentity.arn, eventName, errorMessage | filter errorCode like /AccessDenied|UnauthorizedOperation/ | sort @timestamp desc | limit 50' \
  --query queryId --output text)
sleep 5
aws logs get-query-results --query-id $ABFRAGE --query 'results[*][*].value' --output json
```
EC2 liefert manchmal nur einen verschlüsselten Text (`Encoded authorization failure message`). Entschlüsseln:
```bash
TEXT='hier den ganzen Text einfügen'
aws sts decode-authorization-message --encoded-message "$TEXT" \
  --query DecodedMessage --output text | jq '{allowed, explicitDeny, aktion: .context.action, ressource: .context.resource}'
```

## Prüfen, ob es geht
Mit einem Benutzer ohne Rechte einen Aufruf machen, z. B. `aws iam list-users`. Einige Minuten warten und suchen, für IAM mit `--region us-east-1`. Erwartet: Zeile mit `ListUsers` und `is not authorized to perform`.

## Typische Fehler
- S3 `GetObject` abgelehnt, aber nicht gefunden → Data Event: [Data Events für S3](data-events-fuer-s3.md).
- Nichts gefunden → falsche Region, IAM steht in `us-east-1`.
- `explicitDeny` ist `true` → ein `Deny` blockiert. Ein weiteres `Allow` hilft nicht.
- `explicitDeny` ist `false` → es fehlt ein `Allow` für die genannte Aktion.
- `decode-authorization-message` abgelehnt → `sts:DecodeAuthorizationMessage` fehlt.

## Aufräumen
Nichts, es wurde nur gelesen.

## Mehr dazu
- AWS: [Felder in einem Event](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html), [Event History mit der CLI](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-cli.html)
- [Policy mit dem Simulator prüfen](../iam/policy-mit-simulator-pruefen.md)
- [Logs Insights](../cloudwatch/logs-insights-abfrage.md)
