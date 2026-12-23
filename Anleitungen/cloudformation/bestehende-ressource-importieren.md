[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Von Hand angelegte Ressource in einen Stack übernehmen

**Dienst:** CloudFormation, S3 · **Stichwörter:** resource import, importieren, change set type import, resources-to-import, bestehende ressource, IMPORT_COMPLETE, already exists, DeletionPolicy

## Ziel
Ein von Hand erstellter Bucket gehört danach zum Stack `archiv`. Er wird dabei weder neu angelegt noch geleert.

## Voraussetzungen
- Ressource existiert und gehört zu keinem anderen Stack.
- Jede importierte Ressource braucht in der Vorlage eine `DeletionPolicy`.
- Die Vorlage beschreibt die Ressource so, wie sie wirklich ist.

## Schritte in der Konsole
1. `import.yaml` (unten) speichern, `${BUCKET}` durch den Bucket-Namen ersetzen.
2. CloudFormation → **Create stack** → **With existing resources (import resources)**.
   Bestehender Stack: **Stack actions** → **Import resources into stack**.
3. **Next** → **Upload a template file** → `import.yaml` → **Next**.
4. **Identifier value:** Name des Buckets → **Next**.
5. Stack name `archiv` → **Next**.
6. **Import resources**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=firma-archiv-$KONTO

# Zum Üben: Bucket von Hand anlegen
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

# 1. Vorlage mit DeletionPolicy
cat > import.yaml <<EOF
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  Archiv:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    Properties:
      BucketName: ${BUCKET}
EOF

# 2. Welche echte Ressource gehört zu welchem Namen?
cat > import.json <<EOF
[
  {
    "ResourceType": "AWS::S3::Bucket",
    "LogicalResourceId": "Archiv",
    "ResourceIdentifier": { "BucketName": "${BUCKET}" }
  }
]
EOF

# 3. Change Set vom Typ IMPORT, ansehen, ausführen
aws cloudformation create-change-set --stack-name archiv \
  --change-set-name uebernehmen --change-set-type IMPORT \
  --resources-to-import file://import.json --template-body file://import.yaml
aws cloudformation wait change-set-create-complete \
  --stack-name archiv --change-set-name uebernehmen
aws cloudformation describe-change-set --stack-name archiv \
  --change-set-name uebernehmen \
  --query 'Changes[].ResourceChange.[Action,LogicalResourceId,PhysicalResourceId]'
aws cloudformation execute-change-set --stack-name archiv --change-set-name uebernehmen
aws cloudformation wait stack-import-complete --stack-name archiv
```
Bei einem bestehenden Stack: die **ganze** bisherige Vorlage plus die neue Ressource angeben, sonst nichts ändern.

## Prüfen, ob es geht
```bash
aws cloudformation describe-stacks --stack-name archiv --query 'Stacks[0].StackStatus'

DRIFT=$(aws cloudformation detect-stack-drift --stack-name archiv \
  --query StackDriftDetectionId --output text)
sleep 15
aws cloudformation describe-stack-drift-detection-status \
  --stack-drift-detection-id $DRIFT --query '[DetectionStatus,StackDriftStatus]'
```
Erwartet: `IMPORT_COMPLETE`, dann `DETECTION_COMPLETE` und `IN_SYNC`.

## Typische Fehler
- Meldung zu fehlender `DeletionPolicy` → bei jeder importierten Ressource setzen.
- Ressource gehört schon zu einem Stack → dort `DeletionPolicy: Retain` setzen, ausrollen, dann aus der Vorlage entfernen.
- Fehler wegen anderer Änderungen → beim Import nichts anderes ändern, auch keine Outputs.
- `StackDriftStatus` = `DRIFTED` → Vorlage an die Wirklichkeit anpassen: [Drift erkennen](drift-erkennen.md).
- Welcher Identifier? → `aws cloudformation get-template-summary --template-body file://import.yaml --query ResourceIdentifierSummaries`.

## Aufräumen
```bash
aws cloudformation delete-stack --stack-name archiv
aws cloudformation wait stack-delete-complete --stack-name archiv
# Der Bucket bleibt wegen Retain stehen. Nur löschen, wenn er zum Üben war.
aws s3api delete-bucket --bucket $BUCKET
```

## Mehr dazu
- AWS: [Ressourcen importieren](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/import-resources-manually.html), [in bestehenden Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import-existing-stack.html)
- [DeletionPolicy](deletion-policy-daten-behalten.md)
