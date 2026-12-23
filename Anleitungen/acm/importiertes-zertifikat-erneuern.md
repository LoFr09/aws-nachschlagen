[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Importiertes Zertifikat erneuern

**Dienst:** ACM · **Stichwörter:** acm, reimport, import-certificate, importiert, imported, ablauf, erneuern, gleiche arn, openssl, pem, private key, zertifikatskette, chain, fileb

## Ziel
Ein importiertes Zertifikat durch ein neues ersetzen. Die ARN bleibt gleich, darum musst du am ALB oder an CloudFront nichts ändern. ACM erneuert importierte Zertifikate **nie** selbst.

## Voraussetzungen
- Importiertes Zertifikat: [Selbst machen und importieren](aufgaben/eigenes-zertifikat-importieren.md).
- Neues Zertifikat im PEM-Format mit Schlüssel ohne Passwort.
- Schlüsseltyp und Grösse müssen gleich bleiben (z. B. RSA 2048).

## Schritte in der Konsole
1. Certificate Manager → importiertes Zertifikat öffnen.
2. **Reimport certificate**.
3. **Certificate body**: Inhalt von `neu.pem`.
4. **Certificate private key**: Inhalt von `neu-key.pem`.
5. **Certificate chain**: Kette der CA. Bei selbstsigniert leer lassen.
6. **Next** bis zur Übersicht → **Reimport**.

## Schritte mit der CLI
```bash
# 1. ARN finden
aws acm search-certificates \
  --filter-statement '{"Filter":{"AcmCertificateMetadataFilter":{"Type":"IMPORTED"}}}' \
  --query 'Results[].[CertificateArn,X509Attributes.Subject.CommonName,X509Attributes.NotAfter]' \
  --output text
CERT_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555

# 2. Schlüsseltyp des alten ansehen
aws acm describe-certificate --certificate-arn $CERT_ARN \
  --query 'Certificate.[KeyAlgorithm,NotAfter,InUseBy]'

# 3. Neues Zertifikat erzeugen (selbstsigniert). Von einer CA: deren Dateien nehmen
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout neu-key.pem -out neu.pem \
  -subj "/CN=webshop.example.com" -addext "subjectAltName=DNS:webshop.example.com"

# 4. Mit --certificate-arn importieren: das ersetzt das alte
aws acm import-certificate --certificate-arn $CERT_ARN \
  --certificate fileb://neu.pem --private-key fileb://neu-key.pem
```
Zertifikat von einer CA: in Schritt 4 zusätzlich `--certificate-chain fileb://kette.pem`.

## Prüfen, ob es geht
```bash
aws acm describe-certificate --certificate-arn $CERT_ARN \
  --query 'Certificate.[Status,NotAfter,Serial]' --output text
openssl x509 -in neu.pem -noout -enddate -serial
```
Erwartet: `ISSUED`, neues Ablaufdatum, gleiche Seriennummer wie in der Datei.

## Typische Fehler
- Es entsteht ein zweites Zertifikat → `--certificate-arn` vergessen → das neue löschen, Schritt 4 richtig wiederholen.
- Import abgelehnt → Schlüsseltyp oder Grösse anders → mit gleichem Typ neu erzeugen.
- Fehler beim Lesen der Datei → `file://` statt `fileb://`.
- Fehler beim Schlüssel → er hat ein Passwort → `openssl rsa -in key.pem -out neu-key.pem`.
- Fehler bei der Kette → eigenes Zertifikat steht in der Kette → nur die CA-Zertifikate hineinnehmen.

## Aufräumen
```bash
rm -f neu-key.pem neu.pem
# Zertifikat ganz weg: zuerst vom ALB oder von CloudFront lösen
aws acm delete-certificate --certificate-arn $CERT_ARN
```
Den Schlüssel nie in ein Repo legen.

## Mehr dazu
- [AWS: Zertifikat neu importieren](https://docs.aws.amazon.com/acm/latest/userguide/import-reimport.html)
- [AWS: Voraussetzungen für den Import](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate-prerequisites.html)
- [Ablauf überwachen mit CloudWatch](ablauf-ueberwachen-mit-cloudwatch.md)
