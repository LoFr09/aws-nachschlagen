[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auto Scaling Group mit mehreren Instanztypen und Spot

**Dienst:** EC2 Auto Scaling · **Stichwörter:** mixed instances policy, spot instanzen, on-demand, kosten sparen, OnDemandBaseCapacity, OnDemandPercentageAboveBaseCapacity, price-capacity-optimized, capacity rebalancing, AWSServiceRoleForEC2Spot

## Ziel
Geld sparen: Ein Server läuft normal (On-Demand), alle weiteren als Spot. Spot ist freie Kapazität, günstiger, aber AWS kann sie mit 2 Minuten Vorwarnung zurückholen.

## Voraussetzungen
- [Launch Template `web-lt`](../ec2/launch-template-anlegen.md) (Server-Vorlage), **ohne** Spot-Einstellung
- [Zwei öffentliche Subnetze](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → **Create Auto Scaling group**: `spot-asg`, `web-lt` → **Next**.
2. **Instance type requirements** → **Override launch template** → **Manually add instance types**.
3. `t3.micro`, `t3a.micro` und `t2.micro` hinzufügen.
4. **Instances distribution:** On-Demand `0` %, Spot `100` %.
5. **Include On-Demand base capacity** ankreuzen: `1`.
6. **Spot allocation strategy:** Price capacity optimized. **Capacity Rebalancing** einschalten.
7. **Network:** `firma-vpc`, beide Subnetze → **Next** → **Next**.
8. Desired `3`, Min `1`, Max `4` → **Skip to review** → **Create Auto Scaling group**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «halb Spot, halb On-Demand» | `50` % und `50` % |
| «mindestens 2 fixe Server» | base capacity `2` |

## Prüfen
EC2 → **Instances**, eine Instanz nach der anderen öffnen: Bei **Lifecycle** steht zweimal `spot`, einmal nicht.

## Typische Fehler
- `There is no Spot capacity available` → Mehr Typen und mehr Zonen angeben.
- Alles ist On-Demand → Prozente bei Schritt 4 prüfen.
- Fehler zur Rolle → IAM → Roles → **Create role** → **EC2** → **EC2 - Spot Instances** ([AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/service-linked-roles-spot-instance-requests.html)).
- Server startet nicht → Keine `t4g`-Typen mischen, sie haben einen anderen Prozessor.

## Aufräumen
Die **Gruppe** löschen. Einzeln beendete Server startet sie neu, und sie kosten.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Gemischte Gruppe](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-mixed-instances-group-manual-instance-type-selection.html)
