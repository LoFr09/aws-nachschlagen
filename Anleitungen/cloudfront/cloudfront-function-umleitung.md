[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudFront Function: URLs umleiten

**Dienst:** CloudFront · **Stichwörter:** cloudfront, cloudfront functions, function, redirect, umleitung, 301, 302, www, viewer request, javascript, cloudfront-js-2.0, publish, functionassociations, functioninuse

## Ziel
Eine alte Adresse führt automatisch zur neuen. Eine CloudFront Function (kleines Programm in CloudFront) macht das ohne Server.

## Voraussetzungen
Eine [Distribution](distribution-vor-privatem-s3-mit-oac.md).

## Schritte in der Konsole
1. CloudFront → **Functions** → **Create function** → Name `umleitung`, Runtime **cloudfront-js-2.0** → **Create function**.
2. Code einfügen, Adressen in `ziele` anpassen → **Save changes**.
3. Tab **Test** → **Viewer request**, URL path `/alt` → **Test function**. Erwartet: `301`.
4. Tab **Publish** → **Publish function**.
5. **Add association** → Distribution, **Viewer request**, **Default (\*)** → **Add association**.
6. Warten, bis die Distribution fertig ist.

```js
function handler(event) {
  var request = event.request;
  var ziele = { '/alt': '/neu.html', '/kontakt': '/ueber-uns.html' };
  var ziel = ziele[request.uri];
  if (ziel) {
    return {
      statusCode: 301,
      statusDescription: 'Moved Permanently',
      headers: { location: { value: ziel } }
    };
  }
  return request;
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| vorübergehend | `302` und `'Found'` |
| ganzer Ordner `/blog/` nach `/news/` | unter `var ziel = …`: `if (request.uri.startsWith('/blog/')) { ziel = request.uri.replace('/blog/', '/news/'); }` |
| andere Webseite | Ziel `'https://www.example.com/'` |
| nur HTTP auf HTTPS | keine Function, im Behavior **Redirect HTTP to HTTPS** |

## Prüfen
`https://dxxxx.cloudfront.net/alt` öffnen: Die Adresse wechselt auf `/neu.html`.

## Typische Fehler
- Änderung wirkt nicht → nach dem Speichern nochmals **Publish**.
- Endlose Umleitung → das Ziel wird selbst wieder umgeleitet.
- Leitet immer noch um → der Browser merkt sich 301. Privates Fenster nehmen.
- Zweite Function geht nicht → pro Behavior und Event nur eine. Code zusammenlegen.

## Aufräumen
Im Behavior → **Edit** die Function bei Viewer request entfernen, warten, dann die Function löschen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [Unterordner](default-root-object-und-unterordner.md) · AWS: [Function anlegen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/functions-tutorial.html), [Event](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/functions-event-structure.html)
