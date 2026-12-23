[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instanzen patchen: zuerst prüfen, dann installieren

**Dienst:** SSM Patch Manager, EC2 · **Stichwörter:** patch, update, scan, install, AWS-RunPatchBaseline, patch baseline, missing patches, reboot, NoReboot, describe-instance-patch-states, compliance

## Ziel
Fehlende Sicherheits-Updates einer Instanz anzeigen und installieren.

## Voraussetzungen
- Instanz ist in SSM **Online**: [Session Manager statt SSH](session-manager-statt-ssh.md).
- Instanz erreicht die Paketquellen (Internet, NAT Gateway oder bei Amazon Linux S3-Endpoint).

## Schritte in der Konsole
1. Systems Manager → **Patch Manager** → **Patch now**.
2. **Patching operation:** **Scan**. Das installiert nichts.
3. **Instances to patch:** **Patch only the target instances I specify** → Instanz wählen.
4. **Patch now**. Ergebnis ansehen.
5. Nochmals **Patch now**, jetzt mit **Scan and install**.
6. **Reboot option:** **Reboot if needed**.
7. Instanz wählen → **Patch now**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID

# 1. Nur prüfen
SCAN=$(aws ssm send-command --document-name AWS-RunPatchBaseline \
  --targets Key=InstanceIds,Values=$INSTANZ \
  --parameters '{"Operation":["Scan"]}' \
  --query Command.CommandId --output text)
sleep 5
aws ssm wait command-executed --command-id $SCAN --instance-id $INSTANZ

# 2. Was fehlt?
aws ssm describe-instance-patches --instance-id $INSTANZ \
  --filters Key=State,Values=Missing \
  --query 'Patches[].[Title,Severity]' --output table

# 3. Installieren. Startet die Instanz neu, wenn nötig.
aws ssm send-command --document-name AWS-RunPatchBaseline \
  --targets Key=InstanceIds,Values=$INSTANZ \
  --parameters '{"Operation":["Install"],"RebootOption":["RebootIfNeeded"]}'
```
Ohne Neustart: `"RebootOption":["NoReboot"]`.

## Prüfen, ob es geht
Einige Minuten nach der Installation:
```bash
aws ssm describe-instance-patch-states --instance-ids $INSTANZ \
  --query 'InstancePatchStates[0].[Operation,InstalledCount,MissingCount,FailedCount,InstalledPendingRebootCount]'
```
Erwartet: `Install`, `MissingCount` 0 und `FailedCount` 0.

## Typische Fehler
- Status `Failed` → Instanz erreicht die Paketquellen nicht. NAT Gateway oder Endpoint prüfen.
- Neues Update wird nicht als fehlend gezeigt → die Standard-Baseline von Amazon Linux 2023 gibt Patches erst nach 7 Tagen frei.
- `InstalledPendingRebootCount` grösser als 0 → Instanz neu starten und nochmals scannen.
- Instanz war kurz weg → `RebootIfNeeded` ist die Voreinstellung.
- `wait` bricht ab → der Scan dauert länger. Nur die `wait`-Zeile nochmals ausführen.

## Aufräumen
Nichts. Installierte Patches bleiben auf der Instanz.

## Mehr dazu
- AWS: [Patch now](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-patch-now-on-demand.html), [AWS-RunPatchBaseline](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-aws-runpatchbaseline.html)
- [Jede Woche nachts patchen](maintenance-window-anlegen.md)
