[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Image-Tags unveränderlich machen (Tag Immutability)

**Dienst:** ECR · **Stichwörter:** ecr, tag immutability, immutable, mutable, tags überschreiben verhindern, ImageTagAlreadyExistsException, put-image-tag-mutability, IMMUTABLE_WITH_EXCLUSION, latest

## Ziel
Ein Tag ist das Etikett am Image, zum Beispiel `v1`. Danach lässt sich jedes Tag nur einmal vergeben. Niemand kann `v1` heimlich austauschen.

## Voraussetzungen
[Repository `webshop`](repository-anlegen-image-pushen.md)

## Schritte in der Konsole
1. ECR → **Private registry** → **Repositories**.
2. `webshop` markieren → **Actions** → unter **Edit** **Repository** wählen.
3. **Image tag immutability** → **Immutable**.
4. **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| `latest` darf überschrieben werden | bei **Immutable tag exclusion** `latest` eintragen |
| Alle Test-Tags dürfen wechseln | dort `test-*` eintragen |
| Neues Repository | gleiche Auswahl bei **Create repository** |
| Service soll genau ein Image nutzen | [Digest](image-per-digest-verwenden.md) |

## Prüfen
Ein geändertes Image nochmals als `v1` pushen. Der Push wird abgelehnt. Mit `v2` klappt er.

## Typische Fehler
- `ImageTagAlreadyExistsException` → Tag gibt es schon. Neues nehmen.
- Automatischer Build scheitert beim zweiten Lauf → er pusht immer `latest`. Ausnahme eintragen oder jedes Mal ein neues Tag.

## Aufräumen
Gleicher Weg, **Mutable** wählen → **Save**.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-push-und-pull.md) · [AWS: Tag Immutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html)
