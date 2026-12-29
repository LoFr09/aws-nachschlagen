[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# EC2 einfach erklärt

**Dienst:** EC2 · **Stichwörter:** ec2, ebs, einfach erklärt, überblick, server, instanz, festplatte, welcher weg, unbekannte aufgabe

## Ziel
EC2 ist wie ein gemieteter Computer, der bei AWS steht. Du wählst Grösse, Programme und wer hinein darf.

## Wörter
| Wort | Heisst |
|---|---|
| Instanz | ein Server |
| AMI | Abbild, aus dem er startet |
| Security Group | Firewall des Servers |
| User Data | Skript beim ersten Start |
| EBS-Volume | Festplatte |
| Snapshot | Sicherung der Festplatte |
| Rolle | Rechte für den Server |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Webseite auf einem Server | [Webserver](webserver-mit-user-data-und-imdsv2.md) |
| Server ohne Internet | [Privates Subnetz](webserver-im-privaten-subnetz-ohne-internet.md) |
| nur bestimmte Ports offen | [Security Group](security-group-webserver-ohne-ssh.md) |
| anmelden ohne SSH | [Session Manager](../ssm/session-manager-statt-ssh.md) |
| Server darf auf S3 zugreifen | [Rolle](../iam/rolle-fuer-ec2-mit-instance-profile.md) |
| Adresse bleibt immer gleich | [Elastic IP](elastic-ip-zuweisen.md) |
| Server kopieren | [AMI](ami-aus-instanz-erstellen.md) |
| viele gleiche Server | [Vorlage](launch-template-anlegen.md) |
| Windows | [RDP](windows-instanz-mit-rdp.md) |
| mehr Leistung | [Instanztyp ändern](instanztyp-aendern.md) |
| zusätzliche Festplatte (EBS) | [Volume](../ebs/volume-anlegen-anhaengen-mounten.md), [vergrössern](../ebs/volume-vergroessern.md), [sichern](../ebs/snapshot-erstellen-und-wiederherstellen.md) |
| nachts ausschalten | [Zeitplan](../eventbridge/ec2-abends-stoppen-morgens-starten.md) |
| günstig, Unterbruch ist egal | [Spot](../auto-scaling/mixed-instances-mit-spot.md) |

## Neue Aufgabe? So gehst du vor
1. Aufschreiben: Netz, Ports, Rolle, Skript.
2. Zuerst Netz, Firewall und Rolle bauen, dann den Server.
3. Vor **Launch instance** alles mit der Aufgabe vergleichen.

## Prüfen
Instanz ist `Running`, Status Checks sind bestanden, die Seite öffnet sich.

## Typische Fehler
- Seite lädt endlos → Firewall, öffentliche IP oder Route fehlt.
- Skript geändert, nichts passiert → Neue Instanz starten.
- SSH geht nicht → [Der Reihe nach prüfen](aufgaben/ssh-geht-nicht.md).
- Webserver fehlt → [Skript prüfen](user-data-fehler-finden.md).
