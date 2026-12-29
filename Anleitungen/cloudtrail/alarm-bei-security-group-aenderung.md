[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm, wenn jemand eine Security Group ändert

**Dienst:** CloudTrail, CloudWatch, SNS · **Stichwörter:** security group, AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress, ModifySecurityGroupRules, CreateSecurityGroup, metric filter, alarm, port geöffnet

## Ziel
Eine Security Group ist die Firewall einer Instanz. Ändert sie jemand, kommt eine Mail.

## Voraussetzungen
Der Trail (Aufzeichnung) schreibt in die Log Group `cloudtrail-logs`: [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md).

## Schritte in der Konsole
1. CloudWatch → **Log groups** → `cloudtrail-logs` → **Actions** → **Create metric filter**.
2. **Filter pattern** (eine Zeile):
   ```text
   { ($.eventName = AuthorizeSecurityGroupIngress) || ($.eventName = AuthorizeSecurityGroupEgress) || ($.eventName = RevokeSecurityGroupIngress) || ($.eventName = RevokeSecurityGroupEgress) || ($.eventName = ModifySecurityGroupRules) || ($.eventName = CreateSecurityGroup) || ($.eventName = DeleteSecurityGroup) }
   ```
3. **Next**. **Filter name** `sg-aenderung`, **Metric namespace** `Sicherheit`, **Metric name** `SgAenderung`, **Metric value** `1`.
4. **Next** → **Create metric filter**.
5. Reiter **Metric filters** → Filter ankreuzen → **Create alarm**.
6. **Statistic** `Sum`, **Period** `5 minutes`, **Greater/Equal** `1`.
7. **Additional configuration** → **Treat missing data as good** → **Next**.
8. **In alarm** → **Create new topic** `sicherheit-alarm`, deine Mail eintragen → **Create topic** → **Next**.
9. **Alarm name** `sg-aenderung` → **Next** → **Create alarm**.
10. Link in der Bestätigungsmail anklicken.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Aktionen im Muster |
|---|---|
| Nur geöffnete Ports | `AuthorizeSecurityGroupIngress` |
| Route geändert | `CreateRoute`, `ReplaceRoute`, `DeleteRoute` |
| Bucket Policy geändert | `PutBucketPolicy`, `DeleteBucketPolicy` |
| In der Mail muss stehen, wer es war | [EventBridge](event-an-eventbridge-weiterleiten.md) |

## Prüfen
EC2 → **Security Groups** → eine Testgruppe anlegen und löschen. Nach etwa 10 Minuten kommt eine Mail.

## Typische Fehler
- Nach 2 Minuten noch nichts → normal, CloudTrail braucht etwa 5 Minuten.
- Keine Mail → Abo nicht bestätigt.
- Muster abgelehnt → Klammern und `||` prüfen.

## Aufräumen
Alarm, Filter und Topic löschen. Der Trail kostet weiter.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Alarm mit SNS](../cloudwatch/alarm-mit-sns.md) · [AWS: Alarme für CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)
