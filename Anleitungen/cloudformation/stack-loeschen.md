[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack löschen, auch wenn es hängt (DELETE_FAILED)

**Dienst:** CloudFormation · **Stichwörter:** delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete

## Ziel

Einen Stack samt seinen Ressourcen löschen. Wissen, was zu tun ist, wenn das Löschen scheitert, und wie man einzelne Ressourcen bewusst behält.

## Voraussetzungen

Vorher sichern, was gebraucht wird (Daten im Bucket, Snapshots von Datenbanken). Beim Löschen eines Stacks löscht CloudFormation alle Ressourcen darin, ausser denen mit `DeletionPolicy: Retain`.

Prüfen, ob ein anderer Stack Exporte dieses Stacks importiert:

```bash
aws cloudformation list-exports --query 'Exports[].[Name,ExportingStackId]' --output table
aws cloudformation list-imports --export-name firma-reports-stack-BucketName
```

## Schritte in der Konsole

1. CloudFormation → **Stacks**, Region prüfen, Stack auswählen.
2. **Delete**, bestätigen mit **Delete**. Status wird `DELETE_IN_PROGRESS`, am Ende `DELETE_COMPLETE`. Gelöschte Stacks sind in der Liste ausgeblendet, sichtbar über den Statusfilter **Deleted**.
3. Endet der Stack in `DELETE_FAILED`: Stack auswählen, **Retry delete**:
   - **Delete this stack but retain resources**: die Ressourcen wählen, die sich nicht löschen liessen und bleiben sollen.
   - **Force delete this entire stack**: alle Ressourcen, die sich nicht löschen liessen, bleiben stehen.
   Danach **Delete**. Behaltene Ressourcen haben im Reiter **Resources** des gelöschten Stacks den Status `DELETE_SKIPPED`. Sie musst du selbst im jeweiligen Dienst löschen.

## Schritte mit der CLI

```bash
STACK=firma-reports-stack

# 1. Buckets im Stack zuerst leeren (S3 loescht keine vollen Buckets)
aws s3 rm s3://firma-reports --recursive
# Bei Versioning bleiben alte Versionen und Delete Marker; die muessen auch weg
# (in der S3-Konsole: Bucket → Empty).

# 2. Stack loeschen und warten
aws cloudformation delete-stack --stack-name "$STACK"
aws cloudformation wait stack-delete-complete --stack-name "$STACK"

# 3. Falls DELETE_FAILED: welche Ressource und warum?
aws cloudformation describe-stack-events --stack-name "$STACK" \
  --query "StackEvents[?ResourceStatus=='DELETE_FAILED'].[LogicalResourceId,ResourceStatusReason]" --output table

# 4a. Erneut loeschen und die haengende Ressource behalten (logische ID aus Schritt 3)
aws cloudformation delete-stack --stack-name "$STACK" --retain-resources ReportBucket

# 4b. Oder alles erzwingen: was sich nicht loeschen laesst, bleibt stehen
aws cloudformation delete-stack --stack-name "$STACK" --deletion-mode FORCE_DELETE_STACK
```

Termination protection verhindert das Löschen. Ausschalten:

```bash
aws cloudformation update-termination-protection --no-enable-termination-protection --stack-name "$STACK"
```

Ressource bewusst behalten, schon in der Vorlage:

```yaml
Resources:
  ReportBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    UpdateReplacePolicy: Retain
    Properties:
      BucketName: firma-reports
```

## Prüfen, ob es geht

```bash
aws cloudformation describe-stacks --stack-name firma-reports-stack
# erwartet: Fehlermeldung, dass der Stack nicht existiert → Stack ist weg

aws cloudformation list-stacks --stack-status-filter DELETE_COMPLETE \
  --query "StackSummaries[?StackName=='firma-reports-stack'].[StackName,DeletionTime]"
```

Danach prüfen, dass keine Ressourcen übrig sind, die Geld kosten (behaltene Ressourcen, Ressourcen mit `DeletionPolicy: Retain`).

## Typische Fehler

- `DELETE_FAILED` beim Bucket → Bucket nicht leer (auch alte Versionen zählen) → Bucket leeren, dann nochmals löschen, oder mit `--retain-resources` behalten.
- `DELETE_FAILED` bei einer Security Group → sie hängt noch an einer Instanz oder einem anderen Objekt ausserhalb des Stacks → das zuerst lösen.
- Löschen wird sofort abgelehnt, Stack bleibt unverändert → Termination protection ist an → ausschalten.
- Löschen scheitert wegen Export → ein anderer Stack importiert einen Output → den importierenden Stack zuerst löschen.
- `--retain-resources` wird abgelehnt → laut CLI-Hilfe geht das nur bei Stacks im Status `DELETE_FAILED` → zuerst normal löschen.
- Stack weg, Kosten laufen weiter → Ressourcen mit `DeletionPolicy: Retain` oder behaltene Ressourcen von Hand löschen.
- Löschen scheitert wegen fehlender Rechte → wer löscht, braucht laut AWS neben CloudFormation-Rechten auch die Rechte der Dienste (S3, EC2 ...).

## Aufräumen

Das ist das Aufräumen. Reihenfolge bei mehreren Stacks: zuerst die Stacks, die Exporte importieren, dann die Stacks, die sie exportieren (z. B. App-Stack vor Netzwerk-Stack).

## Passende Policys

- [../../Policy/s3/s3-loeschen-verbieten.md](../../Policy/s3/s3-loeschen-verbieten.md)
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
