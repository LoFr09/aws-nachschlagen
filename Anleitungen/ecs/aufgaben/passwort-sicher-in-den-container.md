[Startseite](../../../README.md) · [ECS (Fargate)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Passwort sicher in einen Container geben

**Dienst:** ECS · **Stichwörter:** secrets, valuefrom, secrets manager, parameter store, umgebungsvariable, execution role, getsecretvalue, resourceinitializationerror, kein klartext

## Aufgabe

Ein Container braucht ein Datenbank-Passwort als Umgebungsvariable `DB_PASSWORT`. Es darf nirgends im Klartext stehen, auch nicht in der Task Definition.

## Lösung

1. **Secrets Manager:** Secret `webshop/db` anlegen, z. B. mit den Schlüsseln `username` und `password`.
2. **Execution Role** (nicht Task Role): `secretsmanager:GetSecretValue` auf dieses Secret. Vorlage: [Execution Role mit Secrets](../../../Policy/ecs/ecs-execution-role-secrets.md).
   *Warum die Execution Role:* ECS holt das Secret, bevor dein Container startet.
3. **Task Definition, neue Revision:** Umgebungsvariable `DB_PASSWORT`, Typ **ValueFrom**, Wert ist der ARN. Für einen einzelnen Schlüssel den Namen und zwei Doppelpunkte anhängen:

```json
"secrets": [
  {
    "name": "DB_PASSWORT",
    "valueFrom": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:webshop/db-AbCdEf:password::"
  }
]
```

4. **Service aktualisieren** auf die neue Revision.

## Prüfen

Task läuft. In der Task Definition steht nur der ARN, kein Passwort. Den Wert nicht ins Log schreiben.

## Wenn es nicht geht

- `ResourceInitializationError: unable to pull secrets` → Recht fehlt an der Execution Role, ARN falsch oder kein Weg ins Internet.
- Container zeigt das ganze JSON → `:password::` am Ende fehlt.
- Passwort geändert, Container kennt noch das alte → er liest nur beim Start. Neues Deployment erzwingen.

## Aufräumen

Secret löschen, Recht aus der Rolle nehmen.
