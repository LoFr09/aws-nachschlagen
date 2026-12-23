[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service Connect: ein Service ruft den anderen per Name auf

**Dienst:** ECS · **Stichwörter:** ecs, service connect, service discovery, namespace, cloud map, clientAliases, portName, dnsName, microservices, interner aufruf, bad address, could not resolve host

## Ziel
Der Service `aufrufer` erreicht den Service `web` über `http://web`. Ohne Load Balancer, ohne IP.

## Voraussetzungen
- Rolle `ecsTaskExecutionRole`: [Cluster und Task Definition](cluster-und-task-definition-fargate.md).
- VPC `10.0.0.0/16` mit öffentlichem Subnetz `10.0.1.0/24`: [Eigene VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. EC2 → **Security Groups** → `connect-sg` anlegen, danach inbound **HTTP** (80) mit Source `connect-sg` ergänzen.
2. ECS → **Create cluster** → `connect-cluster`, **Service Connect defaults** → Default namespace `intern` → **Create**.
3. Beide Task Definitions anlegen (CLI-Schritt 3). Das Port Mapping von `web` braucht einen **Namen**.
4. Zuerst Service `web` anlegen, mit `connect-sg` → **Service Connect** → **Turn on Service Connect** → **Client and server**.
5. Port alias `web`, DNS `web`, Port `80` → **Create**.
6. Wenn `web` läuft: Service `aufrufer` anlegen, mit `connect-sg` → **Turn on Service Connect** → **Client side only** → **Create**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
VPC_ID=$(aws ec2 describe-vpcs --filters Name=cidr-block,Values=10.0.0.0/16 \
  --query 'Vpcs[0].VpcId' --output text)
PUB_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.1.0/24 \
  --query 'Subnets[0].SubnetId' --output text)

# 1. Cluster mit Namespace
aws ecs create-cluster --cluster-name connect-cluster --service-connect-defaults namespace=intern
until [ "$(aws ecs describe-clusters --clusters connect-cluster \
  --query 'clusters[0].status' --output text)" = ACTIVE ]; do sleep 5; done

# 2. Security Group: Port 80 von sich selbst
SG=$(aws ec2 create-security-group --group-name connect-sg --description "Service Connect" \
  --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 80 --source-group $SG

# 3. Zwei Task Definitions. Bei web ist "name" im portMapping Pflicht.
aws logs create-log-group --log-group-name /ecs/connect
LOG='"logConfiguration":{"logDriver":"awslogs","options":{"awslogs-group":"/ecs/connect","awslogs-region":"'$AWS_REGION'","awslogs-stream-prefix":"ecs"}}'
KOPF='"requiresCompatibilities":["FARGATE"],"networkMode":"awsvpc","cpu":"512","memory":"1024","executionRoleArn":"arn:aws:iam::'$KONTO':role/ecsTaskExecutionRole"'
cat > web.json <<EOF
{ "family": "connect-web", $KOPF,
  "containerDefinitions": [{
    "name": "web", "image": "public.ecr.aws/docker/library/nginx:alpine",
    "portMappings": [{ "name": "web", "containerPort": 80, "protocol": "tcp", "appProtocol": "http" }],
    $LOG }] }
EOF
cat > aufrufer.json <<EOF
{ "family": "connect-aufrufer", $KOPF,
  "containerDefinitions": [{
    "name": "aufrufer", "image": "public.ecr.aws/docker/library/alpine:latest",
    "command": ["sh", "-c", "while true; do wget -qO- http://web | grep '<title>'; sleep 10; done"],
    $LOG }] }
EOF
aws ecs register-task-definition --cli-input-json file://web.json
aws ecs register-task-definition --cli-input-json file://aufrufer.json

# 4. Zuerst der Server
NETZ="awsvpcConfiguration={subnets=[$PUB_A],securityGroups=[$SG],assignPublicIp=ENABLED}"
aws ecs create-service --cluster connect-cluster --service-name web \
  --task-definition connect-web --desired-count 1 --launch-type FARGATE \
  --network-configuration "$NETZ" \
  --service-connect-configuration '{"enabled":true,"services":[{"portName":"web","clientAliases":[{"port":80,"dnsName":"web"}]}]}'
aws ecs wait services-stable --cluster connect-cluster --services web

# 5. Dann der Aufrufer (nur Client)
aws ecs create-service --cluster connect-cluster --service-name aufrufer \
  --task-definition connect-aufrufer --desired-count 1 --launch-type FARGATE \
  --network-configuration "$NETZ" \
  --service-connect-configuration enabled=true
aws ecs wait services-stable --cluster connect-cluster --services aufrufer
```

## Prüfen, ob es geht
```bash
sleep 20
aws logs tail /ecs/connect --since 5m | grep title
```
Erwartet: alle 10 Sekunden `<title>Welcome to nginx!</title>`.

## Typische Fehler
- `bad address 'web'` → der Aufrufer lief vor `web`: `aws ecs update-service --cluster connect-cluster --service aufrufer --force-new-deployment`.
- Name unbekannt in einem Task aus `run-task` → als Service starten, nur dort gilt Service Connect.
- `portName` wird abgelehnt → dem Port Mapping in der Task Definition einen `name` geben.
- Timeout oder 503 → Security Group muss Port 80 von sich selbst erlauben.
- Antwort bricht nach 15 Sekunden ab → im Service `timeout` mit `perRequestTimeoutSeconds` setzen.

## Aufräumen
```bash
NS_ARN=$(aws ecs describe-clusters --clusters connect-cluster \
  --query 'clusters[0].serviceConnectDefaults.namespace' --output text)
NS_ID=${NS_ARN##*/}
aws ecs delete-service --cluster connect-cluster --service aufrufer --force
aws ecs delete-service --cluster connect-cluster --service web --force
aws ecs wait services-inactive --cluster connect-cluster --services aufrufer web
aws ecs delete-cluster --cluster connect-cluster
aws ecs deregister-task-definition --task-definition connect-web:1
aws ecs deregister-task-definition --task-definition connect-aufrufer:1
# Reste im Namespace löschen, dann den Namespace
for S in $(aws servicediscovery list-services --filters Name=NAMESPACE_ID,Values=$NS_ID \
  --query 'Services[].Id' --output text); do aws servicediscovery delete-service --id $S; done
aws servicediscovery delete-namespace --id $NS_ID
aws logs delete-log-group --log-group-name /ecs/connect
aws ec2 delete-security-group --group-id $SG
```

## Mehr dazu
- [AWS: Service Connect mit der CLI](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-service-connect.html)
- [AWS: Bestandteile von Service Connect](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-connect-concepts-deploy.html)
- [Service hinter ALB](service-hinter-alb-zwei-az.md)
