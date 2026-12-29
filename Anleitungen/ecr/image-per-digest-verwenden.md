[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Image per Digest statt per Tag verwenden

**Dienst:** ECR, ECS · **Stichwörter:** ecr, digest, sha256, image pinnen, tag kann sich ändern, imageDigest, docker pull digest, task definition, reproduzierbar

## Ziel
Ein Tag wie `v1` ist ein Etikett und kann wandern. Der Digest ist der Fingerabdruck und ändert sich nie. Dein Service nutzt damit immer genau dieses Image.

## Voraussetzungen
[Image `webshop:v1` in ECR](repository-anlegen-image-pushen.md), [Service `webshop-api`](../ecs/service-hinter-alb-zwei-az.md)

## Schritte in der Konsole
1. ECR → **Repositories** → `webshop` → Tag `v1` anklicken.
2. **Digest** kopieren (`sha256:…`).
3. ECS → **Task definitions** → `webshop-api` → **Create new revision**.
4. Image URI: `:v1` durch `@sha256:…` ersetzen → **Create**.
5. Service `webshop-api` → **Update service** → neue Revision (Fassung) → **Update**.

So sieht die Adresse aus:

```
111122223333.dkr.ecr.eu-central-1.amazonaws.com/webshop@sha256:DEIN-DIGEST
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Neue Version ausrollen | neuen Digest holen, Schritte 3 bis 5 wiederholen |
| Tag darf niemand überschreiben | [Tag Immutability](image-tags-unveraenderlich.md) |
| Lokal holen | `docker pull` mit derselben Adresse |

## Prüfen
Neue Revision öffnen: Die Image URI endet mit dem Digest aus Schritt 2. Der Service läuft.

## Typische Fehler
- `invalid reference format` → vor `sha256` steht `@`, nicht `:`.
- Image nicht gefunden → Region und Repository prüfen, Digest neu kopieren.
- Neues Image wird nicht benutzt → richtig so, neuen Digest eintragen.
- Task startet später nicht mehr → Image wurde gelöscht. [Lifecycle Policy](lifecycle-policy-setzen.md) anpassen.

## Aufräumen
Service auf die alte Revision stellen, dann die neue abmelden: **Actions** → **Deregister**.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Image ziehen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-pull-ecr-image.html)
