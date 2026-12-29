[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Secret als Umgebungsvariable in einem ECS-Task

**Dienst:** Secrets Manager, ECS, IAM · **Stichwörter:** ecs, fargate, secrets, valueFrom, execution role, task definition, umgebungsvariable, ResourceInitializationError, unable to pull secrets, json key

## Ziel
Ein Container bekommt das Passwort beim Start aus dem Tresor (Secrets Manager).

## Voraussetzungen
Ein laufender [ECS-Service](../ecs/service-hinter-alb-zwei-az.md) und ein [Secret mit dem Feld `password`](secret-mit-mehreren-werten-json.md).

## Schritte in der Konsole
1. Secret öffnen → **Secret ARN** (eindeutigen Namen) kopieren.
2. IAM → **Roles** → **Execution Role** des Tasks, meist `ecsTaskExecutionRole` → **Add permissions** → **Create inline policy** → **JSON** → unten einfügen, mit deinem ARN → **Next** → Name `secret-lesen` → **Create policy**.
3. ECS → **Task definitions** → Definition wählen → **Create new revision**.
4. Beim Container **Environment variables** → Variable hinzufügen: Key `DB_PASSWORT`, Typ **ValueFrom**.
5. Als Wert den ARN und direkt dahinter `:password::` → **Create**.
6. Service → **Update service** → neue Revision wählen → **Force new deployment** → **Update**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:demo/app/db-AbCdEf"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Secret ist nur ein Text | ARN ohne `:password::` |
| anderes Feld | `:username::` |
| Parameter Store | [so geht es](../ssm/parameter-in-cloudformation-und-ecs.md) |
| eigener KMS-Key | Rolle braucht auch `kms:Decrypt` |

## Prüfen
Service → **Tasks**: Der neue Task läuft, und die Anwendung meldet sich an der Datenbank an.

## Typische Fehler
- `unable to pull secrets`, keine Rechte → Recht gehört in die Execution Role, nicht in die Task Role.
- Gleicher Fehler mit Timeout → öffentliche IP, NAT Gateway oder [Endpoint](zugriff-ueber-vpc-endpoint.md) fehlt.
- Variable enthält alles → `:password::` fehlt.
- Neuer Wert kommt nicht an → **Force new deployment**.

## Aufräumen
Service auf alte Revision, dann Policy und Secret löschen.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Tasks stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md) · [AWS: Secrets in ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
