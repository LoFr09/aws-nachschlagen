[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Images von Hand löschen

**Dienst:** ECR · **Stichwörter:** ecr, image löschen, batch-delete-image, untagged, tag entfernen, digest, delete-repository, RepositoryNotEmptyException, speicher aufräumen

## Ziel
Einzelne Tags, einzelne Images oder alle Images ohne Tag aus dem Repository `webshop` löschen.

## Voraussetzungen
- Repository mit Images: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).
- Löschen lässt sich nicht rückgängig machen. Zuerst prüfen, welches Image ein Service benutzt.

## Schritte in der Konsole
1. ECR → **Repositories** → `webshop`.
2. Images anhaken → **Delete**.
3. Auswahl prüfen → **Delete**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
REPO=webshop

# 1. Was ist da?
aws ecr describe-images --repository-name $REPO \
  --query 'sort_by(imageDetails,&imagePushedAt)[].[imagePushedAt,imageTags[0],imageDigest]' --output table
```
Ein Tag entfernen. Ist es das letzte Tag, verschwindet auch das Image:
```bash
aws ecr batch-delete-image --repository-name $REPO --image-ids imageTag=v1
```
Ein Image samt allen Tags löschen:
```bash
DIGEST=$(aws ecr describe-images --repository-name $REPO --image-ids imageTag=v2 \
  --query 'imageDetails[0].imageDigest' --output text)
aws ecr batch-delete-image --repository-name $REPO --image-ids imageDigest=$DIGEST
```
Alle Images ohne Tag löschen (höchstens 100 pro Aufruf, sonst wiederholen):
```bash
aws ecr list-images --repository-name $REPO --filter tagStatus=UNTAGGED \
  --query 'imageIds[:100]' --output json > ohne-tag.json
cat ohne-tag.json
aws ecr batch-delete-image --repository-name $REPO --image-ids file://ohne-tag.json
```

## Prüfen, ob es geht
```bash
aws ecr list-images --repository-name $REPO
```
Erwartet: Die gelöschten Tags und Digests fehlen. In der Antwort von `batch-delete-image` ist `failures` leer.

## Typische Fehler
- `ImageNotFound` in `failures` → Tag und Region mit Schritt 1 prüfen.
- Image lässt sich nicht löschen, ein Manifest verweist darauf → zuerst das übergeordnete Multi-Arch-Image löschen.
- Fehler bei `file://ohne-tag.json` → Liste ist leer, nichts zu löschen.
- `RepositoryNotEmptyException` → `--force` verwenden.
- Task startet nach dem Löschen nicht mehr → Image neu pushen, Service neu ausrollen.

## Aufräumen
Ganzes Repository mit allen Images löschen:
```bash
aws ecr delete-repository --repository-name $REPO --force
```

## Mehr dazu
- [AWS: Image löschen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/delete_image.html)
- [Automatisch löschen mit Lifecycle Policy](lifecycle-policy-setzen.md)
