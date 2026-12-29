[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudFront

Wofür: Inhalte weltweit schnell ausliefern.

**Neu hier oder unbekannte Aufgabe? Zuerst: [CloudFront einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Statische Webseite weltweit und nur über HTTPS ausliefern](aufgaben/webseite-weltweit-mit-https.md) | cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1 |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [CloudFront einfach erklärt](einfach-erklaert.md) | cloudfront, cdn, einfach erklärt, überblick, distribution, origin, behavior, was nehme ich, unbekannte aufgabe |
| [Cache Policy anlegen und TTL steuern](cache-policy-und-ttl.md) | cloudfront, cache policy, ttl, min ttl, default ttl, max ttl, cache-control, max-age, x-cache, hit from cloudfront, miss, cache key, query string, cachingoptimized, cachingdisabled |
| [CloudFront Function: URLs umleiten](cloudfront-function-umleitung.md) | cloudfront, cloudfront functions, function, redirect, umleitung, 301, 302, www, viewer request, javascript, cloudfront-js-2.0, publish, functionassociations, functioninuse |
| [Startseite und index.html in Unterordnern](default-root-object-und-unterordner.md) | cloudfront, default root object, index.html, unterordner, subdirectory, accessdenied, 403 auf startseite, ordner, url rewrite, cloudfront function, invaliddefaultrootobject |
| [CloudFront vor einem Application Load Balancer](distribution-vor-alb.md) | cloudfront, alb, load balancer, custom origin, distribution, prefix list, com.amazonaws.global.cloudfront.origin-facing, custom header, x-origin-verify, direkter zugriff sperren, cachingdisabled, allviewer, 502, 504 |
| [Distribution vor privatem S3-Bucket mit OAC](distribution-vor-privatem-s3-mit-oac.md) | cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response |
| [Eigene Domain mit ACM-Zertifikat an die Distribution hängen](eigene-domain-mit-acm-zertifikat.md) | cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https |
| [Eigene Fehlerseiten in CloudFront](eigene-fehlerseiten.md) | cloudfront, fehlerseite, error page, custom error response, 404, 403, 503, accessdenied, error caching minimum ttl, single page app, index.html, customerrorresponses |
| [Fehlersuche: CloudFront meldet 403, 502 oder 504](fehlersuche-403-und-504.md) | cloudfront, 403, 502, 504, accessdenied, access denied, bad gateway, gateway timeout, the request could not be satisfied, error from cloudfront, oac, signed url, nons3origindnserror, fehlersuche |
| [Invalidation auslösen, damit neue Inhalte sichtbar werden](invalidation.md) | cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /* |
| [Länder sperren oder erlauben (Geographic Restrictions)](laender-sperren.md) | cloudfront, geo restriction, geoblocking, geographic restrictions, land sperren, whitelist, blacklist, allow list, block list, 403, country, schweiz, ch |
| [Origin Failover mit einer Origin Group](origin-failover-mit-origin-group.md) | cloudfront, origin group, origin failover, zweiter bucket, ausfallsicherheit, primary, secondary, statuscodes, 500, 502, 503, 504, hochverfügbar, zweite region |
| [Sicherheits-Header mit einer Response Headers Policy](response-headers-policy-sicherheit.md) | cloudfront, response headers policy, security headers, hsts, strict-transport-security, content-security-policy, csp, x-frame-options, x-content-type-options, referrer-policy, cors, securityheaderspolicy |
| [Signed URLs mit Key Group](signed-urls-mit-key-group.md) | cloudfront, signed url, signierte url, key group, public key, trusted key group, ablaufzeit, privater download, accessdenied, key-pair-id, aws cloudfront sign, openssl |
| [Standard Logs nach S3 schreiben](standard-logs-nach-s3.md) | cloudfront, access logs, standard logging, standard logging v2, zugriffe protokollieren, s3, log delivery, put-delivery-source, put-delivery-destination, create-delivery, delivery.logs.amazonaws.com, us-east-1 |
| [Zwei Origins: Webseite aus S3, /api/* vom Load Balancer](zwei-origins-mit-behaviors.md) | cloudfront, zwei origins, behavior, cache behavior, path pattern, /api/*, s3 und alb, mehrere ziele, reihenfolge, precedence, pfad, routing |
