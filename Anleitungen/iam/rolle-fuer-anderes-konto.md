[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Rolle für ein anderes Konto (Cross-Account)

**Dienst:** IAM, STS · **Stichwörter:** cross account, anderes konto, trust policy, external id, sts:ExternalId, fremdes konto, partner, assume role, bucket in anderem konto

## Ziel
Leute aus Konto **B** (`444455556666`) lesen einen Bucket in Konto **A** (`111122223333`). Sie wechseln dafür in eine Rolle (Rechte zum Ausleihen) von A.

## Schritte in der Konsole
**In Konto A (dort liegt der Bucket)**
1. IAM → **Roles** → **Create role** → **AWS account** → **Another AWS account**.
2. Account ID `444455556666` → **Next** → **Next**.
3. Name `partner-lesen` → **Create role**.
4. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON**, Policy A einfügen → **Next** → Name `bucket-lesen` → **Create policy**.

**In Konto B (dort sind die Leute)**
1. **User groups** → `entwickler` → **Permissions** → **Add permissions** → **Create inline policy** → **JSON**.
2. Policy B einfügen → **Next** → Name `darf-partner-lesen` → **Create policy**.

Policy A:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListAllMyBuckets", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::daten-konto-a"
    },
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::daten-konto-a/*" }
  ]
}
```
Policy B:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::111122223333:role/partner-lesen"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «External ID», Drittfirma | bei Schritt 2 **Require external ID** |
| nur ein Bucket, ohne Rolle | [Bucket Policy](../s3/zugriff-aus-anderem-konto.md) |
| gleiches Konto | [Rolle übernehmen](rolle-uebernehmen-assume-role.md) |

## Prüfen
Als Benutzer von B: Name oben rechts → **Switch role** → `111122223333`, `partner-lesen` → **Switch Role**. Danach S3 → `daten-konto-a` öffnen: Die Dateien sind da.

## Typische Fehler
- Wechsel scheitert → Policy B fehlt oder Kontonummern vertauscht.
- Wechsel scheitert mit External ID → geht in der Konsole nie, nur per Programm.
- S3 zeigt `AccessDenied` → Policy A prüfen, bei eigenem KMS-Key auch `kms:Decrypt`.

## Aufräumen
In B die Inline Policy entfernen, in A die Rolle löschen.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Trust Policy mit External ID](../../Policy/vertrauen/trust-anderes-konto-externalid.md) · [AWS: Tutorial](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
