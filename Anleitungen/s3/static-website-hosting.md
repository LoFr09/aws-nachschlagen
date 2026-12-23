[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Static Website Hosting direkt aus S3

**Dienst:** S3 · **Stichwörter:** s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website

## Ziel
Eine statische Seite über den S3-Website-Endpunkt (`http://...s3-website...amazonaws.com`) öffentlich erreichbar machen.

Wenn die Aufgabe «Bucket privat» oder «nur über CloudFront» verlangt, ist das hier der **falsche** Weg. Dann gilt [../cloudfront/distribution-vor-privatem-s3-mit-oac.md](../cloudfront/distribution-vor-privatem-s3-mit-oac.md): der Website-Endpunkt geht nicht mit OAC und kann kein HTTPS.

## Voraussetzungen
Ein Bucket (hier `firma-reports`). Nimm für eine öffentliche Seite die Standard-Verschlüsselung SSE-S3, nicht SSE-KMS: anonyme Besucher haben keine KMS-Rechte (eigene Herleitung, nicht in der Doku nachgelesen).

## Schritte in der Konsole
1. S3 → General purpose buckets → Bucket → Properties → Static website hosting → Edit → Enable.
2. Index document `index.html`, Error document `error.html` (Gross-/Kleinschreibung muss zur Datei passen). Save changes.
3. Permissions → Block public access (bucket settings) → Edit → «Block all public access» abwählen → Save changes. Steht dort ein Hinweis auf die Konto-Einstellung, ist Block Public Access auch auf Konto-Ebene an und muss dort ebenfalls angepasst werden.
4. Permissions → Bucket Policy → Edit → Policy aus dem CLI-Teil einfügen (Bucket-Name anpassen) → Save changes.
5. Objects → `index.html` und `error.html` hochladen.
6. Properties → Static website hosting: dort steht der **Bucket website endpoint**. Diese Adresse öffnen.

## Schritte mit der CLI
```bash
BUCKET=firma-reports

# 1. Website-Konfiguration
aws s3 website s3://$BUCKET/ --index-document index.html --error-document error.html

# 2. Block Public Access fuer diesen Bucket ausschalten,
#    sonst wird die oeffentliche Bucket Policy abgelehnt
aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false

# 3. Oeffentliches Lesen nur fuer Objekte (Resource mit /*)
cat > public-read.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$BUCKET/*"
  }]
}
EOF
python3 -m json.tool public-read.json > /dev/null && echo "JSON ok"
aws s3api put-bucket-policy --bucket $BUCKET --policy file://public-read.json

# 4. Inhalte hochladen
echo '<h1>Hallo</h1>' > index.html
echo '<h1>Nicht gefunden</h1>' > error.html
aws s3 cp index.html s3://$BUCKET/ --content-type text/html
aws s3 cp error.html s3://$BUCKET/ --content-type text/html
```
Hinweis zu Schritt 2: Die beiden ACL-Optionen bleiben an, weil die Seite nur über die Bucket Policy öffentlich wird. Ob die Aufgabe alle vier aus haben will, steht in der Aufgabe.

## Prüfen, ob es geht
Der Endpunkt hat je nach Region eine von zwei Formen:
- `http://firma-reports.s3-website-eu-central-1.amazonaws.com`
- `http://firma-reports.s3-website.eu-central-1.amazonaws.com`

Welche für deine Region gilt, liest du in der Konsole unter Properties → Static website hosting ab.
```bash
curl -i http://<endpunkt-aus-der-konsole>/
# erwartet: HTTP/1.1 200 OK und dein index.html

curl -i http://<endpunkt-aus-der-konsole>/gibtsnicht
# erwartet: Fehlerstatus und der Inhalt von error.html

aws s3api get-bucket-policy-status --bucket firma-reports
# erwartet: "IsPublic": true
```

## Typische Fehler
- `put-bucket-policy` scheitert mit AccessDenied, obwohl du Admin bist → Block Public Access blockiert öffentliche Policys → zuerst `BlockPublicPolicy=false`. Auch auf Konto-Ebene prüfen: `aws s3control get-public-access-block --account-id 111122223333`.
- 403 Forbidden auf dem Endpunkt → Bucket Policy fehlt oder `Resource` ohne `/*` → Objekt-ARN `arn:aws:s3:::firma-reports/*` verwenden.
- Bucket Policy lässt sich nicht speichern, Meldung `Policy has invalid resource` → Bucket-Name in der Policy stimmt nicht → Namen vergleichen.
- 403 trotz korrekter Policy → Objekte mit SSE-KMS verschlüsselt (eigene Herleitung, siehe oben) → für öffentliche Seiten SSE-S3.
- `https://` geht nicht → der Website-Endpunkt kann nur HTTP → für HTTPS CloudFront davor.
- Browser lädt die Seite herunter statt sie anzuzeigen → falscher Content-Type → mit `--content-type text/html` hochladen.
- REST-Endpunkt (`firma-reports.s3.eu-central-1.amazonaws.com`) zeigt nicht `index.html` → nur der Website-Endpunkt liefert das Index Document.

## Aufräumen
1. Bucket Policy löschen: `aws s3api delete-bucket-policy --bucket firma-reports`.
2. Website-Konfiguration löschen: `aws s3api delete-bucket-website --bucket firma-reports`.
3. Block Public Access wieder ganz einschalten (siehe [bucket-privat-versioning-verschluesselung.md](bucket-privat-versioning-verschluesselung.md)), oder Bucket leeren und löschen.

## Passende Policys
- [../../Policy/s3/s3-bucket-policy-oeffentlich-lesen.md](../../Policy/s3/s3-bucket-policy-oeffentlich-lesen.md)
- [../../Policy/s3/s3-bucket-einstellungen-verwalten.md](../../Policy/s3/s3-bucket-einstellungen-verwalten.md)
