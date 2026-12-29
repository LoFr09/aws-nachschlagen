[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Auf eine Bestätigung warten mit Task Token

**Dienst:** Step Functions, SQS · **Stichwörter:** step functions, task token, waitForTaskToken, callback, freigabe, bestätigung, approval, send-task-success, send-task-failure, SendTaskSuccess, States.Timeout, mensch entscheidet

## Ziel
Der Ablauf wartet, bis jemand «ja» oder «nein» sagt. Dazu schickt er ein Token (einmaliger Code) in eine Queue. Kommt das Token zurück, geht es weiter.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `freigabe-queue` → **Create queue**.
2. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
3. Name `freigabe-ablauf`, Typ **Standard** → **Continue**.
4. Auf **Code** wechseln, alles ersetzen, Kontonummer anpassen → **Create** → **Confirm**.
```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "FreigabeHolen",
  "States": {
    "FreigabeHolen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sqs:sendMessage.waitForTaskToken",
      "Arguments": {
        "QueueUrl": "https://sqs.eu-central-1.amazonaws.com/111122223333/freigabe-queue",
        "MessageBody": {
          "bestellung": "{% $states.input.id %}",
          "token": "{% $states.context.Task.Token %}"
        }
      },
      "TimeoutSeconds": 3600,
      "Catch": [
        { "ErrorEquals": ["States.Timeout"], "Next": "ZuSpaet" },
        { "ErrorEquals": ["Abgelehnt"], "Next": "Abgelehnt" }
      ],
      "Next": "Freigegeben"
    },
    "Freigegeben": { "Type": "Succeed" },
    "Abgelehnt": { "Type": "Fail", "Error": "Abgelehnt" },
    "ZuSpaet": { "Type": "Fail", "Error": "ZuSpaet" }
  }
}
```
5. **Start execution** mit `{"id": "A-100"}`. Der Ablauf bleibt auf **Running**.
6. SQS → `freigabe-queue` → **Send and receive messages** → **Poll for messages** → Nachricht öffnen, `token` kopieren.
7. Freigeben hat keinen Knopf in der Konsole. Öffne CloudShell (Befehlszeile oben in der Konsole) und setze dein Token ein:
```bash
aws stepfunctions send-task-success --task-token 'DEIN_TOKEN' --task-output '{"freigabe": "ja"}'
```
Ablehnen:
```bash
aws stepfunctions send-task-failure --task-token 'DEIN_TOKEN' --error Abgelehnt --cause 'Zu teuer'
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Wartet höchstens 1 Tag | `"TimeoutSeconds": 86400` |
| Lambda gibt frei | ihre Rolle braucht die Policy unten |

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["states:SendTaskSuccess", "states:SendTaskFailure"],
      "Resource": "*"
    }
  ]
}
```

## Prüfen
Nach der Freigabe zeigt die Ausführung **Succeeded**, nach dem Ablehnen **Failed**.

## Typische Fehler
- Wartet nicht → `.waitForTaskToken` fehlt bei `Resource`.
- `TaskTimedOut` → Zeit abgelaufen oder Token schon benutzt. Neu starten.
- `InvalidOutput` → nach `--task-output` muss gültiges JSON stehen.
- Express → kann nicht auf ein Token warten.

## Aufräumen
State Machine, Rolle und Queue löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [AWS: Task Token](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html#connect-wait-token)
