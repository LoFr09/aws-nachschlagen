[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Prüfen, ob jemand Trail-Logs verändert hat

**Dienst:** CloudTrail · **Stichwörter:** log file validation, integrität, digest, validate-logs, sha-256, manipulation, hash value doesn't match, not found, enable-log-file-validation

## Ziel
Beweisen, dass niemand die Log-Dateien des Trails (dauerhafte Aufzeichnung) geändert oder gelöscht hat.

## Voraussetzungen
- [Trail](trail-fuer-alle-regionen.md) `konto-trail` läuft.
- Früh einschalten: Die Prüfdatei kommt nur **jede Stunde**.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **General details** auf **Edit**.
3. **Log file validation:** **Enabled** → **Save changes**.
4. Mindestens eine Stunde warten.
5. Prüfen geht nur mit einem Befehl. CloudShell öffnen (Symbol oben in der Konsole), Konto und Startzeit anpassen:
   ```bash
   aws cloudtrail validate-logs --region eu-central-1 --verbose \
     --trail-arn arn:aws:cloudtrail:eu-central-1:111122223333:trail/konto-trail \
     --start-time 2026-12-29T06:00:00Z
   ```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Andere Region prüfen | nur `--region` ändern |
| Nur Fehler anzeigen | `--verbose` weglassen |
| Löschen verhindern | [Object Lock](../s3/object-lock-gegen-loeschen.md) |

## Prüfen
| Meldung | Heisst |
|---|---|
| `valid` | unverändert |
| `INVALID: hash value doesn't match` | Inhalt geändert |
| `INVALID: not found` | Datei gelöscht |

## Typische Fehler
- Es wird nichts geprüft → noch keine Prüfdatei da. Eine Stunde warten.
- `AccessDenied` → `s3:GetObject`, `s3:ListBucket` oder `s3:GetBucketLocation` fehlt.
- Logs von vor dem Einschalten → lassen sich nicht prüfen.
- Datei verschoben → sie muss am alten Ort liegen.

## Aufräumen
Kann eingeschaltet bleiben.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Logs verschlüsseln](log-dateien-verschluesseln-mit-kms.md) · [AWS: Logs prüfen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-cli.html)
