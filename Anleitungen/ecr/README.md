[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# ECR

Wofür: Container-Images ablegen.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Image von Docker Hub über ECR holen (Pull-Through-Cache)](aufgaben/docker-hub-pull-through-cache.md) | pull through cache, docker hub, registry-1.docker.io, ecr-pullthroughcache, access token, secret, batchimportupstreamimage, createrepository, rate limit, traefik whoami |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Lifecycle Policy setzen, damit alte Images automatisch gelöscht werden](lifecycle-policy-setzen.md) | ecr, lifecycle policy, lebenszyklus, alte images löschen, untagged, expire, imagecountmorethan, sinceimagepushed, rulepriority, aufräumen, cleanup |
| [Repository mit Scan on push anlegen und Image bauen, taggen, pushen](repository-anlegen-image-pushen.md) | ecr, repository, docker push, image hochladen, tag, scan on push, tag immutability, get-login-password, docker login, registry, dockerfile, build |
| [Scan-Ergebnis eines Images ansehen](scan-ergebnis-ansehen.md) | ecr, image scan, scan on push, schwachstellen, vulnerabilities, cve, findings, severity, critical, high, basic scanning, describe-image-scan-findings |
