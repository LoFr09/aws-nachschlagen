[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Object Lock: Dateien gegen Löschen sperren

**Dienst:** S3 · **Stichwörter:** s3, object lock, worm, retention, aufbewahrung, governance, compliance, legal hold, löschschutz, ransomware, unveränderbar, bypass-governance-retention, put-object-lock-configuration, AccessDenied

## Ziel
Neue Dateien sind 1 Tag lang gegen Löschen und Überschreiben gesperrt.

**Achtung:** Zum Üben nur **Governance** nehmen. Bei **Compliance** kann bis zum Ablauf niemand löschen, auch root (Hauptbenutzer) nicht. Object Lock lässt sich am Bucket nie mehr ausschalten.

## Schritte in der Konsole
1. S3 → **Create bucket**, Name `firma-archiv-111122223333`.
2. **Bucket Versioning**: **Enable**.
3. **Advanced settings** → **Object Lock**: **Enable** und bestätigen → **Create bucket**.
4. Bucket öffnen → **Properties** → **Object Lock** → **Edit**. Steht dort **Enable**, zuerst wählen.
5. **Default retention** (Sperrfrist): **Enable**.
6. **Governance mode**, Dauer `1` Tag → **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| niemand darf löschen, auch root nicht | **Compliance mode** |
| sperren ohne Enddatum | Datei → **Properties** → **Object lock legal hold** → **Edit** → **Enable** |
| nur eine Datei, bis zu einem Datum | Datei → **Properties** → **Object lock retention** → **Edit** |
| Bucket besteht schon | Versioning an, dann ab Schritt 4 |

## Prüfen
Datei hochladen und öffnen → **Properties**: Bei **Object lock retention** stehen Governance und das Datum von morgen.

## Typische Fehler
- Löschen klappt trotzdem → das setzt nur eine Löschmarkierung. Die gesperrte Version ist noch da.
- Version lässt sich löschen → mit `s3:BypassGovernanceRetention` umgeht die Konsole Governance automatisch.
- Alte Dateien nicht gesperrt → die Frist gilt nur für neue.

## Aufräumen
Legal Hold auf **Disable**. Mit **Show versions** alle Versionen löschen (nur bei Governance oder nach Ablauf). Dann [Bucket löschen](bucket-mit-versionen-leeren-und-loeschen.md).

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Policy: Löschen verbieten](../../Policy/s3/s3-loeschen-verbieten.md) · [AWS: Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) · [AWS: einrichten](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html)
