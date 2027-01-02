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
| Container auf Fargate | [Task Definition](task-definition.md) |
| Zwei Tasks, Load Balancer | [Service erstellen](service-erstellen.md) |
| Einmal laufen, dann fertig | [Einmal starten](einmal-starten.md) |
| Jede Nacht um 2 Uhr | [Zeitplan](zeitplan.md) |
| Neue Version ausrollen | [Neue Version](neue-version.md) |
| Bei Fehler zurück | [Rollback](rollback.md) |
| Mehr Tasks bei Last | [Mehr Container](mehr-container.md) |
| Code liest S3 | [Task Role](task-role.md) |
| Passwort im Container | [Passwort geben](aufgaben/passwort-geben.md) |
| Dateien bleiben erhalten | [Dateien (EFS)](dateien-efs.md) |
| Services rufen sich auf | [Service Connect](service-connect.md) |
| Ohne Internet | [Ohne Internet](ohne-internet.md) |
| Günstiger | [Fargate Spot](fargate-spot.md) |

## Neue Aufgabe? So gehst du vor
1. Image in ECR? Welcher Port?
2. Rollen und Log Group anlegen.
3. Task Definition, Service, dann Extras.

## Prüfen
Service: Running gleich Desired, keine Fehler unter **Events**.

## Typische Fehler
- Task stoppt sofort → [Fehlersuche](hilfe-container.md).
- Image nicht ladbar → öffentliche IP oder NAT fehlt.
- `AccessDenied` im Code → Recht gehört an die Task Role.
- Änderung wirkt nicht → Service auf neue Revision umstellen.

---

**Dienst:** ECS · **Stichwörter:** ecs, fargate, container, einfach erklärt, überblick, cluster, service, task, task definition, unbekannte aufgabe
