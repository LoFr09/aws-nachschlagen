[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Standard Logs nach S3 schreiben

**Dienst:** CloudFront · **Stichwörter:** cloudfront, access logs, standard logging, standard logging v2, zugriffe protokollieren, s3, log delivery, put-delivery-source, put-delivery-destination, create-delivery, delivery.logs.amazonaws.com, us-east-1

## Ziel
CloudFront schreibt jeden Besuch in eine Datei (Log) in einem S3-Bucket.

## Voraussetzungen
Eine [Distribution](distribution-vor-privatem-s3-mit-oac.md). Für die Logs einen eigenen Bucket nehmen.

## Schritte in der Konsole
1. S3 → **Create bucket** → `firma-cf-logs-111122223333`, privat, Verschlüsselung SSE-S3 (Standard) lassen → **Create bucket**.
2. CloudFront → Distribution → Tab **Logging** → **Add** → **Amazon S3**.
3. Destination: den Bucket wählen, dahinter `/web` als Ordner.
4. **Additional settings** → Partitioning (Unterordner) `{yyyy}/{MM}/{dd}`, Output format **JSON**.
5. Speichern. Die Bucket Policy ergänzt AWS selbst.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Logs in CloudWatch | bei **Add** CloudWatch Logs wählen |
| Ordner pro Stunde | `{yyyy}/{MM}/{dd}/{HH}` |
| Logs nach 30 Tagen löschen | [Lifecycle-Regel](../s3/lifecycle-regel.md) am Log-Bucket |

## Prüfen
Tab **Logging** zeigt den Bucket. Seite öffnen, später im Bucket unter `web/` nachsehen.

## Typische Fehler
- Keine Dateien → noch zu früh. Änderungen wirken innerhalb von 12 Stunden.
- Noch immer keine → Bucket Policy fehlt oder nennt einen anderen Ordner.
- `AccessDenied` → Bucket nutzt den Key `aws/s3`. SSE-S3 nehmen.

## Aufräumen
Tab **Logging** → Eintrag wählen → **Manage** → **Delete**. Dann den Bucket leeren und löschen.

Die Log-Quelle (delivery source) bleibt im Konto. Sie lässt sich nur per CloudShell (Befehlszeile) löschen, mit dem Namen aus dem ersten Befehl:

```bash
aws logs describe-delivery-sources --region us-east-1
aws logs delete-delivery-source --name NAME --region us-east-1
```

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [Standard Logging](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/standard-logging.html), [Rechte](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-infrastructure-V2-S3.html)
