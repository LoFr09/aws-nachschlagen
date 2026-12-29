[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Neue Version des Containers veröffentlichen

## Ziel
Der Service läuft danach mit `webshop:v2` statt `v1`. Die Seite bleibt dabei erreichbar.

## Voraussetzungen
[Laufender Service](container-mit-load-balancer-service.md) und [Image `webshop:v2` in ECR](../ecr/eigenes-image-hochladen-push.md)

## Schritte in der Konsole
1. ECS → **Task definitions** → `webshop-api` → neueste Revision (Fassung) markieren → **Create new revision**.
2. Container `webshop` → Image URI endet neu auf `webshop:v2` → **Create**.
3. **Clusters** → `webshop-cluster` → Service `webshop-api` → **Update service**.
4. Neue Revision wählen → **Update**.
5. Unter **Deployments** warten, bis nur noch die neue Fassung da ist.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Gleiches Tag neu gepusht (`latest`) | nur Schritt 3, dann **Force new deployment** → **Update** |
| Andere Umgebungsvariable oder mehr Speicher | gleicher Weg, in Schritt 2 ändern |
| Zurück auf die alte Fassung | in Schritt 4 die alte Revision wählen |
| Bei Fehler automatisch zurück | [Circuit Breaker](bei-fehler-zurueck-zur-alten-version-circuit-breaker.md) |

## Prüfen
1. Service: ein Deployment, Status **Completed**, neue Revision.
2. Seite im Browser neu laden: neuer Inhalt.

## Typische Fehler
- Alte Seite bleibt → Service nicht auf die neue Revision gestellt (Schritt 4).
- `CannotPullContainerError` → Tag in ECR und in der Task Definition vergleichen.
- Tasks starten und stoppen immer wieder → [Fehlersuche](hilfe-container-stoppt-sofort-wieder.md).
- Push von `latest` abgelehnt → Tags sind [unveränderlich](../ecr/versionen-duerfen-nicht-ueberschrieben-werden-tag-immutability.md). Neues Tag nehmen.

## Aufräumen
Alte Revision: **Task definitions** → markieren → **Actions** → **Deregister**. Sie kostet nichts.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Policy: Service deployen](../../Policy/ecs/darf-neue-container-version-veroeffentlichen.md) · [Policy: iam:PassRole](../../Policy/iam/darf-eine-rolle-weitergeben-passrole.md) · [AWS: Service ändern](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/update-service-console-v2.html)

---

**Dienst:** ECS · **Stichwörter:** ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen
