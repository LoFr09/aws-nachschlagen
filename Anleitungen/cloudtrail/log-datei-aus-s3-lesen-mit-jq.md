[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Trail-Logs aus S3 laden und mit jq lesen

**Dienst:** CloudTrail, S3 · **Stichwörter:** json.gz, zcat, jq, log datei lesen, Records, AWSLogs, s3 sync, userIdentity, sourceIPAddress, eventName, digest

## Ziel
Die Logs eines Tages herunterladen und die wichtigen Felder als Liste ansehen.

## Voraussetzungen
- Trail läuft: [Trail für alle Regionen](trail-fuer-alle-regionen.md).
- `jq` installiert. In der CloudShell ist es dabei, sonst `sudo dnf install jq`.
- Leserecht auf den Log-Bucket, bei KMS-Verschlüsselung auch `kms:Decrypt`.

## Schritte in der Konsole
1. S3 → Bucket `firma-audit-111122223333`.
2. Ordner öffnen: `AWSLogs/` → Kontonummer → `CloudTrail/` → Region → Jahr → Monat → Tag (UTC).
3. Datei `….json.gz` wählen → **Download**.
4. Auf dem Rechner mit `zcat datei.json.gz | jq .` öffnen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=firma-audit-$KONTO
TAG=$(date -u +%Y/%m/%d)   # heute, sonst z. B. 2026/12/01

# 1. Logs des Tages laden
aws s3 sync s3://$BUCKET/AWSLogs/$KONTO/CloudTrail/$AWS_REGION/$TAG/ ./logs

# 2. Alle Änderungen: Zeit, Aktion, wer, IP
zcat logs/*.json.gz | jq -r '.Records[] | select(.readOnly==false)
  | [.eventTime, .eventName, .userIdentity.arn, .sourceIPAddress] | @tsv' | sort

# 3. Nur eine bestimmte Aktion, mit allen Angaben
zcat logs/*.json.gz | jq '.Records[]
  | select(.eventName=="AuthorizeSecurityGroupIngress")
  | {eventTime, wer: .userIdentity.arn, requestParameters, errorCode}'

# 4. Alles von einer IP
zcat logs/*.json.gz | jq -r '.Records[]
  | select(.sourceIPAddress=="203.0.113.10")
  | [.eventTime, .eventSource, .eventName] | @tsv' | sort

# 5. Häufigste Aktionen
zcat logs/*.json.gz | jq -r '.Records[].eventName' | sort | uniq -c | sort -rn | head
```

## Prüfen, ob es geht
```bash
zcat logs/*.json.gz | jq -s 'map(.Records | length) | add'
```
Erwartet: eine Zahl grösser als 0.

## Typische Fehler
- `sync` lädt nichts → Tag ist in UTC, oder Region falsch. Mit `aws s3 ls s3://$BUCKET/AWSLogs/$KONTO/CloudTrail/` nachsehen.
- `jq: parse error` → Datei ist noch gepackt. `zcat` statt `cat` nehmen.
- IAM-Aktionen fehlen → Ordner `us-east-1` laden.
- Ordner `CloudTrail-Digest` erwischt → das sind Prüfdateien, keine Logs.

## Aufräumen
```bash
rm -r logs
```

## Mehr dazu
- AWS: [Log-Dateien finden](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/get-and-view-cloudtrail-log-files.html), [Felder in einem Event](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- [Logs mit Athena abfragen](logs-mit-athena-abfragen.md) (besser für viele Tage)
