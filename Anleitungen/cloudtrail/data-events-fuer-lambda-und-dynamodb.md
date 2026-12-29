[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Data Events für Lambda und DynamoDB

**Dienst:** CloudTrail, Lambda, DynamoDB · **Stichwörter:** data events, Invoke, PutItem, GetItem, DeleteItem, put-event-selectors, advanced event selectors, AWS::Lambda::Function, AWS::DynamoDB::Table, wer hat aufgerufen

## Ziel
Data Events zeigen Zugriffe auf Daten. Hier: wer die Funktion `report-schreiber` aufruft und wer Einträge in der Tabelle `bestellungen` liest oder ändert.

## Voraussetzungen
- [Trail](trail-fuer-alle-regionen.md) (dauerhafte Aufzeichnung) `konto-trail` läuft.
- Data Events kosten extra, pro Event.

## Schritte in der Konsole
1. ARN (eindeutige Adresse) der Funktion und der Tabelle kopieren.
2. CloudTrail → **Trails** → `konto-trail`.
3. Bei **Data events** auf **Edit**.
4. **Resource type:** `Lambda`. **Log selector template:** **Custom**.
5. Feld **resources.ARN**, Operator **equals**, Wert = ARN der Funktion.
6. **Add data event type**.
7. **Resource type:** `DynamoDB`. **Log selector template:** **Custom**.
8. Feld **resources.ARN**, Operator **equals**, Wert = ARN der Tabelle.
9. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle Funktionen | Template **Log all events** |
| Nur Änderungen | Template **Log only write events** |
| Dateien in S3 | [Data Events für S3](data-events-fuer-s3.md) |

## Prüfen
1. Funktion testen und in der Tabelle einen Eintrag öffnen.
2. Nach etwa 10 Minuten die neuste Datei im Log-Bucket öffnen: [Logs lesen](log-datei-aus-s3-lesen-mit-jq.md). Dort steht `Invoke`.

## Typische Fehler
- Nicht in der Event History → normal, Data Events stehen nur in den Logs des Trails.
- `CreateTable` gesucht → das ist ein Management Event und steht in der [Event History](event-history-durchsuchen.md).
- Nichts aufgezeichnet → ARN mit Versionsnummer oder falscher Region eingetragen.

## Aufräumen
Bei **Data events** auf **Edit**, beide Einträge entfernen, speichern. Sonst kostet es weiter.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · AWS: [Data Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html), [Filtern](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
