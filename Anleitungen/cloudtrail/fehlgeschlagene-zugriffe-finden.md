[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Abgelehnte Zugriffe finden (AccessDenied)

**Dienst:** CloudTrail, CloudWatch Logs · **Stichwörter:** access denied, AccessDenied, UnauthorizedOperation, errorCode, errorMessage, decode-authorization-message, encoded authorization failure message, fehlende berechtigung, failed authentication

## Ziel
Herausfinden, welcher Aufruf abgelehnt wurde, von wem und welches Recht fehlt.

## Schritte in der Konsole
1. Region wählen. Für IAM: `us-east-1`.
2. CloudTrail → **Event history**.
3. Zahnrad → **Select visible columns** → **Error code** einschalten → **Confirm**.
4. Filter **Read only** auf **User name** umstellen, Wert = Benutzer. Bei einer Instanz ist das die Instance ID.
5. Event mit Error code anklicken. `errorMessage` nennt die Aktion, die fehlt.
6. Diese Aktion in der Policy des Benutzers oder der Rolle erlauben.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle abgelehnten Zugriffe als Liste | Abfrage unten |
| Mail bei jedem Fehler | [Metric Filter](../cloudwatch/metric-filter-aus-logs.md) mit `{ $.errorCode = "AccessDenied*" }` |
| Zugriff auf S3-Dateien | [Data Events](data-events-fuer-s3.md) |

CloudWatch → **Logs Insights** → `cloudtrail-logs` ([zuerst einrichten](trail-nach-cloudwatch-logs.md)) → **Run query**:
```text
fields @timestamp, userIdentity.arn, eventName, errorMessage
| filter errorCode like /AccessDenied|UnauthorizedOperation/
| sort @timestamp desc
| limit 50
```

EC2 zeigt manchmal nur einen verschlüsselten Text (`Encoded authorization failure message`). Den liest du nur in der CloudShell:
```bash
aws sts decode-authorization-message --query DecodedMessage --output text \
  --encoded-message "HIER-DEN-TEXT-EINFÜGEN"
```

## Prüfen
Den Aufruf nochmals machen. Jetzt klappt er.

## Typische Fehler
- Nichts gefunden → falsche Region oder einige Minuten warten.
- `explicit deny` im Text → ein `Deny` blockiert. Ein weiteres `Allow` hilft nicht.
- Entschlüsseln abgelehnt → dir fehlt `sts:DecodeAuthorizationMessage`.

## Aufräumen
Nichts, es wurde nur gelesen.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Policy-Simulator](../iam/policy-mit-simulator-pruefen.md) · [AWS: Felder im Event](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
