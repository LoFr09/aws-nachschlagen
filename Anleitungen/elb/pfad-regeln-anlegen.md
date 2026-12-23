[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ALB: Anfragen nach Pfad verteilen

**Dienst:** Elastic Load Balancing · **Stichwörter:** path-pattern, pfad regel, path based routing, listener rule, create-rule, priority, url rewrite, /api, PriorityInUse, 404

## Ziel
`/api` und `/api/…` gehen an die Target Group `api-tg`, alles andere weiter an `web-tg`.

## Voraussetzungen
- ALB `web-alb` mit HTTP-Listener und `web-tg`: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)
- Eine laufende Instanz mit Name-Tag `api-1`, die auf Port 80 unter `/api/` antwortet. Ihre Security Group erlaubt Port 80 von `alb-sg`.

## Schritte in der Konsole
1. EC2 → **Target Groups** → **Create target group**: **Instances**, `api-tg`, HTTP `80`, `firma-vpc`, Health check path `/api/` → **Next**.
2. `api-1` markieren → **Include as pending below** → **Create target group**.
3. **Load Balancers** → `web-alb` → Tab **Listeners and rules** → `HTTP:80` anklicken.
4. Tab **Rules** → **Add rule**, Name `api`.
5. **Add condition** → **Path** → `/api` und `/api/*` → **Confirm**.
6. **Forward to target groups** → `api-tg`.
7. **Priority** `10` → **Next** → **Add rule**.

## Schritte mit der CLI
```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
API_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=api-1 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
LISTENER_HTTP=$(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query 'Listeners[?Port==`80`].ListenerArn | [0]' --output text)

# Target Group für die API
API_TG=$(aws elbv2 create-target-group --name api-tg --protocol HTTP --port 80 \
  --vpc-id "$VPC_ID" --target-type instance --health-check-path /api/ \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 register-targets --target-group-arn "$API_TG" --targets Id="$API_ID"

# Regel: beide Muster, weil /api/* den Pfad /api nicht trifft
API_RULE=$(aws elbv2 create-rule --listener-arn "$LISTENER_HTTP" --priority 10 \
  --conditions 'Field=path-pattern,Values=/api,/api/*' \
  --actions Type=forward,TargetGroupArn="$API_TG" \
  --query 'Rules[0].RuleArn' --output text)
```

## Prüfen, ob es geht
```bash
aws elbv2 describe-target-health --target-group-arn "$API_TG" \
  --query 'TargetHealthDescriptions[].TargetHealth.State' --output text
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
curl -s "http://$ALB_DNS/api/"
curl -s "http://$ALB_DNS/"
```
Erwartet: `healthy`, dann die Antwort der API, dann die normale Startseite.

## Typische Fehler
- 404 bei `/api/…` → die Anwendung kennt den Pfad nicht. Dort anlegen oder `/api` mit einem [URL Rewrite](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-transforms.html) in der Regel entfernen.
- Regel greift nicht → eine Regel mit kleinerer Zahl passt zuerst, Priorität ändern.
- `/API/` geht an die falsche Gruppe → Gross und klein zählt, zweites Muster ergänzen.
- `PriorityInUse` → andere Zahl nehmen.
- 503 → `api-tg` ist leer, Ziel registrieren.

## Aufräumen
```bash
aws elbv2 delete-rule --rule-arn "$API_RULE"
aws elbv2 delete-target-group --target-group-arn "$API_TG"
```

## Mehr dazu
- [AWS: Bedingungen für Regeln](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html)
- [AWS: Regel hinzufügen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/add-rule.html)
- [Nach Hostname verteilen](host-regeln-anlegen.md)
