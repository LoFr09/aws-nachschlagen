[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Einmaligen Task starten (run-task)

**Dienst:** ECS · **Stichwörter:** ecs, fargate, run-task, standalone task, einmaliger task, job, batch, migration, command override, overrides, exit code, tasks-stopped

## Ziel
Ein Container läuft einmal, macht seine Arbeit und stoppt. Ein Service würde ihn neu starten, darum hier keiner.

## Voraussetzungen
[Cluster und `ecsTaskExecutionRole`](cluster-und-task-definition-fargate.md), [VPC mit öffentlichem Subnetz](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)

## Schritte in der Konsole
1. CloudWatch → **Log groups** → **Create log group** → `/ecs/einmal-job`.
2. ECS → **Task definitions** → **Create new task definition** → **Create new task definition with JSON** → einfügen → **Create**:

```json
{
  "family": "einmal-job",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::111122223333:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "job",
      "image": "public.ecr.aws/docker/library/alpine:latest",
      "command": ["sh", "-c", "echo Job fertig"],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/einmal-job",
          "awslogs-region": "eu-central-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

3. **Clusters** → `webshop-cluster` → Tab **Tasks** → **Run task**.
4. **Compute options** → **Launch type** → **FARGATE**.
5. **Task definition** `einmal-job`, **Desired tasks** `1`.
6. **Networking** → VPC, öffentliches Subnetz, Security Group, **Public IP** an.
7. **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Eigenes Image | `image` im JSON |
| Anderer Befehl, nur dieses Mal | **Container Overrides** → **Command override** |
| Variable mitgeben | **Container Overrides** → **Add Environment Variable** |
| Regelmässig | [Geplanter Task](geplanter-task-mit-eventbridge.md) |

## Prüfen
**Tasks** → **Filter desired status** → **Stopped** → Task öffnen: Exit code `0`. Im Log steht `Job fertig`.

## Typische Fehler
- Image nicht ladbar → **Public IP** an, im privaten Subnetz NAT oder Endpoints.
- Exit code nicht `0` → Programm gescheitert, Log lesen.
- Task endet nie → Task auswählen → **Stop**. Er kostet, solange er läuft.

## Aufräumen
Task Definition: **Actions** → **Deregister**. Dann Log Group löschen.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-tasks-stoppen-sofort.md) · [AWS: Task einmalig starten](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/standalone-task-create.html)
