[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudTrail einfach erklärt

## Ziel
CloudTrail ist die Überwachungskamera im Konto. Es zeichnet auf, wer wann was gemacht hat.

## Wörter
| Wort | Heisst |
|---|---|
| Event | eine Aktion, z. B. «Instanz gelöscht» |
| Event History | die letzten 90 Tage, immer an |
| Trail | speichert dauerhaft in einen S3-Bucket |
| Management Event | etwas anlegen, ändern oder löschen |
| Data Event | Zugriff auf Daten, kostet extra |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Wer hat das gelöscht? | [Nachsehen, wer was gemacht hat (Event History)](nachsehen-wer-was-gemacht-hat-event-history.md) |
| Länger als 90 Tage aufbewahren | [Aufzeichnung für alle Regionen (Trail)](aufzeichnung-fuer-alle-regionen-trail.md) |
| Vorhandenen Bucket benutzen | [Vorhandenen Bucket für die Aufzeichnung nehmen](vorhandenen-bucket-fuer-die-aufzeichnung-nehmen.md) |
| Wer hat die Datei gelesen? | [Wer hat welche Datei gelesen? (S3 Data Events)](wer-hat-welche-datei-gelesen-s3-data-events.md) |
| Wer ruft die Funktion auf? | [Wer hat Funktion oder Tabelle benutzt? (Data Events)](wer-hat-funktion-oder-tabelle-benutzt-data-events.md) |
| Mail, wenn Root sich anmeldet | [Alarm, wenn sich Root anmeldet](alarm-wenn-sich-root-anmeldet.md) |
| Mail, wenn jemand die Firewall ändert | [Alarm, wenn jemand die Firewall ändert (Security Group)](alarm-wenn-jemand-die-firewall-aendert-security-group.md) |
| Sofort automatisch reagieren | [Sofort reagieren, wenn jemand etwas macht](sofort-reagieren-wenn-jemand-etwas-macht.md) |
| Warum kommt `AccessDenied`? | [Verweigerte Zugriffe finden (AccessDenied)](verweigerte-zugriffe-finden-accessdenied.md) |
| Beweisen, dass Logs echt sind | [Wurden die Aufzeichnungen verändert?](wurden-die-aufzeichnungen-veraendert.md) |
| Eigener Schlüssel | [Aufzeichnungen verschlüsseln (KMS)](aufzeichnungen-verschluesseln-kms.md) |
| Mit SQL suchen | [Aufzeichnungen mit SQL durchsuchen (Athena)](aufzeichnungen-mit-sql-durchsuchen-athena.md) |
| Ungewöhnlich viele Aufrufe | [Ungewöhnliches melden lassen (Insights)](ungewoehnliches-melden-lassen-insights.md) |

## Neue Aufgabe? So gehst du vor
1. Nur einmal nachsehen? Event History genügt.
2. Dauerhaft oder mit Meldung? Zuerst einen Trail anlegen.
3. Geht es um Dateien oder Einträge? Data Events dazu.
4. Meldung gewünscht? Trail an CloudWatch Logs senden, dann Alarm.

## Prüfen
Selbst etwas ändern, einige Minuten warten, in der Event History suchen.

## Typische Fehler
- Nichts gefunden → falsche Region. IAM steht in `us-east-1`.
- Datei-Zugriffe fehlen → Data Events sind aus.

---

**Dienst:** CloudTrail · **Stichwörter:** cloudtrail, einfach erklärt, überblick, audit, protokoll, unbekannte aufgabe
