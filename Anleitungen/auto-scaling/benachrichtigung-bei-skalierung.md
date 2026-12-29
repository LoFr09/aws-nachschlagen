[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Mail, wenn die Auto Scaling Group Instanzen startet oder beendet

**Dienst:** EC2 Auto Scaling · **Stichwörter:** benachrichtigung, notification, sns, mail, EC2_INSTANCE_LAUNCH, EC2_INSTANCE_TERMINATE, EC2_INSTANCE_LAUNCH_ERROR, activity notifications, put-notification-configuration

## Ziel
Du bekommst eine Mail, wenn die Gruppe einen Server (Instanz) startet, beendet oder nicht starten kann.

## Voraussetzungen
[Auto Scaling Group `web-asg`](asg-mit-launch-template-hinter-alb.md) (Server-Gruppe).

## Schritte in der Konsole
1. SNS (Nachrichtendienst) → **Topics** → **Create topic** → **Standard**, Name `asg-meldungen` → **Create topic**.
2. **Create subscription** → Protocol **Email**, Endpoint = deine Adresse → **Create subscription**.
3. In der Mail auf **Confirm subscription** klicken.
4. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Activity**.
5. **Activity notifications** → **Create notification**.
6. **SNS Topic** `asg-meldungen`, alle vier **Event types** → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur bei Fehlern | bei Schritt 6 nur die zwei Fehler-Typen |
| mehrere Empfänger | Schritte 2 und 3 pro Adresse |
| gut lesbarer Text | [EventBridge](../eventbridge/input-transformer-lesbare-nachricht.md) statt Schritte 4 bis 6 |
| Mail bei viel CPU | [CloudWatch-Alarm](../cloudwatch/alarm-mit-sns.md) |

## Prüfen
1. Tab **Details** → **Group details** → **Edit** → Desired um 1 erhöhen → **Update**.
2. Nach einigen Minuten kommt eine Mail mit `EC2_INSTANCE_LAUNCH`.

## Typische Fehler
- Keine Mail → Bestätigung aus Schritt 3 fehlt, oder die Mail liegt im Spam.
- Keine Mail bei verschlüsseltem Topic → Die Key Policy (Rechte am Schlüssel) muss `AWSServiceRoleForAutoScaling` die Aktionen `kms:GenerateDataKey*` und `kms:Decrypt` erlauben.

## Aufräumen
Desired zurückstellen (der zusätzliche Server kostet). Dann Notification und Topic löschen.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Meldungen von Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-sns-notifications.html)
