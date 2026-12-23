[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Ablauf eines Zertifikats mit CloudWatch überwachen

**Dienst:** ACM, CloudWatch, SNS · **Stichwörter:** acm, ablauf, expiry, DaysToExpiry, AWS/CertificateManager, alarm, sns, mail, zertifikat läuft ab, put-metric-alarm, INSUFFICIENT_DATA

## Ziel
Mail, sobald ein Zertifikat weniger als 30 Tage gültig ist. Ein Alarm gilt für **ein** Zertifikat. Für alle zusammen: [EventBridge](ablauf-event-mit-eventbridge-melden.md).

## Voraussetzungen
- Zertifikat mit Status Issued.
- Alarm, SNS-Topic und Zertifikat in derselben Region. Bei CloudFront ist das `us-east-1`.

## Schritte in der Konsole
1. SNS → **Topics** → **Create topic** → **Standard**, Name `zertifikat-ablauf` → **Create topic**.
2. **Create subscription** → Protocol **Email**, deine Adresse → **Create subscription**.
3. Mail öffnen → **Confirm subscription**.
4. CloudWatch → **Alarms** → **Create alarm** → **Select metric** → **CertificateManager** → **DaysToExpiry** deines Zertifikats.
5. Statistic **Minimum**, Period **1 day**.
6. Bedingung **Lower** than `30` → **Next**.
7. Topic `zertifikat-ablauf` wählen → **Next** → Name `zertifikat-laeuft-ab` → **Create alarm**.

## Schritte mit der CLI
```bash
REGION=eu-central-1
CERT_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555
MAIL=admin@example.com

# 1. Topic und Mail-Abo
TOPIC_ARN=$(aws sns create-topic --region $REGION --name zertifikat-ablauf \
  --query TopicArn --output text)
aws sns subscribe --region $REGION --topic-arn $TOPIC_ARN \
  --protocol email --notification-endpoint $MAIL
# Jetzt den Link in der Mail anklicken

# 2. Alarm. ignore: Alarm bleibt stehen, wenn das Zertifikat abgelaufen ist
aws cloudwatch put-metric-alarm --region $REGION \
  --alarm-name zertifikat-laeuft-ab \
  --namespace AWS/CertificateManager --metric-name DaysToExpiry \
  --dimensions Name=CertificateArn,Value=$CERT_ARN \
  --statistic Minimum --period 86400 --evaluation-periods 1 \
  --threshold 30 --comparison-operator LessThanThreshold \
  --treat-missing-data ignore \
  --alarm-actions $TOPIC_ARN
```

## Prüfen, ob es geht
```bash
# Alarm von Hand auslösen, prüft den Weg bis zur Mail
aws cloudwatch set-alarm-state --region $REGION --alarm-name zertifikat-laeuft-ab \
  --state-value ALARM --state-reason "Test"

# Echter Wert
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query Certificate.NotAfter --output text
aws cloudwatch describe-alarms --region $REGION --alarm-names zertifikat-laeuft-ab \
  --query 'MetricAlarms[0].[StateValue,StateReason]' --output text
```
Erwartet: Mail mit `ALARM`. Beim nächsten Messwert geht der Alarm auf `OK`, wenn das Zertifikat noch länger als 30 Tage gilt.

## Typische Fehler
- `INSUFFICIENT_DATA` → ACM schickt die Metrik nur zweimal pro Tag → warten.
- Metrik fehlt in der Auswahl → falsche Region oder Zertifikat ganz neu.
- Keine Mail → Abo nicht bestätigt → in SNS muss **Confirmed** stehen.
- Alarm bei Amazon-Zertifikat → sollte 45 Tage vor Ablauf automatisch erneuert sein → CNAME und Verwendung prüfen.

## Aufräumen
```bash
aws cloudwatch delete-alarms --region $REGION --alarm-names zertifikat-laeuft-ab
aws sns delete-topic --region $REGION --topic-arn $TOPIC_ARN
```

## Mehr dazu
- [AWS: CloudWatch-Metriken von ACM](https://docs.aws.amazon.com/acm/latest/userguide/cloudwatch-metrics.html)
- [AWS: Erneuerung bei DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-renewal-validation.html)
- [Alarm mit SNS](../cloudwatch/alarm-mit-sns.md)
