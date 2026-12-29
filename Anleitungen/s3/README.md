[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# S3

Wofür: Dateien ablegen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [S3 einfach erklärt](einfach-erklaert.md)**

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
| [S3 einfach erklärt](einfach-erklaert.md) | s3, einfach erklärt, überblick, bucket, speicher, dateien ablegen, was nehme ich, unbekannte aufgabe |
| [Bucket mit Versionen leeren und löschen](bucket-mit-versionen-leeren-und-loeschen.md) | s3, bucket löschen, bucket leeren, empty bucket, BucketNotEmpty, versionen löschen, delete marker, versioning, list-object-versions, delete-objects, rb force, multipart |
| [Bucket nur über HTTPS erlauben](bucket-policy-nur-https.md) | s3, bucket policy, https, tls, http verbieten, aws:SecureTransport, encryption in transit, verschlüsselung unterwegs, deny, AccessDenied, put-bucket-policy, s3-bucket-ssl-requests-only |
| [Bucket privat anlegen, Versioning und SSE-KMS einschalten](bucket-privat-versioning-verschluesselung.md) | s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket |
| [CORS am Bucket einrichten](cors-einrichten.md) | s3, cors, cross-origin, browser, javascript, fetch, upload aus webseite, allowed origins, preflight, options, Access-Control-Allow-Origin, CORS is not enabled for this bucket, This CORS request is not allowed, put-bucket-cors |
| [Event Notification an Lambda oder SQS einrichten](event-notification-lambda-sqs.md) | s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration |
| [Lifecycle-Regel anlegen (Übergang, Ablauf, alte Versionen)](lifecycle-regel.md) | s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten |
| [Object Lock: Dateien gegen Löschen sperren](object-lock-gegen-loeschen.md) | s3, object lock, worm, retention, aufbewahrung, governance, compliance, legal hold, löschschutz, ransomware, unveränderbar, bypass-governance-retention, put-object-lock-configuration, AccessDenied |
| [Nur einen Ordner im Bucket öffentlich lesbar machen](oeffentlicher-lesezugriff-gezielt.md) | s3, öffentlich, public read, public access, block public access, bucket policy, präfix, ordner freigeben, anonym lesen, AccessDenied, 403, BlockPublicPolicy, RestrictPublicBuckets |
| [Ordner mit dem Bucket synchronisieren](ordner-synchronisieren-mit-cli.md) | s3, sync, aws s3 sync, ordner hochladen, ordner herunterladen, abgleichen, spiegeln, backup, delete, dryrun, exclude, include, exact-timestamps |
| [Presigned URL für ein privates Objekt erzeugen](presigned-url.md) | s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject |
| [Replikation in einen zweiten Bucket einrichten](replikation.md) | s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker |
| [Server Access Logs einschalten](server-access-logs.md) | s3, server access logging, access logs, zugriffsprotokoll, wer hat zugegriffen, logging.s3.amazonaws.com, target bucket, put-bucket-logging, InvalidTargetBucketForLogging |
| [Speicherklasse wählen und wechseln](speicherklassen-waehlen-und-wechseln.md) | s3, storage class, speicherklasse, standard-ia, one zone-ia, intelligent-tiering, glacier, deep archive, archiv, restore, wiederherstellen, kosten sparen, InvalidObjectState, restore-object |
| [Static Website Hosting direkt aus S3](static-website-hosting.md) | s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website |
| [Bucket für ein anderes AWS-Konto freigeben](zugriff-aus-anderem-konto.md) | s3, cross-account, anderes konto, fremdes konto, kontoübergreifend, bucket policy, principal, AccessDenied, kms:Decrypt, bucket owner enforced |
