[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# ECS einfach erklärt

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
| Container auf Fargate | [Container vorbereiten (Cluster, Task Definition)](container-vorbereiten-cluster-task-definition.md) |
| Zwei Tasks, Load Balancer | [Container mit Load Balancer (Service)](container-mit-load-balancer-service.md) |
| Einmal laufen, dann fertig | [Container einmal laufen lassen (Task)](container-einmal-laufen-lassen-task.md) |
| Jede Nacht um 2 Uhr | [Container nach Zeitplan starten](container-nach-zeitplan-starten.md) |
| Neue Version ausrollen | [Neue Version des Containers veröffentlichen](neue-version-des-containers-veroeffentlichen.md) |
| Bei Fehler zurück | [Bei Fehler zurück zur alten Version (Circuit Breaker)](bei-fehler-zurueck-zur-alten-version-circuit-breaker.md) |
| Mehr Tasks bei Last | [Mehr Container bei hoher CPU](mehr-container-bei-hoher-cpu.md) |
| Code liest S3 | [Container darf auf S3 und anderes zugreifen (Task Role)](container-darf-auf-s3-und-anderes-zugreifen-task-role.md) |
| Passwort im Container | [Passwort sicher in den Container geben](aufgaben/passwort-sicher-in-den-container-geben.md) |
| Dateien bleiben erhalten | [Dateien des Containers behalten (EFS)](dateien-des-containers-behalten-efs.md) |
| Services rufen sich auf | [Container rufen sich mit Namen auf (Service Connect)](container-rufen-sich-mit-namen-auf-service-connect.md) |
| Ohne Internet | [Container ohne Internet laufen lassen (Endpoints)](container-ohne-internet-laufen-lassen-endpoints.md) |
| Günstiger | [Container günstiger laufen lassen (Spot)](container-guenstiger-laufen-lassen-spot.md) |

## Neue Aufgabe? So gehst du vor
1. Image in ECR? Welcher Port?
2. Rollen und Log Group anlegen.
3. Task Definition, Service, dann Extras.

## Prüfen
Service: Running gleich Desired, keine Fehler unter **Events**.

## Typische Fehler
- Task stoppt sofort → [Fehlersuche](hilfe-container-stoppt-sofort-wieder.md).
- Image nicht ladbar → öffentliche IP oder NAT fehlt.
- `AccessDenied` im Code → Recht gehört an die Task Role.
- Änderung wirkt nicht → Service auf neue Revision umstellen.

---

**Dienst:** ECS · **Stichwörter:** ecs, fargate, container, einfach erklärt, überblick, cluster, service, task, task definition, unbekannte aufgabe
