[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Hilfe: Passwort lässt sich nicht lesen

## Ziel
Eine Anwendung kann ihr Passwort nicht aus dem Tresor (Secrets Manager) lesen. Die Fehlermeldung zeigt dir den Grund.

## Der Reihe nach prüfen
| Meldung | Nachsehen | Beheben |
|---|---|---|
| `ResourceNotFoundException` | Region oben rechts, Name genau gleich? | Name oder Region in der Anwendung ändern |
| `InvalidRequestException` | ist es zum Löschen vorgemerkt? | [zurückholen](passwort-loeschen-und-zurueckholen.md) |
| `AccessDeniedException` | hat die Rolle der Anwendung das Leserecht? | Policy unten anhängen |
| `AccessDeniedException` mit KMS | Secret öffnen: eigener Key? | Rolle braucht [`kms:Decrypt`](../../Policy/secrets-ssm-kms/darf-schluessel-benutzen-kms.md), Key muss aktiv sein |
| Timeout, nichts passiert | privates Netz? | [Endpoint](passwort-ohne-internet-lesen-vpc-endpoint.md) oder NAT Gateway, Port 443 ausgehend |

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
- ECS → Recht gehört in die Execution Role: [Secret in ECS](container-bekommt-ein-passwort-ecs.md).
- Anderes Konto → braucht [drei Freigaben](anderes-konto-darf-das-passwort-lesen.md).
- Neue Rechte wirken nicht sofort → kurz warten.

## Aufräumen
Nichts. Einen neuen Endpoint löschen, wenn er nicht mehr nötig ist, er kostet laufend.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Policy Simulator](../iam/testen-was-ein-benutzer-darf-policy-simulator.md) · [AWS: Troubleshooting](https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot.html)

---

**Dienst:** Secrets Manager, IAM, KMS · **Stichwörter:** secrets manager, fehlersuche, AccessDeniedException, ResourceNotFoundException, InvalidRequestException, kms decrypt, timeout, Access to KMS is not allowed, GetSecretValue
