[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auto Scaling Group auf andere Launch-Template-Version stellen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** launch template version, $Latest, $Default, neue version, version wechseln, zurück zur alten version, rollback, update-auto-scaling-group, modify-launch-template

## Ziel
`web-asg` nutzt eine bestimmte Version von `web-lt`. So wechselst du zur neuen oder zurück zur alten Version.

## Voraussetzungen
- `web-asg` mit Launch Template `web-lt`: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)

| Einstellung | Was die Gruppe nimmt |
|---|---|
| feste Nummer, z. B. `2` | immer diese Version, am sichersten |
| `$Default` | die als Default markierte Version |
| `$Latest` | immer die neueste, auch wenn sie kaputt ist |

## Schritte in der Konsole
1. EC2 → **Launch Templates** → `web-lt` → **Actions** → **Modify template (Create new version)** → ändern → **Create template version**.
2. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Details**.
3. **Launch template** → **Edit**.
4. **Version** wählen → **Update**.
5. Laufende Instanzen ersetzen: Tab **Instance refresh** → **Start instance refresh**, siehe [instance-refresh.md](instance-refresh.md).

## Schritte mit der CLI
```bash
# Neue Version auf Basis der neuesten, hier mit grösserem Typ
NEU=$(aws ec2 create-launch-template-version --launch-template-name web-lt \
  --source-version '$Latest' --version-description "t3.small" \
  --launch-template-data '{"InstanceType":"t3.small"}' \
  --query LaunchTemplateVersion.VersionNumber --output text)
echo "Neue Version: $NEU"

# Gruppe auf genau diese Version stellen
aws autoscaling update-auto-scaling-group --auto-scaling-group-name web-asg \
  --launch-template "LaunchTemplateName=web-lt,Version=$NEU"

# Laufende Instanzen ersetzen
aws autoscaling start-instance-refresh --auto-scaling-group-name web-asg \
  --preferences '{"MinHealthyPercentage": 50, "InstanceWarmup": 120}'
```
Zurück zur alten Version (hier 1):
```bash
aws autoscaling update-auto-scaling-group --auto-scaling-group-name web-asg \
  --launch-template "LaunchTemplateName=web-lt,Version=1"
```
Danach wieder einen Instance Refresh starten.

## Prüfen, ob es geht
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].[LaunchTemplate.Version,Instances[].[InstanceId,LaunchTemplate.Version]]'
```
Erwartet: Gruppe zeigt die neue Nummer. Nach dem Refresh zeigen sie auch alle Instanzen.

## Typische Fehler
- Alte Instanzen bleiben → Instance Refresh starten.
- Neue Version hat keine Wirkung → Gruppe steht auf `$Default`, Default setzen: `aws ec2 modify-launch-template --launch-template-name web-lt --default-version 2`.
- Version ist leer → `$Latest` in einfache Anführungszeichen setzen: `'$Latest'`.
- `You must use a valid fully-formed launch template` → zweiten Teil der Meldung lesen, dort steht der falsche Wert.
- Werte fehlen in der neuen Version → mit `--source-version` neu anlegen.

## Aufräumen
Gruppe zuerst auf eine andere Version stellen, dann die überflüssige löschen:
```bash
aws ec2 delete-launch-template-versions --launch-template-name web-lt --versions "$NEU"
```

## Mehr dazu
- [AWS: Auto Scaling Group ändern](https://docs.aws.amazon.com/autoscaling/ec2/userguide/update-auto-scaling-group.html)
- [AWS: Fehler bei Launch Templates](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ts-as-launch-template.html)
- [Launch Template anlegen](../ec2/launch-template-anlegen.md)
