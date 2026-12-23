[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Systems Manager (SSM)

Wofür: Server verwalten ohne SSH.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Private Datenbank vom eigenen PC erreichen, ohne offenen Port](aufgaben/private-datenbank-vom-eigenen-pc.md) | session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Befehl mit Run Command auf Instanzen ausführen](run-command-ausfuehren.md) | run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh |
| [Mit Session Manager auf eine Instanz statt SSH](session-manager-statt-ssh.md) | session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages |

## Dazu: SSM Parameter Store

| Anleitung | Stichwörter |
|---|---|
| [Parameter nach Pfad lesen, Versionen und Verlauf ansehen](../ssm-parameter-store/parameter-nach-pfad-lesen-und-versionen.md) | parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied |
| [Parameter als String und SecureString anlegen und lesen](../ssm-parameter-store/string-und-securestring-anlegen-und-lesen.md) | parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager |
