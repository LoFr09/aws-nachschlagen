[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret ändern und zur alten Version zurück

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, version, AWSCURRENT, AWSPREVIOUS, put-secret-value, update-secret-version-stage, rollback, alter wert, zurückrollen, staging label

## Ziel
Du änderst ein Passwort im Tresor. War es falsch, holst du das alte zurück. AWS merkt sich den letzten Wert.

## Schritte in der Konsole
**Ändern**
1. Secrets Manager → Secret öffnen → **Overview**.
2. **Retrieve secret value** → **Edit**.
3. Neuen Wert eintragen → **Save**.

**Zurückholen**

Dafür gibt es in der Anleitung von AWS nur den Weg per Befehl. CloudShell (Symbol `>_` oben in der Konsole) öffnen und einfügen, nur die erste Zeile anpassen:
```bash
SECRET=demo/version
NEU=$(aws secretsmanager get-secret-value --secret-id $SECRET \
  --version-stage AWSCURRENT --query VersionId --output text)
ALT=$(aws secretsmanager get-secret-value --secret-id $SECRET \
  --version-stage AWSPREVIOUS --query VersionId --output text)
aws secretsmanager update-secret-version-stage --secret-id $SECRET \
  --version-stage AWSCURRENT --move-to-version-id $ALT --remove-from-version-id $NEU
```
`AWSCURRENT` ist der jetzige Wert, `AWSPREVIOUS` der vorherige.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | So geht es |
|---|---|
| du kennst den alten Wert | einfach mit **Edit** wieder eintragen |
| Wert soll automatisch wechseln | [Rotation](rotation-mit-lambda-fuer-rds-secret.md) |
| nur eines von mehreren Feldern | nur diese Zeile ändern |

## Prüfen
Seite neu laden → **Retrieve secret value**: Der gewünschte Wert steht da.

## Typische Fehler
- Anwendung nimmt noch den alten Wert → neu starten, bei ECS neu ausrollen.
- Datenbank-Login geht nicht mehr → das Secret ändert die Datenbank nicht. Passwort auch dort ändern.
- `ResourceNotFoundException` → falsche Region, oder das Secret wurde noch nie geändert.

## Aufräumen
**Actions** → **Delete secret** → `7` Tage.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [AWS: Wert ändern](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_update-secret-value.html) · [AWS: Zurückholen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/roll-back-secret.html)
