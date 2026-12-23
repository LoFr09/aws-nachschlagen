[Startseite](../../../README.md) · [CloudTrail](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Fehler](#wenn-es-nicht-geht)

# Herausfinden, wer etwas geändert oder gelöscht hat

**Dienst:** CloudTrail · **Stichwörter:** event history, ereignisverlauf, wer hat gelöscht, lookup-events, terminateinstances, deletebucket, username, source ip, 90 tage, untersuchung

## Aufgabe

Eine Instanz ist verschwunden. Finde heraus, wer sie wann und von welcher IP aus beendet hat.

## Lösung

Der **Ereignisverlauf** ist immer an. Du brauchst dafür keinen Trail. Er zeigt die Verwaltungsereignisse der letzten **90 Tage**, pro Region.

1. **Region** oben rechts richtig einstellen.
2. **CloudTrail > Ereignisverlauf**.
3. Filter **Ereignisname** = `TerminateInstances`. Oder **Ressourcenname** = die Instance-ID.
4. Ereignis öffnen: Benutzer, Zeit, Quell-IP. Im JSON steht alles.

| Was ist passiert? | Ereignisname |
|---|---|
| Instanz beendet, gestoppt, gestartet | `TerminateInstances`, `StopInstances`, `RunInstances` |
| Port geöffnet | `AuthorizeSecurityGroupIngress` |
| Bucket gelöscht | `DeleteBucket` |
| Bucket Policy geändert | `PutBucketPolicy` |
| Rolle oder Rechte geändert | `AttachRolePolicy`, `PutRolePolicy` |
| Anmeldung an der Konsole | `ConsoleLogin` |

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances \
  --max-items 5 --query 'Events[].[EventTime,Username,EventName,Resources[0].ResourceName]' --output table

# Quell-IP steht im JSON des Ereignisses
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances \
  --max-items 1 --query 'Events[0].CloudTrailEvent' --output text | python3 -m json.tool | grep -E 'sourceIPAddress|userName|errorCode'
```

## Wenn es nicht geht

- Nichts gefunden → falsche Region. IAM und andere globale Dienste stehen in `us-east-1`.
- Ganz frische Aktion fehlt → einige Minuten warten.
- Herunterladen von S3-Objekten fehlt → das sind Datenereignisse. Die gibt es nur mit einem Trail, der sie aufzeichnet.
- Benutzer ist eine Rolle → unter `userIdentity` nachsehen, wer sie benutzt hat.

Quelle: <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html>
