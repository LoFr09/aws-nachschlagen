[Startseite](../../../README.md) · [CloudFront](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Statische Webseite weltweit und nur über HTTPS ausliefern

**Dienst:** CloudFront · **Stichwörter:** cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1

## Aufgabe

Zwei HTML-Seiten (Start und Kontakt) liegen in S3. Besucher sollen sie weltweit schnell und nur über HTTPS sehen. Die nackte Adresse zeigt die Startseite.

## Lösung

1. **S3:** Bucket anlegen, privat lassen, `index.html` und `contact.html` ganz oben hochladen.
2. **CloudFront > Distribution erstellen:** Origin = der Bucket, Zugriff über **Origin Access Control (OAC)**.
3. Viewer Protocol Policy **Redirect HTTP to HTTPS**.
4. **Default Root Object:** `index.html` (ohne `/` davor).
5. Prüfen, ob die **Bucket Policy** für CloudFront eingetragen ist. Vorlage: [Bucket Policy für OAC](../../../Policy/s3/s3-bucket-policy-cloudfront-oac.md).
6. Eigene Domain nur, wenn verlangt. Dann ACM-Zertifikat in **us-east-1**. Ohne eigene Domain reicht die Adresse `…cloudfront.net`, die kann HTTPS schon.

**Verlangt die Aufgabe ausdrücklich «static website hosting» auf dem Bucket?** Dann das Hosting einschalten und den Website-Endpunkt als Origin nehmen. Dafür muss der Bucket öffentlich lesbar sein, OAC geht mit dem Website-Endpunkt nicht. Den Text genau lesen.

## Prüfen

```bash
curl -I http://DISTRIBUTION.cloudfront.net/               # erwartet: 301 auf https
curl -I https://DISTRIBUTION.cloudfront.net/              # erwartet: 200
curl -I https://DISTRIBUTION.cloudfront.net/contact.html  # erwartet: 200
```

## Wenn es nicht geht

- `AccessDenied` auf `/` → Default Root Object fehlt.
- `AccessDenied` überall → Bucket Policy fehlt oder nennt die falsche Distribution.
- Alte Version sichtbar → [Invalidation](../invalidation.md) auf `/*`.
- Status steht auf «Deploying» → warten und inzwischen an der nächsten Aufgabe arbeiten.

## Aufräumen

Distribution deaktivieren, warten, löschen. Danach Bucket leeren und löschen.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/static-website/>
