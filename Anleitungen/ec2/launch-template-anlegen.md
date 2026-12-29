[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Launch Template für einen Webserver anlegen und neue Version erstellen

**Dienst:** EC2 · **Stichwörter:** launch template, startvorlage, version, default version, $latest, user data base64, auto scaling, security group im template, imdsv2, create-launch-template

## Ziel
Ein Launch Template ist eine Vorlage, aus der gleiche Server entstehen. Auto Scaling braucht sie.

## Voraussetzungen
- [Security Group `web-sg`](security-group-webserver-ohne-ssh.md) (Firewall)
- [Rolle `web-ec2-rolle`](../iam/rolle-fuer-ec2-mit-instance-profile.md) mit `AmazonSSMManagedInstanceCore`
- [Startskript](webserver-mit-user-data-und-imdsv2.md)

## Schritte in der Konsole
1. EC2 → Instances → **Launch Templates** → **Create launch template**.
2. **Launch template name:** `web-lt`. Häkchen «Provide guidance …» setzen.
3. **Application and OS Images:** Amazon Linux 2023.
4. **Instance type:** `t3.micro`.
5. **Key pair:** «Don't include in launch template».
6. **Network settings:** kein Subnet wählen. **Security groups:** `web-sg`.
7. **Advanced details:** **IAM instance profile** `web-ec2-rolle`.
8. **Metadata version:** «V2 only (token required)».
9. **User data:** Startskript einfügen.
10. **Create launch template**.

**Neue Version:** Template markieren → **Actions** → **Modify template (Create new version)** → ändern → **Create template version**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| neue Version als Standard | **Actions** → **Set default version** |
| eigenes Abbild | Schritt 3: [dein AMI](ami-aus-instanz-erstellen.md) |
| Gruppe auf neue Version | [Version wechseln](../auto-scaling/launch-template-version-wechseln.md) |

## Prüfen
1. Template → **Actions** → **Launch instance from template** → öffentliches Subnet wählen → **Launch instance**.
2. Die Webseite kommt. Testinstanz beenden.

## Typische Fehler
- Seite lädt endlos → Security Group fehlt im Template. Neue Version mit `web-sg`.
- Webserver fehlt → Öffentliche IP im [Subnet einschalten](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Änderung wirkt nicht → Laufende Server ändern sich nie: [Instance Refresh](../auto-scaling/instance-refresh.md).

## Aufräumen
Zuerst die Auto Scaling Group löschen (ihre Server kosten), dann Template → **Actions** → **Delete template**.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [Policy: PassRole](../../Policy/iam/iam-passrole.md) · [AWS: Launch Template](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-launch-template.html)
