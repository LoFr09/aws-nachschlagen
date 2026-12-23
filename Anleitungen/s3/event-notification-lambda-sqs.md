[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Event Notification an Lambda oder SQS einrichten

**Dienst:** S3 · **Stichwörter:** s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration

## Ziel
Jedes neue Objekt unter einem Präfix löst eine Lambda-Funktion aus oder legt eine Nachricht in eine SQS-Queue.

## Voraussetzungen
- Bucket `firma-reports`, siehe [bucket-privat-versioning-verschluesselung.md](bucket-privat-versioning-verschluesselung.md).
- Für Lambda: Funktion `report-schreiber` in derselben Region.
- Für SQS: Standard-Queue (hier `report-eingang`) in derselben Region. FIFO-Queues gehen als Ziel nicht (nur über EventBridge).

## Schritte in der Konsole
1. S3 → General purpose buckets → Bucket → Properties → Abschnitt Event Notifications → Create event notification.
2. Event name `neue-reports`. Prefix `eingang/`, Suffix `.csv` (nur wenn verlangt).
3. Event types: All object create events (`s3:ObjectCreated:*`).
4. Destination:
   - Lambda Function → `report-schreiber` wählen. Die S3-Konsole trägt dabei die Berechtigung für S3 an der Funktion selbst ein.
   - SQS Queue → `report-eingang` wählen. Die Queue Policy musst du **vorher** selbst setzen (siehe CLI Schritt 2), sonst lässt sich die Notification nicht speichern.
5. Save changes. S3 schickt dabei eine Testnachricht an das Ziel.

## Schritte mit der CLI
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=firma-reports

# --- Variante A: Lambda ---
FUNC_ARN=$(aws lambda get-function --function-name report-schreiber \
  --query Configuration.FunctionArn --output text)

# 1. S3 darf die Funktion aufrufen, aber nur fuer diesen Bucket und dieses Konto
aws lambda add-permission --function-name report-schreiber \
  --statement-id s3-firma-reports \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::$BUCKET \
  --source-account $KONTO

# --- Variante B: SQS ---
QUEUE_URL=$(aws sqs get-queue-url --queue-name report-eingang --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 2. Queue Policy: S3 darf senden, nur von diesem Bucket.
#    Die Policy muss als String im Attribut "Policy" stehen, deshalb mit python bauen.
python3 - "$QUEUE_ARN" "$BUCKET" "$KONTO" > queue-attr.json <<'EOF'
import json, sys
queue_arn, bucket, konto = sys.argv[1:4]
policy = {
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "s3.amazonaws.com"},
    "Action": "sqs:SendMessage",
    "Resource": queue_arn,
    "Condition": {
      "ArnLike": {"aws:SourceArn": "arn:aws:s3:::" + bucket},
      "StringEquals": {"aws:SourceAccount": konto}
    }
  }]
}
print(json.dumps({"Policy": json.dumps(policy)}))
EOF
python3 -m json.tool queue-attr.json > /dev/null && echo "JSON ok"
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" --attributes file://queue-attr.json

# 3. Notification setzen. Nur die Variante behalten, die verlangt ist.
cat > notification.json <<EOF
{
  "LambdaFunctionConfigurations": [{
    "Id": "neue-reports-lambda",
    "LambdaFunctionArn": "$FUNC_ARN",
    "Events": ["s3:ObjectCreated:*"],
    "Filter": {"Key": {"FilterRules": [
      {"Name": "prefix", "Value": "eingang/"},
      {"Name": "suffix", "Value": ".csv"}
    ]}}
  }],
  "QueueConfigurations": [{
    "Id": "neue-reports-sqs",
    "QueueArn": "$QUEUE_ARN",
    "Events": ["s3:ObjectCreated:*"],
    "Filter": {"Key": {"FilterRules": [
      {"Name": "prefix", "Value": "archiv/"}
    ]}}
  }]
}
EOF
python3 -m json.tool notification.json > /dev/null && echo "JSON ok"

# Achtung: ersetzt die ganze bestehende Notification-Konfiguration des Buckets
aws s3api put-bucket-notification-configuration --bucket $BUCKET \
  --notification-configuration file://notification.json
```

## Prüfen, ob es geht
```bash
aws s3api get-bucket-notification-configuration --bucket firma-reports
# erwartet: deine LambdaFunctionConfigurations bzw. QueueConfigurations

# Test Lambda: Datei hochladen, dann im Log der Funktion nachsehen
echo "a,b" > test.csv
aws s3 cp test.csv s3://firma-reports/eingang/test.csv
# CloudWatch → Log groups → /aws/lambda/report-schreiber → neuer Log-Stream

# Test SQS: Datei hochladen und Nachricht abholen
aws s3 cp test.csv s3://firma-reports/archiv/test.csv
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10
# erwartet: eine Nachricht, im Body steht "eventName" und der Objektschluessel
```

## Typische Fehler
- Speichern scheitert mit einer Meldung, dass die Destination nicht validiert werden kann → S3 prüft beim Speichern, ob es senden bzw. aufrufen darf → zuerst Queue Policy bzw. `lambda add-permission`, dann die Notification.
- Alte Notification ist weg → `put-bucket-notification-configuration` ersetzt die ganze Konfiguration → vorher mit `get-...` holen und zusammenführen.
- Funktion läuft, scheitert aber mit AccessDenied → die Ausführungsrolle der Funktion darf das Objekt nicht lesen (bei SSE-KMS auch `kms:Decrypt`) → Rolle ergänzen, Fehlermeldung im CloudWatch Log nennt die fehlende Action.
- Keine Auslösung → Präfix oder Suffix passt nicht zum Schlüssel → Schlüssel genau vergleichen, Gross- und Kleinschreibung beachten.
- SQS-Queue ist mit eigenem KMS-Key verschlüsselt und bekommt nichts → S3 braucht in der Key Policy `kms:GenerateDataKey` und `kms:Decrypt` (Principal `s3.amazonaws.com`) → Statement in die Key Policy.
- Funktion schreibt in denselben Bucket und löst sich selbst endlos aus → Ausgabe unter ein anderes Präfix als den Filter schreiben, oder in einen anderen Bucket.

## Aufräumen
1. Notification entfernen: `aws s3api put-bucket-notification-configuration --bucket firma-reports --notification-configuration '{}'`.
2. Berechtigung an der Funktion entfernen: `aws lambda remove-permission --function-name report-schreiber --statement-id s3-firma-reports`.
3. Queue, Funktion und Bucket löschen, falls sie nur dafür angelegt wurden.

## Passende Policys
- [../../Policy/lambda/lambda-aufruf-durch-s3.md](../../Policy/lambda/lambda-aufruf-durch-s3.md)
- [../../Policy/sqs-sns/sqs-queue-policy-s3.md](../../Policy/sqs-sns/sqs-queue-policy-s3.md)
- [../../Policy/sqs-sns/sns-topic-policy-s3.md](../../Policy/sqs-sns/sns-topic-policy-s3.md)
- [../../Policy/lambda/lambda-s3-lesen.md](../../Policy/lambda/lambda-s3-lesen.md)
- [../../Policy/lambda/lambda-logs.md](../../Policy/lambda/lambda-logs.md)
- [../../Policy/lambda/python-s3-get.md](../../Policy/lambda/python-s3-get.md)
