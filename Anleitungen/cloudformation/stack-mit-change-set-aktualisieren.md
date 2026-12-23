[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack mit einem Change Set aktualisieren

**Dienst:** CloudFormation · **Stichwörter:** change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete

## Ziel

Eine geänderte Vorlage oder neue Parameterwerte zuerst als Change Set ansehen (was wird hinzugefügt, geändert, ersetzt?) und erst dann ausführen.

## Voraussetzungen

Ein laufender Stack, z. B. `firma-reports-stack` aus [stack-aus-vorlage-erstellen.md](stack-aus-vorlage-erstellen.md). Eine geänderte Vorlage, z. B. `bucket-v2.yaml`: dieselbe Vorlage wie `bucket.yaml`, beim Bucket unter `Properties` ergänzt um eine Lifecycle-Regel:

```yaml
      LifecycleConfiguration:
        Rules:
          - Id: AlteVersionenLoeschen
            Status: Enabled
            NoncurrentVersionExpiration:
              NoncurrentDays: 30
```

## Schritte in der Konsole

1. CloudFormation → **Stacks** → Stack auswählen.
2. **Stack actions** → **Create a change set**.
3. Neue Vorlage: **Replace existing template** → **Upload a template file** → Datei wählen. Nur Parameter ändern: **Use existing template**. **Next**.
4. Auf **Specify stack details** einen Namen für das Change Set eingeben (z. B. `lifecycle-dazu`), Parameter prüfen oder ändern. **Next**.
5. **Configure stack options** übernehmen. Bei IAM-Ressourcen unter **Capabilities** **I acknowledge that CloudFormation might create IAM resources** ankreuzen. **Next**.
6. Prüfen, **Submit**.
7. Im Reiter **Changes** steht, was passieren wird. Status zuerst `CREATE_PENDING`, dann `CREATE_COMPLETE`. Bei Eigenschaftsänderungen zeigt **View details** die Details.
8. Wenn alles passt: **Execute change set**.

## Schritte mit der CLI

```bash
STACK=firma-reports-stack
CS=lifecycle-dazu

# 1. Change Set mit neuer Vorlage anlegen
aws cloudformation create-change-set \
  --stack-name "$STACK" \
  --change-set-name "$CS" \
  --template-body file://bucket-v2.yaml
# Bei IAM-Ressourcen: --capabilities CAPABILITY_IAM

# 2. Warten, bis es berechnet ist
aws cloudformation wait change-set-create-complete --stack-name "$STACK" --change-set-name "$CS"

# 3. Ansehen: was passiert mit welcher Ressource?
aws cloudformation describe-change-set --stack-name "$STACK" --change-set-name "$CS" \
  --query 'Changes[].ResourceChange.[Action,LogicalResourceId,ResourceType,Replacement]' --output table

# 4. Ausfuehren und warten
aws cloudformation execute-change-set --stack-name "$STACK" --change-set-name "$CS"
aws cloudformation wait stack-update-complete --stack-name "$STACK"
```

Nur einen Parameter ändern, Vorlage gleich lassen (Beispiel für die Vorlage aus [vorlage-mit-parametern-und-outputs.md](vorlage-mit-parametern-und-outputs.md)):

```bash
aws cloudformation create-change-set \
  --stack-name "$STACK" \
  --change-set-name umgebung-prod \
  --use-previous-template \
  --parameters \
    ParameterKey=Umgebung,ParameterValue=prod \
    ParameterKey=VpcId,UsePreviousValue=true \
    ParameterKey=BucketName,UsePreviousValue=true \
    ParameterKey=AdminCidr,UsePreviousValue=true
```

Jeden Parameter, den du nicht änderst, mit `UsePreviousValue=true` angeben. Sonst nimmt CloudFormation laut CLI-Hilfe den Default aus der Vorlage.

## Prüfen, ob es geht

Werte aus `describe-change-set` laut CLI-Hilfe:

- `Action`: `Add` (neu), `Modify` (ändern), `Remove` (löschen), dazu `Import`, `Dynamic`, `SyncWithActual`.
- `Replacement` (nur bei `Modify`): `True` heisst, die Ressource wird neu erstellt und die alte gelöscht. `Conditional` heisst, es kann dazu kommen. `False` heisst Änderung an Ort und Stelle.

Nach dem Ausführen:

```bash
aws cloudformation describe-stacks --stack-name "$STACK" --query 'Stacks[0].StackStatus'
# erwartet: "UPDATE_COMPLETE"

aws s3api get-bucket-lifecycle-configuration --bucket firma-reports
# erwartet: Regel AlteVersionenLoeschen
```

## Typische Fehler

- Change Set hat Status `FAILED` → Grund in `StatusReason` (CLI) bzw. **Status** (Konsole) lesen. Häufig: keine Änderung erkannt. Änderungen nur an `DeletionPolicy`, `Outputs` oder `Conditions` zählen laut AWS nicht als Update → zusätzlich etwas an einer Ressource ändern, z. B. ein `Metadata`-Attribut.
- `Replacement: True` bei einer Ressource mit festem Namen (z. B. `BucketName`) → laut AWS legt CloudFormation beim Ersetzen zuerst die neue Ressource an und löscht dann die alte. Mit festem Namen kann das scheitern, weil der Name noch belegt ist → Namen nicht ändern oder festen Namen weglassen. Bei Datenbanken und Buckets prüfen, ob Daten verloren gehen.
- Parameter springen auf den Default zurück → bei `--use-previous-template` nicht alle Parameter mit `UsePreviousValue=true` angegeben.
- `ExecutionStatus` ist `OBSOLETE` → der Stack wurde inzwischen anders aktualisiert → Change Set neu anlegen.
- Update scheitert, Stack geht in `UPDATE_ROLLBACK_COMPLETE` → Reiter **Events**: erste Zeile mit `UPDATE_FAILED` lesen, Vorlage korrigieren, neues Change Set.

## Aufräumen

Nicht ausgeführte Change Sets löschen:

```bash
aws cloudformation list-change-sets --stack-name "$STACK" --query 'Summaries[].[ChangeSetName,Status,ExecutionStatus]'
aws cloudformation delete-change-set --stack-name "$STACK" --change-set-name umgebung-prod
```

Ganzer Stack: [stack-loeschen.md](stack-loeschen.md).

## Passende Policys

- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
- [../../Policy/s3/s3-lifecycle-regel.md](../../Policy/s3/s3-lifecycle-regel.md)
