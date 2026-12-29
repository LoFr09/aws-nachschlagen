[Startseite](../../README.md) · [CodeBuild](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CodeBuild-Projekt anlegen, das ein Docker-Image baut und nach ECR pusht (Privileged Mode)

**Dienst:** CodeBuild · **Stichwörter:** codebuild, build projekt, create-project, privileged mode, privilegiert, docker, ecr push, service role, s3 quelle, source.zip, start-build, build log, managed image

## Ziel
CodeBuild ist ein Computer, der nur zum Bauen angeht. Er holt deinen Code aus S3, baut ein Docker-Image und legt es in ECR (Lager für Images).

## Voraussetzungen
- [Repository `webshop`](../ecr/repository-anlegen-image-pushen.md) in ECR.
- S3-Bucket mit `source.zip`. Darin liegen `Dockerfile`, [`buildspec.yml`](buildspec-docker-ecr.md) und `index.html` **direkt**, ohne Ordner.

## Schritte in der Konsole
1. CodeBuild → **Build projects** → **Create build project** → `webshop-build`.
2. Source: **Amazon S3**, dein Bucket, S3 object key `source.zip`.
3. Environment: **On-demand**, **Managed image**, **EC2**, Amazon Linux, Standard, `aws/codebuild/amazonlinux-x86_64-standard:5.0`.
4. **Privileged** ankreuzen. Ohne das geht kein `docker`-Befehl.
5. **New service role** (Rechte), Namen merken.
6. **Use a buildspec file**, Artifacts **No artifacts**, CloudWatch logs an lassen.
7. **Create build project**.
8. IAM → **Roles** → neue Rolle → **Add permissions** → **Create inline policy** → JSON aus [ECR Push](../../Policy/ecr/ecr-push.md) einfügen, Repository `webshop`.
9. Zurück im Projekt: **Start build**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Code liegt in GitHub | Source provider **GitHub** |
| kein Docker, nur Tests | **Privileged** und Schritt 8 weglassen |
| startet automatisch | [Pipeline](../codepipeline/pipeline-s3-build-ecs-deploy.md) |

## Prüfen
Der Build zeigt **Succeeded**. In ECR liegt ein neues Image `build-1`.

## Typische Fehler
- Fehler zum Docker-Daemon → **Privileged** fehlt.
- `AccessDenied` bei ECR → Schritt 8 fehlt.
- `DOWNLOAD_SOURCE` rot → Bucket, Dateiname oder Recht `s3:GetObject` prüfen.
- buildspec nicht gefunden → Dateien ohne Ordner ins ZIP packen.

## Aufräumen
Projekt, Log Group, Rolle, Images und Bucket löschen. Builds kosten nur, solange sie laufen.

## Mehr dazu
[Policy: CodeBuild](../../Policy/codebuild/codebuild-grundrechte.md) · [Policy: PassRole](../../Policy/iam/iam-passrole.md)
