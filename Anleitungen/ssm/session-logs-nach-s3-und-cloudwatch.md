[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Session-Manager-Sitzungen aufzeichnen (S3 und CloudWatch Logs)

**Dienst:** SSM Session Manager, S3, CloudWatch Logs · **Stichwörter:** session logging, sitzung protokollieren, SSM-SessionManagerRunShell, preferences, audit, s3 logging, cloudwatch logging, wer hat was getippt

## Ziel
Alles, was jemand im Session Manager tippt, wird aufgezeichnet.

## Voraussetzungen
Es klappt schon eine Sitzung im [Session Manager](session-manager-statt-ssh.md). Tunnel (Port Forwarding) und SSH werden **nicht** aufgezeichnet.

## Schritte in der Konsole
1. S3 → Bucket `firma-session-logs-111122223333` anlegen, privat.
2. CloudWatch → Log Group `/firma/ssm-sessions` anlegen, Retention (Aufbewahrung) 30 Tage.
3. IAM → **Roles** → Rolle der **Instanz** → **Add permissions** → **Create inline policy** → **JSON** → unten einfügen → **Next** → Name `session-logs` → **Create policy**.
4. Systems Manager → **Session Manager** → **Preferences** → **Edit**. Alte Werte notieren.
5. **CloudWatch logging** → **Enable** → **Upload session logs**.
6. **Allow only encrypted CloudWatch log groups** ausschalten, dann die Log Group wählen.
7. **S3 logging** → **Enable** → Bucket wählen, **S3 key prefix** `sessions` → **Save**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream", "logs:PutLogEvents",
        "logs:DescribeLogGroups", "logs:DescribeLogStreams",
        "s3:GetEncryptionConfiguration"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::firma-session-logs-111122223333/sessions/*"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur S3 | Schritte 2, 5, 6 weglassen |
| nur wer und wann | [Event History](../cloudtrail/event-history-durchsuchen.md), `StartSession` |

## Prüfen
**Neue** Sitzung öffnen, `whoami` tippen, `exit`. Danach liegt eine Datei im Bucket, die Log Group zeigt den Text.

## Typische Fehler
- Sitzung startet nicht mehr → Schritt 6, die Log Group ist nicht mit KMS verschlüsselt.
- Keine Logs → Rechte gehören an die Rolle der Instanz, nicht an den Benutzer.
- Private Instanz → Endpoints `logs` und `s3` oder NAT Gateway fehlen.

## Aufräumen
Alte Werte unter **Preferences** zurückstellen. Dann Policy, Log Group und Bucket löschen.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: Logs nach S3](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging-s3.html) · [nach CloudWatch](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging-cloudwatch-logs.html)
