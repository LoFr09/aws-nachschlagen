[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Access Logs des ALB nach S3 schreiben

**Dienst:** Elastic Load Balancing · **Stichwörter:** access logs, zugriffsprotokoll, s3, bucket policy, logdelivery.elasticloadbalancing.amazonaws.com, access_logs.s3.enabled, Access Denied for bucket, ELBAccessLogTestFile

## Ziel
Der Load Balancer schreibt jede Anfrage auf: wer, wann, welche Seite, welche Antwort. Die Dateien liegen in einem S3-Bucket (Speicher).

## Voraussetzungen
[Load Balancer `web-alb`](alb-mit-target-group-anlegen.md).

**Bucket Policy** (Erlaubnis zum Schreiben). Bucket-Name, Region und Kontonummer anpassen:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "logdelivery.elasticloadbalancing.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::example-alb-logs-111122223333/web/AWSLogs/111122223333/*",
      "Condition": {
        "ArnLike": {
          "aws:SourceArn": "arn:aws:elasticloadbalancing:eu-central-1:111122223333:loadbalancer/*"
        }
      }
    }
  ]
}
```

## Schritte in der Konsole
1. S3 → **Create bucket**: `example-alb-logs-111122223333`, **gleiche Region** wie der Load Balancer, Verschlüsselung **SSE-S3**, Block Public Access bleibt an.
2. Bucket → Tab **Permissions** → **Bucket policy** → **Edit** → Policy einfügen → **Save changes**.
3. EC2 → **Load Balancers** → `web-alb` → Tab **Attributes** → **Edit**.
4. **Monitoring** → **Access logs** einschalten.
5. **S3 URI:** `s3://example-alb-logs-111122223333/web` → **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderer Ordner (Prefix) | `web` in Policy **und** S3 URI |
| ohne Ordner | `/web` an beiden Orten weglassen |
| alte Logs löschen | [Lifecycle-Regel](../s3/lifecycle-regel.md) |

## Prüfen
1. Im Bucket liegt sofort `ELBAccessLogTestFile`.
2. Webseite ein paarmal öffnen. Nach etwa 5 Minuten kommen `.log.gz`-Dateien.

## Typische Fehler
- `Access Denied for bucket` → Name, Ordner, Region und Kontonummer vergleichen.
- Fehler trotz richtiger Policy → SSE-KMS geht nicht, nur **SSE-S3**.
- Ordner wird abgelehnt → Er darf `AWSLogs` nicht enthalten.

## Aufräumen
Zuerst Access logs ausschalten, dann Bucket leeren und löschen. Speicher und Load Balancer kosten.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Access Logs einschalten](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/enable-access-logging.html) · [AWS: Felder](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)
