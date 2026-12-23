[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Speicherklasse wählen und wechseln

**Dienst:** S3 · **Stichwörter:** s3, storage class, speicherklasse, standard-ia, one zone-ia, intelligent-tiering, glacier, deep archive, archiv, restore, wiederherstellen, kosten sparen, InvalidObjectState, restore-object

## Ziel
Dateien in der passenden Speicherklasse ablegen, die Klasse wechseln und eine archivierte Datei zurückholen.

## Voraussetzungen
Bucket vorhanden.

| Zugriff | Klasse | Name in der CLI | Mindestdauer |
|---|---|---|---|
| oft | S3 Standard | `STANDARD` | keine |
| unbekannt oder wechselnd | Intelligent-Tiering | `INTELLIGENT_TIERING` | keine |
| etwa monatlich, sofort nötig | Standard-IA | `STANDARD_IA` | 30 Tage |
| wie IA, Daten ersetzbar (nur 1 AZ) | One Zone-IA | `ONEZONE_IA` | 30 Tage |
| etwa pro Quartal, sofort nötig | Glacier Instant Retrieval | `GLACIER_IR` | 90 Tage |
| Archiv, Minuten bis Stunden Wartezeit | Glacier Flexible Retrieval | `GLACIER` | 90 Tage |
| Archiv, Stunden Wartezeit | Glacier Deep Archive | `DEEP_ARCHIVE` | 180 Tage |

Wer vor der Mindestdauer löscht, zahlt trotzdem die ganze Dauer.

## Schritte in der Konsole
Beim Hochladen:
1. Bucket → **Upload** → **Add files**.
2. **Properties** → **Storage class** wählen → **Upload**.

Klasse wechseln:
1. Datei markieren → **Actions** → **Edit storage class**.
2. Klasse wählen → **Save changes**.

Intelligent-Tiering als Standard für neue Dateien: Bucket → **Properties** → **Default storage class** → **Edit**.

Archivierte Datei holen:
1. Datei markieren → **Actions** → **Initiate restore**.
2. Anzahl Tage und **Retrieval tier** wählen → **Initiate restore**.

## Schritte mit der CLI
```bash
BUCKET=firma-reports
echo "bericht" > bericht.txt

# 1. Direkt in einer Klasse hochladen
aws s3 cp bericht.txt s3://$BUCKET/bericht.txt --storage-class STANDARD_IA

# 2. Klasse wechseln: Datei auf sich selbst kopieren
aws s3 cp s3://$BUCKET/bericht.txt s3://$BUCKET/bericht.txt --storage-class GLACIER

# 3. Archivierte Datei für 2 Tage zurückholen
aws s3api restore-object --bucket $BUCKET --key bericht.txt \
  --restore-request '{"Days":2,"GlacierJobParameters":{"Tier":"Standard"}}'
```
Viele Dateien nach Alter verschieben: [Lifecycle-Regel](lifecycle-regel.md).

Wartezeit bei `GLACIER`: `Expedited` 1 bis 5 Minuten, `Standard` 3 bis 5 Stunden, `Bulk` 5 bis 12 Stunden. Bei `DEEP_ARCHIVE` gibt es kein `Expedited`, `Standard` dauert bis 12 Stunden.

## Prüfen, ob es geht
```bash
aws s3api head-object --bucket $BUCKET --key bericht.txt --query '[StorageClass,Restore]'
# erwartet: "GLACIER" und ongoing-request="true", nach der Wartezeit "false" mit Ablaufdatum
```
Bei `STANDARD` zeigt `StorageClass` den Wert `null`.

## Typische Fehler
- `InvalidObjectState` beim Lesen → Datei ist archiviert, zuerst `restore-object`.
- Lifecycle verschiebt kleine Dateien nicht → unter 128 KB passiert standardmässig nichts.
- `RestoreAlreadyInProgress` → Restore läuft schon, warten.
- Speicher wächst nach dem Wechsel → bei Versioning bleibt die alte Version in der alten Klasse liegen.

## Aufräumen
```bash
aws s3 rm s3://$BUCKET/bericht.txt
```
Bei Versioning zusätzlich die alten Versionen löschen: [Bucket mit Versionen leeren](bucket-mit-versionen-leeren-und-loeschen.md).

## Mehr dazu
- [AWS: Speicherklassen](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [AWS: Archivierte Dateien holen](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)
- [AWS: Wartezeiten beim Restore](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html)
- [AWS: Default storage class](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-default-storage-class.html)
