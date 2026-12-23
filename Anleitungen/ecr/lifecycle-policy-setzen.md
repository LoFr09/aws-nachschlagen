[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lifecycle Policy setzen, damit alte Images automatisch gelöscht werden

**Dienst:** ECR · **Stichwörter:** ecr, lifecycle policy, lebenszyklus, alte images löschen, untagged, expire, imagecountmorethan, sinceimagepushed, rulepriority, aufräumen, cleanup

## Ziel

Das Repository `webshop` räumt selbst auf: Untagged Images verschwinden nach 14 Tagen, und es bleiben höchstens 10 Images mit Tag-Präfix `v`.

## Voraussetzungen

- Repository `webshop`, siehe [repository-anlegen-image-pushen.md](repository-anlegen-image-pushen.md).

## Schritte in der Konsole

1. ECR-Konsole, Repository `webshop` öffnen.
2. Den Bereich Lifecycle Policy des Repositorys öffnen und eine Regel anlegen.
3. Regel 1: Priorität `1`, nur untagged Images, Kriterium «seit Push» `14` Tage, Aktion löschen (expire).
4. Regel 2: Priorität `2`, getaggte Images mit Tag-Muster `v*`, Kriterium «Anzahl Images grösser als» `10`, Aktion löschen.
5. Speichern. Die Konsole bietet einen Testlauf (Preview), der zeigt, welche Images betroffen wären. Vorher ansehen lohnt sich.

## Schritte mit der CLI

Die Policy als Datei `lifecycle.json` anlegen:

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Untagged nach 14 Tagen loeschen",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 14
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Hoechstens 10 Images mit Tag v*",
      "selection": {
        "tagStatus": "tagged",
        "tagPatternList": ["v*"],
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    }
  ]
}
```

```bash
export AWS_REGION=eu-central-1

# 1. Vorschau: was würde gelöscht? (ändert nichts)
aws ecr start-lifecycle-policy-preview --repository-name webshop \
  --lifecycle-policy-text file://lifecycle.json
aws ecr wait lifecycle-policy-preview-complete --repository-name webshop
aws ecr get-lifecycle-policy-preview --repository-name webshop

# 2. Policy setzen
aws ecr put-lifecycle-policy --repository-name webshop \
  --lifecycle-policy-text file://lifecycle.json
```

## Prüfen, ob es geht

```bash
aws ecr get-lifecycle-policy --repository-name webshop --query lifecyclePolicyText --output text
```

Erwartet: dein JSON mit beiden Regeln. In der Konsole stehen die Regeln unter Lifecycle Policy des Repositorys.

## Typische Fehler

- Policy wird abgelehnt → Regel mit `tagStatus: tagged` ohne `tagPatternList` oder `tagPrefixList` → eine der beiden Listen angeben.
- Policy wird abgelehnt → `countUnit` bei `imageCountMoreThan` gesetzt → `countUnit` nur bei `sinceImagePushed` (und den anderen «since»-Typen) angeben.
- Policy wird abgelehnt → Regel mit `tagStatus: any` hat nicht die höchste `rulePriority` → `any`-Regel immer als letzte Regel (höchste Zahl).
- Zwei Regeln mit derselben `rulePriority` → jede Regel braucht eine eigene Zahl.
- `countNumber` 0 → nicht erlaubt, nur positive ganze Zahlen.
- Mit `tagPatternList: ["prod*", "beta*"]` werden nur Images gewählt, die **beide** Muster tragen → für «prod oder beta» zwei Regeln schreiben.

## Aufräumen

1. `aws ecr delete-lifecycle-policy --repository-name webshop`

## Passende Policys

- [ECR Lifecycle Policy (Vorlage)](../../Policy/ecr/ecr-lifecycle-policy.md)
