[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# ECR privat erreichen und einschränken (VPC Endpoints mit Policy)

**Dienst:** ECR, VPC · **Stichwörter:** ecr, vpc endpoint, privatelink, ecr.api, ecr.dkr, s3 gateway, starport-layer-bucket, endpoint policy, docker pull timeout, private dns, conflicting DNS domain, ohne internet

## Ziel
Ein Server ohne Internet holt Images über private Türen (VPC Endpoints). Erlaubt ist nur `webshop`. Für Container: [Fargate-Task](../ecs/task-im-privaten-subnetz-mit-endpoints.md).

## Voraussetzungen
- [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) `10.0.0.0/16` mit DNS an
- Private Instanz mit Docker und AWS CLI, Rolle mit `AmazonEC2ContainerRegistryPullOnly`, [Session Manager](../vpc/vpc-endpoints-s3-und-ssm.md)

## Schritte in der Konsole
1. EC2 → **Security Groups** → `ecr-endpoint-sg`, Inbound **HTTPS** von `10.0.0.0/16`.
2. VPC → **Endpoints** → **Create endpoint** → `com.amazonaws.eu-central-1.s3`, **Gateway**, private Route Table → **Create endpoint**.
3. **Create endpoint** → `com.amazonaws.eu-central-1.ecr.api`, deine VPC, **Enable DNS name** an.
4. Privates Subnetz, `ecr-endpoint-sg`.
5. **Policy** → **Custom** → einfügen → **Create endpoint**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "arn:aws:ecr:eu-central-1:111122223333:repository/webshop"
    }
  ]
}
```

6. Schritte 3 bis 5 für `ecr.dkr` wiederholen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle Repositories | `repository/*` |
| Auch pushen | [Push-Rechte](../../Policy/ecr/ecr-push.md) ergänzen |
| S3 auch einschränken | [S3-Policy](../../Policy/vpc/s3-gateway-endpoint-policy.md), Bucket `prod-eu-central-1-starport-layer-bucket` |

## Prüfen
Alle Endpoints **Available**. Auf der Instanz:

```bash
REG=111122223333.dkr.ecr.eu-central-1.amazonaws.com
aws ecr get-login-password --region eu-central-1 | sudo docker login --username AWS --password-stdin $REG
sudo docker pull $REG/webshop:v1
```

## Typische Fehler
- Login hängt → `ecr.api`, Port 443 und DNS prüfen.
- Pull hängt → S3 Gateway an die private Route Table hängen.
- `conflicting DNS domain` → Endpoint gibt es schon, diesen nehmen.
- `403 Forbidden` → Repository fehlt in der Policy.

## Aufräumen
Endpoints, dann `ecr-endpoint-sg`. Interface Endpoints kosten pro Stunde und Zone.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Endpoints für ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
