[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Wartungsfenster anlegen (Maintenance Window)

**Dienst:** SSM Maintenance Windows, IAM · **Stichwörter:** wartungsfenster, maintenance window, zeitplan, patchen nachts, register-task, register-target, cutoff, duration, zeitzone, service role

## Ziel
Ein Wartungsfenster ist eine feste Zeit für Arbeiten. Hier: Sonntags um 02:00 bekommen alle Test-Server Updates.

## Voraussetzungen
Instanzen mit Tag (Etikett) `Umgebung` = `test`, in Systems Manager **Online**: [Session Manager](session-manager-statt-ssh.md).

## Schritte in der Konsole
**Wann**
1. Systems Manager → **Maintenance Windows** → **Create maintenance window**.
2. **Name** `sonntag-patchen`, Schedule als Cron `cron(0 2 ? * SUN *)`.
3. **Duration** `3` Stunden, **Stop initiating tasks** `1` Stunde vorher.
4. **Schedule timezone** `Europe/Zurich` → **Create maintenance window**.

**Wo**
1. Fenster öffnen → **Actions** → **Register targets**.
2. Tag `Umgebung` = `test` → **Register target**.

**Was**
1. **Actions** → **Register Run command task**.
2. **Command document** `AWS-RunPatchBaseline`, das Target wählen, **Operation** `Install`.
3. **Rate control**: Concurrency `1`, Error threshold `1`.
4. **IAM service role** leer lassen, AWS nimmt eine eigene → **Register Run command task**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| jeden Tag 03:30 | `cron(30 3 ? * * *)` |
| eigener Befehl | `AWS-RunShellScript` |
| nur prüfen | **Operation** `Scan` |
| «mit eigener Rolle» | Rolle für **Systems Manager** mit Policy unten |

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:SendCommand", "ssm:CancelCommand", "ssm:ListCommands",
        "ssm:ListCommandInvocations", "ssm:GetCommandInvocation",
        "ssm:ListTagsForResource", "ssm:GetParameters",
        "resource-groups:ListGroups", "resource-groups:ListGroupResources",
        "tag:GetResources"
      ],
      "Resource": "*"
    }
  ]
}
```
Du brauchst dann [`iam:PassRole`](../../Policy/iam/iam-passrole.md) auf diese Rolle.

## Prüfen
Fenster ist aktiv, nächster Start Sonntag 02:00. Zum Testen mit **Edit** eine Zeit in 10 Minuten setzen, danach zurückstellen.

## Typische Fehler
- Nichts passiert → Target oder Task fehlt, oder kein Server trägt das Tag.
- Falsche Uhrzeit → ohne Zeitzone gilt UTC.
- **Stop initiating tasks** muss kleiner sein als **Duration**.

## Aufräumen
Fenster wählen → **Delete**, dann die eigene Rolle.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: Fenster anlegen](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-maintenance-create-mw.html)
