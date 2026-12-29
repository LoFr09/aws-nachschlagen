[Startseite](../../README.md) · [SSM Parameter Store](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Parameter nach Pfad lesen, Versionen und Verlauf ansehen

**Dienst:** SSM Parameter Store · **Stichwörter:** parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied

## Ziel
Namen mit `/` funktionieren wie Ordner: `/firma/reports/bucket`. So liest eine Anwendung alle ihre Einstellungen auf einmal. Alte Werte bleiben als Versionen erhalten.

## Voraussetzungen
[Parameter](string-und-securestring-anlegen-und-lesen.md) mit gleichem Anfang, z. B. `/firma/reports/bucket` und `/firma/reports/api-key`.

## Schritte in der Konsole
**Alle unter einem Pfad ansehen**
1. Systems Manager → **Parameter Store**.
2. In der Suche `/firma/reports` eingeben.

**Alte Werte ansehen und benennen**
1. Parameter öffnen → **History**.
2. Version wählen → **Manage labels** → **Add new label** → `produktiv` → **Save changes**.

Ein Label ist ein Name für eine Version.

## Andere Werte in der Aufgabe?
Eine Anwendung liest so. Das gilt auf einem Server mit passender Rolle:

| In der Aufgabe steht | Befehl |
|---|---|
| alle unter dem Pfad | `aws ssm get-parameters-by-path --path /firma/reports --with-decryption` |
| auch Unterordner | zusätzlich `--recursive` |
| Version 1 | `aws ssm get-parameter --name /firma/reports/bucket:1` |
| Version mit Label | `aws ssm get-parameter --name /firma/reports/bucket:produktiv` |

Alten Wert wieder gültig machen: im **History** ansehen, dann **Edit** und neu eintragen.

## Prüfen
Unter **History** stehen alle Versionen, bei der gewählten das Label `produktiv`.

## Typische Fehler
- Unterordner fehlen → `--recursive`.
- `AccessDenied` bei `get-parameters-by-path` → die Policy braucht auch den Pfad selbst, ohne `/*`: [Vorlage](../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md).
- Zu viel lesbar → wer einen Pfad lesen darf, sieht alles darunter. Pfad eng wählen.
- Sperre wirkt nicht → beim Verbieten `ssm:GetParameter*` nehmen, mit Stern.

## Aufräumen
Parameter ankreuzen → **Delete** → **Delete parameters**. Alle Versionen sind dann weg.

## Mehr dazu
[Systems Manager einfach erklärt](../ssm/einfach-erklaert.md) · [AWS: Labels](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-labels.html)
