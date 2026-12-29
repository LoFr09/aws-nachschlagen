[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Daten behalten, wenn der Stack gelöscht wird (DeletionPolicy)

**Dienst:** CloudFormation · **Stichwörter:** DeletionPolicy, UpdateReplacePolicy, Retain, Snapshot, RetainExceptOnCreate, termination protection, löschschutz, daten behalten, rds, s3, dynamodb

## Ziel
Löschst du einen Stack, sind sonst auch die Daten weg. Mit `DeletionPolicy` bleibt der Bucket stehen und vom Volume (Disk) entsteht eine Kopie (Snapshot).

## Schritte in der Konsole
1. Als `daten.yaml` speichern:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Resources:
     Archiv:
       Type: AWS::S3::Bucket
       DeletionPolicy: Retain
       UpdateReplacePolicy: Retain
     Volume:
       Type: AWS::EC2::Volume
       DeletionPolicy: Snapshot
       UpdateReplacePolicy: Snapshot
       Properties:
         AvailabilityZone: !Select [0, !GetAZs ""]
         Size: 1
         VolumeType: gp3
   ```
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `daten.yaml` → **Next**.
3. Stack name `daten` → **Next** → **Next** → **Submit**.

`DeletionPolicy` gilt beim Löschen, `UpdateReplacePolicy` beim Ersetzen durch ein Update. Immer beide setzen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Nimm |
|---|---|
| Bucket oder DynamoDB-Tabelle behalten | `Retain` |
| Letzte Sicherung der Datenbank (RDS) | `Snapshot` |
| Behalten, aber nicht bei missglücktem Anlegen | `RetainExceptOnCreate` |
| Niemand darf den Stack löschen | **Stack actions** → **Edit termination protection** → **Enable** → **Save** |

## Prüfen
Stack löschen. In S3 ist der Bucket noch da, unter EC2 → **Snapshots** liegt ein Snapshot.

## Typische Fehler
- Daten nach einem Update weg → `UpdateReplacePolicy` fehlte.
- `Snapshot` abgelehnt → S3 und DynamoDB können das nicht. `Retain` nehmen.
- Zeile wirkt nicht → sie gehört auf die Höhe von `Type`, nicht unter `Properties`.
- `already exists` beim nächsten Stack → alten Bucket [importieren](bestehende-ressource-importieren.md).

## Aufräumen
Bucket und Snapshot von Hand löschen. Sie kosten weiter.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Stack löschen](stack-loeschen.md) · [AWS: DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)
