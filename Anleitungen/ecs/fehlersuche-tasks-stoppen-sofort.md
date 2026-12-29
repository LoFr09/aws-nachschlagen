[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Tasks starten und stoppen sofort wieder

**Dienst:** ECS · **Stichwörter:** ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting

## Ziel
Du findest heraus, warum ein Task (laufender Container) nicht am Leben bleibt.

## Der Reihe nach prüfen
1. ECS → Cluster → Service → **Events** lesen.
2. Cluster → **Tasks** → **Filter desired status** → **Stopped** (nur 1 Stunde sichtbar).
3. Task öffnen → **Stopped reason** und Exit code lesen.
4. CloudWatch → **Log groups** → `/ecs/webshop-api` lesen.
5. Meldung suchen:

| Meldung enthält | Beheben |
|---|---|
| `failed to resolve ref` | Image oder Tag falsch, mit ECR vergleichen |
| `role has the permissions` | Execution Role mit `AmazonECSTaskExecutionRolePolicy` eintragen |
| `i/o timeout`, `network configuration` | Public IP, NAT Gateway oder [Endpoints](task-im-privaten-subnetz-mit-endpoints.md), dazu Route `0.0.0.0/0` |
| `unable to pull secrets` | Execution Role braucht [Recht aufs Secret](../../Policy/ecs/ecs-execution-role-secrets.md), sonst Netz |
| `failed to initialize logging driver` | Log-Gruppe anlegen |
| `EFS` | [Port 2049 und Security Groups](efs-volume-einbinden.md) |
| `exec format error` (im Log) | Image für `linux/amd64` neu bauen |
| `Essential container in task exited` | Programm stürzt ab, Log lesen |
| `OutOfMemoryError` | mehr Memory in der Task Definition |
| `health checks` | Port, Pfad, Security Group prüfen, Startzeit erhöhen |

## Prüfen
Service: Running gleich Desired, keine neue Stopp-Meldung.

## Typische Fehler
- Gleiche Meldung trotz Korrektur → [neue Revision ausrollen](neues-image-ausrollen.md).
- Gar kein Task → Task Definition inaktiv, neue Revision anlegen.
- Unklar → Image als [einzelnen Task](einmaligen-task-starten.md) starten. Läuft er, liegt es am Service oder Load Balancer.

## Aufräumen
Nichts. Gestoppte Tasks verschwinden von selbst.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Policy: Execution Role](../../Policy/ecs/ecs-task-execution-role.md) · [AWS: Meldungen gestoppter Tasks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-error-codes.html)
