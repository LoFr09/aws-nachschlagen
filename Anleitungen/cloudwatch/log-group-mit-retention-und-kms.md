[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Log Group mit Aufbewahrung und KMS-Key anlegen

**Dienst:** CloudWatch Logs, KMS · **Stichwörter:** log group, retention, aufbewahrung, never expire, kms, verschlüsselung, associate-kms-key, put-retention-policy, key policy, logs.eu-central-1.amazonaws.com

## Ziel
Eine Log Group ist ein Ordner für Logs. `/firma/app` löscht Logs nach 30 Tagen und verschlüsselt sie mit einem eigenen Schlüssel (KMS-Key).

## Schritte in der Konsole
1. KMS → **Customer managed keys** → **Create key** → **Symmetric**, **Encrypt and decrypt** → **Next**.
2. Alias `app-logs` → **Next** bis zum Ende → **Finish**.
3. Key öffnen → **Key policy** → **Edit**.
4. Diesen Block in die Liste `Statement` einfügen, mit Komma getrennt. Konto und Region anpassen → **Save changes**.
   ```json
   {
     "Sid": "LogsDarfVerschluesseln",
     "Effect": "Allow",
     "Principal": { "Service": "logs.eu-central-1.amazonaws.com" },
     "Action": ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:Describe*"],
     "Resource": "*",
     "Condition": { "ArnEquals": {
       "kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:eu-central-1:111122223333:log-group:/firma/app"
     } }
   }
   ```
5. ARN des Keys (seine eindeutige Adresse) kopieren.
6. CloudWatch → **Log groups** → **Create log group**.
7. Name `/firma/app`, **Retention setting** `1 month (30 days)`, **KMS key ARN** einfügen → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur Aufbewahrung, kein Key | nur Schritte 6 und 7, ohne ARN |
| Aufbewahrung bei bestehender Log Group | in der Spalte **Retention** auf den Wert klicken |
| Key für bestehende Log Group | geht nur in der CloudShell, siehe unten |

```bash
aws logs associate-kms-key --log-group-name /firma/app --kms-key-id ARN-DES-KEYS
```

## Prüfen
Log Group öffnen: Dort stehen 30 Tage und die ARN des Keys.

## Typische Fehler
- `The specified KMS key does not exist or is not allowed to be used` → Region, Konto oder Name in der Key Policy falsch.
- `AccessDenied` beim Lesen → `kms:Decrypt` fehlt.
- Alte Logs → nur neue Logs bekommen den Key.

## Aufräumen
Zuerst die Log Group löschen, dann den Key zum Löschen vormerken. Er kostet laufend. Ohne Key sind die Logs nicht mehr lesbar.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Eigener KMS-Key](../kms/eigenen-key-mit-alias-und-rotation.md) · [AWS: Logs verschlüsseln](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/encrypt-log-data-kms.html)
