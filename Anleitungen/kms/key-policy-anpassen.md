[Startseite](../../README.md) · [KMS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Key Policy eines KMS-Keys anpassen

**Dienst:** KMS · **Stichwörter:** key policy, schlüsselrichtlinie, put-key-policy, get-key-policy, key users, key administrators, kms:decrypt, kms:viaservice, policy view, lockout, root, accessdenied kms

## Ziel
Die Key Policy steht am Schlüssel und sagt, wer ihn benutzen darf. Du gibst einer Rolle Zugriff.

## Voraussetzungen
Ein [eigener Key](eigenen-key-mit-alias-und-rotation.md) und die Rolle bestehen schon. Bei Keys von AWS (`aws/s3` usw.) geht es nicht.

## Schritte in der Konsole
**Einfach: eine Rolle darf den Key benutzen**
1. KMS → **Customer managed keys** → Key öffnen.
2. Bei **Key users** die Rolle hinzufügen.

**Genauer: nur über einen bestimmten Dienst**
1. Bei **Key policy** → **Switch to policy view** oder **Policy view (JSON)**.
2. Den alten Text in eine Datei kopieren (Sicherung) → **Edit**.
3. Den zweiten Block unten ergänzen. Der erste mit `root` muss bleiben.
4. **Save changes**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableIAMUserPermissions",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "NurUeberSecretsManager",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:role/report-ec2-rolle" },
      "Action": ["kms:Decrypt", "kms:DescribeKey"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "kms:ViaService": "secretsmanager.eu-central-1.amazonaws.com" }
      }
    }
  ]
}
```
`"Resource": "*"` meint hier nur diesen Key.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderer Dienst, z. B. S3 | `s3.eu-central-1.amazonaws.com` |
| auch verschlüsseln | `kms:Encrypt` und `kms:GenerateDataKey` ergänzen |
| ein AWS-Dienst selbst braucht den Key | [diese Vorlage](../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md) |
| ganze Gruppe | geht hier nicht, Recht per IAM-Policy geben |

## Prüfen
Key öffnen: Beide Blöcke stehen da. Mit der Rolle das Secret lesen: Es klappt.

## Typische Fehler
- Speichern abgelehnt → Block mit `root` fehlt. Du würdest dich aussperren.
- Rolle wird abgelehnt → Name falsch oder Rolle ganz neu. Kurz warten.
- `AccessDenied` trotz IAM-Policy → dort den ARN des Keys eintragen, nicht den Alias.

## Aufräumen
Den gesicherten Text wieder einfügen → **Save changes**.

## Mehr dazu
[Secrets und Keys einfach erklärt](../secrets-manager/einfach-erklaert.md) · [Standard-Key-Policy](../../Policy/secrets-ssm-kms/kms-key-policy-standard.md) · [AWS: Key Policy ändern](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying.html)
