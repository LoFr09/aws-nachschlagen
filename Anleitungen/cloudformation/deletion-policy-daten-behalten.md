[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Daten behalten, wenn der Stack gelöscht wird (DeletionPolicy)

**Dienst:** CloudFormation · **Stichwörter:** DeletionPolicy, UpdateReplacePolicy, Retain, Snapshot, RetainExceptOnCreate, termination protection, löschschutz, daten behalten, rds, s3, dynamodb

## Ziel
Beim Löschen des Stacks bleibt der Bucket erhalten, und vom Volume entsteht ein Snapshot.

## Voraussetzungen
Keine.

| Wert | Wirkung |
|---|---|
| `Delete` | wird gelöscht (Voreinstellung bei den meisten Ressourcen) |
| `Retain` | bleibt stehen, gehört danach zu keinem Stack |
| `Snapshot` | letzter Snapshot, dann gelöscht (z. B. EBS, RDS) |
| `RetainExceptOnCreate` | wie `Retain`, aber bei missglücktem Anlegen gelöscht |

`DeletionPolicy` gilt beim Löschen, `UpdateReplacePolicy` beim **Ersetzen** durch ein Update. Immer beide setzen.

## Schritte in der Konsole
1. Vorlage unten als `daten.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `daten.yaml` → **Next**.
3. Stack name `daten` → **Next** → **Next** → **Submit**.
4. Löschschutz für den ganzen Stack: Stack öffnen → **Stack actions** → **Edit termination protection** → **Enable** → **Save**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
cat > daten.yaml <<'EOF'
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
Outputs:
  BucketName:
    Value: !Ref Archiv
  VolumeId:
    Value: !Ref Volume
EOF
aws cloudformation deploy --stack-name daten --template-file daten.yaml

# Löschschutz für den ganzen Stack
aws cloudformation update-termination-protection --stack-name daten \
  --enable-termination-protection
```

## Prüfen, ob es geht
```bash
BUCKET=$(aws cloudformation describe-stacks --stack-name daten \
  --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" --output text)
VOLUME=$(aws cloudformation describe-stacks --stack-name daten \
  --query "Stacks[0].Outputs[?OutputKey=='VolumeId'].OutputValue" --output text)

# Löschen wird abgelehnt
aws cloudformation delete-stack --stack-name daten

# Schutz weg, dann löschen
aws cloudformation update-termination-protection --stack-name daten \
  --no-enable-termination-protection
aws cloudformation delete-stack --stack-name daten
aws cloudformation wait stack-delete-complete --stack-name daten

aws s3api head-bucket --bucket $BUCKET && echo "Bucket noch da"
aws ec2 describe-snapshots --owner-ids self --filters Name=volume-id,Values=$VOLUME \
  --query 'Snapshots[].[SnapshotId,State]'
```
Erwartet: zuerst eine Fehlermeldung mit `TerminationProtection`, am Schluss `Bucket noch da` und ein Snapshot.

## Typische Fehler
- Daten nach einem Update weg → `UpdateReplacePolicy` fehlte.
- `Snapshot` wird abgelehnt → nicht jede Ressource kann das. S3 und DynamoDB brauchen `Retain`.
- Neuer Stack meldet `already exists` → der behaltene Bucket hat einen festen Namen. [Importieren](bestehende-ressource-importieren.md).
- Kosten laufen weiter → behaltene Ressourcen und Snapshots von Hand löschen.
- `DeletionPolicy` unter `Properties` geschrieben → gehört auf die Höhe von `Type`.

## Aufräumen
```bash
aws s3api delete-bucket --bucket $BUCKET
SNAP=$(aws ec2 describe-snapshots --owner-ids self \
  --filters Name=volume-id,Values=$VOLUME --query 'Snapshots[0].SnapshotId' --output text)
aws ec2 delete-snapshot --snapshot-id $SNAP
```

## Mehr dazu
- AWS: [DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html), [UpdateReplacePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatereplacepolicy.html)
- [Stack löschen](stack-loeschen.md)
