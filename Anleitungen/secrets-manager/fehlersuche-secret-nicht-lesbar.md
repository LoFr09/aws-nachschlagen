[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehlersuche: Secret lässt sich nicht lesen

**Dienst:** Secrets Manager, IAM, KMS · **Stichwörter:** secrets manager, fehlersuche, AccessDeniedException, ResourceNotFoundException, InvalidRequestException, kms decrypt, timeout, Access to KMS is not allowed, GetSecretValue

## Ziel
Aus der Fehlermeldung die Ursache finden.

## Voraussetzungen
Name des Secrets und Rolle der Anwendung. Setze beides hier ein:
```bash
export AWS_REGION=eu-central-1
SECRET=demo/app/db
ROLLE=report-ec2-rolle
```

## Der Reihe nach prüfen
**1. Fehlermeldung zuordnen**

| Meldung | Weiter bei |
|---|---|
| `ResourceNotFoundException` | 2 |
| `InvalidRequestException` | 3 |
| `AccessDeniedException` | 4 |
| `AccessDeniedException` mit KMS | 5 |
| Timeout, Befehl hängt | 6 |

**2. Gibt es das Secret in dieser Region?**
```bash
aws secretsmanager list-secrets --query 'SecretList[].Name' --output table
```
Fehlt es → Region, Konto oder Schreibweise falsch.

**3. Ist es zum Löschen vorgemerkt?**
```bash
aws secretsmanager describe-secret --secret-id $SECRET --query DeletedDate
```
Steht dort ein Datum → `aws secretsmanager restore-secret --secret-id $SECRET`.

**4. Darf die Rolle lesen?** Zuerst auf der Maschine der Anwendung schauen, welche Rolle wirklich benutzt wird:
```bash
aws sts get-caller-identity
```
Dann mit Adminrechten testen:
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
SECRET_ARN=$(aws secretsmanager describe-secret --secret-id $SECRET --query ARN --output text)
aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::$KONTO:role/$ROLLE" \
  --action-names secretsmanager:GetSecretValue --resource-arns "$SECRET_ARN" \
  --query 'EvaluationResults[].EvalDecision' --output text
aws secretsmanager get-resource-policy --secret-id $SECRET --query ResourcePolicy --output text
```
- `implicitDeny` → diese Policy an die Rolle hängen, ARN mit `-*` am Ende:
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
- `explicitDeny` oder ein `Deny` in der Resource Policy → dieses Deny anpassen.

**5. Darf die Rolle den KMS-Key benutzen?**
```bash
aws secretsmanager describe-secret --secret-id $SECRET --query KmsKeyId --output text
```
- `None` → Standard-Key, im selben Konto ist nichts zu tun.
- Eigener Key → Rolle braucht `kms:Decrypt` darauf, siehe [Key benutzen](../../Policy/secrets-ssm-kms/kms-key-nutzen.md).
- Key gesperrt → `aws kms describe-key --key-id KEY-ID --query KeyMetadata.KeyState` muss `Enabled` zeigen.

**6. Gibt es einen Netzwerkweg?** Auf der Maschine der Anwendung:
```bash
curl -sS -m 5 -o /dev/null -w '%{http_code}\n' https://secretsmanager.eu-central-1.amazonaws.com
```
Eine Zahl wie `404` → Netz ist in Ordnung. Timeout → NAT Gateway oder [VPC Endpoint](zugriff-ueber-vpc-endpoint.md) fehlt, oder Port 443 ist gesperrt.

## Prüfen, ob es geht
Auf der Maschine der Anwendung:
```bash
aws secretsmanager get-secret-value --secret-id demo/app/db --region eu-central-1 --query Name
```
Erwartet: der Name des Secrets.

## Typische Fehler
- Policy ohne `-*` am Ende → die ARN hat 6 zusätzliche Zeichen → `-*` anhängen.
- ECS-Task → Recht gehört in die Execution Role → [Secret in ECS](secret-in-ecs-task.md).
- Anderes Konto → [Resource Policy und eigener Key](resource-policy-anderes-konto.md) nötig.

## Aufräumen
Nichts, es wurde nur gelesen. Ausnahme: `restore-secret` in Punkt 3 hebt die Löschung auf.

## Mehr dazu
- [AWS: Troubleshooting](https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot.html)
- [Policy mit Simulator prüfen](../iam/policy-mit-simulator-pruefen.md)
- [Policy: Secret lesen](../../Policy/secrets-ssm-kms/secret-lesen.md)
