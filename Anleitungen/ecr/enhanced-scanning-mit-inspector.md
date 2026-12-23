[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Enhanced Scanning mit Amazon Inspector einschalten

**Dienst:** ECR, Inspector · **Stichwörter:** ecr, enhanced scanning, inspector, schwachstellen, vulnerability, cve, continuous scan, scan on push, SCAN_ELIGIBILITY_EXPIRED, put-registry-scanning-configuration

## Ziel
Images in Repositories mit `webshop` im Namen werden laufend auf Schwachstellen geprüft, im Betriebssystem und in Programmpaketen.

## Voraussetzungen
- Repository `webshop`: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).
- Rechte für ECR und Inspector, dazu `iam:CreateServiceLinkedRole`.
- Enhanced Scanning kostet über Inspector. Reicht der einfache Scan: [Scan-Ergebnis ansehen](scan-ergebnis-ansehen.md).
- Die Einstellung gilt für **alle** Repositories der Region.

## Schritte in der Konsole
1. ECR → **Private registry** → **Settings** → Scanning configuration öffnen.
2. **Scan type** → **Enhanced scanning**.
3. **Continuously scan all repositories** abwählen.
4. Filter `webshop` → **Add filter**.
5. **Save**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com

# 1. Alte Einstellung sichern. War Inspector für ECR schon an?
aws ecr get-registry-scanning-configuration > scan-vorher.json
aws inspector2 batch-get-account-status --query 'accounts[0].resourceState.ecr.status'

# 2. Enhanced Scanning nur für webshop
aws ecr put-registry-scanning-configuration --scan-type ENHANCED \
  --rules '[{"repositoryFilters":[{"filter":"webshop","filterType":"WILDCARD"}],"scanFrequency":"CONTINUOUS_SCAN"}]'

# 3. Image pushen, damit es gescannt wird
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
docker pull public.ecr.aws/docker/library/python:3.12
docker tag public.ecr.aws/docker/library/python:3.12 $REG/webshop:scan-test
docker push $REG/webshop:scan-test
```
Nur beim Push scannen: `SCAN_ON_PUSH` statt `CONTINUOUS_SCAN`.

## Prüfen, ob es geht
```bash
aws ecr get-registry-scanning-configuration --query scanningConfiguration.scanType
aws ecr describe-image-scan-findings --repository-name webshop --image-id imageTag=scan-test \
  --max-items 5 \
  --query '{Status:imageScanStatus.status,Funde:imageScanFindings.enhancedFindings[].[severity,title]}'
```
Erwartet: `ENHANCED`, Status `ACTIVE` und eine Liste mit Schweregrad und CVE. Der erste Scan braucht einige Minuten.

## Typische Fehler
- `ScanNotFoundException` → einige Minuten warten.
- `SCAN_ELIGIBILITY_EXPIRED` → Image neu pushen.
- Repository wird nicht gescannt → Filter prüfen, `*` nimmt alle.
- `AccessDenied` beim Einschalten → `inspector2:Enable` und `iam:CreateServiceLinkedRole` ergänzen.
- `start-image-scan` geht nicht → bei Enhanced gibt es keine manuellen Scans, Image neu pushen.

## Aufräumen
```bash
aws ecr put-registry-scanning-configuration --scan-type BASIC --rules '[]'
aws ecr batch-delete-image --repository-name webshop --image-ids imageTag=scan-test
```
Regeln, die vorher in `scan-vorher.json` standen, bei `--rules` wieder eintragen.

Nur wenn Inspector für ECR in Schritt 1 `DISABLED` war:
```bash
aws inspector2 disable --resource-types ECR
```

## Mehr dazu
- [AWS: Enhanced Scanning einschalten](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-enhanced-enabling.html)
- [AWS: Benötigte Rechte](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-enhanced-iam.html)
