[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EFS-Volume in einen Fargate-Task einbinden

**Dienst:** ECS, EFS · **Stichwörter:** ecs, fargate, efs, volume, mountpoints, efsVolumeConfiguration, mount target, nfs, port 2049, persistente daten, gemeinsamer speicher, ResourceInitializationError, failed to invoke EFS utils

## Ziel
EFS ist ein Netzlaufwerk. Der Container sieht es unter `/daten`. Die Dateien bleiben nach seinem Ende.

## Voraussetzungen
[Cluster und Task Definition](cluster-und-task-definition-fargate.md), [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) mit DNS an.

## Schritte in der Konsole
1. EC2 → **Security Groups** (Firewall) → `efs-task-sg` anlegen, Inbound leer.
2. `efs-sg` anlegen, Inbound **NFS** (2049), Quelle `efs-task-sg`.
3. EFS → **Create file system** → Name `task-daten`, deine VPC → **Customize** → **Next**.
4. Bei jeder Zone die Security Group durch `efs-sg` ersetzen → **Next**.
5. Policy leer lassen → **Next** → **Create**.
6. ECS → **Task definitions** → deine Definition → **Create new revision** → **Storage** → **Add volume**.
7. **Volume name** `daten`, **Volume type** **EFS**, **File system ID** wählen.
8. **Advanced configurations** → **Transit encryption** anhaken.
9. **Add mount point** → Container, **Source volume** `daten`, **Container path** `/daten` → **Create**.
10. Service mit neuer Revision und zusätzlich `efs-task-sg` ausrollen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Anderer Ordner | **Container path** |
| Container darf nur lesen | **Read only** anhaken |
| Nur Zwischenspeicher | **Storage** → **Amount**, bis 200 GiB |

## Prüfen
Datei unter `/daten` anlegen ([Shell](ecs-exec-shell-im-container.md)), Task ersetzen: Datei ist noch da.

## Typische Fehler
- `ResourceInitializationError … EFS` → Port 2049 und `efs-task-sg` am Task prüfen.
- Name nicht gefunden → DNS hostnames und DNS resolution einschalten.
- Fehler in einer Zone → dort fehlt ein Mount Target (Netzanschluss).

## Aufräumen
Service, dann EFS (**Delete**, löscht alle Daten), `efs-sg`, `efs-task-sg`. EFS kostet nach Menge.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [AWS: EFS in der Task Definition](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specify-efs-config.html)
