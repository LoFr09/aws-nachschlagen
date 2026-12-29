[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Task Role: Container darf auf AWS-Dienste zugreifen

**Dienst:** ECS, IAM · **Stichwörter:** ecs, fargate, task role, taskRoleArn, execution role, AccessDenied, Unable to locate credentials, ecs-tasks.amazonaws.com, s3 aus container, iam:PassRole

## Ziel
Dein Code im Container soll einen S3-Bucket (Dateiablage) lesen. Das Recht kommt aus der **Task Role**. Die Execution Role braucht nur ECS selbst, für Image, Logs und Secrets.

## Voraussetzungen
[Cluster und Task Definition](cluster-und-task-definition-fargate.md)

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON** → einfügen, `firma-reports` durch deinen Bucket ersetzen:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::firma-reports" },
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::firma-reports/*" }
  ]
}
```

2. Name `s3-leser` → **Create policy**.
3. IAM → **Roles** → **Create role** → **AWS service** → **Elastic Container Service** → **Elastic Container Service Task**.
4. `s3-leser` anhaken → Name `s3-leser-rolle` → **Create role**.
5. ECS → **Task definitions** → deine Definition → **Create new revision**.
6. **Task role** `s3-leser-rolle` → **Create**.
7. Service → **Update service** → neue Revision → **Update**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Auch hochladen | zusätzlich `s3:PutObject` auf `/*` |
| Tabelle in DynamoDB | `dynamodb:GetItem`, `PutItem`, `Query` auf die Tabelle |
| In eine Queue senden | `sqs:SendMessage` auf die Queue |
| Secret beim Start als Variable | gehört an die Execution Role: [Übung](aufgaben/passwort-sicher-in-den-container.md) |

## Prüfen
Task öffnen: **Task role** zeigt `s3-leser-rolle`. Im Log steht kein `AccessDenied`.

## Typische Fehler
- `AccessDenied` → Recht hängt an der falschen Rolle.
- `Unable to locate credentials` → Task Role fehlt in der Revision.
- Rolle nicht auswählbar → Schritt 3 mit genau diesem Use case wiederholen.
- `iam:PassRole` nicht erlaubt → [Recht für deinen Benutzer](../../Policy/iam/iam-passrole.md).

## Aufräumen
Service zurück auf die alte Revision, dann Rolle und Policy löschen.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Policy: Task Role S3](../../Policy/ecs/ecs-task-role-s3.md) · [AWS: Task Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)
