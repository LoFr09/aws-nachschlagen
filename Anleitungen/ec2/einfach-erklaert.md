[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EC2 einfach erklärt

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
| Webseite auf einem Server | [Webserver mit Startskript (User Data)](webserver-mit-startskript-user-data.md) |
| Server ohne Internet | [Webserver ohne Internet im privaten Netz](webserver-ohne-internet-im-privaten-netz.md) |
| nur bestimmte Ports offen | [Firewall für einen Webserver (Security Group)](firewall-fuer-einen-webserver-security-group.md) |
| anmelden ohne SSH | [Auf den Server ohne SSH (Session Manager)](../ssm/auf-den-server-ohne-ssh-session-manager.md) |
| Server darf auf S3 zugreifen | [Server darf auf AWS zugreifen (Rolle für EC2)](../iam/server-darf-auf-aws-zugreifen-rolle-fuer-ec2.md) |
| Adresse bleibt immer gleich | [Feste IP-Adresse für einen Server (Elastic IP)](feste-ip-adresse-fuer-einen-server-elastic-ip.md) |
| Server kopieren | [Server kopieren (eigenes AMI)](server-kopieren-eigenes-ami.md) |
| viele gleiche Server | [Vorlage für neue Server (Launch Template)](vorlage-fuer-neue-server-launch-template.md) |
| Windows | [Windows-Server starten und verbinden (RDP)](windows-server-starten-und-verbinden-rdp.md) |
| mehr Leistung | [Server grösser oder kleiner machen (Instanztyp)](server-groesser-oder-kleiner-machen-instanztyp.md) |
| zusätzliche Festplatte (EBS) | [Zweite Festplatte an einen Server hängen (EBS)](../ebs/zweite-festplatte-an-einen-server-haengen-ebs.md), [Festplatte vergrössern (EBS)](../ebs/festplatte-vergroessern-ebs.md), [Festplatte sichern und wiederherstellen (Snapshot)](../ebs/festplatte-sichern-und-wiederherstellen-snapshot.md) |
| nachts ausschalten | [Server abends aus, morgens ein](../eventbridge/server-abends-aus-morgens-ein.md) |
| günstig, Unterbruch ist egal | [Geld sparen mit Spot-Servern](../auto-scaling/geld-sparen-mit-spot-servern.md) |

## Neue Aufgabe? So gehst du vor
1. Aufschreiben: Netz, Ports, Rolle, Skript.
2. Zuerst Netz, Firewall und Rolle bauen, dann den Server.
3. Vor **Launch instance** alles mit der Aufgabe vergleichen.

## Prüfen
Instanz ist `Running`, Status Checks sind bestanden, die Seite öffnet sich.

## Typische Fehler
- Seite lädt endlos → Firewall, öffentliche IP oder Route fehlt.
- Skript geändert, nichts passiert → Neue Instanz starten.
- SSH geht nicht → [Der Reihe nach prüfen](aufgaben/ssh-geht-nicht-mehr.md).
- Webserver fehlt → [Skript prüfen](hilfe-startskript-laeuft-nicht-user-data.md).

---

**Dienst:** EC2 · **Stichwörter:** ec2, ebs, einfach erklärt, überblick, server, instanz, festplatte, welcher weg, unbekannte aufgabe
