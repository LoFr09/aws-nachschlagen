[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigenes AMI aus einer Instanz erstellen und davon starten

**Dienst:** EC2 · **Stichwörter:** ami, image, golden image, create-image, eigenes abbild, no-reboot, deregister, snapshot, owners self, vorlage, launch template ami

## Ziel
Ein AMI ist ein Abbild eines Servers. Neue Server daraus haben schon alles installiert.

## Voraussetzungen
Eine fertig eingerichtete Instanz, zum Beispiel der [Webserver](webserver-mit-user-data-und-imdsv2.md).

## Schritte in der Konsole
1. EC2 → **Instances** → Instanz markieren → **Actions** → **Image and templates** → **Create image**.
2. **Image name:** `web-ami-v1`.
3. **Reboot instance** angekreuzt lassen. Die Instanz startet dabei kurz neu.
4. **Create image**.
5. EC2 → Images → **AMIs**: warten, bis **Status** `Available` ist.
6. AMI markieren → **Launch instance from AMI** und wie gewohnt starten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «ohne Neustart» | **Reboot instance** abwählen. Daten können unvollständig sein. |
| in anderer Region starten | AMI → **Actions** → **Copy AMI**, dort starten |
| anderes Konto soll es nutzen | AMI → **Actions** → **Edit AMI permissions** |
| Auto Scaling mit eigenem AMI | AMI im [Launch Template](launch-template-anlegen.md) wählen |

## Prüfen
Die neue Instanz zeigt die Webseite, ohne dass du etwas installiert hast.

## Typische Fehler
- AMI nicht in der Liste → Filter auf «Owned by me» stellen.
- Alle Server zeigen dieselbe alte Instance-ID → Beim Start ein [Skript](webserver-mit-user-data-und-imdsv2.md) mitgeben, das `index.html` neu schreibt.
- Startskript fehlt → Unter **User data** neu einfügen.

## Aufräumen
1. Instanzen aus dem AMI beenden.
2. AMI → **Actions** → **Deregister AMI**.
3. **Delete associated snapshots** ankreuzen, sonst kostet der Speicher weiter → **Deregister AMI**.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [Policy: Snapshots](../../Policy/ec2/ec2-ebs-snapshot.md) · [AWS: AMI erstellen](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html) · [AWS: AMI löschen](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/deregister-ami.html)
