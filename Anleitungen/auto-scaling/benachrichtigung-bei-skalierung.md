[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Mail, wenn die Auto Scaling Group Instanzen startet oder beendet

**Dienst:** EC2 Auto Scaling · **Stichwörter:** benachrichtigung, notification, sns, mail, EC2_INSTANCE_LAUNCH, EC2_INSTANCE_TERMINATE, EC2_INSTANCE_LAUNCH_ERROR, activity notifications, put-notification-configuration

## Ziel
Jeder Start, jedes Beenden und jeder Fehlstart in `web-asg` schickt eine Mail.

## Voraussetzungen
- Auto Scaling Group `web-asg`: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)

## Schritte in der Konsole
1. SNS → **Topics** → **Create topic** → **Standard**, Name `asg-meldungen` → **Create topic**.
2. **Create subscription** → Protocol **Email**, Endpoint = deine Adresse → **Create subscription**.
3. In der Mail auf **Confirm subscription** klicken.
4. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Activity**.
5. **Activity notifications** → **Create notification**.
6. **SNS Topic** `asg-meldungen`, alle vier **Event types** → **Create**.

## Schritte mit der CLI
```bash
TOPIC_ARN=$(aws sns create-topic --name asg-meldungen --query TopicArn --output text)
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email \
  --notification-endpoint ops@example.com
# Jetzt den Link in der Mail anklicken

aws autoscaling put-notification-configuration --auto-scaling-group-name web-asg \
  --topic-arn "$TOPIC_ARN" --notification-types \
    autoscaling:EC2_INSTANCE_LAUNCH \
    autoscaling:EC2_INSTANCE_LAUNCH_ERROR \
    autoscaling:EC2_INSTANCE_TERMINATE \
    autoscaling:EC2_INSTANCE_TERMINATE_ERROR
```

## Prüfen, ob es geht
```bash
aws autoscaling describe-notification-configurations --auto-scaling-group-names web-asg \
  --query 'NotificationConfigurations[].[NotificationType,TopicARN]' --output text

# Eine Instanz mehr starten (Desired muss kleiner als Max sein)
JETZT=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].DesiredCapacity' --output text)
aws autoscaling set-desired-capacity --auto-scaling-group-name web-asg \
  --desired-capacity $((JETZT + 1))
```
Erwartet: vier Zeilen, danach innert Minuten eine Mail mit `Event: autoscaling:EC2_INSTANCE_LAUNCH` und der Instance-ID.

## Typische Fehler
- Keine Mail → Link in der Bestätigungsmail anklicken, Spam-Ordner prüfen.
- Keine Mail bei verschlüsseltem Topic → Key Policy muss der Rolle `AWSServiceRoleForAutoScaling` `kms:GenerateDataKey*` und `kms:Decrypt` erlauben.
- Lesbarer Text oder Filter verlangt → geht hier nicht, EventBridge nehmen: [lesbare Nachricht](../eventbridge/input-transformer-lesbare-nachricht.md).
- `set-desired-capacity` scheitert → Max ist erreicht, Max erhöhen.

## Aufräumen
```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name web-asg --desired-capacity "$JETZT"
aws autoscaling delete-notification-configuration --auto-scaling-group-name web-asg \
  --topic-arn "$TOPIC_ARN"
aws sns delete-topic --topic-arn "$TOPIC_ARN"
```

## Mehr dazu
- [AWS: SNS-Meldungen von Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-sns-notifications.html)
- [SNS-Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md)
