[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Parameter Store in CloudFormation und ECS verwenden

**Dienst:** SSM Parameter Store, CloudFormation, ECS · **Stichwörter:** resolve:ssm, ssm-secure, dynamic reference, AWS::SSM::Parameter::Value, ecs secrets, valueFrom, umgebungsvariable, execution role, ResourceInitializationError

## Ziel
Ein Wert steht nur einmal im Parameter Store (Zettelkasten für Einstellungen). Eine Vorlage und ein Container lesen ihn dort.

## Voraussetzungen
Für ECS ein laufender [Service](../ecs/service-hinter-alb-zwei-az.md) `webshop-api`.

## Schritte in der Konsole
**Werte anlegen**
1. Systems Manager → **Parameter Store** → **Create parameter** → `/shop/bucket-name`, **String**, Wert `shop-daten-111122223333`.
2. Nochmals: `/shop/db-passwort`, **SecureString**.

**In CloudFormation**
1. **Create stack** → `vorlage.yaml` (unten) hochladen → Name `shop-parameter` → **Next** bis zum Ende → **Submit**.

**In ECS**
1. IAM → **Roles** → `ecsTaskExecutionRole` → **Add permissions** → **Create inline policy** → **JSON** (unten) → **Next** → Name `parameter-lesen` → **Create policy**.
2. ECS → **Task definitions** → `webshop-api` → **Create new revision**.
3. **Environment variables**: Key `DB_PASSWORT`, **ValueFrom**, Value = ARN (eindeutiger Name) des Parameters → **Create**.
4. Service → **Update service** → neue Revision → **Update**.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  AmiId:   # immer das neuste Amazon Linux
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
```
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameters",
      "Resource": "arn:aws:ssm:eu-central-1:111122223333:parameter/shop/*"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| SecureString in der Vorlage | `{{resolve:ssm-secure:/name}}`, geht nur an wenigen Stellen, z. B. RDS-Passwort |
| Secrets Manager | [ECS](../secrets-manager/secret-in-ecs-task.md), [CloudFormation](../secrets-manager/secret-in-cloudformation-verwenden.md) |
| eigener KMS-Key | Rolle braucht auch `kms:Decrypt` |

## Prüfen
Stack zeigt `CREATE_COMPLETE`, der Bucket heisst wie im Parameter. Der neue Task läuft.

## Typische Fehler
- `ResourceInitializationError` → Recht fehlt an der **Execution Role**, oder kein Weg zu SSM.
- Alter Wert → Service mit **Force new deployment**, Stack aktualisieren.
- `cannot be found` → `/` am Anfang und Region prüfen.

## Aufräumen
Service auf alte Revision, dann Stack, Policy und Parameter löschen.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: in CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references-ssm.html) · [in ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-ssm-paramstore.html)
