[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EC2

Wofür: virtuelle Server.

**Neu hier oder unbekannte Aufgabe? Zuerst: [EC2 einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Defekte Instanz: SSH geht nicht mehr](aufgaben/ssh-geht-nicht.md) | fehlersuche, troubleshooting, ssh, port 22, connection timed out, permission denied, connection refused, instanz gestoppt, security group, meine ip, öffentliche ip, route table, network acl |
| [Webserver auf EC2, öffentlich erreichbar, ohne SSH](../ablaeufe/webserver-ec2-oeffentlich.md) | ec2, webserver, httpd, apache, user data, benutzerdaten, instance-id, statusseite, port 80, kein ssh, port 22 zu, öffentliche ip, amazon linux 2023 |
| [Eigene VPC mit öffentlicher und privater Instanz](../ablaeufe/vpc-oeffentliche-und-private-instanz.md) | vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [EC2 einfach erklärt](einfach-erklaert.md) | ec2, ebs, einfach erklärt, überblick, server, instanz, festplatte, welcher weg, unbekannte aufgabe |
| [Eigenes AMI aus einer Instanz erstellen und davon starten](ami-aus-instanz-erstellen.md) | ami, image, golden image, create-image, eigenes abbild, no-reboot, deregister, snapshot, owners self, vorlage, launch template ami |
| [Elastic IP anlegen und einer Instanz zuweisen](elastic-ip-zuweisen.md) | elastic ip, eip, feste ip, statische ip, allocate-address, associate-address, release-address, öffentliche ip bleibt, kosten |
| [IMDSv2: Metadaten mit Token abfragen (Instance-ID, AZ, IP)](imdsv2-metadaten-mit-token-abfragen.md) | imdsv2, imds, instance metadata, metadaten, token, put, 169.254.169.254, instance-id, http-tokens required, 401 unauthorized, curl, hop limit |
| [Status Checks lesen und Instanz automatisch wiederherstellen](instanz-mit-status-checks-und-auto-recovery.md) | status check, system status, instance status, StatusCheckFailed_System, auto recovery, recover, ec2:recover, impaired, cloudwatch alarm, selbstheilung, einzelne instanz |
| [Instanztyp einer EC2-Instanz ändern](instanztyp-aendern.md) | instanztyp ändern, resize, change instance type, vertikal skalieren, t3.micro, t3.small, stop start, modify-instance-attribute, architektur, x86_64, arm64 |
| [Key Pair anlegen, importieren und löschen](key-pair-anlegen.md) | key pair, schlüsselpaar, ssh key, pem, ppk, rsa, ed25519, create-key-pair, import-key-pair, private key, chmod 400 |
| [Launch Template für einen Webserver anlegen und neue Version erstellen](launch-template-anlegen.md) | launch template, startvorlage, version, default version, $latest, user data base64, auto scaling, security group im template, imdsv2, create-launch-template |
| [Security Group für einen Webserver ohne SSH anlegen](security-group-webserver-ohne-ssh.md) | security group, sg, port 80, port 443, kein ssh, port 22, inbound, eingehend, firewall, source group, alb, webserver |
| [Instanz gegen Löschen und Stoppen schützen](termination-protection-und-stop-schutz.md) | termination protection, stop protection, löschschutz, stoppschutz, disableApiTermination, disableApiStop, instanz lässt sich nicht löschen |
| [User Data läuft nicht: Fehler im Startskript finden](user-data-fehler-finden.md) | user data, benutzerdaten, startskript, cloud-init, cloud-init-output.log, cloud-init status, skript läuft nicht, get-console-output, system log, dnf fehlgeschlagen, base64 |
| [Webserver im privaten Subnetz ohne Internet (Python statt httpd)](webserver-im-privaten-subnetz-ohne-internet.md) | privates subnetz, private subnet, kein internet, ohne nat, ohne öffentliche ip, user data, python, http.server, httpd fehlt, dnf scheitert, curl error 28, timeout, unable to find a match, systemd, get-console-output, systemlog, nur aus der vpc erreichbar |
| [Webserver mit User Data starten, der seine Instance-ID zeigt](webserver-mit-user-data-und-imdsv2.md) | ec2, run-instances, user data, benutzerdaten, webserver, apache, httpd, dnf, amazon linux 2023, instance-id, imdsv2, kein key pair, öffentliche ip, startseite |
| [Windows-Instanz starten und mit RDP verbinden](windows-instanz-mit-rdp.md) | windows server, rdp, remote desktop, port 3389, administrator passwort, get-password-data, key pair rsa, mstsc, remmina, decrypt password |

## Dazu: EBS

| Anleitung | Stichwörter |
|---|---|
| [EBS-Snapshot erstellen und daraus ein Volume wiederherstellen](../ebs/snapshot-erstellen-und-wiederherstellen.md) | ebs, snapshot, backup, sicherung, create-snapshot, wiederherstellen, restore, volume aus snapshot, andere az, delete-snapshot |
| [EBS-Volume anlegen, anhängen, formatieren und mounten](../ebs/volume-anlegen-anhaengen-mounten.md) | ebs, volume, datenträger, attach-volume, mkfs, xfs, mount, fstab, uuid, nofail, lsblk, nvme, /data, gleiche az |
| [EBS-Volume vergrössern und Dateisystem erweitern](../ebs/volume-vergroessern.md) | ebs, volume vergrössern, resize, modify-volume, elastic volumes, growpart, xfs_growfs, resize2fs, partition, optimizing, speicher voll, root volume |
