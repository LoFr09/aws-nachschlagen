[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Sicherheits-Header mit einer Response Headers Policy

**Dienst:** CloudFront · **Stichwörter:** cloudfront, response headers policy, security headers, hsts, strict-transport-security, content-security-policy, csp, x-frame-options, x-content-type-options, referrer-policy, cors, securityheaderspolicy

## Ziel
CloudFront schickt mit jeder Seite Sicherheitsregeln für den Browser mit (Security Headers). Am Server änderst du nichts.

## Voraussetzungen
Eine [Distribution](distribution-vor-privatem-s3-mit-oac.md).

## Schritte in der Konsole
**Schnell, ohne Content-Security-Policy:**
1. Distribution → **Behaviors** → Default (`*`) → **Edit**.
2. Response headers policy **SecurityHeadersPolicy** → **Save changes**.

**Mit eigenen Werten:**
1. CloudFront → **Policies** → Tab **Response headers** → **Create response headers policy** → Name `firma-sicherheit`.
2. Unter **Security headers** einschalten, was verlangt ist:

| Header | Wert | Wirkung |
|---|---|---|
| Strict-Transport-Security | `31536000` | 1 Jahr nur HTTPS |
| X-Content-Type-Options | – | Dateityp nicht raten |
| X-Frame-Options | `DENY` | nicht in fremde Seiten einbauen |
| Referrer-Policy | `strict-origin-when-cross-origin` | wenig verraten |
| Content-Security-Policy | `default-src 'self'` | nur eigene Inhalte |

3. Überall **Origin override** anhaken → **Create**.
4. Im Behavior `firma-sicherheit` wählen → **Save changes**.

## Prüfen
Browser: F12 → **Network** → Seite neu laden → erste Zeile anklicken. Die Header stehen bei der Antwort.

## Typische Fehler
- Seite sieht kaputt aus → Content-Security-Policy sperrt etwas. F12 → **Console** nennt es. Quelle ergänzen.
- Header fehlen auf einem Pfad → jedes Behavior braucht die Policy.
- Falscher Wert → **Origin override** ist aus.
- Seite soll in eigene Seiten → `SAMEORIGIN` statt `DENY`.

## Aufräumen
Policy im Behavior entfernen, dann löschen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [Policy anlegen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/creating-response-headers-policies.html), [fertige Policys](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-response-headers-policies.html)
