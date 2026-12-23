[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Event History durchsuchen: wer hat was gemacht?

**Dienst:** CloudTrail · **Stichwörter:** event history, ereignisverlauf, lookup-events, 90 tage, wer hat, username, eventname, resourcename, read only, zeitraum, csv, throttling

## Ziel
Eine Aktion der letzten 90 Tage finden: wer, wann, von welcher IP. Ohne Trail, die Event History ist immer an.

## Voraussetzungen
- Region, in der die Aktion passiert ist. IAM steht in `us-east-1`.
- Nur Management Events. S3-Downloads und Lambda-Aufrufe fehlen hier: [Data Events für S3](data-events-fuer-s3.md).

## Schritte in der Konsole
1. CloudTrail → **Event history**.
2. Filter wählen, z. B. **Event name** = `RunInstances` oder **User name**. Es geht nur ein Filter auf einmal.
3. Zeitraum einstellen.
4. Event-Name anklicken. Unten im **Event record** stehen `userIdentity`, `sourceIPAddress` und `errorCode`.
5. Lesende Aufrufe fehlen? Voreingestellten Filter **Read only** = `false` mit **X** entfernen.
6. Speichern: **Download events** → **Download as CSV** oder **Download as JSON**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Nach Aktion suchen
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances \
  --max-items 10 \
  --query 'Events[].[EventTime,Username,EventName,Resources[0].ResourceName]' --output table

# 2. Nach Benutzer suchen, nur letzte 2 Stunden
BENUTZER=anna
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=$BENUTZER \
  --start-time $(date -u -d '-2 hours' +%Y-%m-%dT%H:%M:%SZ) \
  --query 'Events[].[EventTime,EventName,EventSource]' --output table

# 3. Nach Ressource suchen (Instance ID, Bucket-Name, sg-...)
RESSOURCE=i-0123456789abcdef0
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=$RESSOURCE \
  --query 'Events[].[EventTime,Username,EventName]' --output table

# 4. IP und ganzer Auftrag zu einer Aktion
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances \
  --max-items 5 --output json \
  | jq '.Events[].CloudTrailEvent | fromjson
        | {eventTime, wer: .userIdentity.arn, ip: .sourceIPAddress, errorCode, requestParameters}'
```
Weitere Schlüssel: `EventSource` (z. B. `s3.amazonaws.com`), `ResourceType`, `ReadOnly`, `AccessKeyId`.

## Prüfen, ob es geht
Selbst eine Aktion auslösen (z. B. einen Tag an einer Instanz setzen), einige Minuten warten, dann:
```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateTags \
  --max-items 1 --query 'Events[0].[EventTime,Username]' --output text
```
Erwartet: Zeit und dein Benutzer- oder Sitzungsname.

## Typische Fehler
- Nichts gefunden → falsche Region. Für IAM `--region us-east-1` anhängen.
- Immer noch nichts → Gross-/Kleinschreibung zählt: `RunInstances`, nicht `runinstances`.
- Zwei Filter gehen nicht → nur einer möglich. Den Rest mit `jq` filtern.
- `ThrottlingException` → höchstens 2 Abfragen pro Sekunde und Region.
- Älter als 90 Tage → nur mit Trail: [Trail für alle Regionen](trail-fuer-alle-regionen.md).

## Aufräumen
Nichts, es wurde nur gelesen.

## Mehr dazu
- AWS: [Event history in der Konsole](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-console.html), [mit der CLI](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-cli.html)
- [Aufgabe: Wer hat das gelöscht?](aufgaben/wer-hat-das-geloescht.md)
- [Fehlgeschlagene Zugriffe finden](fehlgeschlagene-zugriffe-finden.md)
