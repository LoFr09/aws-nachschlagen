[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Secret aus einem anderen Konto lesen (Resource Policy)

**Dienst:** Secrets Manager, KMS, IAM · **Stichwörter:** secrets manager, cross-account, resource policy, put-resource-policy, kms key policy, anderes konto, AccessDeniedException, aws/secretsmanager

## Ziel
Ein Server in Konto **B** (`444455556666`) liest ein Secret (Passwort im Tresor) aus Konto **A** (`111122223333`). Drei Stellen müssen Ja sagen: Secret, Schlüssel und Rolle.

## Schritte in der Konsole
1. **Konto B:** [Rolle für EC2](../iam/rolle-fuer-ec2-mit-instance-profile.md) `partner-app` anlegen und an die Instanz hängen.
2. **Konto A:** KMS → **Create key** → **Symmetric** → Alias `partner-secret`. Bei **Key users** → **Add another AWS account** → `444455556666`.
3. **Konto A:** Secrets Manager → **Store a new secret** → **Encryption key** `partner-secret` → Name `demo/partner`.
4. Secret öffnen → **Overview** → **Resource permissions** → **Edit permissions** → Policy A → **Save**.
5. **Konto B:** Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → Policy B mit deinen beiden ARNs (eindeutigen Namen).

Policy A:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/partner-app" },
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*"
    }
  ]
}
```
Policy B:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:demo/partner-AbCdEf"
    },
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:eu-central-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Lambda in Konto B | Name ihrer Rolle in Policy A, Policy B an diese Rolle |
| Key nur für diese eine Rolle | [Key Policy](../kms/key-policy-anpassen.md) mit dem ARN der Rolle |

## Prüfen
Auf der Instanz in B, mit dem ganzen ARN:
```bash
aws secretsmanager get-secret-value --region eu-central-1 --query Name \
  --secret-id arn:aws:secretsmanager:eu-central-1:111122223333:secret:demo/partner-AbCdEf
```
Erwartet: `"demo/partner"`.

## Typische Fehler
- Secret nicht gefunden → ganzen ARN nehmen, nicht nur den Namen.
- `AccessDeniedException` mit KMS → Schritt 2 oder `kms:Decrypt`. Mit `aws/secretsmanager` geht es nie.
- `AccessDeniedException` ohne KMS → Policy A oder B.
- Policy A abgelehnt → Rolle in B besteht noch nicht.

## Aufräumen
Secret, dann Key, dann Rolle löschen. Secret und Key kosten laufend.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [AWS: Zugriff aus anderem Konto](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_examples_cross.html)
