[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Von Hand angelegte Ressource in einen Stack übernehmen

**Dienst:** CloudFormation, S3 · **Stichwörter:** resource import, importieren, change set type import, resources-to-import, bestehende ressource, IMPORT_COMPLETE, already exists, DeletionPolicy

## Ziel
Ein Bucket wurde von Hand angelegt. Danach gehört er zu einem Stack. Er wird nicht neu gebaut und nicht geleert.

## Voraussetzungen
Der Bucket existiert und gehört zu keinem anderen Stack.

## Schritte in der Konsole
1. Als `import.yaml` speichern, Bucket-Namen anpassen. `DeletionPolicy` ist Pflicht:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Resources:
     Archiv:
       Type: AWS::S3::Bucket
       DeletionPolicy: Retain
       Properties:
         BucketName: firma-archiv-111122223333
   ```
2. CloudFormation → **Create stack** → **With existing resources (import resources)** → **Next**.
3. **Upload a template file** → `import.yaml` → **Next**.
4. **Identifier value:** Name des Buckets → **Next**.
5. Stack name `archiv` → **Next**.
6. **Import resources**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| In einen bestehenden Stack | **Stack actions** → **Import resources into stack**. Ganze alte Vorlage plus neue Ressource hochladen |
| Tabelle statt Bucket | `AWS::DynamoDB::Table`, Identifier ist der Tabellenname |
| Vorlage aus Bestehendem erzeugen lassen | **IaC generator** im Menü links |

## Prüfen
1. Der Stack steht auf `IMPORT_COMPLETE`.
2. [Drift prüfen](drift-erkennen.md): Es muss **IN_SYNC** stehen.

## Typische Fehler
- Meldung zu `DeletionPolicy` → bei jeder importierten Ressource setzen.
- Gehört schon zu einem Stack → dort `DeletionPolicy: Retain` setzen und aktualisieren. Dann aus jener Vorlage entfernen und nochmals aktualisieren.
- Fehler wegen anderer Änderungen → beim Import sonst nichts ändern, auch keine Outputs.
- **MODIFIED** beim Drift → Vorlage an die Wirklichkeit anpassen.

## Aufräumen
Stack löschen. Der Bucket bleibt wegen `Retain` stehen und kostet weiter.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [DeletionPolicy](deletion-policy-daten-behalten.md) · AWS: [Importieren](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/import-resources-manually.html), [in bestehenden Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import-existing-stack.html)
