[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudFormation

Wofür: Infrastruktur als Vorlage.

**Neu hier oder unbekannte Aufgabe? Zuerst: [CloudFormation einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Webserver mit einer Vorlage aufbauen (CloudFormation)](aufgaben/webserver-als-vorlage.md) | template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [CloudFormation einfach erklärt](einfach-erklaert.md) | cloudformation, einfach erklärt, überblick, infrastructure as code, vorlage lesen, unbekannte aufgabe |
| [Eine Vorlage für Test und Produktion (Conditions und Mappings)](bedingungen-und-mappings.md) | conditions, mappings, Fn::If, Fn::FindInMap, Fn::Equals, AWS::NoValue, umgebung, test, prod, parameter, instanztyp |
| [Von Hand angelegte Ressource in einen Stack übernehmen](bestehende-ressource-importieren.md) | resource import, importieren, change set type import, resources-to-import, bestehende ressource, IMPORT_COMPLETE, already exists, DeletionPolicy |
| [Stack wartet, bis der Webserver wirklich läuft (cfn-init, CreationPolicy)](cfn-init-und-creation-policy.md) | cfn-init, cfn-signal, CreationPolicy, ResourceSignal, user data, AWS::CloudFormation::Init, Failed to receive 1 resource signal(s), timeout, webserver |
| [Daten behalten, wenn der Stack gelöscht wird (DeletionPolicy)](deletion-policy-daten-behalten.md) | DeletionPolicy, UpdateReplacePolicy, Retain, Snapshot, RetainExceptOnCreate, termination protection, löschschutz, daten behalten, rds, s3, dynamodb |
| [Drift eines Stacks erkennen](drift-erkennen.md) | drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions |
| [Werte zwischen Stacks weitergeben (Export und ImportValue)](exports-und-imports-zwischen-stacks.md) | export, Fn::ImportValue, outputs, cross stack reference, list-exports, list-imports, cannot be deleted as it is in use, netzwerk stack |
| [Fehlersuche: Stack macht Rollback](fehlersuche-rollback.md) | ROLLBACK_COMPLETE, ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_FAILED, CREATE_FAILED, DELETE_FAILED, Resource creation cancelled, continue-update-rollback, disable-rollback, stack failure options, InsufficientCapabilities |
| [Lambda-Funktion mit eigener Rolle als Vorlage](lambda-mit-rolle-als-vorlage.md) | lambda vorlage, AWS::Lambda::Function, AWS::IAM::Role, ZipFile, inline code, CAPABILITY_IAM, InsufficientCapabilitiesException, umgebungsvariable, log group |
| [Nested Stacks: grosse Vorlage aufteilen](nested-stacks.md) | nested stack, AWS::CloudFormation::Stack, TemplateURL, package, root stack, CAPABILITY_AUTO_EXPAND, verschachtelt, modul |
| [S3-Bucket mit Bucket Policy als Vorlage](s3-bucket-mit-policy-als-vorlage.md) | bucket vorlage, AWS::S3::Bucket, AWS::S3::BucketPolicy, https erzwingen, versioning, lifecycle, verschlüsselung, public access block, template |
| [Stack aus einer Vorlage erstellen (Beispiel: privater S3-Bucket)](stack-aus-vorlage-erstellen.md) | cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs |
| [Stack löschen, auch wenn es hängt (DELETE_FAILED)](stack-loeschen.md) | delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete |
| [Stack mit einem Change Set aktualisieren](stack-mit-change-set-aktualisieren.md) | change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete |
| [Vorlage mit Parameters, Conditions und Outputs schreiben](vorlage-mit-parametern-und-outputs.md) | cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname |
| [VPC mit öffentlichen und privaten Subnetzen als Vorlage](vpc-als-vorlage.md) | vpc vorlage, template, subnetz, internet gateway, nat gateway, route table, zwei az, Fn::GetAZs, Fn::Cidr, yaml |
