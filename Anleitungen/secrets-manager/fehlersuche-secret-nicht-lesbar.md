[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehlersuche: Secret lässt sich nicht lesen

**Dienst:** Secrets Manager, IAM, KMS · **Stichwörter:** secrets manager, fehlersuche, AccessDeniedException, ResourceNotFoundException, InvalidRequestException, kms decrypt, timeout, Access to KMS is not allowed, GetSecretValue

## Ziel
Eine Anwendung kann ihr Passwort nicht aus dem Tresor (Secrets Manager) lesen. Die Fehlermeldung zeigt dir den Grund.

## Der Reihe nach prüfen
| Meldung | Nachsehen | Beheben |
|---|---|---|
| `ResourceNotFoundException` | Region oben rechts, Name genau gleich? | Name oder Region in der Anwendung ändern |
| `InvalidRequestException` | ist es zum Löschen vorgemerkt? | [zurückholen](secret-loeschen-und-wiederherstellen.md) |
| `AccessDeniedException` | hat die Rolle der Anwendung das Leserecht? | Policy unten anhängen |
| `AccessDeniedException` mit KMS | Secret öffnen: eigener Key? | Rolle braucht [`kms:Decrypt`](../../Policy/secrets-ssm-kms/kms-key-nutzen.md), Key muss aktiv sein |
| Timeout, nichts passiert | privates Netz? | [Endpoint](zugriff-ueber-vpc-endpoint.md) oder NAT Gateway, Port 443 ausgehend |

Policy für die Rolle: IAM → **Roles** → Rolle → **Add permissions** → **Create inline policy** → **JSON**. Das `-*` am Ende ist nötig:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:demo/app/db-*"
    }
  ]
}
```

Hat die Rolle das Recht schon? Dann verbietet es etwas anderes: Secret → **Overview** → **Resource permissions** nach `Deny` durchsuchen.

Welche Rolle ist es? Bei Lambda unter **Configuration** → **Permissions**. Auf EC2 zeigt es dieser Befehl:
```bash
aws sts get-caller-identity
```

## Prüfen
Die Anwendung nochmals starten: Die Meldung ist weg.

## Typische Fehler
- ECS → Recht gehört in die Execution Role: [Secret in ECS](secret-in-ecs-task.md).
- Anderes Konto → braucht [drei Freigaben](resource-policy-anderes-konto.md).
- Neue Rechte wirken nicht sofort → kurz warten.

## Aufräumen
Nichts. Einen neuen Endpoint löschen, wenn er nicht mehr nötig ist, er kostet laufend.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Policy Simulator](../iam/policy-mit-simulator-pruefen.md) · [AWS: Troubleshooting](https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot.html)
