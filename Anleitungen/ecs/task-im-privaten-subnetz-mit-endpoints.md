[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fargate-Task im privaten Subnetz ohne NAT (VPC Endpoints)

**Dienst:** ECS, VPC · **Stichwörter:** ecs, fargate, privates subnetz, ohne internet, ohne nat, vpc endpoint, ecr.api, ecr.dkr, logs, s3 gateway endpoint, CannotPullContainerError, ResourceInitializationError, assignPublicIp DISABLED

## Ziel
Ein Task läuft im privaten Subnetz ohne Internet. Image und Logs gehen über VPC Endpoints.

| Endpoint | Typ | Wofür |
|---|---|---|
| `ecr.api`, `ecr.dkr` | Interface | Anmeldung und Image |
| `s3` | Gateway | Image-Layer |
| `logs` | Interface | CloudWatch Logs |
| `secretsmanager`, `ssm` | Interface | nur bei Secrets oder Parametern in der Task Definition |
| `ssmmessages` | Interface | nur für ECS Exec |

## Voraussetzungen
- VPC `10.0.0.0/16` mit DNS eingeschaltet, private Subnetze `10.0.11.0/24` und `10.0.12.0/24`: [Eigene VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Cluster `webshop-cluster` und Task Definition `webshop-api`: [Cluster und Task Definition](cluster-und-task-definition-fargate.md).
- Das Image liegt in **deinem privaten ECR**. Docker Hub und `public.ecr.aws` sind ohne Internet nicht erreichbar.

## Schritte in der Konsole
1. EC2 → **Security Groups** → `task-privat-sg` anlegen, inbound leer.
2. `endpoint-sg` anlegen, inbound **HTTPS** (443), Source `task-privat-sg`.
3. VPC → **Endpoints** → **Create endpoint** → `com.amazonaws.eu-central-1.s3`, Type **Gateway**, private Route Table → **Create endpoint**.
4. **Create endpoint** → `com.amazonaws.eu-central-1.ecr.api`, Type **Interface**.
5. VPC wählen, **Additional settings** → **Enable DNS name** angehakt lassen, beide privaten Subnetze, `endpoint-sg` → **Create endpoint**.
6. Schritte 4 und 5 für `ecr.dkr` und `logs` wiederholen.
7. Warten, bis alle **Available** sind.
8. Task oder Service starten: private Subnetze, `task-privat-sg`, **Public IP** aus.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. IDs holen
VPC_ID=$(aws ec2 describe-vpcs --filters Name=cidr-block,Values=10.0.0.0/16 \
  --query 'Vpcs[0].VpcId' --output text)
PRIV_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.11.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
PRIV_B=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.12.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
RT_PRIV=$(aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=$PRIV_A \
  --query 'RouteTables[0].RouteTableId' --output text)
echo $VPC_ID $PRIV_A $PRIV_B $RT_PRIV

# 2. Security Groups
TASK_SG=$(aws ec2 create-security-group --group-name task-privat-sg --description "Task privat" \
  --vpc-id $VPC_ID --query GroupId --output text)
VPCE_SG=$(aws ec2 create-security-group --group-name endpoint-sg --description "VPC Endpoints" \
  --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $VPCE_SG \
  --protocol tcp --port 443 --source-group $TASK_SG

# 3. S3 Gateway Endpoint (kostenlos). Gibt es schon einen: weglassen.
VPCE_IDS=$(aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.$AWS_REGION.s3 --route-table-ids $RT_PRIV \
  --query VpcEndpoint.VpcEndpointId --output text)

# 4. Interface Endpoints
for DIENST in ecr.api ecr.dkr logs; do
  ID=$(aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Interface \
    --service-name com.amazonaws.$AWS_REGION.$DIENST --subnet-ids $PRIV_A $PRIV_B \
    --security-group-ids $VPCE_SG --private-dns-enabled \
    --query VpcEndpoint.VpcEndpointId --output text)
  VPCE_IDS="$VPCE_IDS $ID"
done

# 5. Warten, bis nichts mehr «pending» ist
while aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $VPCE_IDS \
  --query 'VpcEndpoints[].State' --output text | grep -qi pending; do sleep 10; done

# 6. Task starten, ohne öffentliche IP
TASK=$(aws ecs run-task --cluster webshop-cluster --task-definition webshop-api --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$PRIV_A,$PRIV_B],securityGroups=[$TASK_SG],assignPublicIp=DISABLED}" \
  --query 'tasks[0].taskArn' --output text)
aws ecs wait tasks-running --cluster webshop-cluster --tasks $TASK
```

## Prüfen, ob es geht
```bash
aws ecs describe-tasks --cluster webshop-cluster --tasks $TASK \
  --query 'tasks[0].{Status:lastStatus,Grund:stoppedReason}'
aws logs tail /ecs/webshop-api --since 10m
```
Erwartet: `RUNNING`, kein Grund, und im Log steht die Startmeldung des Containers.

## Typische Fehler
- `unable to pull secrets or registry auth` → `ecr.api` fehlt oder `endpoint-sg` lässt Port 443 nicht zu.
- Pull startet und läuft in einen Timeout → S3 Gateway Endpoint an die private Route Table hängen.
- Task stoppt wegen Logging → `logs`-Endpoint und Log Group anlegen.
- Alles da, trotzdem Timeout → **Enable DNS name** am Endpoint und DNS der VPC einschalten.
- Pull von `docker.io` oder `public.ecr.aws` scheitert → [Image nach ECR kopieren](../ecr/image-aus-anderer-registry-kopieren.md).

## Aufräumen
Interface Endpoints kosten pro Stunde und AZ.
```bash
aws ecs stop-task --cluster webshop-cluster --task $TASK
aws ecs wait tasks-stopped --cluster webshop-cluster --tasks $TASK
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $VPCE_IDS
# Warten, bis die Netzwerkschnittstellen weg sind
until [ "$(aws ec2 describe-network-interfaces --filters Name=group-id,Values=$VPCE_SG,$TASK_SG \
  --query 'length(NetworkInterfaces)' --output text)" = 0 ]; do sleep 10; done
aws ec2 delete-security-group --group-id $VPCE_SG
aws ec2 delete-security-group --group-id $TASK_SG
```

## Mehr dazu
- [AWS: Endpoints für ECS und Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/vpc-endpoints.html)
- [AWS: Endpoints für ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [VPC Endpoints für S3 und SSM](../vpc/vpc-endpoints-s3-und-ssm.md)
