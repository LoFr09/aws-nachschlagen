[Startseite](../../../README.md) · [IAM](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# «AccessDenied» beheben, ohne zu viel zu erlauben

**Dienst:** IAM · **Stichwörter:** accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole

## Aufgabe

Eine Anwendung meldet `AccessDenied`. Gib genau das fehlende Recht, nicht `*`.

## Lösung

**1. Die Meldung lesen.** Sie enthält meist alles:

```
User: arn:aws:sts::111122223333:assumed-role/app-rolle/i-0abc is not authorized to perform:
s3:ListBucket on resource: "arn:aws:s3:::firma-reports" because no identity-based policy allows ...
```

- **Wer:** Rolle `app-rolle`
- **Was fehlt:** `s3:ListBucket`
- **Worauf:** der Bucket
- **Warum:** kein Recht vorhanden. Steht dort `explicit deny`, verbietet es eine Policy ausdrücklich. Dann hilft kein Allow, das Deny muss weg.

**2. Das Recht an die richtige Rolle geben,** mit genau dieser Aktion und Ressource.

**3. Typische Fallen**

| Falle | Richtig |
|---|---|
| `ListBucket` auf `BUCKET/*` | `ListBucket` gilt für den **Bucket**: `arn:aws:s3:::BUCKET` |
| `GetObject` auf `BUCKET` | `GetObject` gilt für **Objekte**: `arn:aws:s3:::BUCKET/*` |
| `iam:PassRole` fehlt | Wer einem Dienst eine Rolle gibt, braucht dieses Recht: [PassRole](../../../Policy/iam/iam-passrole.md) |
| Bucket ist mit KMS verschlüsselt | zusätzlich Rechte auf den Schlüssel |
| Rolle lässt sich nicht übernehmen | Trust Policy prüfen, nicht die Rechte |

## Prüfen

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/app-rolle \
  --action-names s3:ListBucket --resource-arns arn:aws:s3:::firma-reports \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
# erwartet: allowed
```

Danach die Anwendung selbst testen. Neue Rechte brauchen manchmal ein paar Sekunden.

Mehr: [Policy Simulator](../policy-mit-simulator-pruefen.md)
