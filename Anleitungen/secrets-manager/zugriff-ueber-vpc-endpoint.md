[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secrets Manager über VPC Endpoint erreichen

**Dienst:** Secrets Manager, VPC · **Stichwörter:** secrets manager, vpc endpoint, interface endpoint, privatelink, private dns, kein internet, timeout, privates subnetz, com.amazonaws.eu-central-1.secretsmanager, endpoint policy

## Ziel
Ein Endpoint ist eine private Tür von deinem Netz zu AWS. Server ohne Internet können damit Secrets lesen.

## Schritte in der Konsole
1. VPC → **Your VPCs** → deine VPC → **Actions** → **Edit VPC settings** → DNS resolution und DNS hostnames einschalten → **Save changes**.
2. EC2 → **Security Groups** → **Create security group** → Name `secrets-endpoint-sg`, deine VPC.
3. Inbound: Type **HTTPS**, Source = Adressbereich (CIDR) der VPC → **Create security group**.
4. VPC → **Endpoints** → **Create endpoint** → **AWS services**.
5. Service `com.amazonaws.eu-central-1.secretsmanager`.
6. VPC wählen und pro Availability Zone ein privates Subnetz.
7. **Additional settings** → **Enable DNS name** angehakt lassen.
8. Security Group `secrets-endpoint-sg` → **Create endpoint**. Nach einigen Minuten steht dort **Available**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Parameter Store statt Secret | Service `com.amazonaws.eu-central-1.ssm` |
| Zugriff nur auf eigene Secrets | **Policy** → **Custom** → [Vorlage](../../Policy/vpc/interface-endpoint-policy.md) |
| mit Rotation | keine eigene Policy, Rotation muss auch schreiben |
| S3 oder Session Manager | [andere Endpoints](../vpc/vpc-endpoints-s3-und-ssm.md) |

## Prüfen
Auf einem Server im privaten Subnetz:
```bash
getent hosts secretsmanager.eu-central-1.amazonaws.com
```
Erwartet: Adressen aus deiner VPC, z. B. `10.0.…`.

## Typische Fehler
- Öffentliche Adressen → Schritt 1 oder 7 fehlt.
- Aufruf hängt → Port 443 fehlt: am Endpoint eingehend oder am Server ausgehend.
- `AccessDeniedException` nennt die VPC endpoint policy → diese Policy ist zu eng.

## Aufräumen
Endpoint löschen, er kostet laufend und pro Zone. Warten, bis er weg ist, dann die Security Group löschen.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [AWS: Endpoint für Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/vpc-endpoint-overview.html)
