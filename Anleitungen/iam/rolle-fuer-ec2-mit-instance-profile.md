[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Rolle für EC2 anlegen und als Instance Profile an die Instanz hängen

**Dienst:** IAM · **Stichwörter:** iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role

## Ziel
Eine Rolle gibt einem Server Rechte, ohne Passwort oder Schlüssel. Das Instance Profile verbindet die Rolle mit der Instanz.

## Voraussetzungen
Rolle **vor** der Instanz anlegen. User Data (das Startskript) läuft nur beim ersten Start und braucht die Rechte dann schon.

## Schritte in der Konsole
1. IAM → **Roles** → **Create role**.
2. **AWS service** → bei **Service or use case** **EC2** → **Next**.
3. Policys ankreuzen, z. B. `AmazonSSMManagedInstanceCore` für Session Manager → **Next**.
4. **Role name** `report-ec2-rolle` → **Create role**. Das Instance Profile entsteht automatisch mit.
5. Neue Instanz: beim Start **Advanced details** → **IAM instance profile** → Rolle wählen.
6. Laufende Instanz: EC2 → Instanz markieren → **Actions** → **Security** → **Modify IAM role** → Rolle wählen → speichern.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| liest aus S3, Secret, Datenbank | [eigene Policy](eigene-policy-anlegen-und-anhaengen.md) bei Schritt 3 |
| Lambda statt EC2 | bei Schritt 2 **Lambda** wählen |
| Container (ECS) | [Task Role](../ecs/task-role-fuer-aws-zugriff.md) |

## Prüfen
Auf der Instanz:
```bash
aws sts get-caller-identity
```
Erwartet: `assumed-role/report-ec2-rolle/i-…`.

## Typische Fehler
- `Unable to locate credentials` → Instanz hat keine Rolle, Schritt 6.
- Rolle nicht wählbar → sie wurde nicht für EC2 angelegt, Schritt 2.
- Fehlt im Session Manager → [Fehlersuche](../ssm/fehlersuche-instanz-erscheint-nicht.md).

## Aufräumen
Zuerst die Instanz beenden (sie kostet laufend). Dann **Roles** → Rolle ankreuzen → **Delete**. Das Instance Profile geht mit weg.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Trust Policy für EC2](../../Policy/vertrauen/trust-ec2.md) · [Policy: S3 lesen](../../Policy/ec2/ec2-rolle-s3-lesen.md)
