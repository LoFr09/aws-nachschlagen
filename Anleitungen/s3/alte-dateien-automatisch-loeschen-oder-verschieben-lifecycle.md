[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Alte Dateien automatisch löschen oder verschieben (Lifecycle)

## Ziel
Dateien wandern nach einigen Tagen in einen günstigeren Speicher und werden später gelöscht. S3 macht das selbst.

## Voraussetzungen
Ein [Bucket](privaten-bucket-erstellen-versionen-verschluesselung.md). Für alte Versionen muss Versioning an sein.

## Schritte in der Konsole
1. S3 → Bucket → **Management** → **Create lifecycle rule**.
2. Name `reports-archiv`.
3. **Limit the scope to specific prefixes or tags** → Prefix (Ordner) `reports/`.
4. Aktionen anhaken und Tage eintragen:

| Ich will | Aktion | Beispiel |
|---|---|---|
| günstiger lagern | Transition current versions | 30 Tage Standard-IA, 90 Tage Glacier Flexible Retrieval |
| löschen | Expire current versions | 365 Tage |
| alte Versionen löschen | Permanently delete noncurrent versions | 30 Tage |
| halbe Uploads löschen | Delete incomplete multipart uploads | 7 Tage |

5. **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ganzer Bucket | **This rule applies to all objects in the bucket** und bestätigen |
| nur bestimmte Tags | **Add tag** |
| die letzten 3 Versionen behalten | **Number of newer versions to retain** `3` |

## Prüfen
**Management** → die Regel steht da und ist «Enabled». Die Wirkung siehst du erst nach Tagen.

## Typische Fehler
- Regel wirkt nicht → Prefix genau wie der Ordner schreiben, mit `/` am Ende.
- Regel abgelehnt → zu wenig Tage zwischen zwei Klassen. [Mindestdauer](guenstiger-speichern-speicherklasse.md) beachten.
- Kleine Dateien wandern nicht → unter 128 KB ist das normal.
- **Ohne Versioning löscht «Expire» endgültig.**

## Aufräumen
Regel markieren → **Delete**.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Policy: Lifecycle](../../Policy/s3/alte-dateien-automatisch-loeschen-lifecycle.md) · [AWS: Lifecycle-Regel](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-to-set-lifecycle-configuration-intro.html)

---

**Dienst:** S3 · **Stichwörter:** s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten, Lifecycle-Regel, Übergang
