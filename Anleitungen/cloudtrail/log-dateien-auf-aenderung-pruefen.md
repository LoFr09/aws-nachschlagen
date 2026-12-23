[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Prüfen, ob jemand Trail-Logs verändert hat

**Dienst:** CloudTrail · **Stichwörter:** log file validation, integrität, digest, validate-logs, sha-256, manipulation, hash value doesn't match, not found, enable-log-file-validation

## Ziel
Beweisen, dass die Log-Dateien von `konto-trail` nicht geändert oder gelöscht wurden.

## Voraussetzungen
- Trail läuft: [Trail für alle Regionen](trail-fuer-alle-regionen.md).
- Die Dateien liegen noch am ursprünglichen Ort in S3.
- Die Prüfdatei (Digest) kommt nur **stündlich**. Früh einschalten.

## Schritte in der Konsole
Einschalten geht in der Konsole, prüfen nur mit der CLI.
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **General details** auf **Edit**.
3. **Log file validation:** **Enabled**.
4. **Save changes**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
TRAIL=konto-trail
TRAIL_ARN=arn:aws:cloudtrail:${AWS_REGION}:${KONTO}:trail/${TRAIL}

# 1. Einschalten
aws cloudtrail update-trail --name $TRAIL --enable-log-file-validation

# 2. Nach mindestens einer Stunde prüfen (hier: letzte 3 Stunden)
aws cloudtrail validate-logs --trail-arn $TRAIL_ARN \
  --start-time $(date -u -d '-3 hours' +%Y-%m-%dT%H:%M:%SZ) \
  --region $AWS_REGION --verbose
```
`validate-logs` prüft immer nur eine Region. Für andere Regionen `--region` ändern.

## Prüfen, ob es geht
Mit `--verbose` steht hinter jeder Datei `valid`, am Schluss eine Zusammenfassung. Ohne `--verbose` erscheinen nur Fehler.

| Meldung | Bedeutung |
|---|---|
| `valid` | unverändert |
| `INVALID: hash value doesn't match` | Inhalt wurde geändert |
| `INVALID: not found` | Datei wurde gelöscht |
| `INVALID: has been moved from its original location` | Digest wurde verschoben |

## Typische Fehler
- Es wird nichts geprüft → noch kein Digest da. Eine Stunde warten.
- `AccessDenied` → es fehlt `s3:GetObject`, `s3:ListBucket` oder `s3:GetBucketLocation` auf den Bucket.
- Logs von vor dem Einschalten → haben keinen Digest und lassen sich nicht prüfen.

## Aufräumen
Kann eingeschaltet bleiben. Ausschalten:
```bash
aws cloudtrail update-trail --name $TRAIL --no-enable-log-file-validation
```

## Mehr dazu
- AWS: [Logs mit der CLI prüfen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-cli.html)
- [Object Lock gegen Löschen](../s3/object-lock-gegen-loeschen.md)
- [Logs mit KMS verschlüsseln](log-dateien-verschluesseln-mit-kms.md)
