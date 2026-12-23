[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Sicherheits-Header mit einer Response Headers Policy

**Dienst:** CloudFront · **Stichwörter:** cloudfront, response headers policy, security headers, hsts, strict-transport-security, content-security-policy, csp, x-frame-options, x-content-type-options, referrer-policy, cors, securityheaderspolicy

## Ziel
CloudFront hängt jeder Antwort Sicherheits-Header an. Am Webserver ändert sich nichts.

## Voraussetzungen
Eine Distribution, z. B. [vor privatem S3-Bucket](distribution-vor-privatem-s3-mit-oac.md), und `jq`.

## Schritte in der Konsole
**Schnell:** Distribution → **Behaviors** → Default (`*`) → **Edit** → Response headers policy **SecurityHeadersPolicy** → **Save changes**. Fertig, aber ohne Content-Security-Policy.

**Mit eigener Policy:**
1. CloudFront → **Policies** → Tab **Response headers** → **Create response headers policy** → Name `firma-sicherheit`.
2. Unter **Security headers** einschalten: Strict-Transport-Security (`31536000`), X-Content-Type-Options, X-Frame-Options (`DENY`), Referrer-Policy (`strict-origin-when-cross-origin`), Content-Security-Policy (`default-src 'self'`).
3. Bei allen **Origin override** ankreuzen → **Create**.
4. Distribution → **Behaviors** → Default (`*`) → **Edit** → Response headers policy `firma-sicherheit` → **Save changes**.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)

# 2. Eigene Policy. Für die fertige Policy Schritt 2 weglassen und setzen:
#    RHP_ID=67f7725c-6f97-4210-82d7-5512b31e9d03
cat > header-policy.json <<'EOF'
{
  "Name": "firma-sicherheit",
  "SecurityHeadersConfig": {
    "StrictTransportSecurity": { "Override": true, "AccessControlMaxAgeSec": 31536000, "IncludeSubdomains": false, "Preload": false },
    "ContentTypeOptions": { "Override": true },
    "FrameOptions": { "Override": true, "FrameOption": "DENY" },
    "ReferrerPolicy": { "Override": true, "ReferrerPolicy": "strict-origin-when-cross-origin" },
    "ContentSecurityPolicy": { "Override": true, "ContentSecurityPolicy": "default-src 'self'" }
  }
}
EOF
RHP_ID=$(aws cloudfront create-response-headers-policy \
  --response-headers-policy-config file://header-policy.json \
  --query ResponseHeadersPolicy.Id --output text)

# 3. In der Distribution eintragen
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json
jq --arg p "$RHP_ID" '.DefaultCacheBehavior.ResponseHeadersPolicyId = $p' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```

## Prüfen, ob es geht
```bash
curl -sI https://$DIST_DOMAIN/ | grep -iE 'strict-transport|x-content|x-frame|referrer|content-security'
```
Erwartet: fünf Zeilen mit den gesetzten Werten.

## Typische Fehler
- Seite sieht kaputt aus → `default-src 'self'` sperrt fremde Schriften, Skripte und Inline-Code. Browser-Konsole (F12) nennt, was fehlt. Quelle in der CSP ergänzen.
- Header fehlen auf einzelnen Pfaden → jedes Behavior braucht die Policy einzeln.
- Anderer Wert als eingestellt → der Webserver schickt den Header selbst und **Origin override** ist aus.
- Seite lässt sich nicht mehr als iFrame einbinden → `DENY` durch `SAMEORIGIN` ersetzen.

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
RHP_ETAG=$(aws cloudfront get-response-headers-policy --id $RHP_ID --query ETag --output text)
aws cloudfront delete-response-headers-policy --id $RHP_ID --if-match $RHP_ETAG
```
Die fertige Policy von AWS lässt sich nicht löschen, dort genügt das Zurückstellen.

## Mehr dazu
- AWS: [Response Headers Policy anlegen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/creating-response-headers-policies.html)
- AWS: [Fertige Policys](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html)
- [Eigene Domain mit Zertifikat](eigene-domain-mit-acm-zertifikat.md)
