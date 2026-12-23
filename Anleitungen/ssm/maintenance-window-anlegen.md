[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Wartungsfenster anlegen (Maintenance Window)

**Dienst:** SSM Maintenance Windows, IAM · **Stichwörter:** wartungsfenster, maintenance window, zeitplan, patchen nachts, register-task, register-target, cutoff, duration, zeitzone, service role

## Ziel
Jeden Sonntag um 02:00 Schweizer Zeit werden alle Instanzen mit Tag `Umgebung=test` gepatcht.

## Voraussetzungen
- Instanzen in SSM **Online** und mit Tag `Umgebung=test`.
- Wer den Task anlegt, braucht `iam:PassRole` auf die Rolle.

## Schritte in der Konsole
1. Rolle `wartung-rolle` anlegen (CLI Schritt 1).
2. Systems Manager → **Maintenance Windows** → **Create maintenance window**.
3. **Name** `sonntag-patchen`, Schedule als Cron: `cron(0 2 ? * SUN *)`.
4. **Duration** `3` Stunden, **Stop initiating tasks** `1` Stunde vorher, **Schedule timezone** `Europe/Zurich`.
5. **Create maintenance window**.
6. Fenster öffnen → **Actions** → **Register targets** → Tag `Umgebung` = `test` → **Register target**.
7. **Actions** → **Register Run command task**.
8. **Command document** `AWS-RunPatchBaseline`, das Target wählen, **Operation** `Install`.
9. **Rate control:** Concurrency `1`, Error threshold `1`.
10. **IAM service role:** `wartung-rolle` → **Register Run command task**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
ROLLE=wartung-rolle

# 1. Rolle für das Wartungsfenster
cat > trust-ssm.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "ssm.amazonaws.com" }, "Action": "sts:AssumeRole" }]
}
EOF
cat > wartung-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:SendCommand",
        "ssm:CancelCommand",
        "ssm:ListCommands",
        "ssm:ListCommandInvocations",
        "ssm:GetCommandInvocation",
        "ssm:ListTagsForResource",
        "ssm:GetParameters",
        "resource-groups:ListGroups",
        "resource-groups:ListGroupResources",
        "tag:GetResources"
      ],
      "Resource": "*"
    }
  ]
}
EOF
aws iam create-role --role-name $ROLLE --assume-role-policy-document file://trust-ssm.json
aws iam put-role-policy --role-name $ROLLE \
  --policy-name wartung --policy-document file://wartung-policy.json
sleep 10

# 2. Fenster: 3 Stunden, in der letzten Stunde startet nichts Neues
FENSTER=$(aws ssm create-maintenance-window --name sonntag-patchen \
  --schedule "cron(0 2 ? * SUN *)" --schedule-timezone Europe/Zurich \
  --duration 3 --cutoff 1 --no-allow-unassociated-targets \
  --query WindowId --output text)

# 3. Welche Instanzen
ZIEL=$(aws ssm register-target-with-maintenance-window --window-id $FENSTER \
  --resource-type INSTANCE --targets Key=tag:Umgebung,Values=test \
  --query WindowTargetId --output text)

# 4. Was ausgeführt wird
TASK=$(aws ssm register-task-with-maintenance-window --window-id $FENSTER \
  --task-type RUN_COMMAND --task-arn AWS-RunPatchBaseline \
  --targets Key=WindowTargetIds,Values=$ZIEL \
  --service-role-arn arn:aws:iam::$KONTO:role/$ROLLE \
  --max-concurrency 1 --max-errors 1 --priority 1 \
  --task-invocation-parameters '{"RunCommand":{"Parameters":{"Operation":["Install"],"RebootOption":["RebootIfNeeded"]}}}' \
  --query WindowTaskId --output text)
```

## Prüfen, ob es geht
```bash
aws ssm get-maintenance-window --window-id $FENSTER --query '[Enabled,NextExecutionTime]'
```
Erwartet: `true` und nächster Sonntag 02:00.

Sofort testen: einmaligen Start in 10 Minuten setzen.
```bash
aws ssm update-maintenance-window --window-id $FENSTER \
  --schedule "at($(TZ=Europe/Zurich date -d '+10 minutes' +%Y-%m-%dT%H:%M:%S))"
```
Erst **nach dem Lauf** ansehen und den Zeitplan zurückstellen:
```bash
aws ssm describe-maintenance-window-executions --window-id $FENSTER \
  --query 'WindowExecutions[].[StartTime,Status,StatusDetails]' --output table
aws ssm update-maintenance-window --window-id $FENSTER --schedule "cron(0 2 ? * SUN *)"
```
Erwartet: `SUCCESS`.

## Typische Fehler
- Lauf endet sofort ohne Wirkung → kein Target oder kein Task registriert, oder keine Instanz trägt den Tag.
- `cutoff` wird abgelehnt → muss kleiner sein als `duration`.
- Falsche Uhrzeit → ohne `--schedule-timezone` gilt UTC.
- Rolle wird abgelehnt → Trust Policy nennt `ssm.amazonaws.com` nicht, oder dir fehlt `iam:PassRole`.

## Aufräumen
```bash
aws ssm deregister-task-from-maintenance-window --window-id $FENSTER --window-task-id $TASK
aws ssm deregister-target-from-maintenance-window --window-id $FENSTER --window-target-id $ZIEL
aws ssm delete-maintenance-window --window-id $FENSTER
aws iam delete-role-policy --role-name $ROLLE --policy-name wartung
aws iam delete-role --role-name $ROLLE
```

## Mehr dazu
- AWS: [Fenster anlegen](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-maintenance-create-mw.html), [Tasks zuweisen](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-maintenance-assign-tasks.html), [Rolle dafür](https://docs.aws.amazon.com/systems-manager/latest/userguide/configuring-maintenance-window-permissions-cli.html)
- [Patch Manager](patch-manager-scan-und-installation.md)
- [Policy: iam:PassRole](../../Policy/iam/iam-passrole.md)
