[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Anderes Konto darf Images ziehen (Repository Policy)

**Dienst:** ECR, IAM · **Stichwörter:** ecr, repository policy, cross-account, anderes konto, set-repository-policy, pull access denied, 403 forbidden, not authorized to perform ecr:BatchGetImage

## Ziel
Konto `444455556666` darf Images aus deinem Repository holen. Dafür müssen beide Konten Ja sagen: deines am Repository, das andere an seiner Rolle.

## Voraussetzungen
[Repository `webshop`](repository-anlegen-image-pushen.md) im Konto `111122223333` und Zugriff auf beide Konten.

## Schritte in der Konsole
Im Konto `111122223333`:
1. ECR → **Repositories** → `webshop` → links **Permissions** → **Edit**.
2. **Add statement** → Name `FremdesKontoPull`, Effect **Allow**.
3. **AWS Account IDs** `444455556666`.
4. **Actions**: `BatchCheckLayerAvailability`, `GetDownloadUrlForLayer`, `BatchGetImage` → **Save**.

Im Konto `444455556666`:

5. IAM → Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → einfügen → speichern:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ecr:GetAuthorizationToken", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "arn:aws:ecr:eu-central-1:111122223333:repository/webshop"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ECS im anderen Konto | Schritt 5 entfällt, wenn die Execution Role `AmazonECSTaskExecutionRolePolicy` hat |
| Lambda im anderen Konto | auch `lambda.amazonaws.com` erlauben: [AWS-Anleitung](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) |
| Eigene Kopie im anderen Konto | [Replikation](replikation-in-andere-region.md) |

## Prüfen
Im anderen Konto einen ECS-Task mit `111122223333.dkr.ecr.eu-central-1.amazonaws.com/webshop:v1` starten. Er läuft.

## Typische Fehler
- `403` oder `not authorized … BatchGetImage` → eine der zwei Seiten fehlt.
- Anmelden scheitert → `ecr:GetAuthorizationToken` mit `"Resource": "*"` fehlt.
- `Invalid parameter … Principal` → Kontonummer prüfen.
- Meldung nennt KMS → [Key prüfen](verschluesselung-mit-kms.md).

## Aufräumen
Statement unter **Permissions** löschen, im anderen Konto die Inline Policy.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [Policy-Vorlage](../../Policy/ecr/ecr-repository-policy-anderes-konto.md) · [AWS: Beispiele](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-policy-examples.html)
