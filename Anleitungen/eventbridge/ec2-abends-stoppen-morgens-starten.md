[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# EC2 abends stoppen und morgens starten, ohne Lambda

**Dienst:** EventBridge Scheduler, EC2 · **Stichwörter:** eventbridge scheduler, ec2 stoppen, ec2 starten, stopinstances, startinstances, kosten sparen, feierabend, cron, universal target, aws-sdk:ec2:stopInstances, automatisch ausschalten

## Ziel
Eine Instanz (virtueller Server) stoppt Montag bis Freitag um 19:00 und startet um 07:00. Das spart Kosten.

## Voraussetzungen
Eine EC2-Instanz mit EBS-Volume. Auch gestoppt kosten Volume und Elastic IP weiter.

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **Custom trust policy**, einfügen → **Next** → **Next**. Name `ec2-zeitplan-rolle` → **Create role**.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "scheduler.amazonaws.com" },
         "Action": "sts:AssumeRole"
       }
     ]
   }
   ```
2. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON**. Einfügen, Konto und Instanz-ID anpassen, speichern.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["ec2:StopInstances", "ec2:StartInstances"],
         "Resource": "arn:aws:ec2:eu-central-1:111122223333:instance/i-0123456789abcdef0"
       }
     ]
   }
   ```
3. EventBridge → **Scheduler** → **Schedules** → **Create schedule**, Name `ec2-stoppen`.
4. **Recurring schedule** → **Cron-based schedule**: `0 19 ? * MON-FRI *`, Zeitzone `Europe/Zurich`, **Flexible time window** auf **Off** → **Next**.
5. **All APIs** → **Amazon EC2** → **StopInstances**, Input `{"InstanceIds": ["i-0123456789abcdef0"]}` → **Next**.
6. **Use existing role** → `ec2-zeitplan-rolle` → **Next** → **Create schedule**.
7. Schritte 3 bis 6 wiederholen: `ec2-starten`, `0 7 ? * MON-FRI *`, **StartInstances**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Jeden Tag | `0 19 * * ? *` |
| Mehrere Instanzen | IDs mit Komma im Input und in der Policy |

## Prüfen
Zeit kurz auf in 2 Minuten stellen. Die Instanz zeigt **Stopped**. Zeit zurückstellen.

## Typische Fehler
- Nichts passiert → Instanz-ID in der Policy falsch.
- Startet und stoppt gleich → Volume mit eigenem KMS-Key. Rolle braucht `kms:CreateGrant`.
- Neue öffentliche IP → [Elastic IP](../ec2/elastic-ip-zuweisen.md) zuweisen.

## Aufräumen
Beide Zeitpläne, dann die Rolle löschen.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Starten und stoppen nach Tag](../../Policy/ec2/ec2-start-stop-nach-tag.md) · [AWS: Universal Targets](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-targets-universal.html)
