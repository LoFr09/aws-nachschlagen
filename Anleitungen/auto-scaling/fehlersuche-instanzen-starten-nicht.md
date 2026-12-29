[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Auto Scaling Group startet keine Instanzen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** instanz startet nicht, launch failed, activity history, describe-scaling-activities, StatusMessage, insufficient capacity, security group does not exist, Client.InternalError, You are not authorized to use launch template, suspended processes

## Ziel
Warum startet die Gruppe keine Server (Instanzen) oder beendet sie gleich?

## Der Reihe nach prüfen
1. EC2 → **Auto Scaling Groups** → Gruppe → Tab **Activity** → **Activity history**. Meldung in der Tabelle suchen.
2. Keine Einträge? Tab **Details**: Desired muss über `0` sein.
3. Tab **Details** → **Advanced configurations** → **Edit**: Steht bei **Suspended processes** (angehalten) etwas, entfernen → **Update**.
4. [Launch Template](../ec2/launch-template-anlegen.md) (Server-Vorlage) einzeln testen: **Actions** → **Launch instance from template**.

| Meldung | Beheben |
|---|---|
| `security group … does not exist` | Firewall aus der richtigen VPC ins Template |
| `key pair … does not exist` | Key Pair aus dem Template nehmen |
| `not supported in your requested Availability Zone` | anderer Typ oder andere Subnetze |
| `sufficient … capacity`, `no Spot capacity` | andere Typen, mehr Zonen oder warten |
| `instance(s) are already running` | Limit erreicht: Service Quotas erhöhen |
| `Client.InternalError` | eigener KMS-Schlüssel: Key Policy muss `AWSServiceRoleForAutoScaling` erlauben |
| `Lifecycle Action … was abandoned` | [Lifecycle Hook](lifecycle-hook-beim-starten.md) prüfen |
| `not authorized to use launch template` | dir fehlt [`iam:PassRole`](../../Policy/iam/iam-passrole.md), `ec2:RunInstances` oder `ec2:CreateTags` |
| `ELB health check` beim Beenden | Webseite antwortet nicht: [Health Check](../elb/health-check-einstellen-und-fehler-finden.md) |

## Prüfen
Tab **Instance management**: So viele Instanzen wie Desired, alle `InService` und `Healthy`.

## Typische Fehler
- Template korrigiert, Fehler bleibt → [Version wechseln](launch-template-version-wechseln.md).
- Server läuft, Webseite fehlt → [Startskript prüfen](../ec2/user-data-fehler-finden.md).

## Aufräumen
Testinstanz beenden, sie kostet.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Instanzen starten nicht](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ts-as-instancelaunchfailure.html)
