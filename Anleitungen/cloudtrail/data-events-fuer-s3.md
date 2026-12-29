[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Data Events für S3: wer hat welche Datei gelesen oder gelöscht?

**Dienst:** CloudTrail, S3 · **Stichwörter:** data events, datenereignisse, GetObject, PutObject, DeleteObject, put-event-selectors, advanced event selectors, objektzugriff, resources.ARN, wer hat datei gelöscht

## Ziel
Data Events zeigen Zugriffe auf Daten. Hier: wer im Bucket `firma-reports` welche Datei liest, hochlädt oder löscht.

## Voraussetzungen
- [Trail](trail-fuer-alle-regionen.md) (dauerhafte Aufzeichnung) `konto-trail` läuft.
- `firma-reports` ist **nicht** der Bucket, in den der Trail schreibt.
- Data Events kosten extra, pro Event.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **Data events** auf **Edit**.
3. **Resource type:** `S3`.
4. **Log selector template:** **Custom**.
5. **Selector name:** `reports-objekte`.
6. Feld **resources.ARN**, Operator **starts with**, Wert `arn:aws:s3:::firma-reports/` (mit `/` am Ende).
7. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur Hochladen und Löschen | **+ Field**: **readOnly** **equals** `false` |
| Nur ein Ordner | `arn:aws:s3:::firma-reports/rechnungen/` |
| Alle Buckets | Template **Log all events** (teuer) |
| Lambda oder DynamoDB | [Andere Data Events](data-events-fuer-lambda-und-dynamodb.md) |

## Prüfen
1. Eine Datei hochladen und wieder löschen.
2. Nach etwa 10 Minuten die neuste Datei im Log-Bucket öffnen: [Logs lesen](log-datei-aus-s3-lesen-mit-jq.md). Dort stehen `PutObject` und `DeleteObject`.

## Typische Fehler
- Nicht in der Event History → normal, Data Events stehen nur in den Logs des Trails.
- Nichts aufgezeichnet → `/` am Ende fehlt oder **equals** statt **starts with**.
- Sehr viele Logs und Kosten → der Log-Bucket wird mit aufgezeichnet.

## Aufräumen
Bei **Data events** auf **Edit**, Eintrag entfernen, speichern. Sonst kostet es weiter.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Athena](logs-mit-athena-abfragen.md) · [AWS: Data Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
