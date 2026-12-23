[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudFront

Wofür: Inhalte weltweit schnell ausliefern.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Statische Webseite weltweit und nur über HTTPS ausliefern](aufgaben/webseite-weltweit-mit-https.md) | cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1 |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Distribution vor privatem S3-Bucket mit OAC](distribution-vor-privatem-s3-mit-oac.md) | cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response |
| [Eigene Domain mit ACM-Zertifikat an die Distribution hängen](eigene-domain-mit-acm-zertifikat.md) | cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https |
| [Invalidation auslösen, damit neue Inhalte sichtbar werden](invalidation.md) | cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /* |
