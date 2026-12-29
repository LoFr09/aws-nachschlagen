[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Secret auf einer EC2-Instanz lesen

**Dienst:** Secrets Manager, EC2, IAM · **Stichwörter:** ec2, secret lesen, instance profile, GetSecretValue, python, boto3, Unable to locate credentials, AccessDeniedException, kein passwort im code

## Ziel
Ein Server holt sein Passwort aus dem Tresor (Secrets Manager). Die Erlaubnis kommt von seiner Rolle, auf dem Server liegt nichts Geheimes.

## Voraussetzungen
Eine EC2-Instanz und ein [Secret](secret-mit-mehreren-werten-json.md) `demo/ec2/db` mit `username` und `password`. Beides kostet laufend.

## Schritte in der Konsole
1. Secret öffnen → **Secret ARN** (eindeutigen Namen) kopieren.
2. IAM → **Roles** → **Create role** → **AWS service** → **EC2** → **Next**.
3. `AmazonSSMManagedInstanceCore` ankreuzen → **Next** → Name `secret-leser` → **Create role**.
4. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → unten einfügen, mit deinem ARN → **Next** → Name `secret-lesen` → **Create policy**.
5. EC2 → Instanz wählen → **Actions** → **Security** → **Modify IAM role** → `secret-leser` → **Update IAM role**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:demo/ec2/db-AbCdEf"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Instanz hat schon eine Rolle | nur Schritt 4, an dieser Rolle |
| eigener KMS-Key | Rolle braucht auch `kms:Decrypt` |
| Python-Programm | [Code](secret-mit-mehreren-werten-json.md), vorher `sudo dnf install -y python3-boto3` |

## Prüfen
Instanz → **Connect** → **Session Manager** → **Connect**. Dann:
```bash
aws secretsmanager get-secret-value --secret-id demo/ec2/db --region eu-central-1 \
  --query SecretString --output text
```
Erwartet: deine Werte.

## Typische Fehler
- `Unable to locate credentials` → Schritt 5 fehlt.
- `AccessDeniedException` → ARN falsch, die sechs Zeichen am Ende gehören dazu.
- `You must specify a region` → `--region eu-central-1` fehlt.
- Befehl hängt → privates Netz, [Endpoint](zugriff-ueber-vpc-endpoint.md) oder NAT Gateway fehlt.

## Aufräumen
Instanz beenden, Rolle löschen, Secret löschen.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Rolle für EC2](../iam/rolle-fuer-ec2-mit-instance-profile.md) · [AWS: Secret mit Python lesen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets-python-sdk.html)
