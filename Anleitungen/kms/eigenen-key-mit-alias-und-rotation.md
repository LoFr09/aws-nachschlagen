[Startseite](../../README.md) · [KMS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigenen KMS-Key mit Alias und automatischer Rotation anlegen

**Dienst:** KMS · **Stichwörter:** kms, customer managed key, kundenverwalteter schlüssel, cmk, create-key, alias, create-alias, key rotation, schlüsselrotation, enable-key-rotation, symmetric, schedule-key-deletion

## Ziel
Ein KMS-Key ist ein Schlüssel, mit dem AWS deine Daten verschlüsselt. Ein Alias ist sein Name, Rotation heisst: AWS erneuert ihn jedes Jahr.

## Schritte in der Konsole
1. KMS → Region prüfen → **Customer managed keys** → **Create key**.
2. **Key type** **Symmetric**, **Key usage** **Encrypt and decrypt** → **Next**.
3. **Alias** `report-key`, ohne `alias/` davor → **Next**.
4. **Key administrators** (dürfen verwalten): dein Benutzer oder die Admin-Rolle → **Next**.
5. **Key users** (dürfen benutzen): die Rollen der Anwendung → **Next** → **Next** → **Finish**.
6. Key öffnen → **Key rotation** → **Automatic key rotation** → **Edit** → **Enable** → **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «alle 180 Tage erneuern» | bei Schritt 6 die Tage, möglich sind 90 bis 2560 |
| S3, EBS, RDS oder Secret verschlüsseln | dort `report-key` wählen, nicht `aws/…` |
| nur ein Dienst darf ihn benutzen | [Key Policy](key-policy-anpassen.md) |
| anderes Konto | bei Schritt 5 **Add another AWS account** |

## Prüfen
Key öffnen: aktiv, Alias `report-key`, Rotation an.

## Typische Fehler
- Alias heisst `alias/alias/report-key` → Reiter **Aliases** → löschen und neu anlegen.
- RDS hat den falschen Key → lässt sich nicht umstellen, Datenbank neu anlegen.
- Lesen scheitert trotz `s3:GetObject` → Rolle braucht `kms:Decrypt` auf den ARN (eindeutigen Namen) des Keys.

## Aufräumen
Der Key kostet laufend. Ankreuzen → **Key actions** → **Schedule key deletion** → `7` Tage. Achtung: Er ist sofort gesperrt, danach sind seine Daten für immer unlesbar.

## Mehr dazu
[Secrets und Keys einfach erklärt](../secrets-manager/einfach-erklaert.md) · [Policy: Key benutzen](../../Policy/secrets-ssm-kms/kms-key-nutzen.md) · [AWS: Rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotating-keys-enable.html)
