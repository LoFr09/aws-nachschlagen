[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instance Refresh: laufende Instanzen auf neue Launch-Template-Version bringen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen

## Ziel
Nach einer Änderung am Launch Template (neues AMI, neue User Data, andere Security Group) alle Instanzen der Gruppe schrittweise ersetzen, ohne dass die Webseite ausfällt.

## Voraussetzungen
- Auto Scaling Group hinter ALB: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)
- Neue Version des Launch Templates: [../ec2/launch-template-anlegen.md](../ec2/launch-template-anlegen.md)

Wichtig: Eine neue Template-Version ändert laufende Instanzen nie. Sie wirkt nur auf neu gestartete. Darum der Refresh.

## Schritte in der Konsole
1. Launch Template neue Version erstellen (z. B. geänderte User Data).
2. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Instance refresh** → **Start instance refresh**.
3. **Minimum healthy percentage:** z. B. `90`. **Instance warmup:** z. B. `120` Sekunden.
4. Unter den Einstellungen zur gewünschten Konfiguration das Launch Template mit der neuen Version (oder `Latest`) wählen, falls die Gruppe noch auf der alten steht. **Skip matching** einschalten, dann bleiben Instanzen, die schon passen, stehen.
5. **Start instance refresh**. Fortschritt im selben Tab.

## Schritte mit der CLI
```bash
# 1. Neue Template-Version mit geänderter User Data
USERDATA_B64=$(base64 -w0 userdata-v2.sh)
aws ec2 create-launch-template-version --launch-template-name web-lt \
  --source-version 1 --version-description "v2 neue Startseite" \
  --launch-template-data "{\"UserData\":\"$USERDATA_B64\"}"

# 2. Refresh starten, Ziel: neueste Version des Templates
cat > refresh.json <<'EOF'
{
  "LaunchTemplate": { "LaunchTemplateName": "web-lt", "Version": "$Latest" }
}
EOF
REFRESH_ID=$(aws autoscaling start-instance-refresh \
  --auto-scaling-group-name web-asg \
  --strategy Rolling \
  --desired-configuration file://refresh.json \
  --preferences '{"MinHealthyPercentage": 90, "InstanceWarmup": 120, "SkipMatching": true}' \
  --query InstanceRefreshId --output text)

# 3. Fortschritt (wiederholt aufrufen)
aws autoscaling describe-instance-refreshes --auto-scaling-group-name web-asg \
  --query 'InstanceRefreshes[0].[Status,PercentageComplete,InstancesToUpdate,StatusReason]' --output text
```
In `refresh.json` steht `$Latest` in einer Datei mit `<<'EOF'` (Anführungszeichen um EOF). So ersetzt die Shell `$Latest` nicht.

Abbrechen oder zurückrollen:
```bash
aws autoscaling cancel-instance-refresh --auto-scaling-group-name web-asg
aws autoscaling rollback-instance-refresh --auto-scaling-group-name web-asg
```

## Prüfen, ob es geht
- `describe-instance-refreshes` zeigt `Successful` und `100`.
- Alle Instanzen laufen mit der neuen Version:
  ```bash
  aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
    --query 'AutoScalingGroups[0].Instances[].[InstanceId,LaunchTemplate.Version,HealthStatus]' --output text
  ```
- Der ALB liefert die neue Startseite. Während des Refreshs bleibt die Seite erreichbar.

## Typische Fehler
- Refresh startet, ersetzt aber nichts → Gruppe benutzt `$Default`, neue Version ist nicht Default, und `SkipMatching` hält alle für passend → `--desired-configuration` mit `$Latest` angeben oder Default-Version setzen.
- Refresh hängt oder scheitert → neue Instanzen werden nicht `healthy` (z. B. User Data kaputt) → `StatusReason` lesen, Target Health prüfen, abbrechen oder `rollback-instance-refresh`.
- Bei 2 Instanzen und `MinHealthyPercentage` 100 geht es nicht vorwärts → kein Platz zum Ersetzen → Wert senken (z. B. 50) oder `MaxHealthyPercentage` über 100 setzen, damit erst neue Instanzen starten.
- Fehler «refresh already in progress» → es läuft schon einer → abwarten oder abbrechen.
- `$Latest` in der Shell zerlegt → in doppelten Anführungszeichen ersetzt Bash die Variable → Datei mit `<<'EOF'` oder einfache Anführungszeichen.

## Aufräumen
Nichts Zusätzliches. Alte Launch-Template-Versionen bleiben im Template, bis du es löschst.

## Passende Policys
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
- [../../Policy/grundlagen/service-linked-rollen.md](../../Policy/grundlagen/service-linked-rollen.md)
