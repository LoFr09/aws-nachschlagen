[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# CloudTrail einfach erklärt

**Dienst:** CloudTrail · **Stichwörter:** cloudtrail, einfach erklärt, überblick, audit, protokoll, unbekannte aufgabe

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
| Wer hat das gelöscht? | [Event History](event-history-durchsuchen.md) |
| Länger als 90 Tage aufbewahren | [Trail](trail-fuer-alle-regionen.md) |
| Vorhandenen Bucket benutzen | [Bucket Policy](bucket-policy-fuer-trail.md) |
| Wer hat die Datei gelesen? | [Data Events für S3](data-events-fuer-s3.md) |
| Wer ruft die Funktion auf? | [Data Events für Lambda](data-events-fuer-lambda-und-dynamodb.md) |
| Mail, wenn Root sich anmeldet | [Alarm](alarm-bei-root-anmeldung.md) |
| Mail, wenn jemand die Firewall ändert | [Alarm Security Group](alarm-bei-security-group-aenderung.md) |
| Sofort automatisch reagieren | [EventBridge](event-an-eventbridge-weiterleiten.md) |
| Warum kommt `AccessDenied`? | [Abgelehnte Zugriffe](fehlgeschlagene-zugriffe-finden.md) |
| Beweisen, dass Logs echt sind | [Logs prüfen](log-dateien-auf-aenderung-pruefen.md) |
| Eigener Schlüssel | [KMS](log-dateien-verschluesseln-mit-kms.md) |
| Mit SQL suchen | [Athena](logs-mit-athena-abfragen.md) |
| Ungewöhnlich viele Aufrufe | [Insights](insights-einschalten.md) |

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
