[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudFormation

Wofür: Infrastruktur als Vorlage.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Webserver mit einer Vorlage aufbauen (CloudFormation)](aufgaben/webserver-als-vorlage.md) | template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Drift eines Stacks erkennen](drift-erkennen.md) | drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions |
| [Stack aus einer Vorlage erstellen (Beispiel: privater S3-Bucket)](stack-aus-vorlage-erstellen.md) | cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs |
| [Stack löschen, auch wenn es hängt (DELETE_FAILED)](stack-loeschen.md) | delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete |
| [Stack mit einem Change Set aktualisieren](stack-mit-change-set-aktualisieren.md) | change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete |
| [Vorlage mit Parameters, Conditions und Outputs schreiben](vorlage-mit-parametern-und-outputs.md) | cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname |
