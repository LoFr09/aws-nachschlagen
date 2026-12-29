[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: docker push oder pull mit ECR geht nicht

**Dienst:** ECR · **Stichwörter:** ecr, no basic auth credentials, 403 forbidden, denied, name unknown, repository does not exist, not found, pull access denied, token expired, timeout, CannotPullContainerError, ImageTagAlreadyExistsException, exec format error

## Ziel
Du findest heraus, warum das Hochladen (Push) oder Holen (Pull) eines Images scheitert.

## Der Reihe nach prüfen
| Meldung | Nachsehen und beheben |
|---|---|
| `no basic auth credentials`, Token abgelaufen | Repository → **View push commands** → ersten Befehl neu ausführen. Gilt 12 Stunden und nur für diese Region |
| `name unknown` | ECR → **Repositories**: Gibt es den Namen in dieser Region? Sonst anlegen |
| `not found` | Repository öffnen: Gibt es das Tag? Ohne Angabe sucht Docker `latest` |
| `403 Forbidden`, `denied` | Kontonummer und Region in der Adresse, dann [Rechte](../../Policy/ecr/ecr-push.md) prüfen |
| Timeout, hängt | Internet, NAT oder [VPC Endpoints](zugriff-ueber-vpc-endpoints.md) prüfen |
| Tag existiert schon | neues Tag nehmen: [Tag Immutability](image-tags-unveraenderlich.md) |
| `exec format error` | mit `--platform linux/amd64` neu bauen |
| `toomanyrequests` | Docker Hub bremst: [Image kopieren](image-aus-anderer-registry-kopieren.md) |

Bei `403` auch **Permissions** im Repository ansehen. Ein **Deny** dort sperrt immer. Bei einem anderen Konto braucht es die [Repository Policy](repository-policy-fuer-anderes-konto.md).

## Prüfen
Den gleichen Befehl nochmals ausführen. Nach dem Push steht das Tag im Repository.

## Typische Fehler
- Lokal geht es, in ECS nicht → [Tasks stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md).
- `sudo docker push` ohne Anmeldung → auch die Anmeldung mit `sudo docker login`.
- `Filesystem verification failed` → Platte voll, mit `df -h` prüfen.
- Image ist archiviert → zuerst in ECR wiederherstellen.

## Aufräumen
Nichts.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Docker-Fehler](https://docs.aws.amazon.com/AmazonECR/latest/userguide/common-errors-docker.html) · [AWS: Rechte für Push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html)
