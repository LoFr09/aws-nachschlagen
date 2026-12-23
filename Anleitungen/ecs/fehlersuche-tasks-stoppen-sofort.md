[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Tasks starten und stoppen sofort wieder

**Dienst:** ECS · **Stichwörter:** ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting

## Ziel

Herausfinden, warum Tasks eines Service nicht laufen bleiben, und die Ursache beheben.

## Voraussetzungen

- Service, der Tasks startet, siehe [service-hinter-alb-zwei-az.md](service-hinter-alb-zwei-az.md).
- Gestoppte Tasks sind in der Konsole nur kurz sichtbar (laut Doku 1 Stunde). Schnell nachsehen.

## Schritte in der Konsole

1. Cluster `webshop-cluster`, Service `webshop-api`, Reiter **Events**: Hier steht, was ECS tut: Tasks gestartet, Tasks gestoppt, Targets deregistriert, Health Checks fehlgeschlagen.
2. Cluster, Reiter **Tasks**, Filter **Filter desired status** auf **Stopped** stellen.
3. Gestoppten Task öffnen. Oben steht der Stopped reason, beim Container der Exit code und der Grund.
4. Läuft der Container kurz und bricht dann ab: CloudWatch Logs, Log-Gruppe `/ecs/webshop-api`, Stream `ecs/webshop/<task-id>` lesen.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1

# 1. Was sagt der Service? Die letzten 10 Events
aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].events[:10].[createdAt,message]' --output table

# 2. Gestoppte Tasks auflisten
STOPPED=$(aws ecs list-tasks --cluster webshop-cluster --desired-status STOPPED \
  --query 'taskArns[0]' --output text)

# 3. Grund ansehen: stopCode, stoppedReason, und pro Container exitCode und reason
aws ecs describe-tasks --cluster webshop-cluster --tasks $STOPPED \
  --query 'tasks[0].{Code:stopCode,Grund:stoppedReason,Container:containers[].{Name:name,Exit:exitCode,Grund:reason}}'

# 4. Logs des Containers (falls er überhaupt gestartet ist)
aws logs tail /ecs/webshop-api --since 30m
```

## Prüfen, ob es geht

Nach der Behebung:

```bash
aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].{Running:runningCount,Desired:desiredCount}'
```

Erwartet: `Running` gleich `Desired`, und die Events melden keine neu gestoppten Tasks mehr.

## Typische Fehler

Die Meldung im `stoppedReason` oder beim Container führt zur Ursache. Wichtig ist der genaue Text, nicht nur das Wort «Error».

- `CannotPullContainerError ... failed to resolve ref` → Image oder Tag gibt es nicht → Image URI in der Task Definition mit `aws ecr describe-images --repository-name webshop` vergleichen.
- «The task can't pull the image. Check that the role has the permissions...» → Execution Role fehlt oder hat keine ECR-Rechte → `ecsTaskExecutionRole` mit `AmazonECSTaskExecutionRolePolicy` eintragen.
- «request canceled while waiting for connection», «i/o timeout», «Check your task network configuration» → Task kommt nicht zu ECR → in öffentlichen Subnetzen `assignPublicIp=ENABLED`, in privaten Subnetzen NAT Gateway oder VPC Endpoints. Die Route `0.0.0.0/0` zum IGW prüfen.
- `ResourceInitializationError` mit «unable to pull secrets or registry auth» → gleiches Netzproblem, oder fehlende Rechte für Secrets Manager / Parameter Store an der Execution Role.
- `failed to initialize logging driver` → Log-Gruppe aus `awslogs-group` existiert nicht → Log-Gruppe anlegen.
- `exec format error` im Log → Image für die falsche CPU-Architektur gebaut (z. B. arm64 vom Mac) → mit `--platform linux/amd64` neu bauen oder `runtimePlatform` anpassen.
- «Essential container in task exited», Exit code 1 oder ähnlich → die Anwendung selbst stürzt ab → Logs in CloudWatch lesen.
- Meldung mit `OutOfMemoryError` → zu wenig Memory → Task-Memory erhöhen (gültiges Fargate-Paar wählen).
- Task läuft, wird aber nach einiger Zeit ersetzt, die Events melden fehlgeschlagene Health Checks des Load Balancers → Health Check scheitert → Task-SG muss Port 80 von der ALB-SG zulassen, Health-Check-Pfad muss 200 liefern, ggf. `--health-check-grace-period-seconds` erhöhen.
- Service erstellt gar keine Tasks, Event nennt eine inaktive Task Definition → Task Definition registrieren.

Gegenprobe: Läuft dasselbe Image als einzelner Task (`aws ecs run-task`) mit denselben Subnetzen, liegt das Problem am Service oder am Load Balancer, nicht am Image.

## Aufräumen

Nichts Eigenes. Gestoppte Tasks verschwinden von selbst.

## Passende Policys

- [ECS Task Execution Role](../../Policy/ecs/ecs-task-execution-role.md)
- [Execution Role mit Secrets](../../Policy/ecs/ecs-execution-role-secrets.md)
- [Logs lesen](../../Policy/cloudwatch/logs-lesen.md)
- [ECR Pull](../../Policy/ecr/ecr-pull.md)
