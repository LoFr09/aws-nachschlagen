[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# ECR privat erreichen und einschränken (VPC Endpoints mit Policy)

**Dienst:** ECR, VPC · **Stichwörter:** ecr, vpc endpoint, privatelink, ecr.api, ecr.dkr, s3 gateway, starport-layer-bucket, endpoint policy, docker pull timeout, private dns, conflicting DNS domain, ohne internet

## Ziel
Eine EC2-Instanz im privaten Subnetz zieht Images ohne Internet. Über die Endpoints ist nur das Repository `webshop` erlaubt.

Für Fargate-Tasks: [Task im privaten Subnetz mit Endpoints](../ecs/task-im-privaten-subnetz-mit-endpoints.md).

## Voraussetzungen
- VPC `10.0.0.0/16` mit DNS eingeschaltet, privates Subnetz `10.0.11.0/24`: [Eigene VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Instanz im privaten Subnetz mit Docker und AWS CLI, erreichbar über Session Manager. Ohne Internet braucht er eigene Endpoints: [VPC Endpoints für S3 und SSM](../vpc/vpc-endpoints-s3-und-ssm.md).
- Rolle der Instanz mit `AmazonEC2ContainerRegistryPullOnly`.
- Repository `webshop` mit Image `v1`: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).

## Schritte in der Konsole
1. EC2 → **Security Groups** → `ecr-endpoint-sg` anlegen, inbound **HTTPS** (443), Source `10.0.0.0/16`.
2. VPC → **Endpoints** → **Create endpoint** → `com.amazonaws.eu-central-1.s3`, Type **Gateway**, private Route Table → **Create endpoint**.
3. **Create endpoint** → `com.amazonaws.eu-central-1.ecr.api`, VPC wählen, **Additional settings** → **Enable DNS name** angehakt lassen.
4. Privates Subnetz, `ecr-endpoint-sg`.
5. **Policy** → **Custom** → Policy aus CLI-Schritt 2, `$AWS_REGION` und `$KONTO` ersetzen → **Create endpoint**.
6. Schritte 3 bis 5 für `ecr.dkr` wiederholen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. IDs und Security Group
VPC_ID=$(aws ec2 describe-vpcs --filters Name=cidr-block,Values=10.0.0.0/16 \
  --query 'Vpcs[0].VpcId' --output text)
PRIV_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.11.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
RT_PRIV=$(aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=$PRIV_A \
  --query 'RouteTables[0].RouteTableId' --output text)
VPCE_SG=$(aws ec2 create-security-group --group-name ecr-endpoint-sg --description "ECR Endpoints" \
  --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $VPCE_SG \
  --protocol tcp --port 443 --cidr 10.0.0.0/16

# 2. Endpoint Policy: nur Pull aus webshop
cat > ecr-endpoint-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "arn:aws:ecr:$AWS_REGION:$KONTO:repository/webshop"
    }
  ]
}
EOF

# 3. S3 Gateway (Image-Layer liegen in S3). Gibt es schon einen: Schritt weglassen.
VPCE_IDS=$(aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.$AWS_REGION.s3 --route-table-ids $RT_PRIV \
  --query VpcEndpoint.VpcEndpointId --output text)

# 4. Interface Endpoints
for DIENST in ecr.api ecr.dkr; do
  ID=$(aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Interface \
    --service-name com.amazonaws.$AWS_REGION.$DIENST --subnet-ids $PRIV_A \
    --security-group-ids $VPCE_SG --private-dns-enabled \
    --policy-document file://ecr-endpoint-policy.json \
    --query VpcEndpoint.VpcEndpointId --output text)
  VPCE_IDS="$VPCE_IDS $ID"
done
```
S3 auch einschränken: in der Policy des Gateway Endpoints nur `s3:GetObject` auf `arn:aws:s3:::prod-eu-central-1-starport-layer-bucket/*` erlauben.

## Prüfen, ob es geht
```bash
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $VPCE_IDS \
  --query 'VpcEndpoints[].[ServiceName,State]' --output table
```
Erwartet: alle `available`. Danach auf der Instanz:
```bash
export AWS_REGION=eu-central-1
KONTO=111122223333   # deine Kontonummer. sts geht hier nicht, dafür fehlt ein Endpoint.
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com
getent hosts api.ecr.$AWS_REGION.amazonaws.com
aws ecr get-login-password | sudo docker login --username AWS --password-stdin $REG
sudo docker pull $REG/webshop:v1
```
Erwartet: eine Adresse aus `10.0.11.x`, `Login Succeeded`, Image wird geladen.

## Typische Fehler
- Login hängt → `ecr.api` fehlt oder `ecr-endpoint-sg` lässt Port 443 nicht zu.
- Login geht, Pull hängt bei den Layern → S3 Gateway Endpoint an die private Route Table hängen.
- `getent` zeigt öffentliche Adresse → **Enable DNS name** am Endpoint und DNS der VPC einschalten.
- `conflicting DNS domain` beim Anlegen → Endpoint gibt es schon, den bestehenden verwenden.
- `403 Forbidden` nur in dieser VPC → ARN des Repositorys in der Endpoint Policy ergänzen.

## Aufräumen
Interface Endpoints kosten pro Stunde und AZ.
```bash
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $VPCE_IDS
until [ "$(aws ec2 describe-network-interfaces --filters Name=group-id,Values=$VPCE_SG \
  --query 'length(NetworkInterfaces)' --output text)" = 0 ]; do sleep 10; done
aws ec2 delete-security-group --group-id $VPCE_SG
```

## Mehr dazu
- [AWS: VPC Endpoints für ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [Policy: S3 Gateway Endpoint](../../Policy/vpc/s3-gateway-endpoint-policy.md)
