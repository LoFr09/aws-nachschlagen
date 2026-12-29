[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Images löschen

## Ziel
Du löschst einzelne Images (Programm-Pakete) aus dem Repository `webshop`. Das spart Speicherkosten.

## Voraussetzungen
Achtung: Löschen lässt sich nicht rückgängig machen. Zuerst in ECS (**Task definitions**) und Lambda nachsehen, welches Image noch gebraucht wird.

## Schritte in der Konsole
1. ECR → **Repositories** → `webshop` öffnen.
2. Images anhaken → **Delete**.
3. Auswahl nochmals prüfen → **Delete**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle ohne Tag (Etikett) löschen | in der Liste die Images ohne Tag anhaken |
| Automatisch löschen | [Lifecycle Policy](alte-images-automatisch-loeschen-lifecycle.md) |
| Ganzes Repository | in der Liste `webshop` auswählen → **Delete** |
| Nur ein Tag entfernen, Image bleibt | Befehl unten |

Hat ein Image mehrere Tags, entfernt dieser Befehl in der CloudShell (Terminal in der Konsole) nur eines. Ist es das letzte Tag, verschwindet auch das Image:

```bash
aws ecr batch-delete-image --repository-name webshop --image-ids imageTag=v1
```

## Prüfen
Liste neu laden: Die gelöschten Images fehlen.

## Typische Fehler
- Löschen abgelehnt, etwas verweist darauf → zuerst das übergeordnete [Multi-Arch-Image](ein-image-fuer-intel-und-arm.md) löschen.
- Task startet nicht mehr → sein Image ist weg. Neu pushen und [ausrollen](../ecs/neue-version-des-containers-veroeffentlichen.md).
- Image ist noch da → falsche Region.

## Aufräumen
Nichts weiter.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Image löschen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/delete_image.html)

---

**Dienst:** ECR · **Stichwörter:** ecr, image löschen, batch-delete-image, untagged, tag entfernen, digest, delete-repository, RepositoryNotEmptyException, speicher aufräumen, Hand
