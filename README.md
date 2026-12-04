# AWS nachschlagen

Sammlung von AWS-Mustern (IAM-Policys, Trust Policys, Bucket Policys, Lambda-Code) zum schnellen Nachschlagen.

**Einstieg: [INDEX.md](INDEX.md)**, dort mit Ctrl+F nach einem Stichwort suchen.

Die Muster wurden mit KI-Unterstützung (Claude) vorbereitet. Sie sind nicht gegen ein AWS-Konto getestet. Vor dem Einsatz gegen die verlinkte AWS-Dokumentation prüfen. Platzhalter wie `KONTO-ID`, `REGION` und `BUCKET` ersetzen.

## Ordner

`vertrauen/` Trust Policys · `s3/` · `lambda/` · `ec2/` · `dynamodb/` · `ecs/` · `ecr/` · `secrets-ssm-kms/` · `cloudwatch/` · `iam/` · `rds/` · `route53/` · `codebuild/`

## Neues Muster anlegen

`muster/_vorlage.md` in den passenden Ordner kopieren, ausfüllen und in `INDEX.md` eintragen.
