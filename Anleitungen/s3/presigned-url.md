[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Presigned URL für ein privates Objekt erzeugen

**Dienst:** S3 · **Stichwörter:** s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject

## Ziel
Ein Objekt aus einem privaten Bucket für eine begrenzte Zeit per Link herunterladbar machen, ohne den Bucket zu öffnen.

## Voraussetzungen
- Privater Bucket mit einem Objekt, siehe [bucket-privat-versioning-verschluesselung.md](bucket-privat-versioning-verschluesselung.md).
- Der Link handelt mit den Rechten dessen, der ihn erzeugt. Diese Identität braucht `s3:GetObject` auf das Objekt, bei SSE-KMS auch `kms:Decrypt`.

## Schritte in der Konsole
1. S3 → General purpose buckets → `firma-reports` → in der Objects-Liste das Objekt anhaken.
2. Object actions → Share with a presigned URL.
3. Gültigkeit eintragen (in der Konsole höchstens 12 Stunden).
4. Create presigned URL. Die URL ist danach in der Zwischenablage.

## Schritte mit der CLI
```bash
BUCKET=firma-reports
KEY=reports/monat.csv

# Link fuer 1 Stunde (3600 Sekunden). Standard ohne Angabe: 3600, Maximum: 604800 (7 Tage)
URL=$(aws s3 presign s3://$BUCKET/$KEY --expires-in 3600 --region eu-central-1)
echo "$URL"
```
`aws s3 presign` erzeugt nur Links zum Herunterladen (GET). Für Upload-Links braucht es ein SDK, zum Beispiel boto3 mit `generate_presigned_url`.

## Prüfen, ob es geht
```bash
curl -s -o /dev/null -w '%{http_code}\n' "$URL"
# erwartet: 200

curl -s -o /dev/null -w '%{http_code}\n' "https://firma-reports.s3.eu-central-1.amazonaws.com/reports/monat.csv"
# erwartet: 403, denn ohne Signatur ist das Objekt privat
```
Die URL immer in Anführungszeichen setzen, sonst schneidet die Shell sie am `&` ab.

## Typische Fehler
- Link liefert 403 → die erzeugende Identität darf das Objekt selbst nicht lesen (oder bei SSE-KMS fehlt `kms:Decrypt`) → Rechte der Identität prüfen, nicht die des Empfängers.
- Link läuft früher ab als eingestellt → mit temporären Zugangsdaten (Rolle, Lab-Konto) erzeugt; der Link gilt nicht länger als diese Zugangsdaten (nicht in der Doku nachgelesen) → mit langlebigen Zugangsdaten erzeugen oder kürzere Zeit wählen.
- Signatur-Fehler → Region nicht gesetzt oder falsch; die CLI-Hilfe verlangt, dass die Region für presign ausdrücklich konfiguriert ist → `--region` passend zum Bucket angeben.
- Link ohne Wirkung in curl → URL ohne Anführungszeichen übergeben → `"$URL"`.

## Aufräumen
Nichts. Der Link läuft von selbst ab. Wer ihn vorher ungültig machen will, muss die Rechte der erzeugenden Identität entziehen oder das Objekt löschen.

## Passende Policys
- [../../Policy/s3/s3-ein-objekt-lesen.md](../../Policy/s3/s3-ein-objekt-lesen.md)
- [../../Policy/s3/s3-getobject-lesen.md](../../Policy/s3/s3-getobject-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
