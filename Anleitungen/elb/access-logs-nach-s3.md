[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Access Logs des ALB nach S3 schreiben

**Dienst:** Elastic Load Balancing · **Stichwörter:** access logs, zugriffsprotokoll, s3, bucket policy, logdelivery.elasticloadbalancing.amazonaws.com, access_logs.s3.enabled, Access Denied for bucket, ELBAccessLogTestFile

## Ziel
Der ALB `web-alb` schreibt jede Anfrage in Log-Dateien in einem S3-Bucket.

## Voraussetzungen
- ALB `web-alb` in `eu-central-1`: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)
- Der Bucket liegt in derselben Region und nutzt **SSE-S3**. SSE-KMS geht nicht.

**Bucket Policy** (`log-policy.json`), Bucketname und Kontonummer anpassen:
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
1. S3 → **Create bucket**: `example-alb-logs-111122223333`, Verschlüsselung **SSE-S3**, Block Public Access bleibt an.
2. Bucket → Tab **Permissions** → **Bucket policy** → **Edit** → Policy von oben → **Save changes**.
3. EC2 → **Load Balancers** → `web-alb` → Tab **Attributes** → **Edit**.
4. **Monitoring** → **Access logs** einschalten.
5. **S3 URI:** `s3://example-alb-logs-111122223333/web` → **Save changes**.

## Schritte mit der CLI
Zuerst `log-policy.json` von oben speichern.
```bash
BUCKET=example-alb-logs-111122223333
aws s3api create-bucket --bucket "$BUCKET" --region eu-central-1 \
  --create-bucket-configuration LocationConstraint=eu-central-1
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://log-policy.json

ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" --attributes \
  Key=access_logs.s3.enabled,Value=true \
  Key=access_logs.s3.bucket,Value="$BUCKET" \
  Key=access_logs.s3.prefix,Value=web
```

## Prüfen, ob es geht
```bash
aws s3 ls "s3://$BUCKET/web/AWSLogs/" --recursive
```
Erwartet: sofort die Datei `ELBAccessLogTestFile`. Webseite ein paarmal aufrufen, nach etwa 5 Minuten kommen `.log.gz`-Dateien dazu. Lesen:
```bash
aws s3 cp "s3://$BUCKET/web/AWSLogs/" logs --recursive --exclude "*" --include "*.log.gz"
find logs -name '*.log.gz' -exec zcat {} + | tail -n 5
```

## Typische Fehler
- `Access Denied for bucket` → Bucketname, Prefix, Region und Kontonummer in der Policy vergleichen.
- Fehler trotz richtiger Policy → neuen Bucket mit SSE-S3 in der Region des ALB nehmen.
- Nur die Testdatei da → Seite aufrufen, 5 Minuten warten.
- Prefix wird abgelehnt → er darf `AWSLogs` nicht enthalten, das hängt AWS selbst an.

## Aufräumen
Der Speicher in S3 kostet. Zuerst die Logs ausschalten, dann den Bucket löschen.
```bash
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" \
  --attributes Key=access_logs.s3.enabled,Value=false
aws s3 rm "s3://$BUCKET" --recursive
aws s3api delete-bucket --bucket "$BUCKET"
rm -rf logs
```

## Mehr dazu
- [AWS: Access Logs einschalten](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/enable-access-logging.html)
- [AWS: Felder im Access Log](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)
- [502, 503 und 504 finden](fehlersuche-502-503-504.md)
