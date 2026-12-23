[Startseite](../../../README.md) · [EventBridge und Scheduler](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Mail bekommen, wenn eine EC2-Instanz stoppt

**Dienst:** EventBridge · **Stichwörter:** event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung

## Aufgabe

Sobald eine Instanz gestoppt oder beendet wird, bekommt der Betrieb eine Mail.

## Lösung

1. **SNS:** Standard-Thema mit E-Mail-Abo, Mail bestätigen.
2. **EventBridge > Regeln > Regel erstellen:** Event Bus `default`, Regel mit Ereignismuster:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped", "terminated"] }
}
```

3. **Ziel:** SNS-Thema.
4. Das Thema muss EventBridge das Senden erlauben. Vorlage: [Topic Policy für EventBridge](../../../Policy/sqs-sns/sns-topic-policy-eventbridge.md).

*Nur eine Instanz?* Im Muster unter `detail` ergänzen: `"instance-id": ["i-0123456789abcdef0"]`.

## Prüfen

Muster vorab testen, danach eine Testinstanz stoppen:

```bash
aws events test-event-pattern \
  --event-pattern '{"source":["aws.ec2"],"detail":{"state":["stopped"]}}' \
  --event '{"id":"1","source":"aws.ec2","detail-type":"EC2 Instance State-change Notification","account":"111122223333","time":"2027-01-01T00:00:00Z","region":"eu-central-1","resources":[],"detail":{"state":"stopped"}}'
# erwartet: "Result": true
```

## Wenn es nicht geht

- Regel wird ausgelöst, aber keine Mail → Topic Policy fehlt oder Abo nicht bestätigt.
- Regel wird nie ausgelöst → Schreibweise im Muster prüfen, falsche Region oder falscher Event Bus.

## Aufräumen

Ziel entfernen, Regel löschen, SNS-Thema löschen.
