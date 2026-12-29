[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Speicherklasse wählen und wechseln

**Dienst:** S3 · **Stichwörter:** s3, storage class, speicherklasse, standard-ia, one zone-ia, intelligent-tiering, glacier, deep archive, archiv, restore, wiederherstellen, kosten sparen, InvalidObjectState, restore-object

## Ziel
Dateien günstiger lagern. Selten gebrauchte Dateien kommen in eine andere Speicherklasse (Preisstufe).

| In der Aufgabe steht | Klasse | Mindestens |
|---|---|---|
| oft gebraucht | S3 Standard | – |
| unbekannt, wechselt | Intelligent-Tiering | – |
| monatlich, sofort da | Standard-IA | 30 Tage |
| ersetzbar, nur ein Rechenzentrum | One Zone-IA | 30 Tage |
| pro Quartal, sofort da | Glacier Instant Retrieval | 90 Tage |
| Archiv, Minuten bis Stunden warten | Glacier Flexible Retrieval | 90 Tage |
| Archiv, viele Stunden warten | Glacier Deep Archive | 180 Tage |

Löschst du früher, zahlst du trotzdem die ganze Zeit.

## Schritte in der Konsole
**Beim Hochladen:** Bucket → **Upload** → **Add files** → **Properties** → **Storage class** → **Upload**.

**Wechseln:**
1. Datei markieren → **Actions** → **Edit storage class**.
2. Klasse wählen → **Save changes**.

**Aus dem Archiv holen:**
1. Datei markieren → **Actions** → **Initiate restore**.
2. Anzahl Tage und **Retrieval tier** (Tempo) wählen → **Initiate restore**.

**Automatisch nach Alter:** [Lifecycle-Regel](lifecycle-regel.md).

**Intelligent-Tiering für alle neuen Dateien:** **Properties** → **Default storage class** → **Edit**.

## Prüfen
In der Liste zeigt die Spalte **Storage class** die neue Klasse.

## Typische Fehler
- `InvalidObjectState` → Datei liegt im Archiv. Zuerst holen.
- Holen dauert → Flexible: Expedited 1 bis 5 Minuten, Standard 3 bis 5 Stunden, Bulk 5 bis 12. Deep Archive: Standard bis 12 Stunden, kein Expedited.
- Speicher wächst → bei Versioning bleibt die alte Version liegen.

## Aufräumen
Datei löschen, bei Versioning auch [alte Versionen](bucket-mit-versionen-leeren-und-loeschen.md).

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [AWS: Speicherklassen](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) · [AWS: Wartezeiten](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html)
