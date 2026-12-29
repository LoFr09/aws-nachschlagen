[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Automation Runbook ausführen

**Dienst:** SSM Automation, EC2 · **Stichwörter:** runbook, automation, AWS-RestartEC2Instance, start-automation-execution, AutomationAssumeRole, instanz neu starten, abläufe automatisieren

## Ziel
Ein Runbook ist ein fertiges Rezept von AWS. Dieses hier stoppt eine Instanz und startet sie wieder.

## Schritte in der Konsole
1. Systems Manager → **Automation** → **Execute automation**.
2. `AWS-RestartEC2Instance` suchen und wählen → **Next**.
3. **Simple execution**.
4. **InstanceId**: Instanz wählen.
5. **AutomationAssumeRole** leer lassen. Dann gelten deine eigenen Rechte.
6. **Execute**.

Achtung: Ohne Elastic IP (feste Adresse) ändert sich die öffentliche IP.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur stoppen oder nur starten | `AWS-StopEC2Instance` oder `AWS-StartEC2Instance` |
| Befehl **auf** dem Server | [Run Command](run-command-ausfuehren.md) |
| läuft automatisch, z. B. mit EventBridge | eigene Rolle, siehe unten |

**Eigene Rolle:** IAM → **Roles** → **Create role** → **AWS service** → **Systems Manager** → **Next** → **Next** → Name `automation-neustart`. Danach diese Inline Policy anhängen und die Rolle bei Schritt 5 wählen:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:StopInstances", "ec2:StartInstances"],
      "Resource": "arn:aws:ec2:eu-central-1:111122223333:instance/*"
    },
    {
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances", "ec2:DescribeInstanceStatus"],
      "Resource": "*"
    }
  ]
}
```
Wer startet, braucht zusätzlich [`iam:PassRole`](../../Policy/iam/iam-passrole.md) auf diese Rolle.

## Prüfen
Nach einigen Minuten steht bei jedem Schritt **Success**. Die Instanz läuft wieder.

## Typische Fehler
- **Failed** beim Stoppen → `ec2:StopInstances` fehlt. Der Schritt zeigt den Grund.
- Rolle abgelehnt → sie muss `ssm.amazonaws.com` vertrauen.
- Start verboten → dir fehlt `ssm:StartAutomationExecution`.

## Aufräumen
Nur die Rolle löschen, falls angelegt.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: Automation ausführen](https://docs.aws.amazon.com/systems-manager/latest/userguide/running-simple-automations.html) · [AWS: dieses Runbook](https://docs.aws.amazon.com/systems-manager-automation-runbooks/latest/userguide/automation-aws-restartec2instance.html)
