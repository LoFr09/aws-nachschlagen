[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Repository beim Push automatisch anlegen (Creation Template)

**Dienst:** ECR · **Stichwörter:** ecr, repository creation template, create on push, CREATE_ON_PUSH, repository automatisch anlegen, vorlage, name unknown, repository does not exist, prefix, ROOT

## Ziel
Du lädst ein Image nach `prod/irgendwas` hoch und ECR legt das Repository (Ablage) selbst an. Eine Vorlage bestimmt die Einstellungen.

## Voraussetzungen
Die Vorlage gilt nur für **neue** Repositories.

## Schritte in der Konsole
1. ECR → **Private registry** → **Repository creation templates** → **Create template**.
2. **A specific prefix** → `prod`. Das gilt für alles unter `prod/`.
3. **Applied for** → `CREATE_ON_PUSH` → **Next**.
4. **Image tag mutability** → **Immutable** (Tags nicht überschreibbar).
5. **Repository lifecycle policy** → einfügen. Es bleiben nur 10 Images:

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Nur 10 Images behalten",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    }
  ]
}
```

6. **Next** → **Create**.
7. Testen: Image wie [hier](repository-anlegen-image-pushen.md) pushen, aber mit dem Namen `prod/test-app:v1`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Für alle Repositories | **Any prefix in your ECR registry** |
| Auch für kopierte Images | zusätzlich `REPLICATION` |
| Für Docker-Hub-Cache | `PULL_THROUGH_CACHE` |
| Mit Tags (AWS-Schildern) oder KMS | Rolle nötig: [AWS: Rolle](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-creation-templates-create-iam.html) |

## Prüfen
ECR → **Repositories**: `prod/test-app` ist da, mit **Immutable** und Lifecycle Policy.

## Typische Fehler
- Repository existiert nicht → Name muss mit `prod/` beginnen, `CREATE_ON_PUSH` muss gewählt sein.
- `AccessDenied` beim ersten Push → `ecr:CreateRepository` ergänzen.
- Einstellungen fehlen → Repository gab es schon. Von Hand setzen.

## Aufräumen
Vorlage löschen, dann `prod/test-app` samt Images.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [Lifecycle Policy](lifecycle-policy-setzen.md) · [AWS: Creation Templates](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-creation-templates.html)
