[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Image hochladen oder holen geht nicht

## Ziel
Ein Image lässt sich nicht hochladen (Push) oder holen (Pull). Die Meldung im Terminal sagt dir, warum.

## Fall 1: Nicht angemeldet
```
no basic auth credentials
```
**Das heisst:** Docker ist bei AWS nicht angemeldet, oder die Anmeldung ist abgelaufen. Sie gilt 12 Stunden.

**Das machst du:** ECR → Repository öffnen → **View push commands** → den ersten Befehl nochmals ausführen.

## Fall 2: Das Repository gibt es nicht
```
name unknown
```
**Das heisst:** In dieser Region gibt es kein Repository mit diesem Namen.

**Das machst du:** ECR → **Repositories**: Region oben rechts und Namen vergleichen. Fehlt es, anlegen.

## Fall 3: Die Version gibt es nicht
```
not found
```
**Das heisst:** Das Repository ist da, aber nicht diese Version (Tag). Ohne Angabe sucht Docker `latest`.

**Das machst du:** Repository öffnen und das richtige Tag abschreiben.

## Fall 4: Du darfst nicht
```
denied
403 Forbidden
```
**Das heisst:** Die Adresse ist falsch, oder dir fehlt ein Recht.

**Das machst du:** Zuerst Kontonummer und Region in der Adresse vergleichen. Dann die [Rechte](../../Policy/ecr/darf-images-hochladen.md) prüfen. Ein **Deny** unter **Permissions** im Repository sperrt immer.

## Fall 5: Es hängt
```
timeout
```
**Das heisst:** Der Server kommt nicht zu ECR.

**Das machst du:** Internet oder NAT Gateway prüfen. Ohne Internet: [VPC Endpoints](images-ohne-internet-holen-vpc-endpoints.md).

## Fall 6: Image startet nicht
```
exec format error
```
**Das heisst:** Das Image ist für einen anderen Prozessor gebaut.

**Das machst du:** Neu bauen mit `--platform linux/amd64`.

## Seltener
- Tag existiert schon: [Überschreiben ist gesperrt](versionen-duerfen-nicht-ueberschrieben-werden-tag-immutability.md). Neues Tag nehmen.
- `toomanyrequests`: Docker Hub bremst. [Image nach AWS kopieren](fremdes-image-nach-aws-kopieren.md).
- `Filesystem verification failed`: Platte voll, mit `df -h` prüfen.
- Mit `sudo docker push` → auch die Anmeldung mit `sudo` machen.
- Image in einem anderen Konto: [Freigabe nötig](anderes-konto-darf-images-holen.md).

## Prüfen
Den gleichen Befehl nochmals ausführen. Nach dem Hochladen steht das Tag im Repository.

## Aufräumen
Nichts nötig.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Docker-Fehler](https://docs.aws.amazon.com/AmazonECR/latest/userguide/common-errors-docker.html) · [AWS: Rechte für Push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html)

---

**Dienst:** ECR · **Stichwörter:** ecr, no basic auth credentials, 403 forbidden, denied, name unknown, repository does not exist, not found, pull access denied, token expired, timeout, CannotPullContainerError, ImageTagAlreadyExistsException, exec format error, Fehlersuche
