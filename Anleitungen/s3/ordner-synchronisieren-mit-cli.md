[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Ordner mit dem Bucket synchronisieren

**Dienst:** S3 · **Stichwörter:** s3, sync, aws s3 sync, ordner hochladen, ordner herunterladen, abgleichen, spiegeln, backup, delete, dryrun, exclude, include, exact-timestamps

## Ziel
Der lokale Ordner `website/` und `s3://firma-reports/website/` haben denselben Inhalt. Übertragen wird nur, was neu oder geändert ist.

## Voraussetzungen
- Bucket vorhanden.
- Rechte auf den Bucket. Reicht deine Rolle nicht, hänge diese Policy an:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::firma-reports/website/*"
    }
  ]
}
```

## Schritte in der Konsole
Abgleichen geht nur mit der CLI. Einmalig hochladen:
1. S3 → Bucket öffnen → **Upload**.
2. **Add folder** → Ordner wählen.
3. **Upload**.

## Schritte mit der CLI
```bash
BUCKET=firma-reports
mkdir -p website
echo "<h1>Hallo</h1>" > website/index.html

# 1. Probelauf: zeigt nur, was passieren würde
aws s3 sync website/ s3://$BUCKET/website/ --dryrun

# 2. Hochladen
aws s3 sync website/ s3://$BUCKET/website/

# 3. Herunterladen
aws s3 sync s3://$BUCKET/website/ kopie/
```
Varianten:
```bash
# Im Ziel löschen, was lokal fehlt. Immer zuerst mit --dryrun.
aws s3 sync website/ s3://$BUCKET/website/ --delete --dryrun
aws s3 sync website/ s3://$BUCKET/website/ --delete

# Dateien auslassen
aws s3 sync website/ s3://$BUCKET/website/ --exclude "*.log" --exclude ".git/*"
```

## Prüfen, ob es geht
```bash
aws s3 ls s3://$BUCKET/website/ --recursive
aws s3 sync website/ s3://$BUCKET/website/ --dryrun
# erwartet: alle Dateien gelistet, der zweite Befehl gibt nichts aus
```

## Typische Fehler
- Dateien im Ziel sind weg → `--delete` mit falscher Quelle oder falscher Richtung, darum zuerst `--dryrun`.
- `--include` wirkt nicht → `--exclude "*"` muss davor stehen.
- Geänderte Datei kommt beim Herunterladen nicht → gleiche Grösse, lokale Datei neuer: `--exact-timestamps`.
- `AccessDenied` bei `ListObjectsV2` → `s3:ListBucket` fehlt auf dem Bucket selbst, ohne `/*`.
- `AccessDenied` nur beim Hochladen in einen Bucket mit SSE-KMS → `kms:GenerateDataKey` auf den Key fehlt.

## Aufräumen
```bash
aws s3 rm s3://$BUCKET/website/ --recursive
rm -r website kopie
```

## Mehr dazu
- [AWS: S3-Befehle der CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html)
- [Policy: lesen, schreiben, auflisten](../../Policy/s3/s3-lesen-schreiben-auflisten.md)
