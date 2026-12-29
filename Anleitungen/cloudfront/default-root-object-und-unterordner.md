[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Startseite und index.html in Unterordnern

**Dienst:** CloudFront · **Stichwörter:** cloudfront, default root object, index.html, unterordner, subdirectory, accessdenied, 403 auf startseite, ordner, url rewrite, cloudfront function, invaliddefaultrootobject

## Ziel
`/` zeigt `index.html`, und `/hilfe/` zeigt `hilfe/index.html`. Die Einstellung «Default root object» gilt nur für `/`. Für Ordner braucht es ein kleines Programm.

## Voraussetzungen
[Distribution](distribution-vor-privatem-s3-mit-oac.md) mit `index.html` und `hilfe/index.html` im Bucket.

## Schritte in der Konsole
Startseite:
1. CloudFront → Distribution → Tab **General** → Settings **Edit**.
2. **Default root object** `index.html`, ohne `/` davor → **Save changes**.

Nur wenn es Unterordner gibt:

3. **Functions** → **Create function** → Name `ordner-index`, **cloudfront-js-2.0** → **Create function**.
4. Code einfügen → **Save changes**.
5. Tab **Publish** → **Publish function**.
6. **Add association** → Distribution, **Viewer request**, **Default (\*)** → **Add association**.

```js
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  if (uri.endsWith('/')) {
    request.uri = uri + 'index.html';
  } else if (!uri.split('/').pop().includes('.')) {
    request.uri = uri + '/index.html';
  }
  return request;
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Startseite heisst anders | Namen in Schritt 2 und im Code ändern |
| App mit React oder Vue | statt Function: [Fehlerseite](eigene-fehlerseiten.md) auf `/index.html` mit Code 200 |

## Prüfen
`/`, `/hilfe/` und `/hilfe` im Browser öffnen. Überall kommt die richtige Seite.

## Typische Fehler
- 403 auf `/` → Eintrag fehlt oder Name falsch. Gross und klein zählt.
- 403 nur in Ordnern → Function nicht veröffentlicht oder nicht verbunden.
- Bilder fehlen bei `/hilfe` → Pfade im HTML mit `/` beginnen, z. B. `/css/stil.css`.
- Fehler bleibt → [Invalidation](invalidation.md) auf `/*`.

## Aufräumen
Im Behavior → **Edit** die Function bei Viewer request entfernen, warten, dann die Function löschen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [Umleiten](cloudfront-function-umleitung.md) · AWS: [Default root object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html), [Function verbinden](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/associate-function.html)
