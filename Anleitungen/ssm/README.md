[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Systems Manager (SSM)

Wofür: Server verwalten ohne SSH.

**Neu hier oder unbekannte Aufgabe? Zuerst: [Systems Manager (SSM) einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Private Datenbank vom eigenen PC erreichen, ohne offenen Port](aufgaben/private-datenbank-vom-eigenen-pc.md) | session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Systems Manager einfach erklärt](einfach-erklaert.md) | ssm, systems manager, parameter store, einfach erklärt, überblick, server verwalten, welches werkzeug, unbekannte aufgabe |
| [Automation Runbook ausführen](automation-runbook-ausfuehren.md) | runbook, automation, AWS-RestartEC2Instance, start-automation-execution, AutomationAssumeRole, instanz neu starten, abläufe automatisieren |
| [SSM für alle Instanzen ohne eigenes Instance Profile](default-host-management-einschalten.md) | default host management configuration, dhmc, ohne instance profile, fleet manager, update-service-setting, AWSSystemsManagerDefaultEC2InstanceManagementRole, imdsv2, managed instance |
| [Eigenes Command-Dokument schreiben](eigenes-command-dokument.md) | ssm dokument, command document, schemaVersion 2.2, aws:runShellScript, create-document, send-command, parameter, interpolationType, wiederverwendbares skript |
| [Fehlersuche: Instanz erscheint nicht in Systems Manager](fehlersuche-instanz-erscheint-nicht.md) | managed node, instanz fehlt, TargetNotConnected, connection lost, ssm agent offline, AmazonSSMManagedInstanceCore, ssmmessages, vpc endpoint, ssm-cli get-diagnostics |
| [Inventar einschalten: welche Software ist wo installiert?](inventory-einschalten.md) | inventory, inventar, AWS-GatherSoftwareInventory, installierte software, version, list-inventory-entries, get-inventory, association |
| [Wartungsfenster anlegen (Maintenance Window)](maintenance-window-anlegen.md) | wartungsfenster, maintenance window, zeitplan, patchen nachts, register-task, register-target, cutoff, duration, zeitzone, service role |
| [Parameter Store in CloudFormation und ECS verwenden](parameter-in-cloudformation-und-ecs.md) | resolve:ssm, ssm-secure, dynamic reference, AWS::SSM::Parameter::Value, ecs secrets, valueFrom, umgebungsvariable, execution role, ResourceInitializationError |
| [Instanzen patchen: zuerst prüfen, dann installieren](patch-manager-scan-und-installation.md) | patch, update, scan, install, AWS-RunPatchBaseline, patch baseline, missing patches, reboot, NoReboot, describe-instance-patch-states, compliance |
| [Port einer Instanz auf den eigenen PC holen (Port Forwarding)](port-forwarding-zur-instanz.md) | port forwarding, tunnel, AWS-StartPortForwardingSession, localhost, private instanz, rdp, webserver ohne öffentliche ip, start-session, SessionManagerPlugin is not found |
| [Befehl mit Run Command auf Instanzen ausführen](run-command-ausfuehren.md) | run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh |
| [Session-Manager-Sitzungen aufzeichnen (S3 und CloudWatch Logs)](session-logs-nach-s3-und-cloudwatch.md) | session logging, sitzung protokollieren, SSM-SessionManagerRunShell, preferences, audit, s3 logging, cloudwatch logging, wer hat was getippt |
| [Mit Session Manager auf eine Instanz statt SSH](session-manager-statt-ssh.md) | session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages |
| [Zustand immer wieder herstellen (State Manager)](state-manager-association.md) | association, state manager, regelmässig ausführen, zeitplan, create-association, cron, rate, tag target, soll-zustand, AWS-RunShellScript, start-associations-once |

## Dazu: SSM Parameter Store

| Anleitung | Stichwörter |
|---|---|
| [Parameter nach Pfad lesen, Versionen und Verlauf ansehen](../ssm-parameter-store/parameter-nach-pfad-lesen-und-versionen.md) | parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied |
| [Parameter als String und SecureString anlegen und lesen](../ssm-parameter-store/string-und-securestring-anlegen-und-lesen.md) | parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager |
