[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lifecycle-Regel anlegen (Übergang, Ablauf, alte Versionen)

**Dienst:** S3 · **Stichwörter:** s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten

## Ziel
Objekte unter einem Präfix wandern nach einer Anzahl Tage in eine günstigere Storage Class und werden später gelöscht. Alte Versionen und abgebrochene Multipart-Uploads räumen sich selbst weg.

## Voraussetzungen
Bucket vorhanden, siehe [bucket-privat-versioning-verschluesselung.md](bucket-privat-versioning-verschluesselung.md). Für die Regel zu alten Versionen muss Versioning an sein.

## Schritte in der Konsole
1. S3 → Bucket `firma-reports` → Management → Lifecycle rules → Create lifecycle rule.
2. Lifecycle rule name `reports-archiv`.
3. Rule scope: auf Filter begrenzen, Prefix `reports/`. Ohne Filter gilt die Regel für den ganzen Bucket, die Konsole verlangt dann eine Bestätigung.
4. Unter Lifecycle rule actions die verlangten Aktionen anhaken und die Tage eintragen, zum Beispiel:
   - Übergang aktueller Versionen: nach 30 Tagen nach Standard-IA, nach 90 Tagen nach Glacier Flexible Retrieval.
   - Ablauf aktueller Versionen: nach 365 Tagen.
   - Endgültiges Löschen nicht-aktueller Versionen: 30 Tage nach dem Nicht-aktuell-werden.
   - Unvollständige Multipart-Uploads löschen: nach 7 Tagen.
5. Create rule.

Die Tage oben sind Beispielwerte. Im Wettkampf gelten die Werte aus der Aufgabe.

## Schritte mit der CLI
```bash
BUCKET=firma-reports

cat > lifecycle.json <<'EOF'
{
  "Rules": [
    {
      "ID": "reports-archiv",
      "Status": "Enabled",
      "Filter": { "Prefix": "reports/" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 90, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 365 },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
EOF
python3 -m json.tool lifecycle.json > /dev/null && echo "JSON ok"

# Achtung: ersetzt ALLE bestehenden Lifecycle-Regeln des Buckets
aws s3api put-bucket-lifecycle-configuration --bucket $BUCKET \
  --lifecycle-configuration file://lifecycle.json
```
Gültige Werte für `StorageClass` laut CLI-Hilfe: `STANDARD_IA`, `ONEZONE_IA`, `INTELLIGENT_TIERING`, `GLACIER_IR`, `GLACIER`, `DEEP_ARCHIVE`. Welcher Wert welchem Konsolennamen entspricht, habe ich nicht in der Doku nachgelesen. Im Zweifel die Regel in der Konsole anlegen oder nach dem CLI-Befehl in der Konsole ansehen.

## Prüfen, ob es geht
```bash
aws s3api get-bucket-lifecycle-configuration --bucket firma-reports
# erwartet: die Regel "reports-archiv" mit "Status": "Enabled" und Prefix "reports/"
```
Ob Objekte tatsächlich wandern, siehst du erst nach Tagen. Im Wettkampf wird die Regel selbst bewertet.

## Typische Fehler
- Bestehende Regeln sind weg → `put-bucket-lifecycle-configuration` ersetzt die ganze Konfiguration → vorher mit `get-...` holen und die neue Regel dazuschreiben.
- Regel greift auf den ganzen Bucket → Filter vergessen → `"Filter": { "Prefix": "reports/" }`.
- Präfix greift nicht → Schrägstrich vergessen oder vertippt (`report/` statt `reports/`) → Präfix exakt wie die Schlüssel im Bucket.
- Regel wird abgelehnt → eine einzelne Regel darf ein Objekt nicht vor Ablauf der Mindestspeicherdauer der vorherigen Klasse weiterschieben (Beispiel aus der Doku: nach Glacier Instant Retrieval mit 90 Tagen Mindestdauer frühestens 90 Tage später weiter) → Tage weiter auseinanderlegen.
- Kleine Testdateien wandern nie → Objekte unter 128 KB werden standardmässig gar nicht verschoben → ist so gewollt, im Wettkampf zählt die Regel.
- `NoncurrentVersionExpiration` tut nichts → Versioning ist aus → zuerst Versioning einschalten.

## Aufräumen
```bash
aws s3api delete-bucket-lifecycle --bucket firma-reports
```
Danach den Bucket wie in [bucket-privat-versioning-verschluesselung.md](bucket-privat-versioning-verschluesselung.md) beschrieben leeren und löschen.

## Passende Policys
- [../../Policy/s3/s3-lifecycle-regel.md](../../Policy/s3/s3-lifecycle-regel.md)
- [../../Policy/s3/s3-bucket-einstellungen-verwalten.md](../../Policy/s3/s3-bucket-einstellungen-verwalten.md)
