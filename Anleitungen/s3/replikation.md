[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Replikation in einen zweiten Bucket einrichten

**Dienst:** S3 · **Stichwörter:** s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker

## Ziel
S3 kopiert jede neue Datei automatisch in einen zweiten Bucket, auch in eine andere Region.

## Voraussetzungen
- [Bucket](bucket-privat-versioning-verschluesselung.md) `firma-reports`. **Beide** Buckets brauchen Versioning.
- Du darfst die Rolle weitergeben: [`iam:PassRole`](../../Policy/iam/iam-passrole.md).

## Schritte in der Konsole
1. Zweiten Bucket `firma-reports-kopie` anlegen, Region nach Aufgabe, Versioning **Enable**.
2. `firma-reports` öffnen → **Management** → **Replication rules** → **Create replication rule**.
3. Name `nach-kopie`, Status **Enabled**.
4. **Apply to all objects in the bucket**.
5. **Choose a bucket in this account** → `firma-reports-kopie`.
6. IAM role: **Create new role** → **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur ein Ordner | **Limit the scope…** → Prefix `reports/` |
| Löschen auch übertragen | **Delete marker replication** anhaken |
| KMS-Verschlüsselung | Encryption **Replicate** → **Specify destination key** |
| Ziel in günstiger Klasse | **Change the storage class for the replicated objects** |
| eigene Rolle | [Rechte](../../Policy/s3/s3-replikation-rolle.md) und [Vertrauen](../../Policy/vertrauen/trust-s3-replikation.md) |

## Prüfen
Datei hochladen, kurz warten. Sie liegt auch im zweiten Bucket.

## Typische Fehler
- Regel lässt sich nicht speichern → Versioning oder `iam:PassRole` fehlt.
- Alte Dateien fehlen → es kommen nur neue. Alte: neu hochladen oder [Batch Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-batch-replication-existing-config.html).
- Status `FAILED` → der Rolle fehlen Rechte.
- KMS-Dateien fehlen → die Rolle braucht `kms:Decrypt` auf den Key der Quelle und `kms:Encrypt` auf den Key im Ziel.

## Aufräumen
Regel löschen, beide Buckets [leeren und löschen](bucket-mit-versionen-leeren-und-loeschen.md), dann die Rolle. Die zweite Kopie kostet laufend extra.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [AWS: Replikation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-walkthrough1.html)
