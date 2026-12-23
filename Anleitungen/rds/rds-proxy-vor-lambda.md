[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# RDS Proxy zwischen Lambda und Datenbank

**Dienst:** RDS · **Stichwörter:** rds proxy, lambda, connection pool, verbindungen, too many connections, remaining connection slots, create-db-proxy, register-db-proxy-targets, iam auth, PENDING_PROXY_CAPACITY, rds-db:connect, pg8000

## Ziel
Eine Lambda-Funktion fragt `webshop-db` über einen RDS Proxy ab. Weg: Lambda → Proxy (IAM-Token) → DB (Passwort aus Secrets Manager).

## Voraussetzungen
- PostgreSQL-DB `webshop-db` mit Datenbank `webshop` und Masterpasswort in Secrets Manager: [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).
- Der Proxy kostet, solange er existiert.

## Schritte in der Konsole
1. VPC → **Security groups**: `lambda-sg` und `proxy-sg` anlegen.
2. Eingehend 5432 erlauben: `proxy-sg` von `lambda-sg`, `db-sg` von `proxy-sg`.
3. RDS → **Proxies** → **Create proxy**.
4. **Engine family** PostgreSQL, **Proxy identifier** `webshop-proxy`, **Database** `webshop-db`.
5. **Secrets Manager secrets**: das Secret der DB (`rds!db-…`). **IAM role**: neue Rolle anlegen lassen.
6. **IAM authentication**: **Required**. **Require Transport Layer Security** einschalten.
7. **Subnets**: nur die zwei privaten. **VPC security group**: `proxy-sg` → **Create proxy**.
8. Weiter mit CLI-Schritt 4. Vorher `DB_ID`, `KONTO`, `REGION`, `SUBNETS`, `LAMBDA_SG`, `PROXY_HOST` und `PROXY_RES` setzen (Schritte 1 und 3).

## Schritte mit der CLI
**1. Security Groups**
```bash
DB_ID=webshop-db
KONTO=$(aws sts get-caller-identity --query Account --output text)
REGION=eu-central-1

read VPC_ID DB_SG SECRET_ARN <<< $(aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].[DBSubnetGroup.VpcId,VpcSecurityGroups[0].VpcSecurityGroupId,MasterUserSecret.SecretArn]' --output text)
SUBNETS=$(aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].DBSubnetGroup.Subnets[].SubnetIdentifier' --output text)

LAMBDA_SG=$(aws ec2 create-security-group --group-name lambda-sg \
  --description "Lambda" --vpc-id $VPC_ID --query GroupId --output text)
PROXY_SG=$(aws ec2 create-security-group --group-name proxy-sg \
  --description "RDS Proxy" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $PROXY_SG \
  --protocol tcp --port 5432 --source-group $LAMBDA_SG
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 5432 --source-group $PROXY_SG
```
**2. Rolle: Der Proxy liest das Secret**
```bash
cat > proxy-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue", "Resource": "$SECRET_ARN" },
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:$REGION:$KONTO:key/*",
      "Condition": { "StringEquals": { "kms:ViaService": "secretsmanager.$REGION.amazonaws.com" } }
    }
  ]
}
EOF
aws iam create-role --role-name webshop-proxy-rolle \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"rds.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
aws iam put-role-policy --role-name webshop-proxy-rolle \
  --policy-name secret-lesen --policy-document file://proxy-policy.json
sleep 15    # die neue Rolle braucht einen Moment
```
**3. Proxy anlegen und mit der DB verbinden**
```bash
aws rds create-db-proxy --db-proxy-name webshop-proxy --engine-family POSTGRESQL \
  --auth "[{\"AuthScheme\":\"SECRETS\",\"SecretArn\":\"$SECRET_ARN\",\"IAMAuth\":\"REQUIRED\"}]" \
  --role-arn arn:aws:iam::$KONTO:role/webshop-proxy-rolle \
  --vpc-subnet-ids $SUBNETS --vpc-security-group-ids $PROXY_SG --require-tls

# Warten, bis "available" steht (einige Minuten)
until [ "$(aws rds describe-db-proxies --db-proxy-name webshop-proxy \
  --query 'DBProxies[0].Status' --output text)" = available ]; do sleep 15; done

aws rds register-db-proxy-targets --db-proxy-name webshop-proxy \
  --target-group-name default --db-instance-identifiers $DB_ID

read PROXY_HOST PROXY_ARN <<< $(aws rds describe-db-proxies --db-proxy-name webshop-proxy \
  --query 'DBProxies[0].[Endpoint,DBProxyArn]' --output text)
PROXY_RES=${PROXY_ARN##*:}    # prx-...
```
**4. Lambda-Funktion**
```bash
cat > lambda-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds-db:connect",
      "Resource": "arn:aws:rds-db:$REGION:$KONTO:dbuser:$PROXY_RES/dbadmin"
    }
  ]
}
EOF
aws iam create-role --role-name db-abfrage-rolle \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
aws iam attach-role-policy --role-name db-abfrage-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole
aws iam put-role-policy --role-name db-abfrage-rolle \
  --policy-name proxy-connect --policy-document file://lambda-policy.json
sleep 15

mkdir -p paket
cat > paket/app.py <<'EOF'
import os
import ssl
import boto3
import pg8000.native

HOST = os.environ["DB_HOST"]
USER = os.environ["DB_USER"]

def handler(event, context):
    token = boto3.client("rds").generate_db_auth_token(
        DBHostname=HOST, Port=5432, DBUsername=USER)
    con = pg8000.native.Connection(
        USER, host=HOST, port=5432, database=os.environ["DB_NAME"],
        password=token, ssl_context=ssl.create_default_context())
    try:
        return {"zeit": str(con.run("SELECT now()")[0][0])}
    finally:
        con.close()
EOF
python3 -m pip install --target paket pg8000
(cd paket && python3 -m zipfile -c ../paket.zip *)

aws lambda create-function --function-name db-abfrage \
  --runtime python3.14 --handler app.handler --timeout 15 \
  --role arn:aws:iam::$KONTO:role/db-abfrage-rolle \
  --zip-file fileb://paket.zip \
  --vpc-config SubnetIds=$(echo $SUBNETS | tr ' ' ','),SecurityGroupIds=$LAMBDA_SG \
  --environment "Variables={DB_HOST=$PROXY_HOST,DB_USER=dbadmin,DB_NAME=webshop}"
aws lambda wait function-active-v2 --function-name db-abfrage
```

## Prüfen, ob es geht
```bash
aws rds describe-db-proxy-targets --db-proxy-name webshop-proxy \
  --query 'Targets[].TargetHealth'
# erwartet: "State": "AVAILABLE" (dauert einige Minuten, wiederholen)

aws lambda invoke --function-name db-abfrage antwort.json && cat antwort.json
# erwartet: {"zeit": "2026-..."} und kein "FunctionError"
```

## Typische Fehler
- Target `UNAVAILABLE` → `db-sg` lässt `proxy-sg` nicht auf 5432 herein, oder die Proxy-Rolle darf das Secret nicht lesen.
- Lambda läuft ins Timeout → `proxy-sg` lässt `lambda-sg` nicht herein, oder `DB_HOST` ist falsch.
- IAM-Anmeldung abgelehnt → in der Policy muss die Proxy-ID `prx-…` stehen, nicht `db-…` und nicht der Name.
- `No module named 'pg8000'` → `paket.zip` enthält nur `app.py`, Paket neu bauen.

## Aufräumen
```bash
aws lambda delete-function --function-name db-abfrage

aws rds delete-db-proxy --db-proxy-name webshop-proxy
while aws rds describe-db-proxies --db-proxy-name webshop-proxy > /dev/null 2>&1; do sleep 15; done
aws iam delete-role-policy --role-name webshop-proxy-rolle --policy-name secret-lesen
aws iam delete-role --role-name webshop-proxy-rolle

aws ec2 revoke-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 5432 --source-group $PROXY_SG
aws ec2 delete-security-group --group-id $PROXY_SG

# Warten, bis Lambda seine Netzwerkschnittstellen entfernt hat (bis 20 Minuten).
# Die Rolle erst danach löschen, sonst bleiben sie hängen.
until [ "$(aws ec2 describe-network-interfaces --filters Name=group-id,Values=$LAMBDA_SG \
  --query 'length(NetworkInterfaces)' --output text)" = 0 ]; do sleep 30; done
aws ec2 delete-security-group --group-id $LAMBDA_SG
aws iam delete-role-policy --role-name db-abfrage-rolle --policy-name proxy-connect
aws iam detach-role-policy --role-name db-abfrage-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole
aws iam delete-role --role-name db-abfrage-rolle
aws logs delete-log-group --log-group-name /aws/lambda/db-abfrage
```

## Mehr dazu
- [AWS: RDS Proxy anlegen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-creating.html)
- [AWS: Rolle für RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-iam-setup.html)
- [AWS: Über den Proxy verbinden](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-connecting.html)
- [Lambda in der VPC](../lambda/lambda-in-vpc.md)
