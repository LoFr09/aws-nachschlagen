[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret in CloudFormation erzeugen und verwenden

**Dienst:** Secrets Manager, CloudFormation, RDS · **Stichwörter:** cloudformation, dynamic reference, resolve:secretsmanager, GenerateSecretString, SecretTargetAttachment, passwort in vorlage, rds, MasterUserPassword

## Ziel
CloudFormation baut Dinge nach einer Vorlage. Diese Vorlage erfindet ein Passwort, legt es in den Tresor (Secrets Manager) und startet damit eine MySQL-Datenbank. Im Text steht nie ein Passwort.

## Schritte in der Konsole
1. Vorlage unten als `secret-db.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)**.
3. **Upload a template file** → Datei wählen → **Next**.
4. Stack name `secret-db` → **Next** → **Next** → **Submit**.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  DbSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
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

  # Schreibt host, port und engine ins Secret
  SecretVerknuepfung:
    Type: AWS::SecretsManager::SecretTargetAttachment
    Properties:
      SecretId: !Ref DbSecret
      TargetId: !Ref Datenbank
      TargetType: AWS::RDS::DBInstance
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Secret gibt es schon | `{{resolve:secretsmanager:demo/app/db:SecretString:password}}`, ohne `!Sub` |
| PostgreSQL | `Engine: postgres` |
| Passwort länger | `PasswordLength` |
| eigene Subnetze | `DBSubnetGroupName` und `VPCSecurityGroups` bei der Datenbank ergänzen |

## Prüfen
1. Stack zeigt `CREATE_COMPLETE`.
2. **Resources** → Secret öffnen → **Retrieve secret value**: `username`, `password`, `host` und `port` sind da.

## Typische Fehler
- `{{resolve:…}}` wird nicht ersetzt → Tippfehler, Doppelpunkte zählen.
- Passwort abgelehnt → `ExcludePunctuation: true` fehlt.
- Secret geändert, Datenbank nicht → CloudFormation liest den Wert nur, wenn sich die Datenbank in der Vorlage ändert.
- `AccessDenied` → dir fehlt `secretsmanager:GetSecretValue`.

## Aufräumen
Stack → **Delete**. Das löscht auch die Datenbank samt Daten. Sie kostet laufend.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Stack erstellen](../cloudformation/stack-aus-vorlage-erstellen.md) · [AWS: Secret in Vorlagen](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references-secretsmanager.html)
