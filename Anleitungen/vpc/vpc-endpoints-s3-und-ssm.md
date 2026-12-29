[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC Endpoints: Gateway Endpoint für S3 und Interface Endpoints für Session Manager

**Dienst:** VPC · **Stichwörter:** vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443

## Ziel
Ein VPC Endpoint ist ein privater Seiteneingang zu AWS-Diensten. Instanzen ohne Internet erreichen so S3 und den Session Manager (Zugang ohne SSH).

| Art | Für | Kosten |
|---|---|---|
| Gateway | S3, DynamoDB | gratis |
| Interface | fast alles andere | pro Stunde und AZ |

## Voraussetzungen
- [VPC](eigene-vpc-mit-subnetzen-anlegen.md) mit **DNS hostnames** und **DNS resolution** an.
- Instanz mit einer Rolle mit `AmazonSSMManagedInstanceCore`.

## Schritte in der Konsole
**S3**
1. VPC → **Endpoints** → **Create endpoint** → `firma-s3-endpoint`.
2. `com.amazonaws.eu-central-1.s3` mit Type **Gateway** wählen.
3. VPC und die **private Route Table** ankreuzen, Policy **Full access** → **Create endpoint**.

**Session Manager**

4. **Security Groups** → `firma-vpce-sg` in derselben VPC. Inbound **HTTPS** von `10.0.0.0/16`.
5. **Create endpoint** → `com.amazonaws.eu-central-1.ssm` (Type **Interface**).
6. VPC wählen, privaten DNS-Namen angekreuzt lassen.
7. In jeder AZ das private Subnetz, Gruppe `firma-vpce-sg` → **Create endpoint**.
8. Schritte 5 bis 7 mit `ssmmessages` und `ec2messages` wiederholen. Warten auf **Available**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Secrets Manager, Logs, KMS | Interface Endpoint `secretsmanager`, `logs`, `kms` |
| DynamoDB | Gateway Endpoint `dynamodb` |
| nur ein Bucket erlaubt | [Endpoint Policy](../../Policy/vpc/s3-gateway-endpoint-policy.md) |

## Prüfen
EC2 → Instanz → **Connect** → **Session Manager**. Das Terminal öffnet sich.

## Typische Fehler
- Instanz fehlt → alle drei Endpoints, Port 443 und Rolle prüfen. Dann Instanz neu starten.
- S3 hängt → falsche Route Table oder andere Region.

## Aufräumen
Zuerst Endpoints, dann `firma-vpce-sg` löschen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [AWS-Doku](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
