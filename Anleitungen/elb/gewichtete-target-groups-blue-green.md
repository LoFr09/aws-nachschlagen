[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Blue/Green mit gewichteten Target Groups

**Dienst:** Elastic Load Balancing · **Stichwörter:** blue green deployment, canary, weighted target groups, gewichtung, forward config, neue version ausrollen, rollback, modify-listener, AWSALBTG

## Ziel
Neue Version (`green-tg`) zuerst mit 10 % der Anfragen testen, dann ganz umschalten. Zurück geht es mit einem Befehl.

## Voraussetzungen
- ALB `web-alb`, HTTP-Listener zeigt auf `web-tg` (Blue, alte Version): [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)
- Eine laufende Instanz mit der neuen Version, Name-Tag `web-green`. Ihre Security Group erlaubt Port 80 von `alb-sg`.

## Schritte in der Konsole
1. EC2 → **Target Groups** → **Create target group**: **Instances**, `green-tg`, HTTP `80`, `firma-vpc` → **Next**.
2. `web-green` markieren → **Include as pending below** → **Create target group**.
3. **Load Balancers** → `web-alb` → **Listeners and rules** → `HTTP:80` anklicken → Tab **Rules** → Regel **Default** markieren → **Actions** → **Edit rule**.
4. **Forward to target groups:** `web-tg` Gewicht `100`, **Add target group** → `green-tg` Gewicht `0` → **Save changes**. Erst jetzt prüft der ALB die neue Gruppe.
5. **Target Groups** → `green-tg` → Tab **Targets**: warten, bis `healthy`.
6. Regel wie in Schritt 3 öffnen, Gewichte auf `90` und `10`.
7. Alles gut: auf `0` und `100`. Fehler: zurück auf `100` und `0`.

## Schritte mit der CLI
```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
GREEN_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=web-green Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
LISTENER_HTTP=$(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query 'Listeners[?Port==`80`].ListenerArn | [0]' --output text)
BLUE_TG=$(aws elbv2 describe-target-groups --names web-tg \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
GREEN_TG=$(aws elbv2 create-target-group --name green-tg --protocol HTTP --port 80 \
  --vpc-id "$VPC_ID" --target-type instance \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 register-targets --target-group-arn "$GREEN_TG" --targets Id="$GREEN_ID"

# Funktion: gewichte BLUE GREEN
gewichte() {
  cat > forward.json <<EOF
[
  {
    "Type": "forward",
    "ForwardConfig": {
      "TargetGroups": [
        { "TargetGroupArn": "$BLUE_TG", "Weight": $1 },
        { "TargetGroupArn": "$GREEN_TG", "Weight": $2 }
      ]
    }
  }
]
EOF
  aws elbv2 modify-listener --listener-arn "$LISTENER_HTTP" \
    --default-actions file://forward.json
}

gewichte 100 0     # Gruppe anhängen, erst dann läuft ihr Health Check
aws elbv2 wait target-in-service --target-group-arn "$GREEN_TG"
gewichte 90 10     # 10 % auf die neue Version
```
Nach dem Test umschalten:
```bash
gewichte 0 100     # ganz auf die neue Version
# gewichte 100 0   # zurück zur alten Version
```

## Prüfen, ob es geht
Bei 90/10, wenn sich die Startseiten unterscheiden:
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
for i in $(seq 50); do curl -s "http://$ALB_DNS/"; echo; done | sort | uniq -c
```
Erwartet: etwa 5 von 50 Antworten kommen von der neuen Version. Nach dem Umschalten alle.

## Typische Fehler
- 502 oder 503 bei einem Teil der Anfragen → `green-tg` hat kein gesundes Ziel, Gewicht auf 0.
- Besucher springt zwischen den Versionen → in `ForwardConfig` ergänzen: `"TargetGroupStickinessConfig": {"Enabled": true, "DurationSeconds": 600}`.
- Fehler beim Speichern, weil eine Gruppe Sticky Sessions hat → dieselbe Zeile ergänzen.
- Gewicht wirkt nicht → eine andere Regel des Listeners greift vorher.

## Aufräumen
Der Listener zeigt danach wieder nur auf `web-tg`. Ist Green deine neue Version, diesen Teil weglassen.
```bash
aws elbv2 modify-listener --listener-arn "$LISTENER_HTTP" \
  --default-actions Type=forward,TargetGroupArn="$BLUE_TG"
aws elbv2 delete-target-group --target-group-arn "$GREEN_TG"
aws ec2 terminate-instances --instance-ids "$GREEN_ID"
```

## Mehr dazu
- [AWS: Aktionen für Regeln, gewichtete Gruppen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html)
- [Instance Refresh statt zweiter Gruppe](../auto-scaling/instance-refresh.md)
