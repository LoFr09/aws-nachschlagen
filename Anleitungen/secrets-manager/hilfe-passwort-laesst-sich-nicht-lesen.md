[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Hilfe: Passwort lässt sich nicht lesen

## Ziel
Eine Anwendung kann ihr Passwort (Secret) nicht lesen. Die Meldung im Log sagt dir, warum.

## Fall 1: Das Passwort wird nicht gefunden
```
ResourceNotFoundException
```
**Das heisst:** Unter diesem Namen gibt es in dieser Region nichts.

**Das machst du:** Secrets Manager öffnen, Region oben rechts und Namen vergleichen. In der Anwendung korrigieren.

## Fall 2: Es ist zum Löschen vorgemerkt
```
InvalidRequestException
```
**Das heisst:** Jemand hat das Passwort gelöscht. Es ist noch da, aber gesperrt.

**Das machst du:** [Passwort zurückholen](passwort-loeschen-und-zurueckholen.md).

## Fall 3: Die Anwendung darf nicht
```
AccessDeniedException
```
**Das heisst:** Der Rolle der Anwendung fehlt das Leserecht.

**Das machst du:** IAM → **Roles** → Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → das hier einfügen. Name und Region anpassen, das `-*` am Ende stehen lassen:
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

## Fall 4: Der Schlüssel ist gesperrt
```
Access to KMS is not allowed
```
**Das heisst:** Das Passwort ist mit einem eigenen Schlüssel verschlossen. Die Rolle darf ihn nicht benutzen.

**Das machst du:** Der Rolle [`kms:Decrypt`](../../Policy/secrets-ssm-kms/darf-schluessel-benutzen-kms.md) geben. Der Schlüssel muss aktiv sein.

## Fall 5: Es passiert nichts
```
timeout
```
**Das heisst:** Die Anwendung hat kein Internet und erreicht den Secrets Manager nicht.

**Das machst du:** [Endpoint anlegen](passwort-ohne-internet-lesen-vpc-endpoint.md) oder NAT Gateway nehmen. Port 443 muss hinaus offen sein.

## Welche Rolle ist es?
- **Lambda:** Funktion → **Configuration** → **Permissions**.
- **ECS:** die [Execution Role](container-bekommt-ein-passwort-ecs.md).
- **EC2:** auf dem Server `aws sts get-caller-identity` eingeben.

## Prüfen
Die Anwendung nochmals starten: Die Meldung ist weg.

## Typische Fehler
- Recht ist da, geht trotzdem nicht → Beim Secret unter **Resource permissions** nach `Deny` suchen.
- Passwort in einem anderen Konto → [Drei Freigaben nötig](anderes-konto-darf-das-passwort-lesen.md).

## Aufräumen
Einen neuen Endpoint löschen, wenn du ihn nicht mehr brauchst. Er kostet laufend.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Policy Simulator](../iam/testen-was-ein-benutzer-darf-policy-simulator.md) · [AWS: Troubleshooting](https://docs.aws.amazon.com/secretsmanager/latest/userguide/troubleshoot.html)

---

**Dienst:** Secrets Manager, IAM, KMS · **Stichwörter:** secrets manager, fehlersuche, AccessDeniedException, ResourceNotFoundException, InvalidRequestException, kms decrypt, timeout, Access to KMS is not allowed, GetSecretValue
