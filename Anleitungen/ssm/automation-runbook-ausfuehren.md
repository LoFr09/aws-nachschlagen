[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Automation Runbook ausführen

**Dienst:** SSM Automation, EC2 · **Stichwörter:** runbook, automation, AWS-RestartEC2Instance, start-automation-execution, AutomationAssumeRole, instanz neu starten, abläufe automatisieren

## Ziel
Das fertige Runbook `AWS-RestartEC2Instance` stoppt eine Instanz und startet sie wieder.

## Voraussetzungen
- EC2-Instanz.
- Eigene Rechte: `ssm:StartAutomationExecution`, `ssm:GetAutomationExecution` sowie `ec2:StopInstances`, `ec2:StartInstances`, `ec2:DescribeInstances`, `ec2:DescribeInstanceStatus`.

Achtung: Beim Stoppen ändert sich die öffentliche IP, wenn keine Elastic IP da ist.

## Schritte in der Konsole
1. Systems Manager → **Automation** → **Execute automation**.
2. `AWS-RestartEC2Instance` suchen und wählen → **Next**.
3. **Simple execution**.
4. **InstanceId:** Instanz wählen.
5. **AutomationAssumeRole** leer lassen. Dann gelten deine eigenen Rechte.
6. **Execute**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID

LAUF=$(aws ssm start-automation-execution \
  --document-name AWS-RestartEC2Instance \
  --parameters InstanceId=$INSTANZ \
  --query AutomationExecutionId --output text)
```

Nur wenn das Runbook eine eigene Rolle braucht, z. B. beim Start durch EventBridge:
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
cat > trust-ssm.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "ssm.amazonaws.com" }, "Action": "sts:AssumeRole" }]
}
EOF
cat > neustart-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:StopInstances", "ec2:StartInstances"],
      "Resource": "arn:aws:ec2:${AWS_REGION}:${KONTO}:instance/*"
    },
    {
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances", "ec2:DescribeInstanceStatus"],
      "Resource": "*"
    }
  ]
}
EOF
aws iam create-role --role-name automation-neustart \
  --assume-role-policy-document file://trust-ssm.json
aws iam put-role-policy --role-name automation-neustart \
  --policy-name neustart --policy-document file://neustart-policy.json
sleep 10
LAUF=$(aws ssm start-automation-execution \
  --document-name AWS-RestartEC2Instance \
  --parameters InstanceId=$INSTANZ,AutomationAssumeRole=arn:aws:iam::$KONTO:role/automation-neustart \
  --query AutomationExecutionId --output text)
```
Wer das startet, braucht zusätzlich `iam:PassRole` auf diese Rolle.

## Prüfen, ob es geht
```bash
aws ssm get-automation-execution --automation-execution-id $LAUF \
  --query 'AutomationExecution.[AutomationExecutionStatus,StepExecutions[].[StepName,StepStatus]]'
```
Erwartet: zuerst `InProgress`, nach einigen Minuten `Success`, ebenso bei jedem Schritt.

## Typische Fehler
- `Failed` beim Stoppen → `ec2:StopInstances` fehlt. Grund steht im Feld `FailureMessage`.
- Rolle kann nicht übernommen werden → Trust Policy muss `ssm.amazonaws.com` nennen.
- Parameter abgelehnt → Gross- und Kleinschreibung prüfen: `InstanceId`, `AutomationAssumeRole`.
- Befehl **auf** der Instanz ausführen → dafür [Run Command](run-command-ausfuehren.md) nehmen.

## Aufräumen
Nur wenn die Rolle angelegt wurde:
```bash
aws iam delete-role-policy --role-name automation-neustart --policy-name neustart
aws iam delete-role --role-name automation-neustart
```

## Mehr dazu
- AWS: [Automation ausführen](https://docs.aws.amazon.com/systems-manager/latest/userguide/running-simple-automations.html), [AWS-RestartEC2Instance](https://docs.aws.amazon.com/systems-manager-automation-runbooks/latest/userguide/automation-aws-restartec2instance.html)
- [Policy: iam:PassRole](../../Policy/iam/iam-passrole.md)
