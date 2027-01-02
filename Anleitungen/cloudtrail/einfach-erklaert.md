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
| Wer hat das gelöscht? | [Event History](event-history.md) |
| Länger als 90 Tage aufbewahren | [Trail erstellen](trail-erstellen.md) |
| Vorhandenen Bucket benutzen | [Eigener Bucket](eigener-bucket.md) |
| Wer hat die Datei gelesen? | [S3 Zugriffe](s3-zugriffe.md) |
| Wer ruft die Funktion auf? | [Lambda & DynamoDB](lambda-dynamodb.md) |
| Mail, wenn Root sich anmeldet | [Root Alarm](root-alarm.md) |
| Mail, wenn jemand die Firewall ändert | [Firewall Alarm](firewall-alarm.md) |
| Sofort automatisch reagieren | [Sofort reagieren](sofort-reagieren.md) |
| Warum kommt `AccessDenied`? | [Verweigerte Zugriffe](verweigerte-zugriffe.md) |
| Beweisen, dass Logs echt sind | [Echtheit prüfen](echtheit-pruefen.md) |
| Eigener Schlüssel | [Logs verschlüsseln](logs-verschluesseln.md) |
| Mit SQL suchen | [SQL Suche](sql-suche.md) |
| Ungewöhnlich viele Aufrufe | [Insights](insights.md) |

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
