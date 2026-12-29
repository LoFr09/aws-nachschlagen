[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auf einen API-Aufruf sofort reagieren (EventBridge)

**Dienst:** CloudTrail, EventBridge, SNS · **Stichwörter:** AWS API Call via CloudTrail, event pattern, eventbridge regel, detail-type, eventName, sns, input transformer, security group, FailedInvocations

## Ziel
EventBridge reagiert sofort auf eine Aktion im Konto. Öffnet jemand einen Port in einer Security Group (Firewall), kommt eine Mail mit Name und Aktion.

## Voraussetzungen
Ein [Trail](trail-fuer-alle-regionen.md) (dauerhafte Aufzeichnung) läuft. Sonst kommt nichts an.

## Schritte in der Konsole
1. [SNS-Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md) `api-meldungen` anlegen, Link in der Mail anklicken.
2. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
3. Name `sg-regel-geoeffnet`, **Rule with an event pattern** → **Next**.
4. **Custom pattern (JSON editor)** → einfügen → **Next**:
   ```json
   {
     "source": ["aws.ec2"],
     "detail-type": ["AWS API Call via CloudTrail"],
     "detail": {
       "eventSource": ["ec2.amazonaws.com"],
       "eventName": ["AuthorizeSecurityGroupIngress", "ModifySecurityGroupRules"]
     }
   }
   ```
5. **AWS service** → **SNS topic** → `api-meldungen`. **Execution role:** **Create a new role for this specific resource**.
6. **Additional settings** → **Configure input transformer** (macht die Mail lesbar):
   ```text
   Input path:
   {"wer":"$.detail.userIdentity.arn","was":"$.detail.eventName"}
   Template:
   "<was> durch <wer>"
   ```
7. **Next** → **Next** → **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Bucket gelöscht | `aws.s3`, `s3.amazonaws.com`, `DeleteBucket` |
| Neuer Benutzer | `aws.iam`, `iam.amazonaws.com`, `CreateUser`, Regel in `us-east-1` |
| Automatisch reparieren | Ziel **Lambda function** statt SNS |

## Prüfen
Testgruppe anlegen, Port 443 öffnen, Gruppe löschen. Eine Mail mit `AuthorizeSecurityGroupIngress` kommt.

## Typische Fehler
- Keine Mail → Abo nicht bestätigt.
- Regel löst nie aus → kein Trail oder falsche Region.
- Lesende Aufrufe (`Describe…`, `List…`) fehlen → normal, das geht nicht in der Konsole.

## Aufräumen
Regel, dann Topic und Rolle löschen.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Regel löst nicht aus](../eventbridge/fehlersuche-regel-loest-nicht-aus.md) · [AWS: CloudTrail-Events](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-service-event-cloudtrail.html)
