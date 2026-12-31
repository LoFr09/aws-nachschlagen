[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Es starten keine Server

## Ziel
Die Gruppe startet keine Server oder beendet sie gleich wieder. Du findest heraus, warum.

## Zuerst: den Grund finden
1. EC2 → **Auto Scaling Groups** → deine Gruppe öffnen.
2. Tab **Activity** → **Activity history**: die oberste Meldung lesen.
3. Unten suchen, was gleich aussieht.

## Fall 1: Es steht gar keine Meldung da
**Das heisst:** Die Gruppe versucht es nicht einmal.

**Das machst du:** Tab **Details** öffnen. **Desired** muss mindestens `1` sein. Unter **Advanced configurations** darf bei **Suspended processes** nichts stehen.

## Fall 2: Etwas in der Vorlage gibt es nicht
```
security group ... does not exist
key pair ... does not exist
```
**Das heisst:** Die Server-Vorlage (Launch Template) nennt eine Firewall oder einen Schlüssel, den es nicht gibt.

**Das machst du:** In der Vorlage eine Firewall aus dem richtigen Netz (VPC) wählen oder den Schlüssel weglassen. Danach in der Gruppe die [neue Version wählen](neue-server-mit-anderer-vorlage-starten.md).

## Fall 3: AWS hat diesen Server gerade nicht
```
not supported in your requested Availability Zone
sufficient ... capacity
```
**Das heisst:** Diesen Servertyp gibt es in dieser Zone nicht, oder er ist ausgebucht.

**Das machst du:** Einen anderen Typ wählen oder mehr Zonen (Subnetze) angeben.

## Fall 4: Du darfst die Vorlage nicht benutzen
```
not authorized to use launch template
```
**Das heisst:** Dir fehlt ein Recht.

**Das machst du:** Diese Rechte prüfen: [`iam:PassRole`](../../Policy/iam/darf-eine-rolle-weitergeben-passrole.md), `ec2:RunInstances`, `ec2:CreateTags`.

## Fall 5: Server startet und wird wieder beendet
```
ELB health check
```
**Das heisst:** Der Server läuft, aber seine Webseite antwortet nicht. Die Gruppe hält ihn für kaputt.

**Das machst du:** [Health Check prüfen](../elb/hilfe-server-ist-unhealthy-health-check.md) und das [Startskript prüfen](../ec2/hilfe-startskript-laeuft-nicht-user-data.md).

## Seltener
- `instance(s) are already running`: Dein Limit ist erreicht. In Service Quotas erhöhen.
- `Client.InternalError`: Der eigene KMS-Schlüssel muss `AWSServiceRoleForAutoScaling` erlauben.
- `Lifecycle Action … was abandoned`: [Lifecycle Hook](server-erst-benutzen-wenn-er-fertig-ist-lifecycle-hook.md) prüfen.

## Prüfen
Tab **Instance management**: Alle Server sind `InService` und `Healthy`.

## Aufräumen
Nichts nötig.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Instanzen starten nicht](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ts-as-instancelaunchfailure.html)

---

**Dienst:** EC2 Auto Scaling · **Stichwörter:** instanz startet nicht, launch failed, activity history, describe-scaling-activities, StatusMessage, insufficient capacity, security group does not exist, Client.InternalError, You are not authorized to use launch template, suspended processes, Fehlersuche, Instanzen
