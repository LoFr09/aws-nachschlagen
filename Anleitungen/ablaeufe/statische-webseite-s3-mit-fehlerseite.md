[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Statische Webseite auf S3 mit eigener Fehlerseite

**Dienst:** S3 · **Stichwörter:** s3, static website hosting, statische webseite, index.html, error.html, fehlerseite, 404, 403, bucket policy, öffentlich, block public access, acl gesperrt, website endpoint

## Ziel
S3 zeigt deine Webseite ohne Server. Wer eine falsche Adresse eintippt, sieht deine eigene Fehlerseite. Der Bucket ist die Ablage für deine Dateien.

## Schritte
1. **S3 > Bucket erstellen.**
2. **Berechtigungen > Öffentlichen Zugriff blockieren:** die zwei **ACL**-Haken anlassen, die zwei **Richtlinien**-Haken wegnehmen.
3. **Berechtigungen > Bucket-Richtlinie:** Text aus [Bucket Policy: öffentlich lesbar](../../Policy/s3/s3-bucket-policy-oeffentlich-lesen.md) einfügen, `BUCKET` ersetzen. Das `/*` am Schluss muss bleiben.
4. **Objekte > Hochladen:** `index.html` und `error.html` als **Dateien**, nicht als Ordner.
5. **Eigenschaften > Hosten einer statischen Website:** einschalten, Index `index.html`, Fehler `error.html`.
6. Der Link steht danach ganz unten unter **Eigenschaften**.

Alles im Bucket ist danach öffentlich. Keine privaten Dateien hochladen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| HTTPS oder Bucket bleibt privat | [CloudFront vor privatem Bucket](../cloudfront/distribution-vor-privatem-s3-mit-oac.md) |
| Fehlerseite heisst `404.html` | Datei und Feld «Fehler» in Schritt 5 |
| eigene Domain mit HTTPS | CloudFront, dann [Alias](../route53/alias-auf-alb-oder-cloudfront.md) |

## Prüfen
1. Link öffnen: Die Startseite erscheint.
2. `/gibt-es-nicht` anhängen: Die Fehlerseite erscheint.

## Typische Fehler
- `403` überall → Policy fehlt, `/*` fehlt oder die Richtlinien-Haken sind noch an.
- `404` auf der Startseite → Dateien liegen in einem Unterordner.
- XML-Fehler statt Webseite → du hast die Objekt-URL. Link aus Schritt 6 nehmen.
- `https` geht nicht → dieser Link kann nur `http`.

## Aufräumen
Dateien löschen, dann den Bucket. Gespeicherte Dateien kosten.

## Mehr dazu
[S3 einfach erklärt](../s3/einfach-erklaert.md) · [Static Website Hosting](../s3/static-website-hosting.md)
