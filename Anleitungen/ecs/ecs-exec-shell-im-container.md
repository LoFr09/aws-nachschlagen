[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ECS Exec: Shell in einem laufenden Fargate-Container öffnen

**Dienst:** ECS · **Stichwörter:** ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh

## Ziel
Du öffnest eine Befehlszeile im laufenden Container. Ohne SSH und ohne offenen Port.

## Voraussetzungen
[Laufender Service `webshop-api`](service-hinter-alb-zwei-az.md)

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **AWS service** → **Elastic Container Service** → **Elastic Container Service Task** → Name `webshop-task-role`.
2. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → einfügen → speichern:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssmmessages:CreateControlChannel",
        "ssmmessages:CreateDataChannel",
        "ssmmessages:OpenControlChannel",
        "ssmmessages:OpenDataChannel"
      ],
      "Resource": "*"
    }
  ]
}
```

3. ECS → **Task definitions** → `webshop-api` → **Create new revision** → **Task role** `webshop-task-role` → **Create**.
4. Service `webshop-api` → **Update service** → neue Revision.
5. **Troubleshooting configuration** → **Turn on ECS Exec**. Dazu **Force new deployment** → **Update**.
6. Wenn der neue Task läuft: Service → **Tasks** → Task öffnen → Container `webshop` → **Connect**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Task Role gibt es schon | nur Policy aus Schritt 2 anhängen |
| Subnetz ohne Internet | [Endpoint](task-im-privaten-subnetz-mit-endpoints.md) `ssmmessages` |
| Shell auf EC2 statt Container | [Session Manager](../ssm/session-manager-statt-ssh.md) |

## Prüfen
In der Shell `ls /` eingeben: Ordner des Containers erscheinen. Beenden mit `exit`. Nach 20 Minuten ohne Eingabe bricht sie ab.

## Typische Fehler
- Verbindung geht nicht → der Task ist älter als Schritt 5. Neuen Task nehmen.
- Trotzdem nicht → Rechte hängen an der Execution Role statt an der **Task Role**.
- `bash` nicht gefunden → `/bin/sh` nehmen.
- Container ist schreibgeschützt (Read only root file system) → ausschalten.

## Aufräumen
Service: ECS Exec ausschalten, neu ausrollen. Danach Rolle löschen, wenn sie niemand braucht.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Policy: ECS Exec](../../Policy/ecs/ecs-exec.md) · [AWS: ECS Exec](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-exec.html)
