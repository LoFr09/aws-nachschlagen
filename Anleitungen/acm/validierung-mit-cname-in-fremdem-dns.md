[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat validieren, wenn das DNS nicht bei Route 53 liegt

**Dienst:** ACM · **Stichwörter:** acm, cname, fremder dns, externer provider, registrar, godaddy, infomaniak, cloudflare, dns validierung, export to csv, doppelter domainname, unterstrich, pending validation

## Ziel
Zertifikat für `shop.example.com` ausstellen. Die Domain liegt bei einem anderen DNS-Anbieter, du trägst den CNAME dort von Hand ein.

## Voraussetzungen
- Zugang zur DNS-Verwaltung beim Anbieter.
- Region: ALB und API Gateway = `eu-central-1`, CloudFront = `us-east-1`.

## Schritte in der Konsole
1. Certificate Manager → **Request a certificate** → öffentliches Zertifikat.
2. `shop.example.com` eintragen.
3. **DNS validation – recommended** → **Request**.
4. Zertifikat öffnen → Abschnitt **Domains** → **CNAME name** und **CNAME value** kopieren (oder **Export to CSV**).
5. Beim DNS-Anbieter einen neuen Eintrag anlegen, Typ **CNAME**.
6. Name eintragen. Hängt der Anbieter die Domain selbst an, nur den Teil **vor** `.example.com` nehmen.
7. Wert eintragen → speichern.
8. Warten, bis ACM **Issued** zeigt.

Beispiel:

| Feld | Anbieter will den vollen Namen | Anbieter hängt die Domain an |
|---|---|---|
| Name | `_a1b2c3.shop.example.com.` | `_a1b2c3.shop` |
| Wert | `_d4e5f6.acm-validations.aws.` | `_d4e5f6.acm-validations.aws.` |

## Schritte mit der CLI
```bash
REGION=eu-central-1

CERT_ARN=$(aws acm request-certificate --region $REGION \
  --domain-name shop.example.com --validation-method DNS \
  --query CertificateArn --output text)
sleep 15

# Name und Wert für den Anbieter
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query 'Certificate.DomainValidationOptions[].ResourceRecord' --output table

# CNAME beim Anbieter eintragen, dann warten
aws acm wait certificate-validated --region $REGION --certificate-arn $CERT_ARN
```

## Prüfen, ob es geht
```bash
REC_NAME=$(aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord.Name' --output text)

dig +short CNAME $REC_NAME @1.1.1.1
# erwartet: _....acm-validations.aws.

aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query Certificate.Status --output text
# erwartet: ISSUED
```

## Typische Fehler
- `dig` zeigt nichts → Domain doppelt, prüfen mit `dig +short CNAME ${REC_NAME}example.com` → kommt dort ein Wert, beim Anbieter nur den vorderen Teil eintragen.
- Anbieter lehnt den Wert ab → er setzt den Punkt am Ende selbst → Punkt weglassen.
- Anbieter verbietet den Unterstrich im **Wert** → im Wert weglassen. Im **Namen** muss er bleiben.
- `dig` stimmt, Status bleibt Pending → CAA-Eintrag sperrt Amazon → [CAA prüfen](caa-eintrag-pruefen-und-setzen.md).
- **Validation timed out** → 72 Stunden vorbei → Zertifikat löschen und neu anfordern.

## Aufräumen
```bash
aws acm delete-certificate --region $REGION --certificate-arn $CERT_ARN
```
Danach den CNAME beim Anbieter löschen. Bleibt das Zertifikat in Betrieb, muss der CNAME stehen bleiben, sonst erneuert ACM es nicht.

## Mehr dazu
- [AWS: DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [AWS: Probleme bei DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-DNS-validation.html)
- [Fehlersuche: Pending validation](fehlersuche-pending-validation.md)
