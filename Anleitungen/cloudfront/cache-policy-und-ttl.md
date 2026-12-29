[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Cache Policy anlegen und TTL steuern

**Dienst:** CloudFront · **Stichwörter:** cloudfront, cache policy, ttl, min ttl, default ttl, max ttl, cache-control, max-age, x-cache, hit from cloudfront, miss, cache key, query string, cachingoptimized, cachingdisabled

## Ziel
Bestimmen, wie lange CloudFront eine Kopie behält. Diese Zeit heisst TTL und steht in Sekunden.

## Voraussetzungen
Eine [Distribution](distribution-vor-privatem-s3-mit-oac.md). Oft reicht eine fertige Policy, dann nur Schritte 4 und 5:
- **CachingOptimized**: Bilder und Dateien, 24 Stunden.
- **CachingDisabled**: Login, Warenkorb, API.

## Schritte in der Konsole
1. CloudFront → **Policies** → Tab **Cache** → **Create cache policy**.
2. Name `firma-5min`, Minimum TTL `0`, Default TTL `300`, Maximum TTL `3600`.
3. Headers, Cookies und Query strings (Teil nach `?`): **None** → **Create**.
4. Distribution → **Behaviors** → Default (`*`) → **Edit**.
5. Cache policy `firma-5min` → **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 1 Stunde, 1 Tag | `3600`, `86400` |
| `?version=2` ist eine eigene Datei | **Include specified query strings** → `version` |
| nur Bilder länger | eigenes Behavior mit Path pattern `*.jpg` |
| nur eine Datei anders | beim Hochladen in S3: Metadata `Cache-Control` = `max-age=3600` |

## Prüfen
Browser: F12 → **Network** → Seite zweimal laden → Datei anklicken. Beim zweiten Mal steht bei `x-cache`: `Hit from cloudfront`.

## Typische Fehler
- Alte Datei bleibt trotz kürzerer TTL → [Invalidation](invalidation.md).
- Immer `Miss` → der Server schickt `no-cache`, oder zu viele Header oder Cookies sind gewählt.
- Benutzer sehen fremde Daten → **CachingDisabled** nehmen.
- Parameter kommt nicht an → bei Query strings eintragen.

## Aufräumen
Im Behavior die alte Policy wählen, dann `firma-5min` löschen. Benutzte Policys lassen sich nicht löschen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [Policy anlegen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-create-cache-policy.html), [fertige Policys](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html), [Dauer](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
