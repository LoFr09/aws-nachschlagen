[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Warm Pool: vorbereitete Instanzen für schnelles Hochskalieren

**Dienst:** EC2 Auto Scaling · **Stichwörter:** warm pool, vorgewärmte instanzen, Warmed:Stopped, Warmed:Pending:Wait, put-warm-pool, langer start, bootzeit, lifecycle hook, reuse on scale in, hibernated

## Ziel
Ein Warm Pool ist eine Reserve: fertig installierte, gestoppte Server (Instanzen). Bei viel Last müssen sie nur noch starten.

## Voraussetzungen
- [Zwei öffentliche Subnetze](../vpc/eigene-vpc-mit-subnetzen-anlegen.md), automatische öffentliche IP an
- [Security Group `web-sg`](../ec2/security-group-webserver-ohne-ssh.md) (Firewall)

**Policy** (Recht für «fertig melden»), Kontonummer ersetzen:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "autoscaling:CompleteLifecycleAction",
      "Resource": "arn:aws:autoscaling:eu-central-1:111122223333:autoScalingGroup:*:autoScalingGroupName/warm-asg"
    }
  ]
}
```
**User Data** (Startskript). Es meldet «fertig» bei jedem Start:
```bash
#!/bin/bash
# Deine Installation, nur beim ersten Start
dnf install -y httpd && systemctl enable --now httpd || exit 1

# Dieser Ordner läuft bei jedem Start
cat > /var/lib/cloud/scripts/per-boot/fertig.sh <<'EOS'
#!/bin/bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
for i in $(seq 30); do
  aws autoscaling complete-lifecycle-action --region eu-central-1 \
    --auto-scaling-group-name warm-asg --lifecycle-hook-name setup-fertig \
    --instance-id "$ID" --lifecycle-action-result CONTINUE && break
  sleep 10
done
EOS
chmod +x /var/lib/cloud/scripts/per-boot/fertig.sh
/var/lib/cloud/scripts/per-boot/fertig.sh
```

## Schritte in der Konsole
1. Schritte 1 bis 6 von [Lifecycle Hook](lifecycle-hook-beim-starten.md) (Wartepunkt) machen, aber mit Policy und Skript von **hier**. Namen: `warm-policy`, `warm-ec2-rolle`, `warm-lt`, `warm-asg`. Der Hook heisst auch `setup-fertig`. Max `3`.
2. Gruppe → Tab **Instance management** → **Warm pool** → **Create warm pool**.
3. State **Stopped**, Minimum size `0`, **Default specification** → **Create**.
4. Tab **Details** → **Group details** → **Edit**: Desired `1` → **Update**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| immer 2 in Reserve | Minimum size `2` |
| Reserve soll laufen | State **Running**, kostet mehr |
| Server kommen zurück in die Reserve | **Reuse on scale in** ankreuzen |

## Prüfen
1. Nach einigen Minuten zeigt der Warm Pool 2 Instanzen mit `Warmed:Stopped`.
2. Desired auf `2`: Eine davon wird `InService`.

## Typische Fehler
- Hängt in `Pending:Wait` → Kontonummer, Gruppen- und Hook-Name prüfen.
- Reserve bleibt leer → Max muss grösser als Desired sein.
- Webserver fehlt → Der Hook fehlt, AWS hat zu früh gestoppt.

## Aufräumen
Gruppe löschen, dann Launch Template, Rolle, Policy. Auch gestoppte Server kosten (Festplatte).

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Warm Pools](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
