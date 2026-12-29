[Startseite](../../../README.md) · [CloudTrail](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Herausfinden, wer etwas geändert oder gelöscht hat

**Dienst:** CloudTrail · **Stichwörter:** event history, ereignisverlauf, wer hat gelöscht, lookup-events, terminateinstances, deletebucket, username, source ip, 90 tage, untersuchung

## Aufgabe

Eine Instanz ist verschwunden. Finde heraus, wer sie wann und von welcher IP aus beendet hat.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Der **Ereignisverlauf** ist immer an und zeigt die letzten **90 Tage**.

1. **Region** oben rechts richtig einstellen.
2. **CloudTrail > Ereignisverlauf**.
3. Filter **Ereignisname** = `TerminateInstances`. Oder **Ressourcenname** = die Instance-ID.
4. Ereignis öffnen: Benutzer, Zeit, Quell-IP.

| Was ist passiert? | Ereignisname |
|---|---|
| Instanz beendet, gestoppt | `TerminateInstances`, `StopInstances` |
| Instanz neu erstellt, wieder gestartet | `RunInstances`, `StartInstances` |
| Port geöffnet | `AuthorizeSecurityGroupIngress` |
| Bucket gelöscht | `DeleteBucket` |
| Bucket Policy geändert | `PutBucketPolicy` |
| Rechte einer Rolle geändert | `AttachRolePolicy`, `PutRolePolicy` |
| Anmeldung an der Konsole | `ConsoleLogin` |

</details>

## Prüfen

Du kannst drei Dinge nennen: Benutzer, Zeit und IP. Die Instance-ID im Ereignis ist die aus der Aufgabe.

## Wenn es nicht geht

- Nichts gefunden → falsche Region. IAM steht in `us-east-1`.
- Ganz frische Aktion fehlt → einige Minuten warten.
- Herunterladen aus S3 fehlt → dafür braucht es [Datenereignisse](../data-events-fuer-s3.md).
- Benutzer ist eine Rolle → unter `userIdentity` nachsehen, wer sie benutzt hat.

## Aufräumen

Nichts, es wurde nur gelesen.

Quelle: <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html>
