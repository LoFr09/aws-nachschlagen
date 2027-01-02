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
| Webseite auf einem Server | [Webserver starten](webserver-starten.md) |
| Server ohne Internet | [Privater Webserver](privater-webserver.md) |
| nur bestimmte Ports offen | [Firewall](firewall.md) |
| anmelden ohne SSH | [Session Manager](../ssm/session-manager.md) |
| Server darf auf S3 zugreifen | [EC2 Rolle](../iam/ec2-rolle.md) |
| Adresse bleibt immer gleich | [Feste IP](feste-ip.md) |
| Server kopieren | [Server kopieren](server-kopieren.md) |
| viele gleiche Server | [Launch Template](launch-template.md) |
| Windows | [Windows Server](windows-server.md) |
| mehr Leistung | [Instanztyp ändern](instanztyp-aendern.md) |
| zusätzliche Festplatte (EBS) | [Zweite Disk](../ebs/zweite-disk.md), [Disk vergrössern](../ebs/disk-vergroessern.md), [Snapshot](../ebs/snapshot.md) |
| nachts ausschalten | [Server Zeitplan](../eventbridge/server-zeitplan.md) |
| günstig, Unterbruch ist egal | [Spot Server](../auto-scaling/spot-server.md) |

## Neue Aufgabe? So gehst du vor
1. Aufschreiben: Netz, Ports, Rolle, Skript.
2. Zuerst Netz, Firewall und Rolle bauen, dann den Server.
3. Vor **Launch instance** alles mit der Aufgabe vergleichen.

## Prüfen
Instanz ist `Running`, Status Checks sind bestanden, die Seite öffnet sich.

## Typische Fehler
- Seite lädt endlos → Firewall, öffentliche IP oder Route fehlt.
- Skript geändert, nichts passiert → Neue Instanz starten.
- SSH geht nicht → [Der Reihe nach prüfen](aufgaben/ssh-kaputt.md).
- Webserver fehlt → [Skript prüfen](hilfe-startskript.md).

---

**Dienst:** EC2 · **Stichwörter:** ec2, ebs, einfach erklärt, überblick, server, instanz, festplatte, welcher weg, unbekannte aufgabe
