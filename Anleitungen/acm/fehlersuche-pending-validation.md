[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehlersuche: Zertifikat bleibt auf Pending validation

**Dienst:** ACM · **Stichwörter:** acm, pending validation, validation timed out, failed, hängt, wartet, cname, ns, delegation, private hosted zone, caa, 72 stunden, create records in route 53 fehlt

## Ziel
Herausfinden, warum das Zertifikat nicht **Issued** wird. Bis zu 30 Minuten Wartezeit sind normal.

## Voraussetzungen
`dig` ist installiert. Setze zuerst die Variablen:
```bash
REGION=eu-central-1       # CloudFront: us-east-1
DOMAIN=example.com
CERT_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555
```

## Der Reihe nach prüfen
**1. Welcher Name hängt?**
```bash
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query 'Certificate.[Status,FailureReason]' --output text
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN --output text \
  --query 'Certificate.DomainValidationOptions[].[DomainName,ValidationStatus,ValidationMethod,ResourceRecord.Name,ResourceRecord.Value]'
```
Jeder Name braucht `SUCCESS`. Steht bei der Methode `EMAIL`, wartet ACM auf den Klick in der Mail.

**2. Ist der CNAME öffentlich sichtbar?**
```bash
REC_NAME=$(aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN --output text \
  --query "Certificate.DomainValidationOptions[?ValidationStatus!='SUCCESS'] | [0].ResourceRecord.Name")
dig +short CNAME $REC_NAME @1.1.1.1
```
- Richtiger Wert kommt → weiter bei 5.
- Nichts kommt → weiter bei 3.

**3. Ist die richtige Zone zuständig?**
```bash
dig +short NS $DOMAIN
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name $DOMAIN \
  --query 'HostedZones[0].Id' --output text)
aws route53 get-hosted-zone --id $ZONE_ID \
  --query '[HostedZone.Name,HostedZone.Config.PrivateZone,DelegationSet.NameServers]'
```
- Nameserver verschieden → die Domain zeigt nicht auf deine Zone → [Nameserver umstellen](../route53/domain-extern-registriert-nameserver-umstellen.md) oder den CNAME beim zuständigen Anbieter eintragen.
- `PrivateZone` ist `true` → private Zonen gehen nicht → öffentliche Zone benutzen.
- Zwei öffentliche Zonen mit gleichem Namen → nur die mit den passenden Nameservern zählt.

**4. Steht der CNAME richtig in der Zone?**
```bash
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Type=='CNAME'].[Name,ResourceRecords[0].Value]" --output text
```
- Fehlt → in ACM **Create records in Route 53** oder [per CLI eintragen](zertifikat-anfordern-dns-validierung.md).
- Domain doppelt (`….example.com.example.com.`) → löschen und mit richtigem Namen neu anlegen.

**5. Sperrt ein CAA-Eintrag Amazon?**
```bash
dig +short CAA $DOMAIN
```
Nichts oder `amazon.com` ist gut. Steht nur eine andere CA da: [CAA setzen](caa-eintrag-pruefen-und-setzen.md).

## Prüfen, ob es geht
```bash
aws acm wait certificate-validated --region $REGION --certificate-arn $CERT_ARN && echo ausgestellt
```
Erwartet: `ausgestellt`.

## Typische Fehler
- Status `VALIDATION_TIMED_OUT` → 72 Stunden vorbei → Zertifikat löschen, CNAME korrigieren, neu anfordern.
- Status `FAILED` → lässt sich nicht wiederholen → Ursache beheben, neu anfordern.
- Domain gehört dir nicht (z. B. `example.com`, `*.amazonaws.com`) → geht nie → [selbstsigniertes Zertifikat](aufgaben/eigenes-zertifikat-importieren.md).
- Knopf **Create records in Route 53** fehlt → Zone im anderen Konto, keine Rechte oder Name schon validiert.

## Aufräumen
Nur gescheiterte Anfragen löschen:
```bash
aws acm delete-certificate --region $REGION --certificate-arn $CERT_ARN
```

## Mehr dazu
- [AWS: Probleme bei DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-DNS-validation.html)
- [AWS: Zertifikatsanfrage scheitert](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-cert-requests.html)
- [Fehlersuche DNS](../route53/fehlersuche-dns-loest-nicht-auf.md)
