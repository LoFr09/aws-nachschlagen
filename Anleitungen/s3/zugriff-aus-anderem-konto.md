[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket für ein anderes AWS-Konto freigeben

**Dienst:** S3 · **Stichwörter:** s3, cross-account, anderes konto, fremdes konto, kontoübergreifend, bucket policy, principal, AccessDenied, kms:Decrypt, bucket owner enforced

## Ziel
Eine Rolle (Rechte zum Ausleihen) aus Konto B liest und schreibt im Bucket von Konto A. **Beide** Konten müssen es erlauben.

## Voraussetzungen
Konto A `111122223333` hat den Bucket `firma-reports`. Konto B `444455556666` hat die Rolle `partner-rolle`.

## Schritte in der Konsole
1. Konto A: S3 → Bucket → **Permissions** → **Bucket policy** → **Edit**.
2. Ersten Text einfügen → **Save changes**.
3. Konto B: IAM → **Roles** → `partner-rolle` → **Add permissions** → **Create inline policy** → **JSON**.
4. Zweiten Text einfügen → **Next** → Name `bucket-konto-a` → **Create policy**.

Konto A:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/partner-rolle" },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/partner-rolle" },
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
```

Konto B:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur lesen | `"s3:PutObject"` in beiden Texten weg |
| ganzes Konto B | Principal `arn:aws:iam::444455556666:root` |
| eigener KMS-Key | `kms:Decrypt` und `kms:GenerateDataKey` in der Key Policy (A) **und** bei der Rolle (B). `aws/s3` geht nicht. |

## Prüfen
In Konto B zur Rolle wechseln und die CloudShell (Befehlszeile) öffnen. Der fremde Bucket steht nicht in der Bucket-Liste, darum hier ein Befehl:

```bash
aws s3 ls s3://firma-reports/
```

Erwartet: die Liste der Dateien.

## Typische Fehler
- `AccessDenied` → eine der zwei Policys fehlt.
- `Invalid principal in policy` → Rolle falsch geschrieben oder nicht vorhanden.
- Nur verschlüsselte Dateien gehen nicht → KMS-Rechte fehlen.
- Rolle neu angelegt, Zugriff weg → Bucket Policy neu speichern.

## Aufräumen
Beide Policys löschen.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Rolle für anderes Konto](../iam/rolle-fuer-anderes-konto.md) · [Policy](../../Policy/s3/s3-bucket-policy-anderes-konto.md) · [AWS: Beispiel](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-walkthroughs-managing-access-example2.html)
