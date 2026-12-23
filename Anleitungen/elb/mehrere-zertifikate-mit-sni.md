[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Mehrere Zertifikate auf einem HTTPS-Listener (SNI)

**Dienst:** Elastic Load Balancing · **Stichwörter:** sni, mehrere zertifikate, mehrere domains, https, acm, add-listener-certificates, zertifikatswarnung, NET::ERR_CERT_COMMON_NAME_INVALID, server name indication

## Ziel
`www.example.com` und `shop.example.com` laufen über denselben ALB. Er wählt das Zertifikat nach dem aufgerufenen Namen (SNI).

## Voraussetzungen
- ALB `web-alb` mit HTTPS-Listener und Zertifikat für `www.example.com`: [https-listener-mit-acm-und-umleitung.md](https-listener-mit-acm-und-umleitung.md)
- Zweites ACM-Zertifikat für `shop.example.com`, Status **Issued**, in **derselben Region** wie der ALB: [../acm/zertifikat-anfordern-dns-validierung.md](../acm/zertifikat-anfordern-dns-validierung.md)

## Schritte in der Konsole
1. EC2 → **Load Balancers** → `web-alb` → Tab **Listeners and rules**.
2. `HTTPS:443` anklicken → Tab **Certificates**.
3. **Add certificate**.
4. Zertifikat `shop.example.com` markieren → **Include as pending below**.
5. **Add pending certificates**.
6. Shop an eigene Server leiten: [Host-Regel anlegen](host-regeln-anlegen.md) beim Listener 443.

## Schritte mit der CLI
```bash
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
LISTENER_HTTPS=$(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query 'Listeners[?Port==`443`].ListenerArn | [0]' --output text)
CERT_SHOP=$(aws acm list-certificates --certificate-statuses ISSUED \
  --query "CertificateSummaryList[?DomainName=='shop.example.com'].CertificateArn | [0]" \
  --output text)

aws elbv2 add-listener-certificates --listener-arn "$LISTENER_HTTPS" \
  --certificates CertificateArn="$CERT_SHOP"
```

## Prüfen, ob es geht
```bash
aws elbv2 describe-listener-certificates --listener-arn "$LISTENER_HTTPS" \
  --query 'Certificates[].[CertificateArn,IsDefault]' --output text

ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
for NAME in www.example.com shop.example.com; do
  openssl s_client -connect "$ALB_DNS:443" -servername "$NAME" </dev/null 2>/dev/null \
    | openssl x509 -noout -subject
done
```
Erwartet: beide Zertifikate in der Liste, eines davon mit `True`. Danach zu jedem Namen das passende `subject`.

## Typische Fehler
- Warnung im Browser → kein Zertifikat passt, Name im Zertifikat prüfen.
- Zertifikat fehlt in der Auswahl → es muss **Issued** und in der Region des ALB sein.
- Richtiges Zertifikat, falsche Seite → [Host-Regel](host-regeln-anlegen.md) ergänzen.
- Standard-Zertifikat lässt sich nicht entfernen → mit `aws elbv2 modify-listener --certificates` ersetzen.

## Aufräumen
```bash
aws elbv2 remove-listener-certificates --listener-arn "$LISTENER_HTTPS" \
  --certificates CertificateArn="$CERT_SHOP"
# Nur wenn das Zertifikat sonst niemand braucht
aws acm delete-certificate --certificate-arn "$CERT_SHOP"
```

## Mehr dazu
- [AWS: Zertifikate am HTTPS-Listener](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/https-listener-certificates.html)
- [AWS: Zertifikate hinzufügen und ersetzen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-certificates.html)
