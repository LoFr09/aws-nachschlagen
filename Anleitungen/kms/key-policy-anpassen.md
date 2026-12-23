[Startseite](../../README.md) · [KMS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Key Policy eines KMS-Keys anpassen

**Dienst:** KMS · **Stichwörter:** key policy, schlüsselrichtlinie, put-key-policy, get-key-policy, key users, key administrators, kms:decrypt, kms:viaservice, policy view, lockout, root, accessdenied kms

## Ziel

Festlegen, wer einen eigenen KMS-Key verwalten und benutzen darf, z. B. eine Rolle als Key user eintragen oder die Nutzung auf einen Dienst beschränken.

## Voraussetzungen

Ein eigener Key (customer managed key) existiert: [eigenen-key-mit-alias-und-rotation.md](eigenen-key-mit-alias-und-rotation.md). Die Rolle, die eingetragen werden soll, existiert schon. Eine Key Policy darf laut CLI-Hilfe nur Principals enthalten, die es gibt. Eine ganz neue Rolle ist für KMS manchmal nicht sofort sichtbar, dann kurz warten und nochmals versuchen.

Key Policys von AWS managed keys (`aws/s3`, `aws/rds` ...) kannst du nicht ändern.

## Schritte in der Konsole

Einfacher Weg (Default view, nur wenn der Key in der Konsole angelegt wurde):

1. KMS öffnen, **Customer managed keys**, den Key anklicken.
2. Im Abschnitt **Key administrators** bzw. **Key users** die Rolle hinzufügen oder entfernen.

Freier Weg (JSON):

1. Key öffnen, im Abschnitt **Key policy** **Switch to policy view**. Wenn dort **Default view** und **Policy view (JSON)** stehen, **Policy view (JSON)** wählen.
2. **Edit**, Statement ergänzen oder ändern.
3. **Save changes**.

## Schritte mit der CLI

```bash
KEY_ID=$(aws kms describe-key --key-id alias/report-key --query KeyMetadata.KeyId --output text)

# 1. Aktuelle Policy sichern (Vorzustand)
aws kms get-key-policy --key-id "$KEY_ID" --policy-name default \
  --query Policy --output text > key-policy-vorher.json

# 2. Neue Policy schreiben. Das erste Statement (Konto/root) immer drinlassen.
cat > key-policy.json <<'EOF'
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
      "Sid": "RolleDarfUeberSecretsManagerEntschluesseln",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:role/report-ec2-rolle" },
      "Action": [ "kms:Decrypt", "kms:DescribeKey" ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "secretsmanager.eu-central-1.amazonaws.com"
        }
      }
    }
  ]
}
EOF

# 3. Policy setzen. Es gibt nur den Policy-Namen "default".
aws kms put-key-policy --key-id "$KEY_ID" --policy-name default --policy file://key-policy.json
```

In einer Key Policy steht bei `Resource` immer `"*"`. Gemeint ist damit der Key selbst, an dem die Policy hängt.

`kms:ViaService` heisst: Die Rolle darf den Key nur benutzen, wenn der Aufruf über diesen Dienst kommt (hier Secrets Manager in `eu-central-1`), nicht direkt.

## Prüfen, ob es geht

```bash
aws kms get-key-policy --key-id "$KEY_ID" --policy-name default --query Policy --output text
# erwartet: beide Statements, das root-Statement ist noch da
```

Echter Test von der Instanz aus (mit der Rolle): `aws secretsmanager get-secret-value --secret-id <secret-name>` liefert den Wert. Ein direktes `aws kms decrypt` wird wegen `kms:ViaService` abgelehnt, solange nicht eine IAM-Policy der Rolle `kms:Decrypt` ohne diese Bedingung erlaubt. Das root-Statement lässt IAM-Policys nämlich mitentscheiden.

## Typische Fehler

- `put-key-policy` wird abgelehnt mit Hinweis auf die Lockout-Prüfung → die neue Policy erlaubt dir selbst kein weiteres `PutKeyPolicy` → root-Statement wieder aufnehmen. Den Schalter `--bypass-policy-lockout-safety-check` nicht benutzen, sonst kann der Key unverwaltbar werden.
- Principal wird abgelehnt → Rolle existiert nicht, ist falsch geschrieben oder für KMS noch nicht sichtbar → ARN prüfen, kurz warten.
- Rolle hat `kms:Decrypt` in der IAM-Policy, trotzdem `AccessDenied` → die Key Policy erlaubt IAM-Policys nicht (root-Statement fehlt) und nennt die Rolle auch nicht selbst → root-Statement oder Rolle in die Key Policy.
- IAM-Policy mit `kms:Decrypt` auf `alias/report-key` als Resource → Alias geht dort nicht → Key-ARN `arn:aws:kms:eu-central-1:111122223333:key/<key-id>` eintragen.
- Default view in der Konsole zeigt keine Key users → Key wurde per CLI angelegt, die Policy hat dieses Format nicht → im Policy view arbeiten.
- Gruppe in die Key Policy eingetragen → laut AWS geht das nicht, nur Benutzer, Rollen und Konten → Rechte für Gruppen über IAM-Policy geben.

## Aufräumen

Alte Policy zurückspielen:

```bash
aws kms put-key-policy --key-id "$KEY_ID" --policy-name default --policy file://key-policy-vorher.json
```

Oder den Key ganz löschen, siehe [eigenen-key-mit-alias-und-rotation.md](eigenen-key-mit-alias-und-rotation.md).

## Passende Policys

- [../../Policy/secrets-ssm-kms/kms-key-policy-standard.md](../../Policy/secrets-ssm-kms/kms-key-policy-standard.md)
- [../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md](../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/secrets-ssm-kms/secret-lesen.md](../../Policy/secrets-ssm-kms/secret-lesen.md)
- [../../Policy/grundlagen/condition-operatoren.md](../../Policy/grundlagen/condition-operatoren.md)
