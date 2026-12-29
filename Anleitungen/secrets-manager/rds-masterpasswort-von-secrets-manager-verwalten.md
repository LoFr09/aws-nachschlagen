[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# RDS-Masterpasswort von Secrets Manager verwalten und rotieren lassen

**Dienst:** Secrets Manager, RDS · **Stichwörter:** rds, masterpasswort, master user password, manage master credentials in aws secrets manager, manage-master-user-password, managed rotation, rotation rds, rotate-master-user-password, secret kms key, rds!db, rotationsplan, schedule expression

## Ziel
RDS erfindet das Datenbank-Passwort selbst, legt es in den Tresor (Secrets Manager) und wechselt es automatisch.

## Schritte in der Konsole
**Neue Datenbank**
1. RDS → **Create database**, Werte wie in der Aufgabe.
2. **Credential settings** → **Manage master credentials in AWS Secrets Manager**.
3. Key für das Secret wählen. Später geht das nicht mehr.
4. Bei der Verschlüsselung des Speichers den Key **nochmals** wählen.
5. Datenbank anlegen.

**Bestehende Datenbank**
1. Datenbank → **Modify** → **Settings** → **Manage master credentials in AWS Secrets Manager**.
2. Am Schluss **Apply immediately**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «alle 30 Tage wechseln» | Secret öffnen → **Rotation schedule** → 30 Tage → **Save** (Standard: 7 Tage) |
| «jetzt sofort wechseln» | **Modify** → **Rotate secret immediately** → **Apply immediately** |
| mit Read Replica (Lesekopie) | geht meist nicht, [eigenes Secret mit Lambda](rotation-mit-lambda-fuer-rds-secret.md) |

## Prüfen
Datenbank → **Configuration** → **Master Credentials ARN** ist da. **Manage in Secrets Manager** zeigt Key und Wechsel.

## Typische Fehler
- Secret hat falschen Key → Datenbank neu anlegen.
- Anwendung kann nicht lesen → Rolle braucht `secretsmanager:GetSecretValue` und bei eigenem Key `kms:Decrypt`.
- Status `impaired` → Key Policy prüfen, RDS kommt nicht an den Key.
- Anlegen verboten → es fehlen `secretsmanager:CreateSecret`, `secretsmanager:TagResource` und `kms:DescribeKey`, bei eigenem Key auch `kms:Decrypt`, `kms:GenerateDataKey`, `kms:CreateGrant`.

## Aufräumen
Datenbank löschen, sie kostet laufend. Das Secret geht mit weg. Key zuletzt.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Policy: Secret lesen](../../Policy/secrets-ssm-kms/secret-lesen.md) · [AWS: RDS und Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
