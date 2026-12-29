[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Trail-Logs aus S3 laden und mit jq lesen

**Dienst:** CloudTrail, S3 · **Stichwörter:** json.gz, zcat, jq, log datei lesen, Records, AWSLogs, s3 sync, userIdentity, sourceIPAddress, eventName, digest

## Ziel
Eine Log-Datei des Trails (dauerhafte Aufzeichnung) herunterladen und lesbar machen. `jq` ist ein Werkzeug, das JSON-Text ordnet.

## Voraussetzungen
[Trail](trail-fuer-alle-regionen.md) läuft und du darfst den Bucket lesen.

## Schritte in der Konsole
1. S3 → Bucket `firma-audit-111122223333`.
2. Ordner öffnen: `AWSLogs/` → Kontonummer → `CloudTrail/` → Region → Jahr → Monat → Tag.
3. Datei mit `.json.gz` wählen → **Download**.
4. CloudShell öffnen (Symbol oben in der Konsole) → **Actions** → **Upload file** → Datei wählen.
5. In der CloudShell eingeben. Das zeigt Zeit, Aktion, wer und IP:
   ```bash
   zcat *.json.gz | jq -r '.Records[]
     | [.eventTime, .eventName, .userIdentity.arn, .sourceIPAddress] | @tsv'
   ```

## Andere Werte in der Aufgabe?
Nach `.Records[]` einfügen:

| In der Aufgabe steht | Einfügen |
|---|---|
| Nur Änderungen | `\| select(.readOnly==false)` |
| Nur eine Aktion | `\| select(.eventName=="DeleteBucket")` |
| Nur eine IP | `\| select(.sourceIPAddress=="203.0.113.10")` |
| Viele Tage | [Athena](logs-mit-athena-abfragen.md) nehmen |

## Prüfen
Du siehst eine Zeile pro Aktion.

## Typische Fehler
- Kein Ordner für heute → der Tag ist in UTC (Weltzeit), oder falsche Region.
- `parse error` → `zcat` nehmen, nicht `cat`.
- IAM-Aktionen fehlen → Ordner `us-east-1` öffnen.
- Ordner `CloudTrail-Digest` → das sind Prüfdateien, keine Logs.

## Aufräumen
In der CloudShell `rm *.json.gz`.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · AWS: [Log-Dateien finden](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/get-and-view-cloudtrail-log-files.html), [Felder](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
