[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Funktion darf ins private Netz (VPC)

## Ziel
Die Funktion kommt in dein privates Netz (VPC). So erreicht sie zum Beispiel eine Datenbank.

## Voraussetzungen
- [Funktion `report-schreiber`](funktion-erstellen-mit-rolle.md)
- [VPC mit zwei privaten Subnetzen](../vpc/eigenes-netz-erstellen-vpc-mit-subnetzen.md)

Achtung: In der VPC hat die Funktion kein Internet mehr, auch nicht im öffentlichen Subnetz.

## Schritte in der Konsole
1. EC2 → **Security Groups** (Firewall) → **Create security group**, Name `report-schreiber-sg`, deine VPC, Inbound leer.
2. Security Group der Datenbank → Inbound-Regel: Port der Datenbank, Quelle `report-schreiber-sg`.
3. Lambda → `report-schreiber` → **Configuration** → **Permissions** → Rollennamen anklicken.
4. **Add permissions** → **Attach policies** → `AWSLambdaVPCAccessExecutionRole` hinzufügen.
5. Zurück zur Funktion → **Configuration** → **VPC** → **Edit**.
6. VPC, beide privaten Subnetze und `report-schreiber-sg` wählen → **Save**.
7. Einige Minuten warten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Datenbank MySQL / PostgreSQL | Port `3306` / `5432` |
| Funktion braucht auch Internet | [NAT Gateway](../vpc/internet-fuer-private-server-nat-gateway.md) |
| S3 oder DynamoDB ohne Internet | [Gateway Endpoint](../vpc/s3-und-aws-dienste-ohne-internet-vpc-endpoints.md) |
| Sehr viele Verbindungen zur Datenbank | [RDS Proxy](../rds/zu-viele-verbindungen-rds-proxy-davor.md) |

## Prüfen
Tab **Test** → **Test**: kein `timed out`.

## Typische Fehler
- `CreateNetworkInterface` nicht erlaubt → Schritt 4 fehlt.
- Timeout zur Datenbank → Regel aus Schritt 2 prüfen.
- Timeout zu S3, Secrets Manager oder Internet → NAT Gateway oder Endpoint (privater Weg) fehlt.

## Aufräumen
Funktion löschen, bis zu 20 Minuten warten, dann Security Group, zuletzt die Rolle. Funktion nur aus der VPC lösen: laut AWS-Doku per Befehl in der CloudShell (Terminal in der Konsole):

```bash
aws lambda update-function-configuration --function-name report-schreiber \
  --vpc-config SubnetIds=[],SecurityGroupIds=[]
```

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Policy: Lambda in VPC](../../Policy/lambda/funktion-darf-ins-private-netz-vpc.md) · [AWS: Lambda in der VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)

---

**Dienst:** Lambda, VPC · **Stichwörter:** lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout, Lambda-Funktion
