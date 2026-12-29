[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SSM für alle Instanzen ohne eigenes Instance Profile

**Dienst:** SSM, EC2, IAM · **Stichwörter:** default host management configuration, dhmc, ohne instance profile, fleet manager, update-service-setting, AWSSystemsManagerDefaultEC2InstanceManagementRole, imdsv2, managed instance

## Ziel
Ein Schalter für die ganze Region: Alle EC2-Instanzen erscheinen in Systems Manager, auch ohne eigene Rolle (Rechte für den Server).

## Voraussetzungen
- SSM Agent (Programm von AWS) ab Version `3.2.582.0`. Bei aktuellem Amazon Linux ist er da.
- Instanzen benutzen **IMDSv2** (sichere Abfrage mit Token): [so geht es](../ec2/imdsv2-metadaten-mit-token-abfragen.md).
- Weg hinaus auf Port 443: Internet, NAT Gateway oder [Endpoints](../vpc/vpc-endpoints-s3-und-ssm.md).

## Schritte in der Konsole
1. Systems Manager → Region prüfen → **Fleet Manager**.
2. **Account management** → **Configure Default Host Management Configuration**.
3. **Enable Default Host Management Configuration** einschalten.
4. Die empfohlene Rolle wählen, die Konsole legt sie an.
5. **Configure**.
6. Bis zu 30 Minuten warten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| mehrere Regionen | in jeder Region wiederholen |
| nur eine Instanz, oder es eilt | [eigene Rolle](../iam/rolle-fuer-ec2-mit-instance-profile.md) mit `AmazonSSMManagedInstanceCore` |
| Server braucht auch S3 | eigene Rolle, der Schalter gibt nur Rechte für Systems Manager |

## Prüfen
**Fleet Manager**: Die Instanzen stehen dort als **Online**.

## Typische Fehler
- Instanz fehlt → 30 Minuten warten, dann Instanz neu starten.
- Instanz mit eigener Rolle fehlt → es gilt nur ihre Rolle. Dort `AmazonSSMManagedInstanceCore` anhängen.
- Programme auf der Instanz gehen nicht mehr → sie benutzen noch das alte IMDSv1.

## Aufräumen
Gleicher Weg: Schalter ausschalten → **Configure**. Danach in IAM die Rolle `AWSSystemsManagerDefaultEC2InstanceManagementRole` löschen.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-instanz-erscheint-nicht.md) · [AWS: Default Host Management](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-default-host-management-configuration.html)
