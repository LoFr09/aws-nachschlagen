[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secrets Manager über VPC Endpoint erreichen

**Dienst:** Secrets Manager, VPC · **Stichwörter:** secrets manager, vpc endpoint, interface endpoint, privatelink, private dns, kein internet, timeout, privates subnetz, com.amazonaws.eu-central-1.secretsmanager, endpoint policy

## Ziel
Instanzen, Lambdas und Tasks in privaten Subnetzen lesen Secrets ohne Internet und ohne NAT Gateway.

## Voraussetzungen
VPC mit privaten Subnetzen. Der Interface Endpoint kostet laufend, pro Availability Zone.

## Schritte in der Konsole
1. VPC → **Your VPCs** → deine VPC → **Actions** → **Edit VPC settings** → DNS resolution und DNS hostnames einschalten → **Save changes**.
2. EC2 → **Security Groups** → **Create security group** → Name `secrets-endpoint-sg`, deine VPC.
3. Inbound: Type **HTTPS**, Source = CIDR der VPC → **Create security group**.
4. VPC → **Endpoints** → **Create endpoint** → Type **AWS services**.
5. Service `com.amazonaws.eu-central-1.secretsmanager` wählen.
6. VPC und pro AZ ein privates Subnetz wählen.
7. **Additional settings** → **Enable DNS name** angehakt lassen.
8. Security Group `secrets-endpoint-sg` wählen.
9. **Policy** → **Custom** → JSON aus Schritt 4 der CLI, mit deiner Kontonummer → **Create endpoint**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Eigene Werte eintragen, höchstens ein Subnetz pro AZ
VPC_ID=vpc-0123456789abcdef0
SUBNETZ_A=subnet-0aaaaaaaaaaaaaaaa
SUBNETZ_B=subnet-0bbbbbbbbbbbbbbbb
VPC_CIDR=$(aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --query 'Vpcs[0].CidrBlock' --output text)

# 2. DNS in der VPC einschalten, nötig für Private DNS
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-support Value=true
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames Value=true

# 3. Security Group: 443 aus der VPC
SG_ID=$(aws ec2 create-security-group --group-name secrets-endpoint-sg \
  --description "HTTPS zum Secrets-Manager-Endpoint" --vpc-id "$VPC_ID" \
  --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" \
  --protocol tcp --port 443 --cidr "$VPC_CIDR"

# 4. Endpoint Policy: nur lesen, nur Secrets dieses Kontos
cat > endpoint-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
      "Resource": "arn:aws:secretsmanager:eu-central-1:$KONTO:secret:*"
    }
  ]
}
EOF

# 5. Endpoint
ENDPOINT_ID=$(aws ec2 create-vpc-endpoint --vpc-id "$VPC_ID" \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.eu-central-1.secretsmanager \
  --subnet-ids "$SUBNETZ_A" "$SUBNETZ_B" --security-group-ids "$SG_ID" \
  --private-dns-enabled --policy-document file://endpoint-policy.json \
  --query VpcEndpoint.VpcEndpointId --output text)
```
Läuft auch die Rotation über diesen Endpoint, lass die Endpoint Policy weg, denn Rotation braucht Schreibrechte.

## Prüfen, ob es geht
```bash
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids "$ENDPOINT_ID" \
  --query 'VpcEndpoints[0].State' --output text
```
Erwartet: `available` (dauert einige Minuten). Dann **auf einer Instanz im privaten Subnetz**:
```bash
getent hosts secretsmanager.eu-central-1.amazonaws.com
```
Erwartet: private IPs aus deiner VPC. Danach funktioniert `aws secretsmanager get-secret-value` ohne NAT.

## Typische Fehler
- `getent` zeigt öffentliche IPs → Private DNS ist aus oder Schritt 2 fehlt.
- Aufruf hängt → Security Group des Endpoints lässt 443 nicht zu, oder ausgehend 443 ist an der Instanz gesperrt.
- `AccessDeniedException` nennt die VPC endpoint policy → Endpoint Policy erlaubt Aktion oder Secret nicht.

## Aufräumen
```bash
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids "$ENDPOINT_ID"
# Warten, bis der Endpoint weg ist, sonst ist die Security Group noch in Gebrauch
while aws ec2 describe-vpc-endpoints --vpc-endpoint-ids "$ENDPOINT_ID" > /dev/null 2>&1; do
  sleep 10
done
aws ec2 delete-security-group --group-id "$SG_ID"
rm -f endpoint-policy.json
```

## Mehr dazu
- [AWS: VPC Endpoint für Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/vpc-endpoint-overview.html)
- [AWS: Interface Endpoint anlegen](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html)
- [Policy: Interface Endpoint](../../Policy/vpc/interface-endpoint-policy.md)
