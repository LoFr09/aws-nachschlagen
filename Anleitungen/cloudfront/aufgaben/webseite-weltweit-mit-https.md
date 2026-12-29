[Startseite](../../../README.md) · [CloudFront](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Statische Webseite weltweit und nur über HTTPS ausliefern

**Dienst:** CloudFront · **Stichwörter:** cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1

## Aufgabe

Zwei HTML-Seiten (Start und Kontakt) liegen in S3. Besucher sollen sie weltweit schnell und nur über HTTPS sehen. Die Adresse ohne Dateiname zeigt die Startseite.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. S3 → Bucket anlegen, privat lassen. `index.html` und `contact.html` ganz oben hochladen.
2. CloudFront → **Create distribution** → **Amazon S3** → den Bucket → **Use recommended origin settings**. So darf nur CloudFront lesen (OAC).
3. **Behaviors** → **Edit** → **Redirect HTTP to HTTPS**.
4. **General** → **Edit** → **Default root object** `index.html`, ohne `/` davor.
5. Im Bucket prüfen, ob die [Policy für CloudFront](../../../Policy/s3/s3-bucket-policy-cloudfront-oac.md) da ist.
6. Eigene Domain nur, wenn verlangt. Das Zertifikat muss in **us-east-1** liegen. Die Adresse `…cloudfront.net` kann HTTPS schon.

**Steht «static website hosting» in der Aufgabe?** Dann das Hosting einschalten und den Website-Endpunkt als Origin (Quelle) nehmen. Der Bucket muss dafür öffentlich lesbar sein, OAC geht dann nicht.

Jeder Klick: [Distribution vor privatem Bucket](../distribution-vor-privatem-s3-mit-oac.md)

</details>

## Prüfen

1. `http://dxxxx.cloudfront.net/` springt auf `https://` und zeigt die Startseite.
2. `https://dxxxx.cloudfront.net/contact.html` zeigt die Kontaktseite.

## Wenn es nicht geht

- `AccessDenied` nur auf `/` → Default root object fehlt.
- `AccessDenied` überall → Bucket Policy fehlt oder nennt die falsche Distribution.
- Alte Version → [Invalidation](../invalidation.md) auf `/*`.
- «Deploying» → warten und an der nächsten Aufgabe arbeiten.

## Aufräumen

Distribution **Disable**, warten, **Delete**. Danach Bucket leeren und löschen.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/static-website/>
