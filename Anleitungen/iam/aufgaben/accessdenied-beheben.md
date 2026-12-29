[Startseite](../../../README.md) · [IAM](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen)

# «AccessDenied» beheben, ohne zu viel zu erlauben

**Dienst:** IAM · **Stichwörter:** accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole

## Aufgabe
Eine Anwendung meldet `AccessDenied` (Zugriff verboten). Gib genau das fehlende Recht, nicht `*`.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

**1. Die Meldung lesen.** Sie sagt fast alles:

```
User: arn:aws:sts::111122223333:assumed-role/app-rolle/i-0abc is not authorized to perform:
s3:ListBucket on resource: "arn:aws:s3:::firma-reports" because no identity-based policy allows ...
```

- **Wer:** Rolle `app-rolle`
- **Was fehlt:** `s3:ListBucket`
- **Worauf:** Bucket `firma-reports`
- **Warum:** Es gibt kein Recht dafür. Steht dort `explicit deny`, verbietet es eine Policy. Dann muss dieses Verbot weg.

**2. Das Recht geben.** IAM → **Roles** → `app-rolle` → **Add permissions** → **Create inline policy** → **JSON** → einfügen → **Next** → Name `bucket-auflisten` → **Create policy**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::firma-reports" }
  ]
}
```

**3. Geht es noch nicht?**

| Falle | Richtig |
|---|---|
| `ListBucket` auf `BUCKET/*` | nur `arn:aws:s3:::BUCKET` |
| `GetObject` auf `BUCKET` | `arn:aws:s3:::BUCKET/*` |
| `iam:PassRole` fehlt | nötig, wenn du einem Dienst eine Rolle gibst: [PassRole](../../../Policy/iam/iam-passrole.md) |
| Bucket hat eigenen KMS-Key | zusätzlich [Rechte auf den Key](../../../Policy/secrets-ssm-kms/kms-key-nutzen.md) |
| Rolle lässt sich nicht übernehmen | **Trust relationships** prüfen, nicht die Rechte |

</details>

## Prüfen
1. IAM → **Policy simulator** → `app-rolle`, Aktion `s3:ListBucket`, Ressource `arn:aws:s3:::firma-reports`. Erwartet: erlaubt.
2. Die Anwendung selbst testen. Neue Rechte brauchen manchmal ein paar Sekunden.

Mehr: [IAM einfach erklärt](../einfach-erklaert.md) · [Policy Simulator](../policy-mit-simulator-pruefen.md)
