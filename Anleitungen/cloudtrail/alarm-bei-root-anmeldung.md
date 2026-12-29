[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm, wenn sich der Root-Benutzer anmeldet

**Dienst:** CloudTrail, CloudWatch, SNS · **Stichwörter:** root login, root user, ConsoleLogin, metric filter, alarm, sicherheit, userIdentity.type, signin, sns mail, test-metric-filter

## Ziel
Root ist der mächtigste Benutzer im Konto. Bei jeder Anmeldung mit Root kommt eine Mail.

## Voraussetzungen
Trail (Aufzeichnung) für **alle Regionen**, der in die Log Group `cloudtrail-logs` schreibt: [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md).

## Schritte in der Konsole
1. CloudWatch → **Log groups** → `cloudtrail-logs` → **Actions** → **Create metric filter**.
2. **Filter pattern:**
   ```text
   { ($.eventName = "ConsoleLogin") && ($.userIdentity.type = "Root") }
   ```
3. **Next**. **Filter name** `root-anmeldung`, **Metric namespace** `Sicherheit`, **Metric name** `RootAnmeldung`, **Metric value** `1`.
4. **Next** → **Create metric filter**.
5. Reiter **Metric filters** → Filter ankreuzen → **Create alarm**.
6. **Statistic** `Sum`, **Period** `5 minutes`, **Greater/Equal** `1`.
7. **Additional configuration** → **Treat missing data as good** → **Next**.
8. **In alarm** → **Create new topic** `sicherheit-alarm`, deine Mail eintragen → **Create topic** → **Next**.
9. **Alarm name** `root-anmeldung` → **Next** → **Create alarm**.
10. Link in der Bestätigungsmail anklicken.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Filter pattern |
|---|---|
| Falsches Passwort | `{ ($.eventName = "ConsoleLogin") && ($.errorMessage = "Failed authentication") }` |
| Trail wird abgeschaltet | `{ $.eventName = "StopLogging" }` |
| Rechte wurden geändert | `{ $.eventName = "AttachRolePolicy" }` |
| Port wurde geöffnet | [Alarm Security Group](alarm-bei-security-group-aenderung.md) |

## Prüfen
Beim Anlegen des Filters unter **Test pattern** diese Zeile einfügen. Sie muss gefunden werden:
```json
{"eventName":"ConsoleLogin","userIdentity":{"type":"Root"}}
```

## Typische Fehler
- Keine Mail → in SNS steht `Pending confirmation`. Link in der Mail anklicken.
- Echte Anmeldung löst nichts aus → der Trail gilt nur für eine Region.

## Aufräumen
Alarm, Filter und Topic löschen. Der Trail kostet weiter.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Metric Filter](../cloudwatch/metric-filter-aus-logs.md) · [AWS: Alarme für CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)
