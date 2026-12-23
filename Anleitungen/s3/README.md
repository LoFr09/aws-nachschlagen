[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# S3

Wofür: Dateien ablegen.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Gelöschte oder überschriebene Datei zurückholen](aufgaben/geloeschte-datei-wiederherstellen.md) | versioning, versionierung, delete marker, löschmarkierung, wiederherstellen, alte version, versionen anzeigen, versehentlich gelöscht |
| [Lambda schreibt Dateien in einen privaten S3-Bucket](../ablaeufe/lambda-schreibt-in-s3.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied |
| [Statische Webseite auf S3 mit eigener Fehlerseite](../ablaeufe/statische-webseite-s3-mit-fehlerseite.md) | s3, static website hosting, statische webseite, index.html, error.html, fehlerseite, 404, 403, bucket policy, öffentlich, block public access, acl gesperrt, website endpoint |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Bucket privat anlegen, Versioning und SSE-KMS einschalten](bucket-privat-versioning-verschluesselung.md) | s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket |
| [Event Notification an Lambda oder SQS einrichten](event-notification-lambda-sqs.md) | s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration |
| [Lifecycle-Regel anlegen (Übergang, Ablauf, alte Versionen)](lifecycle-regel.md) | s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten |
| [Presigned URL für ein privates Objekt erzeugen](presigned-url.md) | s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject |
| [Replikation in einen zweiten Bucket einrichten](replikation.md) | s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker |
| [Static Website Hosting direkt aus S3](static-website-hosting.md) | s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website |
