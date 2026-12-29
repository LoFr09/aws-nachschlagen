[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Container ohne Internet laufen lassen (Endpoints)

## Ziel
Ein Container läuft ohne Internet. Image und Logs gehen über VPC Endpoints (private Türen zu AWS-Diensten).

## Voraussetzungen
[Private Subnetze](../vpc/eigenes-netz-erstellen-vpc-mit-subnetzen.md), DNS in der VPC an, [Task Definition](container-vorbereiten-cluster-task-definition.md). Das Image liegt im eigenen ECR, nicht bei Docker Hub.

## Schritte in der Konsole
1. EC2 → **Security Groups** → `task-privat-sg` anlegen, Inbound leer.
2. `endpoint-sg` anlegen, Inbound **HTTPS** (443), Quelle `task-privat-sg`.
3. VPC → **Endpoints** → **Create endpoint** → `com.amazonaws.eu-central-1.s3`, **Gateway**, private Route Table → **Create endpoint**.
4. **Create endpoint** → `com.amazonaws.eu-central-1.ecr.api`, **Interface**, deine VPC.
5. **Enable DNS name** an, beide privaten Subnetze, `endpoint-sg` → **Create endpoint**.
6. Schritte 4 und 5 für `ecr.dkr` und `logs` wiederholen.
7. Warten, bis alle **Available** sind.
8. Task oder Service starten: private Subnetze, `task-privat-sg`, **Public IP** aus.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Passwort aus Secrets Manager | auch `secretsmanager` |
| Parameter Store | auch `ssm` |
| Shell im Container | auch `ssmmessages` |
| Internet erlaubt | [NAT Gateway](../vpc/internet-fuer-private-server-nat-gateway.md) statt Endpoints |

## Prüfen
Task steht auf **Running**. Im Log erscheint die Startmeldung.

## Typische Fehler
- `unable to pull … registry auth` → `ecr.api` fehlt oder Port 443 ist zu.
- Pull hängt → S3 Gateway an die private Route Table hängen.
- Fehler bei Logs → `logs` und Log Group anlegen.
- Image von aussen → [nach ECR kopieren](../ecr/fremdes-image-nach-aws-kopieren.md).

## Aufräumen
Service, Endpoints, `endpoint-sg`, `task-privat-sg`. Interface Endpoints kosten pro Stunde und Zone.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [AWS: Endpoints für ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/vpc-endpoints.html)

---

**Dienst:** ECS, VPC · **Stichwörter:** ecs, fargate, privates subnetz, ohne internet, ohne nat, vpc endpoint, ecr.api, ecr.dkr, logs, s3 gateway endpoint, CannotPullContainerError, ResourceInitializationError, assignPublicIp DISABLED, Fargate-Task
