[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene Fehlerseiten in CloudFront

**Dienst:** CloudFront · **Stichwörter:** cloudfront, fehlerseite, error page, custom error response, 404, 403, 503, accessdenied, error caching minimum ttl, single page app, index.html, customerrorresponses

## Ziel
Fehlt eine Seite, zeigt CloudFront deine eigene Fehlerseite statt einer technischen Meldung.

## Voraussetzungen
[Distribution mit privatem Bucket](distribution-vor-privatem-s3-mit-oac.md) `firma-reports`.

## Schritte in der Konsole
1. S3 → `firma-reports` → Datei `404.html` in den Ordner `fehler/` hochladen.
2. CloudFront → Distribution → Tab **Error pages** → **Create custom error response**.
3. HTTP error code **403**. Ein privater Bucket meldet fehlende Dateien als 403.
4. Error caching minimum TTL (so lange gemerkt) `10`.
5. Customize error response **Yes** → Response page path `/fehler/404.html` → HTTP response code **404** → **Create**.
6. Schritte 2 bis 5 nochmals für den Code **404**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| App mit React oder Vue | Response page path `/index.html`, response code **200** |
| Wartungsseite bei Ausfall | Codes 500, 502, 503, 504. Die Seite liegt in S3, nicht auf dem kaputten Server: [Zwei Origins](zwei-origins-mit-behaviors.md) mit `/fehler/*` |
| Webseite nur mit S3 | [Error document](../ablaeufe/statische-webseite-s3-mit-fehlerseite.md) |

## Prüfen
`https://dxxxx.cloudfront.net/gibt-es-nicht.html` öffnen: Deine Fehlerseite erscheint.

## Typische Fehler
- Noch immer `AccessDenied` → nur 404 eingetragen. 403 auch eintragen.
- Fehlerseite kommt nicht → Pfad muss mit `/` beginnen und genau stimmen.
- Datei ist da, Fehler bleibt → kurz warten oder [Invalidation](invalidation.md).
- API-Fehler zeigen auch die Fehlerseite → sie gilt für die ganze Distribution.

## Aufräumen
Beide Einträge unter **Error pages** löschen, dann `404.html` in S3.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [Fehlerseiten einrichten](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages-procedure.html), [welche Codes](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/creating-custom-error-pages.html)
