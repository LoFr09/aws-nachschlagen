[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Events in ein anderes Konto oder eine andere Region schicken

**Dienst:** EventBridge · **Stichwörter:** eventbridge, cross account, cross region, anderes konto, andere region, event bus policy, put-permission, events:PutEvents, zentraler bus, AccessDeniedException

## Ziel
Konto A (`111122223333`) schickt seine Bestell-Events an den Bus (Kanal) `zentral-bus` in Konto B (`444455556666`).

**Merke:** B muss den Empfang erlauben, A muss senden dürfen.

## Schritte in der Konsole
**Konto B, Empfänger:**
1. EventBridge → **Event buses** → **Create event bus**, Typ **Custom Event Bus - Classic**, Name `zentral-bus`.
2. Bei der Resource-based policy einfügen → **Create**.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AbsenderDarfSenden",
         "Effect": "Allow",
         "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
         "Action": "events:PutEvents",
         "Resource": "arn:aws:events:eu-central-1:444455556666:event-bus/zentral-bus"
       }
     ]
   }
   ```
3. Auf `zentral-bus` eine Regel anlegen, die [in CloudWatch Logs schreibt](regel-schreibt-in-cloudwatch-logs.md), Muster `{"account": ["111122223333"]}`.

**Konto A, Absender:**
1. **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
2. Name `bestellung-weiterleiten`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, einfügen → **Next**.
   ```json
   { "source": ["firma.webshop"], "detail-type": ["Bestellung erstellt"] }
   ```
4. **EventBridge event bus** → **Event bus in a different account or Region** → ARN `arn:aws:events:eu-central-1:444455556666:event-bus/zentral-bus`.
5. **Create a new role for this specific resource** → **Next** bis **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Andere Region, gleiches Konto | eigene Kontonummer und Zielregion in der ARN, Policy aus Schritt 2 weglassen |

## Prüfen
Konto A: **Send events** mit Source `firma.webshop` und Detail type `Bestellung erstellt`. Konto B: Das Event steht im Log.

## Typische Fehler
- Kommt nicht an → Policy in B nennt falsches Konto oder falschen Bus.
- `FailedInvocations` in A → Rolle fehlt oder ARN ist falsch.
- Andere Region abgelehnt → Zielbus muss **Classic** sein.

## Aufräumen
A: Regel und Rolle. B: Regel, Bus, Log Group.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [AWS: Zwischen Konten](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-account.html) · [AWS: Zwischen Regionen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-region.html)
