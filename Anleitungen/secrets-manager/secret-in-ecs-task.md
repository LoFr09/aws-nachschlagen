[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret als Umgebungsvariable in einem ECS-Task

**Dienst:** Secrets Manager, ECS, IAM · **Stichwörter:** ecs, fargate, secrets, valueFrom, execution role, task definition, umgebungsvariable, ResourceInitializationError, unable to pull secrets, json key

## Ziel
Ein Fargate-Container bekommt das Passwort aus dem Secret als Variable `DB_PASSWORT`.

## Voraussetzungen
`jq` ist installiert. Default VPC in `eu-central-1`. Das Leserecht gehört in die **Execution Role**, nicht in die Task Role.

## Schritte in der Konsole
1. IAM → **Roles** → Execution Role öffnen → **Add permissions** → **Create inline policy** → `secret-policy.json` aus Schritt 2.
2. ECS → **Task definitions** → Definition wählen → **Create new revision**.
3. Beim Container **Environment variables** aufklappen und eine Variable hinzufügen.
4. Key `DB_PASSWORT`, Typ **ValueFrom**, Wert `SECRET-ARN:password::`.
5. **Create**, danach den Service mit **Force new deployment** aktualisieren.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Secret mit zwei Werten
umask 077
aws secretsmanager get-random-password --exclude-punctuation \
  --query RandomPassword --output text |
  jq -R '{username: "app", password: .}' > secret.json
SECRET_ARN=$(aws secretsmanager create-secret --name demo/ecs/db \
  --secret-string file://secret.json --query ARN --output text)
rm -f secret.json

# 2. Execution Role mit Leserecht auf dieses Secret
cat > trust-ecs.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
cat > secret-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue", "Resource": "$SECRET_ARN" }
  ]
}
EOF
ROLLE_ARN=$(aws iam create-role --role-name demo-ecs-execution \
  --assume-role-policy-document file://trust-ecs.json --query Role.Arn --output text)
aws iam attach-role-policy --role-name demo-ecs-execution \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam put-role-policy --role-name demo-ecs-execution \
  --policy-name secret-lesen --policy-document file://secret-policy.json
sleep 10

# 3. Log Group und Cluster
aws logs create-log-group --log-group-name /ecs/secret-demo
aws ecs create-cluster --cluster-name secret-demo

# 4. Task Definition. Ende der ARN: ":password::" = nur dieser JSON-Schlüssel
cat > taskdef.json <<EOF
{
  "family": "secret-demo",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "$ROLLE_ARN",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "public.ecr.aws/docker/library/busybox:latest",
      "essential": true,
      "command": ["sh", "-c", "test -n \"\$DB_PASSWORT\" && echo Secret ist da"],
      "secrets": [
        { "name": "DB_PASSWORT", "valueFrom": "$SECRET_ARN:password::" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/secret-demo",
          "awslogs-region": "eu-central-1",
          "awslogs-stream-prefix": "app"
        }
      }
    }
  ]
}
EOF
TASKDEF_ARN=$(aws ecs register-task-definition --cli-input-json file://taskdef.json \
  --query taskDefinition.taskDefinitionArn --output text)

# 5. Task einmal starten
SUBNETZ=$(aws ec2 describe-subnets --filters Name=default-for-az,Values=true \
  --query 'Subnets[0].SubnetId' --output text)
TASK_ARN=$(aws ecs run-task --cluster secret-demo --launch-type FARGATE \
  --task-definition "$TASKDEF_ARN" \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNETZ],assignPublicIp=ENABLED}" \
  --query 'tasks[0].taskArn' --output text)
aws ecs wait tasks-stopped --cluster secret-demo --tasks "$TASK_ARN"
```

## Prüfen, ob es geht
```bash
aws logs tail /ecs/secret-demo --since 10m
aws ecs describe-tasks --cluster secret-demo --tasks "$TASK_ARN" \
  --query 'tasks[0].[stoppedReason,containers[0].exitCode]'
```
Erwartet: `Secret ist da` und Exit Code `0`.

## Typische Fehler
- `ResourceInitializationError: unable to pull secrets` wegen fehlender Rechte → Recht liegt an der Task Role statt an der Execution Role.
- Gleicher Fehler mit Timeout → kein Weg zu Secrets Manager → öffentliche IP, NAT Gateway oder [Endpoint](zugriff-ueber-vpc-endpoint.md).
- Variable enthält das ganze JSON → `:password::` am Ende der ARN fehlt.
- Neuer Wert kommt nicht an → er wird nur beim Start gelesen → `aws ecs update-service --force-new-deployment`.

## Aufräumen
```bash
aws ecs deregister-task-definition --task-definition "$TASKDEF_ARN"
aws ecs delete-task-definitions --task-definitions "$TASKDEF_ARN"
aws ecs delete-cluster --cluster secret-demo
aws logs delete-log-group --log-group-name /ecs/secret-demo
aws iam delete-role-policy --role-name demo-ecs-execution --policy-name secret-lesen
aws iam detach-role-policy --role-name demo-ecs-execution \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name demo-ecs-execution
aws secretsmanager delete-secret --secret-id "$SECRET_ARN" --force-delete-without-recovery
rm -f trust-ecs.json secret-policy.json taskdef.json
```

## Mehr dazu
- [AWS: Secrets als Umgebungsvariable](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- [Policy: Execution Role mit Secrets](../../Policy/ecs/ecs-execution-role-secrets.md)
- [Fehlersuche: Tasks stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md)
