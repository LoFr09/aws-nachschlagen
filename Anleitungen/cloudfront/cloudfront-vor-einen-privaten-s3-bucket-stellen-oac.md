[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# CloudFront vor einen privaten S3-Bucket stellen (OAC)

## Ziel
Eine Webseite weltweit mit HTTPS zeigen. Der Bucket bleibt privat, nur CloudFront darf lesen. Das heisst OAC.

## Voraussetzungen
[Privater Bucket](../s3/privaten-bucket-erstellen-versionen-verschluesselung.md) `firma-reports` mit `index.html`. Static website hosting **nicht** einschalten, das geht nicht mit OAC.

## Schritte in der Konsole
1. CloudFront → **Create distribution** → Name eintragen → **Single website or app** → **Next**.
2. **Amazon S3** → **Browse S3** → `firma-reports`.
3. **Use recommended origin settings** → **Next**. Das richtet OAC ein.
4. WAF (Schutz, kostet) nur, wenn verlangt → **Next** → **Create distribution**.
5. Distribution → Tab **General** → Settings **Edit** → **Default root object** `index.html`, ohne `/` → **Save changes**.
6. Warten, bis statt «Deploying» ein Datum steht.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| HTTP auf HTTPS umleiten | **Behaviors** → **Edit** → **Redirect HTTP to HTTPS** |
| eigene Domain | [Zertifikat und Domain](eigenen-namen-fuer-cloudfront-benutzen.md) |
| eigene Fehlerseite | [Fehlerseiten](eigene-fehlerseite-zeigen-404.md) |
| Bucket mit eigenem KMS-Key | Text unten in die Key Policy, mit deiner Distribution-ID |

```json
{
  "Sid": "AllowCloudFrontServicePrincipalSSE-KMS",
  "Effect": "Allow",
  "Principal": { "Service": ["cloudfront.amazonaws.com"] },
  "Action": ["kms:Decrypt", "kms:Encrypt", "kms:GenerateDataKey*"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/E1ABCDEFGHIJKL"
    }
  }
}
```

## Prüfen
1. `https://dxxxx.cloudfront.net/` zeigt die Seite.
2. **Object URL** der Datei in S3 zeigt `AccessDenied`.

## Typische Fehler
- Überall 403 → es fehlt die [Policy für OAC](../../Policy/s3/bucket-nur-cloudfront-darf-lesen-oac.md) oder sie nennt eine andere Distribution.
- Nur `/` gibt 403 → Default root object fehlt.
- Alte Version → [Invalidation](alte-seite-wird-noch-gezeigt-cache-leeren.md).

**Den Bucket nie öffentlich machen, damit es geht.**

## Aufräumen
Distribution anhaken → **Disable**, warten, **Delete**. Hat sie einen Pricing Plan, zuerst den Plan kündigen. Dann den Bucket.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [AWS: Erste Distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.SimpleDistribution.html) · [AWS: OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)

---

**Dienst:** CloudFront · **Stichwörter:** cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response
