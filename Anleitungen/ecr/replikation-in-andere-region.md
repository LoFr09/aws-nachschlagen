[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Images automatisch in eine andere Region kopieren

**Dienst:** ECR · **Stichwörter:** ecr, replication, replikation, cross-region, cross-account, andere region, disaster recovery, put-replication-configuration, repositoryFilters, PREFIX_MATCH

## Ziel
Jedes Image, das in `eu-central-1` in ein Repository mit Präfix `webshop` gepusht wird, erscheint auch in `eu-west-1`.

## Voraussetzungen
- Repository `webshop` in `eu-central-1`: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).
- Nur Images, die **nach** dem Einschalten gepusht werden, werden kopiert.
- Das Repository in der Zielregion legt ECR selbst an.

## Schritte in der Konsole
1. ECR in `eu-central-1` → **Private registry** → **Settings**.
2. Bei **Replication configuration** → **Edit** → **Add replication rule**.
3. Cross-Region replication einschalten → **Next**.
4. Zielregion `eu-west-1` → **Next**.
5. Filter `webshop` → **Add** → **Next**.
6. **Submit rule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Bestehende Regeln ansehen. Schritt 2 ersetzt alle.
aws ecr describe-registry

# 2. Regel setzen
cat > replikation.json <<EOF
{
  "rules": [
    {
      "destinations": [{ "region": "eu-west-1", "registryId": "$KONTO" }],
      "repositoryFilters": [{ "filter": "webshop", "filterType": "PREFIX_MATCH" }]
    }
  ]
}
EOF
aws ecr put-replication-configuration --replication-configuration file://replikation.json

# 3. Neues Image pushen
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
printf 'FROM public.ecr.aws/docker/library/alpine:latest\nRUN date > /test\n' \
  | docker build --provenance=false -t $REG/webshop:repl-test -
docker push $REG/webshop:repl-test
```
Ziel in einem **anderen Konto**: bei `registryId` die `444455556666` eintragen und dort diese Registry Policy setzen:
```bash
cat > registry-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReplikationErlauben",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
      "Action": ["ecr:ReplicateImage", "ecr:CreateRepository"],
      "Resource": "arn:aws:ecr:eu-west-1:444455556666:repository/*"
    }
  ]
}
EOF
aws ecr put-registry-policy --policy-text file://registry-policy.json --region eu-west-1
```

## Prüfen, ob es geht
```bash
aws ecr describe-image-replication-status --repository-name webshop --image-id imageTag=repl-test
aws ecr describe-images --repository-name webshop --region eu-west-1 \
  --query 'imageDetails[].imageTags'
```
Erwartet: `status` ist `COMPLETE`, in `eu-west-1` steht `repl-test`. Bei `IN_PROGRESS` warten.

## Typische Fehler
- Altes Image fehlt im Ziel → neu pushen.
- Gar nichts kommt an → Präfix im Filter prüfen.
- Anderes Konto bekommt nichts → Registry Policy im **Zielkonto** und in der Zielregion setzen.
- Im Ziel fehlen Tag Immutability oder Lifecycle Policy → [Repository Creation Template](repository-creation-template.md) in der Zielregion anlegen.
- Gelöschtes Image bleibt im Ziel → dort selbst löschen.

## Aufräumen
```bash
aws ecr put-replication-configuration --replication-configuration '{"rules":[]}'
aws ecr delete-repository --repository-name webshop --region eu-west-1 --force
aws ecr batch-delete-image --repository-name webshop --image-ids imageTag=repl-test
```
Im anderen Konto: `aws ecr delete-registry-policy --region eu-west-1`.

## Mehr dazu
- [AWS: Replikation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html)
- [AWS: Replikation einrichten](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry-settings-configure.html)
