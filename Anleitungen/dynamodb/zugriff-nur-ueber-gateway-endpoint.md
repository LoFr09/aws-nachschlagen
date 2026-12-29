[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Tabelle nur über einen Gateway Endpoint erreichbar machen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, gateway endpoint, vpc endpoint, privat, ohne nat, ohne internet, aws:SourceVpce, resource-based policy, ressourcenrichtlinie, route table, prefix list, put-resource-policy, explicit deny

## Ziel
Private Server erreichen DynamoDB ohne Internet. Der Weg heisst Gateway Endpoint (Tür im eigenen Netz). Alle anderen Wege zu den Daten sind gesperrt.

## Voraussetzungen
- [VPC mit privatem Subnetz](../vpc/eigene-vpc-mit-subnetzen-anlegen.md), DNS hostnames und DNS resolution an.
- Tabelle `Bestellungen` in derselben Region.
- EC2-Instanz darin mit [Rechten auf die Tabelle](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md) und [Session Manager](../ssm/session-manager-statt-ssh.md). Ohne NAT braucht der [eigene Endpoints](../vpc/vpc-endpoints-s3-und-ssm.md), die kosten.

## Schritte in der Konsole
1. VPC → **Endpoints** → **Create endpoint**, Name `ddb-endpoint`.
2. **AWS services** → Filter **Type = Gateway** → `com.amazonaws.eu-central-1.dynamodb`.
3. Deine VPC, dann die **private** Route Table ankreuzen.
4. Policy **Custom**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "dynamodb:*",
    "Resource": [
      "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
      "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/index/*"
    ]
  }]
}
```
5. **Create endpoint**. ID `vpce-…` kopieren.
6. DynamoDB → `Bestellungen` → **Permissions** → **Create table policy**, deine `vpce-…` einsetzen → **Create policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DatenNurUeberEndpoint",
    "Effect": "Deny",
    "Principal": "*",
    "Action": [
      "dynamodb:GetItem", "dynamodb:BatchGetItem", "dynamodb:Query", "dynamodb:Scan",
      "dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:DeleteItem", "dynamodb:BatchWriteItem",
      "dynamodb:PartiQLSelect", "dynamodb:PartiQLInsert", "dynamodb:PartiQLUpdate", "dynamodb:PartiQLDelete"
    ],
    "Resource": [
      "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
      "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/index/*"
    ],
    "Condition": { "StringNotEquals": { "aws:SourceVpce": "vpce-0123456789abcdef0" } }
  }]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur ohne Internet, keine Sperre | Schritt 4 **Full access**, Schritt 6 weglassen |
| S3 statt DynamoDB | [S3-Endpoint](../vpc/vpc-endpoints-s3-und-ssm.md) |

## Prüfen
1. Auf der EC2-Instanz klappt der Zugriff. Das geht nur per Befehl:
```bash
aws dynamodb scan --table-name Bestellungen --max-items 1 --region eu-central-1
```
2. In der Konsole zeigt **Explore table items** `AccessDenied`. Richtig so.

## Typische Fehler
- Befehl hängt → falsche Route Table, oder Port 443 ausgehend gesperrt.
- `AccessDenied` auf der Instanz → Rolle, Endpoint-Policy und `vpce-…` prüfen.
- Policy abgelehnt → nie `dynamodb:*` im Deny, das sperrt dich aus.

## Aufräumen
Zuerst die Tabellen-Policy löschen, dann den Endpoint. Der Gateway Endpoint ist gratis.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [AWS: Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html) · [AWS: Tabellen-Policys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/rbac-examples.html)
