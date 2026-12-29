[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket nur über HTTPS erlauben

**Dienst:** S3 · **Stichwörter:** s3, bucket policy, https, tls, http verbieten, aws:SecureTransport, encryption in transit, verschlüsselung unterwegs, deny, AccessDenied, put-bucket-policy, s3-bucket-ssl-requests-only

## Ziel
Wer den Bucket ohne HTTPS (verschlüsselte Verbindung) anspricht, wird abgelehnt.

## Voraussetzungen
Ein [Bucket](bucket-privat-versioning-verschluesselung.md), hier `firma-reports`.

## Schritte in der Konsole
1. S3 → **General purpose buckets** → Bucket öffnen.
2. Tab **Permissions** → **Bucket policy** (Regeln für den Zugriff) → **Edit**.
3. Text unten einfügen. Den Bucket-Namen an **beiden** Stellen anpassen.
4. **Save changes**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurHTTPS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::firma-reports",
        "arn:aws:s3:::firma-reports/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| es gibt schon eine Policy | nur den Block `{ "Sid": … }` in die Liste `Statement` setzen, Komma dazwischen |
| nur verschlüsselt speichern | [andere Policy](../../Policy/s3/s3-nur-verschluesselt-hochladen.md) |
| nur aus der VPC | [andere Policy](../../Policy/s3/s3-bucket-policy-nur-vpc-endpoint.md) |

## Prüfen
1. **Permissions** → die Policy steht da, mit `Deny` und `"false"`.
2. Tab **Objects** zeigt die Dateien noch. Die Konsole benutzt HTTPS.

## Typische Fehler
- Dateien gehen weiter über HTTP → die Zeile mit `/*` fehlt.
- Alles gesperrt → `"true"` statt `"false"`.
- Anderer Zugriff ist weg → alte Policy überschrieben. Beide zusammenführen.
- Speichern geht nicht → Bucket-Name falsch.

## Aufräumen
Nur den Block `NurHTTPS` aus der Policy nehmen.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Policy: nur HTTPS](../../Policy/s3/s3-bucket-policy-nur-https.md) · [AWS: Beispiele](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
