[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudTrail

Wofür: wer hat was im Konto gemacht.

**Neu hier oder unbekannte Aufgabe? Zuerst: [CloudTrail einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Alle Änderungen im Konto dauerhaft aufzeichnen (Trail)](aufgaben/trail-einrichten.md) | cloudtrail, trail, audit, protokoll, s3, multi-region, alle regionen, log file validation, protokolldateiprüfung, management events, verwaltungsereignisse |
| [Herausfinden, wer etwas geändert oder gelöscht hat](aufgaben/wer-hat-das-geloescht.md) | event history, ereignisverlauf, wer hat gelöscht, lookup-events, terminateinstances, deletebucket, username, source ip, 90 tage, untersuchung |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [CloudTrail einfach erklärt](einfach-erklaert.md) | cloudtrail, einfach erklärt, überblick, audit, protokoll, unbekannte aufgabe |
| [Alarm, wenn sich der Root-Benutzer anmeldet](alarm-bei-root-anmeldung.md) | root login, root user, ConsoleLogin, metric filter, alarm, sicherheit, userIdentity.type, signin, sns mail, test-metric-filter |
| [Alarm, wenn jemand eine Security Group ändert](alarm-bei-security-group-aenderung.md) | security group, AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress, ModifySecurityGroupRules, CreateSecurityGroup, metric filter, alarm, port geöffnet |
| [Bestehenden Bucket für einen Trail freigeben](bucket-policy-fuer-trail.md) | bucket policy, InsufficientS3BucketPolicyException, aws:SourceArn, bucket-owner-full-control, prefix, s3-key-prefix, bestehender bucket, policy ergänzen |
| [Data Events für Lambda und DynamoDB](data-events-fuer-lambda-und-dynamodb.md) | data events, Invoke, PutItem, GetItem, DeleteItem, put-event-selectors, advanced event selectors, AWS::Lambda::Function, AWS::DynamoDB::Table, wer hat aufgerufen |
| [Data Events für S3: wer hat welche Datei gelesen oder gelöscht?](data-events-fuer-s3.md) | data events, datenereignisse, GetObject, PutObject, DeleteObject, put-event-selectors, advanced event selectors, objektzugriff, resources.ARN, wer hat datei gelöscht |
| [Auf einen API-Aufruf sofort reagieren (EventBridge)](event-an-eventbridge-weiterleiten.md) | AWS API Call via CloudTrail, event pattern, eventbridge regel, detail-type, eventName, sns, input transformer, security group, FailedInvocations |
| [Event History durchsuchen: wer hat was gemacht?](event-history-durchsuchen.md) | event history, ereignisverlauf, lookup-events, 90 tage, wer hat, username, eventname, resourcename, read only, zeitraum, csv, throttling |
| [Abgelehnte Zugriffe finden (AccessDenied)](fehlgeschlagene-zugriffe-finden.md) | access denied, AccessDenied, UnauthorizedOperation, errorCode, errorMessage, decode-authorization-message, encoded authorization failure message, fehlende berechtigung, failed authentication |
| [CloudTrail Insights einschalten (ungewöhnliche Aktivität)](insights-einschalten.md) | insights, anomalie, ApiCallRateInsight, ApiErrorRateInsight, put-insight-selectors, ungewöhnliche aktivität, InsightNotEnabledException, CloudTrail-Insight |
| [Trail-Logs aus S3 laden und mit jq lesen](log-datei-aus-s3-lesen-mit-jq.md) | json.gz, zcat, jq, log datei lesen, Records, AWSLogs, s3 sync, userIdentity, sourceIPAddress, eventName, digest |
| [Prüfen, ob jemand Trail-Logs verändert hat](log-dateien-auf-aenderung-pruefen.md) | log file validation, integrität, digest, validate-logs, sha-256, manipulation, hash value doesn't match, not found, enable-log-file-validation |
| [Trail-Logs mit eigenem KMS-Key verschlüsseln](log-dateien-verschluesseln-mit-kms.md) | sse-kms, kms key, key policy, update-trail, kms-key-id, GenerateDataKey, InsufficientEncryptionPolicyException, logs verschlüsseln |
| [CloudTrail-Logs mit Athena abfragen (SQL)](logs-mit-athena-abfragen.md) | athena, sql, create external table, partition projection, cloudtrail logs, useridentity, start-query-execution, abfrage, query result location, cloudtrail lake |
| [Trail für alle Regionen anlegen](trail-fuer-alle-regionen.md) | trail, multi-region trail, create-trail, start-logging, audit, s3 bucket, is-multi-region-trail, include global service events, IsLogging, InsufficientS3BucketPolicyException |
| [Trail an CloudWatch Logs senden](trail-nach-cloudwatch-logs.md) | cloudtrail, cloudwatch logs, log group, rolle, CloudTrail_CloudWatchLogs_Role, update-trail, cloud-watch-logs-log-group-arn, InvalidCloudWatchLogsRoleArnException, logs insights |
