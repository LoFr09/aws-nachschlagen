[Startseite](../../README.md) · [SSM Parameter Store](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Parameter als String und SecureString anlegen und lesen

**Dienst:** SSM Parameter Store · **Stichwörter:** parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager

## Ziel
Der Parameter Store ist ein Zettelkasten für Einstellungen, z. B. Namen und Adressen. Geheimes kommt als `SecureString` (verschlüsselt) hinein.

## Schritte in der Konsole
1. Systems Manager → **Parameter Store** → **Create parameter**.
2. **Name** `/firma/reports/bucket`, mit `/` am Anfang.
3. **Parameter tier** **Standard**. **Advanced** kostet.
4. **Type** **String**, **Data type** `text`.
5. **Value** `firma-reports` → **Create parameter**.
6. Für Geheimes nochmals, aber **Type** **SecureString**, Name `/firma/reports/api-key`.
7. Die Rolle der Anwendung braucht [diese Policy](../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md) (Liste von Rechten).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| mehrere Werte in einem | **StringList**, mit Komma getrennt: `a,b,c` |
| eigener KMS-Key | bei **KMS Key ID** `alias/report-key`, Rolle braucht `kms:Decrypt` |
| Passwort wechselt automatisch | [Secrets Manager](../secrets-manager/einfach-erklaert.md) |
| Wert ändern | Parameter öffnen → **Edit** → **Save changes** |

## Prüfen
1. Parameter öffnen → **Overview**. **Show** zeigt den geheimen Wert.
2. Auf einem Server mit der Rolle:
```bash
aws ssm get-parameter --name /firma/reports/api-key --with-decryption \
  --region eu-central-1 --query Parameter.Value --output text
```

## Typische Fehler
- Wert ist Zeichensalat → `--with-decryption` fehlt.
- `AccessDenied` → im ARN (eindeutigen Namen) steht nur ein `/`: `parameter/firma/reports/api-key`.
- Typ falsch gewählt → löschen, 30 Sekunden warten, neu anlegen.
- Aufruf hängt → privates Netz ohne NAT Gateway oder Endpoint `ssm`.

## Aufräumen
Parameter ankreuzen → **Delete** → **Delete parameters**. Das löscht alle Versionen für immer. Einen eigenen Key erst danach löschen.

## Mehr dazu
[Systems Manager einfach erklärt](../ssm/einfach-erklaert.md) · [In CloudFormation und ECS](../ssm/parameter-in-cloudformation-und-ecs.md) · [AWS: Parameter anlegen](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-create-console.html)
