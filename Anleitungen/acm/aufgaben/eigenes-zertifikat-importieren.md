[Startseite](../../../README.md) · [Certificate Manager (ACM)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# HTTPS ohne eigene Domain: Zertifikat selbst machen und importieren

**Dienst:** ACM · **Stichwörter:** zertifikat importieren, import certificate, selbstsigniert, self-signed, openssl, pem, private key, https listener, ohne domain, 443

## Aufgabe

Ein Load Balancer soll HTTPS anbieten. Es gibt keine Domain, also kannst du kein öffentliches Zertifikat bestätigen. Eine Warnung im Browser ist in Ordnung.

## Lösung

*Zuerst prüfen:* Gibt es eine Zone in Route 53, nimm ein richtiges Zertifikat: [per DNS validieren](../zertifikat-anfordern-dns-validierung.md). Importieren ist nur der Notweg. **Nie eine Private CA anlegen, die ist teuer.**

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=webshop.example.com" -addext "subjectAltName=DNS:webshop.example.com"

ZERT=$(aws acm import-certificate --certificate fileb://cert.pem \
  --private-key fileb://key.pem --query CertificateArn --output text)
echo $ZERT
```

Danach beim Load Balancer einen Listener **HTTPS 443** mit diesem Zertifikat anlegen: [HTTPS-Listener](../../elb/https-listener-mit-acm-und-umleitung.md). Port 443 in der Security Group öffnen.

*Region:* Das Zertifikat muss in derselben Region liegen wie der Load Balancer. Für CloudFront immer `us-east-1`.

## Prüfen

```bash
aws acm describe-certificate --certificate-arn $ZERT --query 'Certificate.[Status,Type]' --output text
# erwartet: ISSUED IMPORTED
curl -k -I https://DNS-NAME-DES-LB/
# -k ignoriert die Warnung
```

## Wenn es nicht geht

- Import scheitert → `fileb://` benutzen, nicht `file://`. Der Schlüssel darf kein Passwort haben, darum `-nodes`.
- Zertifikat fehlt in der Auswahl → falsche Region.
- Importierte Zertifikate erneuert ACM **nicht** von selbst.

## Aufräumen

Listener löschen, dann das Zertifikat. `key.pem` löschen und nie in ein Repo legen.
