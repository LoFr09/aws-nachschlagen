[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Regel schreibt Events in CloudWatch Logs

**Dienst:** EventBridge, CloudWatch Logs · **Stichwörter:** eventbridge, cloudwatch logs, log group, events mitschreiben, debug, put-resource-policy, resource policy, /aws/events, ec2 state change, events ansehen

## Ziel
Alle Events von EC2 landen in einem Log. So siehst du, wie ein Event genau aussieht, und kannst danach dein Muster schreiben.

## Schritte in der Konsole
1. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
2. Name `ec2-in-logs`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, einfügen → **Next**.
   ```json
   { "source": ["aws.ec2"] }
   ```
4. **AWS service** → **CloudWatch log group**, Name `/aws/events/ec2` → **Next** bis **Create rule**.

Die Konsole legt Log Group (Ordner für Logs) und Rechte an.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ECS statt EC2 | `aws.ecs` |
| S3 | `aws.s3`, dazu am Bucket [EventBridge einschalten](s3-events-ueber-eventbridge.md) |
| Eigenes Programm | eigene Source, z. B. `firma.webshop`, und der richtige Bus |
| Logs nur 7 Tage behalten | CloudWatch → Log Group → **Actions** → **Edit retention setting(s)** |

## Prüfen
1. Eine Testinstanz starten oder stoppen.
2. CloudWatch → **Log groups** → `/aws/events/ec2` → neuster Log Stream: Dort steht `EC2 Instance State-change Notification`.

## Typische Fehler
- Log bleibt leer → Name beginnt nicht mit `/aws/events/`, oder das Recht fehlt. Ziel in der Regel neu auswählen.
- Eigene Rolle gesetzt, trotzdem leer → Rollen zählen bei diesem Ziel nicht. Es braucht die Resource Policy, und die setzt die Konsole.
- `LimitExceededException` → höchstens zehn solche Policys pro Region. Eine bestehende erweitern.

## Aufräumen
Regel löschen, dann Log Group. Logs kosten nach Menge.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Regel löst nicht aus](fehlersuche-regel-loest-nicht-aus.md) · [AWS: Rechte](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-use-resource-based.html) · [AWS: EC2-Events](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-instance-state-changes.html)
