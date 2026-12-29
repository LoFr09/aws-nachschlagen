[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Trail an CloudWatch Logs senden

**Dienst:** CloudTrail, CloudWatch Logs, IAM · **Stichwörter:** cloudtrail, cloudwatch logs, log group, rolle, CloudTrail_CloudWatchLogs_Role, update-trail, cloud-watch-logs-log-group-arn, InvalidCloudWatchLogsRoleArnException, logs insights

## Ziel
Der Trail (dauerhafte Aufzeichnung) schreibt zusätzlich in CloudWatch Logs. Dort kannst du schnell suchen und Alarme setzen.

## Voraussetzungen
[Trail](trail-fuer-alle-regionen.md) `konto-trail` läuft.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **CloudWatch Logs** auf **Edit**.
3. **Enabled** ankreuzen.
4. **Log group** (Ordner für Logs): **New**, Name `cloudtrail-logs`.
5. **IAM Role:** **New**, Name `cloudtrail-logs-rolle`. Die Rechte setzt CloudTrail selbst.
6. **Save changes**.
7. CloudWatch → **Log groups** → bei `cloudtrail-logs` in der Spalte **Retention** auf **Never expire** klicken.
8. 30 Tage wählen → **Save**. Sonst bleiben die Logs für immer und kosten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Vorhandene Log Group oder Rolle | **Existing** statt **New** |
| Andere Aufbewahrung | in Schritt 8 anderen Wert wählen |
| Mail bei Root-Anmeldung | danach [Alarm](alarm-bei-root-anmeldung.md) |
| Mail bei Firewall-Änderung | danach [Alarm Security Group](alarm-bei-security-group-aenderung.md) |

## Prüfen
Nach etwa 5 Minuten: Log Group `cloudtrail-logs` öffnen und einen Eintrag (Log stream) anklicken. Du siehst Zeilen mit `eventName`.

## Typische Fehler
- Log Group bleibt leer → Trail öffnen → **Start logging**.
- `Access denied` im Trail → die vorhandene Rolle darf nicht schreiben. **New** nehmen.
- `InvalidCloudWatchLogsRoleArnException` → 30 Sekunden warten, nochmals speichern.

## Aufräumen
Bei **CloudWatch Logs** auf **Edit**, **Enabled** ausschalten. Dann Log Group und Rolle löschen.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Abgelehnte Zugriffe](fehlgeschlagene-zugriffe-finden.md) · [AWS: CloudWatch Logs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/send-cloudtrail-events-to-cloudwatch-logs.html)
