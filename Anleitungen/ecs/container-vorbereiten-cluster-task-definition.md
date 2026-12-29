[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Container vorbereiten (Cluster, Task Definition)

## Ziel
Die Task Definition ist das Rezept für deinen Container (verpacktes Programm). Er läuft im Cluster. Fargate heisst: ohne Server.

## Voraussetzungen
[Image `webshop:v1` in ECR](../ecr/eigenes-image-hochladen-push.md)

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **AWS service** → **Elastic Container Service** → **Elastic Container Service Task**.
2. `AmazonECSTaskExecutionRolePolicy` anhaken → Name `ecsTaskExecutionRole` → **Create role** (falls sie fehlt).
3. CloudWatch → **Log groups** → **Create log group** → `/ecs/webshop-api`.
4. ECS → **Clusters** → **Create cluster** → `webshop-cluster`, AWS Fargate → **Create**.
5. **Task definitions** → **Create new task definition** → Family `webshop-api`.
6. Launch type **AWS Fargate**, **Linux/X86_64**, CPU `.25 vCPU`, Memory `.5 GB`.
7. Task execution role `ecsTaskExecutionRole`.
8. Container: Name `webshop`, Image URI, Container port `80`.
9. **Use log collection** an, Log-Gruppe `/ecs/webshop-api`, Präfix `ecs`.
10. **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Mehr Leistung | `.5 vCPU` mit 1 bis 4 GB |
| Graviton / ARM | **Linux/ARM64**, Image für arm64 |
| Umgebungsvariable | **Environment variables** |
| Code nutzt AWS | [Task Role](container-darf-auf-s3-und-anderes-zugreifen-task-role.md) |
| JSON gegeben | **Create new task definition with JSON** |

## Prüfen
**Task definitions** zeigt `webshop-api`, Revision (Fassung) 1.

## Typische Fehler
- CPU und Memory ungültig → `.25 vCPU` mit `.5 GB`.
- `failed to initialize logging driver` → Log-Gruppe fehlt.
- Image nicht ladbar → Execution Role fehlt.

## Aufräumen
Services, Task Definition (**Actions** → **Deregister**), Cluster, Log-Gruppe.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Danach: Service](container-mit-load-balancer-service.md) · [Policy: Execution Role](../../Policy/ecs/container-darf-starten-und-logs-schreiben-execution-role.md) · [AWS: Task Definition](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-task-definition.html)

---

**Dienst:** ECS · **Stichwörter:** ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition
