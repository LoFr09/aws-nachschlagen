[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Parameter Store in CloudFormation und ECS verwenden

**Dienst:** SSM Parameter Store, CloudFormation, ECS · **Stichwörter:** resolve:ssm, ssm-secure, dynamic reference, AWS::SSM::Parameter::Value, ecs secrets, valueFrom, umgebungsvariable, execution role, ResourceInitializationError

## Ziel
Ein Wert steht einmal im Parameter Store. CloudFormation und ein ECS-Container lesen ihn dort.

## Voraussetzungen
Für ECS: laufender Service `webshop-api` im Cluster `webshop-cluster` mit Execution Role `ecsTaskExecutionRole` ([Anleitung](../ecs/service-hinter-alb-zwei-az.md)).

## Schritte in der Konsole
1. Systems Manager → **Parameter Store** → **Create parameter**: `/shop/bucket-name` (**String**) und `/shop/db-passwort` (**SecureString**). Jedes Mal **Create parameter**.
2. CloudFormation → **Create stack** → `vorlage.yaml` (unten) hochladen → Name `shop-parameter` → **Next** bis zum Ende → **Submit**.
3. IAM → **Roles** → `ecsTaskExecutionRole` → **Add permissions** → **Create inline policy** → **JSON** → Policy aus B) Schritt 1 → **Next** → Name `parameter-lesen` → **Create policy**.
4. ECS → **Task definitions** → `webshop-api` → **Create new revision**.
5. Beim Container unter **Environment variables**: Key `DB_PASSWORT`, Value type **ValueFrom**, Value = ARN des Parameters.
6. **Create**.
7. **Clusters** → `webshop-cluster` → Service `webshop-api` → **Update service** → neue Revision wählen → **Update**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# Werte anlegen
aws ssm put-parameter --name /shop/bucket-name --type String \
  --value shop-daten-$KONTO
aws ssm put-parameter --name /shop/db-passwort --type SecureString \
  --value "$(aws secretsmanager get-random-password --password-length 24 \
    --exclude-punctuation --query RandomPassword --output text)"
```

**A) CloudFormation**
```bash
cat > vorlage.yaml <<'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  AmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
Resources:
  Daten:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: "{{resolve:ssm:/shop/bucket-name}}"
Outputs:
  Ami:
    Value: !Ref AmiId
  Bucket:
    Value: !Ref Daten
EOF
aws cloudformation deploy --stack-name shop-parameter --template-file vorlage.yaml
```
SecureString geht nur mit `{{resolve:ssm-secure:/name}}` und nur bei wenigen Eigenschaften, z. B. `MasterUserPassword` bei RDS.

**B) ECS**
```bash
ROLLE=ecsTaskExecutionRole

# 1. Die Execution Role liest den Parameter
cat > parameter-lesen.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameters",
      "Resource": "arn:aws:ssm:${AWS_REGION}:${KONTO}:parameter/shop/*"
    }
  ]
}
EOF
aws iam put-role-policy --role-name $ROLLE \
  --policy-name parameter-lesen --policy-document file://parameter-lesen.json

# 2. Jetzige Revision merken, dann eine neue mit dem Secret im ersten Container
REV_ALT=$(aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].taskDefinition' --output text)
aws ecs describe-task-definition --task-definition webshop-api --query taskDefinition \
  | jq --arg arn "arn:aws:ssm:$AWS_REGION:$KONTO:parameter/shop/db-passwort" '
      .containerDefinitions[0].secrets += [{name: "DB_PASSWORT", valueFrom: $arn}]
      | del(.taskDefinitionArn, .revision, .status, .requiresAttributes,
            .compatibilities, .registeredAt, .registeredBy)' > task.json
aws ecs register-task-definition --cli-input-json file://task.json

# 3. Service auf die neue Revision
aws ecs update-service --cluster webshop-cluster --service webshop-api \
  --task-definition webshop-api
```
Bei einem eigenen KMS-Key braucht die Rolle zusätzlich `kms:Decrypt` auf diesen Key.

## Prüfen, ob es geht
```bash
aws cloudformation describe-stacks --stack-name shop-parameter \
  --query 'Stacks[0].Outputs' --output table
aws ecs wait services-stable --cluster webshop-cluster --services webshop-api
aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].deployments[].[status,rolloutState,runningCount]'
```
Erwartet: AMI-ID und Bucket-Name, dann `COMPLETED`.

## Typische Fehler
- `ResourceInitializationError` beim Task → Execution Role ohne `ssm:GetParameters`, oder kein Weg zu SSM (NAT Gateway oder Endpoint).
- Rechte an der Task Role statt an der **Execution Role** → Secrets holt die Execution Role.
- Container hat noch den alten Wert → er wird nur beim Start gelesen: `aws ecs update-service --cluster webshop-cluster --service webshop-api --force-new-deployment`.
- Stack hat noch den alten Wert → nach der Änderung am Parameter den Stack aktualisieren.
- `Parameters: [ssm:…] cannot be found` → Name mit `/` am Anfang und richtige Region prüfen.

## Aufräumen
```bash
aws cloudformation delete-stack --stack-name shop-parameter
aws cloudformation wait stack-delete-complete --stack-name shop-parameter
# Service zurück auf die alte Revision, sonst startet er ohne Parameter nicht mehr
aws ecs update-service --cluster webshop-cluster --service webshop-api \
  --task-definition $REV_ALT
aws ecs wait services-stable --cluster webshop-cluster --services webshop-api
aws iam delete-role-policy --role-name $ROLLE --policy-name parameter-lesen
aws ssm delete-parameters --names /shop/bucket-name /shop/db-passwort
```

## Mehr dazu
- AWS: [Parameter in CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references-ssm.html), [SecureString](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references-ssm-secure-strings.html), [Parameter in ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-ssm-paramstore.html)
- [Parameter anlegen und lesen](../ssm-parameter-store/string-und-securestring-anlegen-und-lesen.md)
- [Policy: Execution Role mit Secrets](../../Policy/ecs/ecs-execution-role-secrets.md)
