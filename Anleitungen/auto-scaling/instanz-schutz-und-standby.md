[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instanz vor Scale-in schützen oder auf Standby setzen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** scale-in protection, instance protection, standby, enter-standby, exit-standby, wartung, instanz aus gruppe nehmen, set-instance-protection, ProtectedFromScaleIn

## Ziel
- **Schutz:** Eine Instanz wird beim Herunterskalieren (Scale-in) nicht beendet.
- **Standby:** Du nimmst eine Instanz für Wartung aus dem Betrieb, ohne dass sie ersetzt wird.

## Voraussetzungen
- Auto Scaling Group `web-asg` mit mindestens 2 Instanzen, Min 1: [asg-mit-launch-template-hinter-alb.md](asg-mit-launch-template-hinter-alb.md)

## Schritte in der Konsole
**Schutz:**
1. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Instance management**.
2. Instanz markieren → **Actions** → **Set scale-in protection** → bestätigen.

**Standby:**

3. Instanz markieren → **Actions** → **Set to Standby**.
4. **Replace instance** abwählen, sonst startet eine Ersatzinstanz.
5. `standby` eintippen → **Set to Standby**.
6. Arbeit an der Instanz machen.
7. Instanz markieren → **Actions** → **Set to InService** → bestätigen.

## Schritte mit der CLI
```bash
EINE_ID=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId' --output text)

# Schutz einschalten
aws autoscaling set-instance-protection --auto-scaling-group-name web-asg \
  --instance-ids "$EINE_ID" --protected-from-scale-in

# Auf Standby setzen, Desired sinkt um 1 (kein Ersatz)
aws autoscaling enter-standby --auto-scaling-group-name web-asg \
  --instance-ids "$EINE_ID" --should-decrement-desired-capacity

# ... Wartung ...

# Zurück in Betrieb, Desired steigt wieder um 1
aws autoscaling exit-standby --auto-scaling-group-name web-asg --instance-ids "$EINE_ID"
```
Alle künftigen Instanzen schützen: `aws autoscaling update-auto-scaling-group --auto-scaling-group-name web-asg --new-instances-protected-from-scale-in`. Ausschalten mit `--no-new-instances-protected-from-scale-in`.

## Prüfen, ob es geht
```bash
aws autoscaling describe-auto-scaling-instances --instance-ids "$EINE_ID" \
  --query 'AutoScalingInstances[0].[LifecycleState,ProtectedFromScaleIn]' --output text
```
Erwartet: `Standby True` während der Wartung, danach `InService True`.

## Typische Fehler
- `enter-standby` scheitert → Desired fiele unter Min, Min senken.
- `exit-standby` scheitert → Desired stiege über Max, Max erhöhen.
- Geschützte Instanz wurde trotzdem ersetzt → Health Check fehlgeschlagen, der Schutz gilt nur für Scale-in.
- Gruppe skaliert nicht herunter → Schutz bei einigen Instanzen entfernen.

## Aufräumen
```bash
aws autoscaling set-instance-protection --auto-scaling-group-name web-asg \
  --instance-ids "$EINE_ID" --no-protected-from-scale-in
```
Instanzen im Standby kosten weiter.

## Mehr dazu
- [AWS: Scale-in-Schutz](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-instance-protection.html)
- [AWS: Standby](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-enter-exit-standby.html)
- [Einzelne Instanz gegen Löschen schützen](../ec2/termination-protection-und-stop-schutz.md)
