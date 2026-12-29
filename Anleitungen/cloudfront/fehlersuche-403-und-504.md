[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: CloudFront meldet 403, 502 oder 504

**Dienst:** CloudFront · **Stichwörter:** cloudfront, 403, 502, 504, accessdenied, access denied, bad gateway, gateway timeout, the request could not be satisfied, error from cloudfront, oac, signed url, nons3origindnserror, fehlersuche

## Ziel
Finden, wer den Fehler macht: CloudFront oder der Origin (Quelle: S3 oder Load Balancer).

## Der Reihe nach prüfen
Steht noch «Deploying»? Dann warten.

| Du siehst | Nachsehen | Beheben |
|---|---|---|
| 403 nur auf `/` | **General** | [Default root object](default-root-object-und-unterordner.md) |
| 403, `AccessDenied` als XML | Gibt es die Datei in S3? | hochladen, gross und klein zählt |
| 403, Datei ist da | Bucket Policy: Stimmt die Distribution? | [Policy für OAC](../../Policy/s3/s3-bucket-policy-cloudfront-oac.md) |
| 403, Policy stimmt | **Origins**: OAC gewählt? KMS-Key? | [OAC-Anleitung](distribution-vor-privatem-s3-mit-oac.md) |
| 403, «The request could not be satisfied» | Domain, Land, WAF, Methode POST | [Domain](eigene-domain-mit-acm-zertifikat.md), [Länder](laender-sperren.md), Allowed methods |
| 403 nur auf geschütztem Pfad | Link ohne Unterschrift | [Signed URL](signed-urls-mit-key-group.md) |
| 502 | Origin: Name und Protocol | **HTTP only** oder gültiges Zertifikat am Origin |
| 504 | Security Group des ALB | CloudFront erlauben: [ALB](distribution-vor-alb.md) |
| 504, ALB ist `internal` | EC2 → **Load Balancers** → Scheme | **internet-facing** neu bauen oder VPC Origin |
| 504, alles offen | **Target groups** → Health | [Health Check](../elb/health-check-einstellen-und-fehler-finden.md) |

## Prüfen
[Invalidation](invalidation.md) auf `/*`, dann die Seite neu laden. Sie erscheint.

## Typische Fehler
- Origin ist die `s3-website`-Adresse → OAC geht damit nicht. Normalen Bucket wählen.
- Statt Fehler kommt die Startseite → unter **Error pages** wird er versteckt. Zum Suchen entfernen.
- S3 mit **AllViewer** → gibt 403. Origin request policy entfernen.

## Aufräumen
Zum Suchen entfernte Einstellungen wieder setzen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [403](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-403-permission-denied.html), [502](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-502-bad-gateway.html), [504](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-504-gateway-timeout.html)
