[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Statische Webseite auf S3 mit eigener Fehlerseite

**Dienst:** S3 · **Stichwörter:** s3, static website hosting, statische webseite, index.html, error.html, fehlerseite, 404, 403, bucket policy, öffentlich, block public access, acl gesperrt, website endpoint

## Ziel

Ein Bucket liefert eine Startseite aus und für falsche Pfade eine eigene Fehlerseite. Freigabe nur über die Bucket Policy, ACLs bleiben gesperrt.

## Schritte

1. **S3 > Bucket erstellen.**
2. **Berechtigungen > Öffentlichen Zugriff blockieren:** die zwei **ACL**-Haken anlassen, die zwei **Richtlinien**-Haken wegnehmen.
   *Warum:* Die Freigabe läuft über die Policy. ACLs braucht es dafür nicht.
3. **Berechtigungen > Bucket-Richtlinie:** Text aus [Bucket Policy: öffentlich lesbar](../../Policy/s3/s3-bucket-policy-oeffentlich-lesen.md), `BUCKET` ersetzen. Das `/*` am Schluss muss bleiben.
4. **Objekte > Hochladen:** `index.html` und `error.html` einzeln als **Dateien** hochladen, nicht als Ordner.
5. **Eigenschaften > Hosten einer statischen Website:** einschalten, Index `index.html`, Fehler `error.html`.
6. Der Link steht danach ganz unten unter **Eigenschaften**.

## Prüfen, ob es geht

```bash
curl -i http://BUCKET.s3-website.eu-central-1.amazonaws.com/
# erwartet: 200 und der Text der Startseite
curl -i http://BUCKET.s3-website.eu-central-1.amazonaws.com/gibt-es-nicht
# erwartet: 404 und der Text der Fehlerseite
```

## Typische Fehler

- `403` auf allem → Policy fehlt, `/*` fehlt oder die Richtlinien-Haken sind noch an.
- `404` auf der Startseite → Dateien liegen in einem Unterordner. Sie müssen ganz oben im Bucket liegen.
- XML-Fehler statt Webseite → falscher Link. Den Website-Link nehmen, nicht die Objekt-URL.
- Mit `https` geht es nicht → der Website-Endpunkt kann nur `http`. Für HTTPS braucht es CloudFront.

## Aufräumen

Objekte löschen, dann den Bucket.

## Mehr dazu

- [Static Website Hosting, mit CLI](../s3/static-website-hosting.md)
- [CloudFront vor privatem Bucket](../cloudfront/distribution-vor-privatem-s3-mit-oac.md)
