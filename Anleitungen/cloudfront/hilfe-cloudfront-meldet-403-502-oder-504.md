[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: CloudFront meldet 403, 502 oder 504

## Ziel
Statt deiner Seite kommt ein Fehler. Die Zahl sagt dir, wo du suchen musst. Steht noch «Deploying»? Dann zuerst warten.

## Fall 1: 403 nur auf der Startseite
```
/ geht nicht, /index.html geht
```
**Das heisst:** CloudFront weiss nicht, welche Datei die Startseite ist.

**Das machst du:** **General** → **Edit** → [Default root object](startseite-festlegen-index-html.md) `index.html`.

## Fall 2: 403, AccessDenied
```
<Code>AccessDenied</Code>
```
**Das heisst:** S3 gibt die Datei nicht heraus. Entweder gibt es sie nicht, oder CloudFront darf sie nicht lesen.

**Das machst du:** Zuerst in S3 nachsehen: Ist die Datei da, gleich geschrieben, auch gross und klein? Wenn ja, die [Bucket Policy](../../Policy/s3/bucket-nur-cloudfront-darf-lesen-oac.md) prüfen. Dann unter **Origins**, ob [OAC](cloudfront-vor-einen-privaten-s3-bucket-stellen-oac.md) gewählt ist.

## Fall 3: 403, CloudFront sperrt selbst
```
The request could not be satisfied
```
**Das heisst:** CloudFront lässt die Anfrage nicht durch.

**Das machst du:** Prüfen: Ist dein [eigener Name](eigenen-namen-fuer-cloudfront-benutzen.md) eingetragen? Ist das [Land gesperrt](laender-sperren-oder-erlauben.md)? Blockiert die WAF? Ist die Methode (POST) erlaubt?

## Fall 4: 502, Verbindung klappt nicht
```
502
```
**Das heisst:** CloudFront kann mit deinem Server nicht richtig reden, meistens wegen HTTPS.

**Das machst du:** **Origins** → **Edit** → Name prüfen. Hat der Server kein gültiges Zertifikat, **HTTP only** wählen.

## Fall 5: 504, keine Antwort
```
504
```
**Das heisst:** Dein Load Balancer antwortet nicht.

**Das machst du:** Seine Firewall muss [CloudFront erlauben](cloudfront-vor-einen-load-balancer-stellen.md). Steht bei Scheme `internal`, braucht es einen neuen mit **internet-facing** oder einen VPC Origin. Sonst [Health Check prüfen](../elb/hilfe-server-ist-unhealthy-health-check.md).

## Prüfen
[Cache leeren](alte-seite-wird-noch-gezeigt-cache-leeren.md) mit `/*`, dann die Seite neu laden.

## Typische Fehler
- Origin ist die `s3-website`-Adresse → OAC geht damit nicht. Den normalen Bucket wählen.
- S3 mit **AllViewer** gibt 403 → Origin request policy entfernen.
- Nur ein geschützter Pfad gibt 403 → Der Link braucht eine [Unterschrift](datei-nur-mit-geheimem-link-oeffnen-signed-url.md).
- Statt des Fehlers kommt die Startseite → Unter **Error pages** wird er versteckt.

## Aufräumen
Zum Suchen entfernte Einstellungen wieder setzen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [403](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-403-permission-denied.html), [502](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-502-bad-gateway.html), [504](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-504-gateway-timeout.html)

---

**Dienst:** CloudFront · **Stichwörter:** cloudfront, 403, 502, 504, accessdenied, access denied, bad gateway, gateway timeout, the request could not be satisfied, error from cloudfront, oac, signed url, nons3origindnserror, fehlersuche
