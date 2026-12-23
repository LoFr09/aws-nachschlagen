[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm mit Metric Math (z. B. Fehlerquote in Prozent)

**Dienst:** CloudWatch, Lambda, SNS · **Stichwörter:** metric math, expression, fehlerquote, error rate, prozent, put-metric-alarm, metrics, ReturnData, errors / invocations

## Ziel
Alarm, wenn mehr als **5 % der Aufrufe** der Lambda-Funktion `report-schreiber` fehlschlagen.

## Voraussetzungen
- Lambda-Funktion, die schon aufgerufen wurde.
- SNS-Topic `app-alarm` mit bestätigtem Abo: [Topic mit E-Mail](../sns/topic-mit-email-abo.md).

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm**.
2. **Select metric** → **Lambda** → **By Function Name**.
3. `Errors` und `Invocations` von `report-schreiber` ankreuzen.
4. Reiter **Graphed metrics**. Bei beiden **Statistic** `Sum`, **Period** `5 minutes`.
5. **Id** ändern: `Errors` → `fehler`, `Invocations` → `aufrufe`.
6. **Add math** → **Start with an empty expression**.
7. `100 * fehler / aufrufe` eintragen → **Apply**.
8. Häkchen bei `fehler` und `aufrufe` **entfernen**. Nur die Expression bleibt angehakt.
9. **Select metric**.
10. **Greater** als `5`.
11. **Additional configuration** → **Treat missing data as good** → **Next**.
12. Topic `app-alarm` → **Next** → Name `lambda-fehlerquote` → **Next** → **Create alarm**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
FUNKTION=report-schreiber
TOPIC_ARN=arn:aws:sns:$AWS_REGION:$KONTO:app-alarm

cat > metriken.json <<EOF
[
  {
    "Id": "quote",
    "Expression": "100 * fehler / aufrufe",
    "Label": "Fehlerquote in Prozent",
    "ReturnData": true
  },
  {
    "Id": "fehler",
    "MetricStat": {
      "Metric": {
        "Namespace": "AWS/Lambda",
        "MetricName": "Errors",
        "Dimensions": [{ "Name": "FunctionName", "Value": "${FUNKTION}" }]
      },
      "Period": 300,
      "Stat": "Sum"
    },
    "ReturnData": false
  },
  {
    "Id": "aufrufe",
    "MetricStat": {
      "Metric": {
        "Namespace": "AWS/Lambda",
        "MetricName": "Invocations",
        "Dimensions": [{ "Name": "FunctionName", "Value": "${FUNKTION}" }]
      },
      "Period": 300,
      "Stat": "Sum"
    },
    "ReturnData": false
  }
]
EOF

aws cloudwatch put-metric-alarm --alarm-name lambda-fehlerquote \
  --metrics file://metriken.json \
  --evaluation-periods 1 --threshold 5 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions $TOPIC_ARN
```
Andere Fehlerquote: nur Namespace, Metriken und Dimensions tauschen, z. B. beim ALB `HTTPCode_Target_5XX_Count` und `RequestCount`.

## Prüfen, ob es geht
```bash
# Expression ausrechnen lassen
aws cloudwatch get-metric-data --metric-data-queries file://metriken.json \
  --start-time $(date -u -d '-3 hours' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --query 'MetricDataResults[].[Label,Values]'

# Mail testen
aws cloudwatch set-alarm-state --alarm-name lambda-fehlerquote \
  --state-value ALARM --state-reason Test
```
Erwartet: eine Liste mit Prozentwerten und eine Mail.

## Typische Fehler
- Fehler wegen `ReturnData` → genau ein Eintrag darf `true` haben.
- `Id` wird abgelehnt → muss mit einem Kleinbuchstaben beginnen.
- `SEARCH` wird abgelehnt → im Alarm nicht erlaubt.
- Alarm bleibt `INSUFFICIENT_DATA` → keine Aufrufe. `--treat-missing-data notBreaching` setzen.
- Alarm bei einem einzigen Fehler → nur ein Aufruf ergibt 100 %. Erst ab 20 Aufrufen rechnen: `IF(aufrufe > 20, 100 * fehler / aufrufe, 0)`.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names lambda-fehlerquote
```

## Mehr dazu
- AWS: [Alarm mit Metric Math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create-alarm-on-metric-math-expression.html)
- [Composite Alarm](composite-alarm.md)
- [Alarm mit SNS](alarm-mit-sns.md)
