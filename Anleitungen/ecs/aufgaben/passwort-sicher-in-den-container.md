[Startseite](../../../README.md) · [ECS (Fargate)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Passwort sicher in einen Container geben

**Dienst:** ECS · **Stichwörter:** secrets, valuefrom, secrets manager, parameter store, umgebungsvariable, execution role, getsecretvalue, resourceinitializationerror, kein klartext

## Aufgabe

Ein Container braucht ein Datenbank-Passwort als Umgebungsvariable (Wert für das Programm) `DB_PASSWORT`. Es darf nirgends lesbar stehen, auch nicht in der Task Definition.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. **Secrets Manager:** Secret `webshop/db` mit den Schlüsseln `username` und `password` anlegen. ARN (eindeutige Adresse) kopieren.
2. **IAM:** An die **Execution Role** das Recht `secretsmanager:GetSecretValue` auf dieses Secret hängen. Vorlage: [Execution Role mit Secrets](../../../Policy/ecs/ecs-execution-role-secrets.md).
3. **ECS → Task definitions → Create new revision → Environment variables:** Key `DB_PASSWORT`, Typ **ValueFrom**, Wert ist der ARN mit `:password::` am Ende:

```
arn:aws:secretsmanager:eu-central-1:111122223333:secret:webshop/db-AbCdEf:password::
```

4. **Service → Update service:** neue Revision wählen → **Update**.

Warum die Execution Role? ECS holt das Passwort, bevor dein Container startet.

</details>

## Prüfen

Der Task läuft. In der Task Definition steht nur der ARN, kein Passwort. Den Wert nie ins Log schreiben.

## Wenn es nicht geht

- `unable to pull secrets` → Recht fehlt an der Execution Role, ARN falsch oder kein Weg ins Internet.
- Container zeigt das ganze JSON → `:password::` fehlt am Ende.
- Passwort geändert, Container kennt das alte → **Update service** → **Force new deployment**.
- Mehr Hilfe: [Secret in ECS-Task](../../secrets-manager/secret-in-ecs-task.md)

## Aufräumen

Service löschen oder umstellen, Recht aus der Rolle nehmen, Secret löschen. Ein Secret kostet laufend.
