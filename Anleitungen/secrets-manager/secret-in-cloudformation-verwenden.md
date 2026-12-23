[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret in CloudFormation erzeugen und verwenden

**Dienst:** Secrets Manager, CloudFormation, RDS · **Stichwörter:** cloudformation, dynamic reference, resolve:secretsmanager, GenerateSecretString, SecretTargetAttachment, passwort in vorlage, rds, MasterUserPassword

## Ziel
Eine Vorlage erzeugt ein Passwort, legt es im Secret ab und startet damit eine MySQL-Datenbank. In der Vorlage steht kein Passwort.

## Voraussetzungen
`jq` ist installiert. Default VPC in `eu-central-1`. Die Datenbank kostet laufend. Einfacher, wenn die Aufgabe es zulässt: [das verwaltete Passwort](rds-masterpasswort-von-secrets-manager-verwalten.md).

## Schritte in der Konsole
1. Vorlage unten als `secret-db.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)**.
3. **Upload a template file** → Datei wählen → **Next**.
4. Stack name `secret-db` → **Next** → **Next** → **Submit**.

## Schritte mit der CLI
Vorlage `secret-db.yaml`:
```yaml
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  DbSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Zugang zur Demo-Datenbank
      GenerateSecretString:
        SecretStringTemplate: '{"username": "dbadmin"}'
        GenerateStringKey: password
        PasswordLength: 24
        ExcludePunctuation: true

  Datenbank:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Delete
    UpdateReplacePolicy: Delete
    Properties:
      Engine: mysql
      DBInstanceClass: db.t4g.micro
      AllocatedStorage: "20"
      StorageEncrypted: true
      PubliclyAccessible: false
      MasterUsername: !Sub "{{resolve:secretsmanager:${DbSecret}:SecretString:username}}"
      MasterUserPassword: !Sub "{{resolve:secretsmanager:${DbSecret}:SecretString:password}}"

  # Schreibt host, port und engine zusätzlich ins Secret
  SecretVerknuepfung:
    Type: AWS::SecretsManager::SecretTargetAttachment
    Properties:
      SecretId: !Ref DbSecret
      TargetId: !Ref Datenbank
      TargetType: AWS::RDS::DBInstance

Outputs:
  SecretArn:
    Value: !Ref DbSecret
```
```bash
export AWS_REGION=eu-central-1
aws cloudformation validate-template --template-body file://secret-db.yaml
aws cloudformation deploy --stack-name secret-db --template-file secret-db.yaml
```
Bestehendes Secret verwenden: statt `${DbSecret}` den Namen schreiben, z. B. `{{resolve:secretsmanager:demo/app/db:SecretString:password}}`.

## Prüfen, ob es geht
```bash
SECRET_ARN=$(aws cloudformation describe-stacks --stack-name secret-db \
  --query 'Stacks[0].Outputs[0].OutputValue' --output text)
aws secretsmanager get-secret-value --secret-id "$SECRET_ARN" \
  --query SecretString --output text | jq -r 'keys[]'
```
Erwartet: unter anderem `host`, `password`, `port`, `username`.

## Typische Fehler
- Text `{{resolve:...}}` wird nicht ersetzt → Tippfehler im Muster.
- Secret geändert, Datenbank hat noch das alte Passwort → CloudFormation liest den Wert nur, wenn sich die Ressource ändert.
- Passwort abgelehnt → RDS erlaubt `/`, `'`, `"`, `@` und Leerzeichen nicht → `ExcludePunctuation: true`.
- `AccessDenied` beim Deploy → dir fehlt `secretsmanager:GetSecretValue`.

## Aufräumen
```bash
aws cloudformation delete-stack --stack-name secret-db
aws cloudformation wait stack-delete-complete --stack-name secret-db
rm -f secret-db.yaml
```

## Mehr dazu
- [AWS: Dynamic References](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references-secretsmanager.html)
- [AWS: Secret mit CloudFormation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/cfn-example_secret.html)
- [Stack aus Vorlage erstellen](../cloudformation/stack-aus-vorlage-erstellen.md)
