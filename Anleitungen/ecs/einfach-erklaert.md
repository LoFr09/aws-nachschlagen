[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# ECS einfach erklärt

**Dienst:** ECS · **Stichwörter:** ecs, fargate, container, einfach erklärt, überblick, cluster, service, task, task definition, unbekannte aufgabe

## Ziel
ECS startet Container (verpackte Programme). Wie im Restaurant: Das Rezept beschreibt das Gericht, der Kellner sorgt für Nachschub.

## Wörter
| Wort | Heisst |
|---|---|
| Task Definition | Rezept: Image, Port, Rollen |
| Task | ein laufendes Gericht |
| Service | Kellner, ersetzt kaputte Tasks |
| Cluster | das Restaurant |
| Fargate | ohne eigene Server |
| Execution Role | Rechte zum Starten (Image, Logs) |
| Task Role | Rechte für deinen Code |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Container auf Fargate | [Cluster und Task Definition](cluster-und-task-definition-fargate.md) |
| Zwei Tasks, Load Balancer | [Service hinter ALB](service-hinter-alb-zwei-az.md) |
| Einmal laufen, dann fertig | [Einmaliger Task](einmaligen-task-starten.md) |
| Jede Nacht um 2 Uhr | [Geplanter Task](geplanter-task-mit-eventbridge.md) |
| Neue Version ausrollen | [Neues Image](neues-image-ausrollen.md) |
| Bei Fehler zurück | [Circuit Breaker](deployment-circuit-breaker-rollback.md) |
| Mehr Tasks bei Last | [Auto Scaling](service-auto-scaling-cpu.md) |
| Code liest S3 | [Task Role](task-role-fuer-aws-zugriff.md) |
| Passwort im Container | [Secret](aufgaben/passwort-sicher-in-den-container.md) |
| Dateien bleiben erhalten | [EFS](efs-volume-einbinden.md) |
| Services rufen sich auf | [Service Connect](service-connect-zwischen-services.md) |
| Ohne Internet | [Endpoints](task-im-privaten-subnetz-mit-endpoints.md) |
| Günstiger | [Fargate Spot](fargate-spot-verwenden.md) |

## Neue Aufgabe? So gehst du vor
1. Image in ECR? Welcher Port?
2. Rollen und Log Group anlegen.
3. Task Definition, Service, dann Extras.

## Prüfen
Service: Running gleich Desired, keine Fehler unter **Events**.

## Typische Fehler
- Task stoppt sofort → [Fehlersuche](fehlersuche-tasks-stoppen-sofort.md).
- Image nicht ladbar → öffentliche IP oder NAT fehlt.
- `AccessDenied` im Code → Recht gehört an die Task Role.
- Änderung wirkt nicht → Service auf neue Revision umstellen.
