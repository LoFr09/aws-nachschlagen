[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Container stoppt sofort wieder

## Ziel
Der Container startet und ist gleich wieder weg. Du findest heraus, warum.

## Zuerst: den Grund finden
1. ECS → Cluster → Tab **Tasks** → **Filter desired status** → **Stopped**. Gestoppte Tasks siehst du nur 1 Stunde lang.
2. Den Task öffnen und **Stopped reason** lesen.
3. Unten suchen, was gleich aussieht.

## Fall 1: Das Image gibt es nicht
```
failed to resolve ref
```
**Das heisst:** Name oder Version (Tag) des Images ist falsch.

**Das machst du:** In ECR die Adresse des Images kopieren und in der Task Definition einsetzen.

## Fall 2: Kein Weg zum Image
```
i/o timeout
```
**Das heisst:** Der Container kommt nicht ins Internet und kann das Image nicht holen.

**Das machst du:** Im öffentlichen Subnetz **Public IP** einschalten, im privaten ein NAT Gateway nehmen. Ganz ohne Internet: [Endpoints](container-ohne-internet-laufen-lassen-endpoints.md).

## Fall 3: Dem Start fehlt ein Recht
```
role has the permissions
unable to pull secrets
```
**Das heisst:** Die Execution Role holt Image und Passwörter. Sie fehlt oder darf zu wenig.

**Das machst du:** Execution Role mit `AmazonECSTaskExecutionRolePolicy` eintragen. Bei Passwörtern zusätzlich [dieses Recht](../../Policy/ecs/container-bekommt-passwoerter-beim-start.md).

## Fall 4: Das Programm stürzt ab
```
Essential container in task exited
```
**Das heisst:** Der Container lief, aber das Programm darin hat aufgehört.

**Das machst du:** CloudWatch → **Log groups** → Log des Containers lesen. Steht dort `exec format error`, das Image für `linux/amd64` neu bauen.

## Fall 5: Zu wenig Speicher
```
OutOfMemoryError
```
**Das heisst:** Das Programm braucht mehr Arbeitsspeicher.

**Das machst du:** In der Task Definition mehr **Memory** geben.

## Fall 6: Load Balancer hält ihn für kaputt
```
health checks
```
**Das heisst:** Der Load Balancer bekommt keine Antwort.

**Das machst du:** Port, Pfad und Firewall prüfen. Startet das Programm langsam, mehr Startzeit geben.

## Seltener
- `failed to initialize logging driver`: Log-Gruppe anlegen.
- `EFS`: [Port 2049 freigeben](dateien-des-containers-behalten-efs.md).

## Prüfen
Beim Service ist **Running** gleich gross wie **Desired**.

## Typische Fehler
- Gleiche Meldung trotz Korrektur → Der Service nutzt noch die alte Fassung. [Neue ausrollen](neue-version-des-containers-veroeffentlichen.md).

## Aufräumen
Nichts nötig.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Policy: Execution Role](../../Policy/ecs/container-darf-starten-und-logs-schreiben-execution-role.md) · [AWS: Meldungen gestoppter Tasks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-error-codes.html)

---

**Dienst:** ECS · **Stichwörter:** ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting, Tasks
