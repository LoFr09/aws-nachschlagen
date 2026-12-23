[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Zertifikat am ALB tauschen

**Dienst:** ACM, ELB · **Stichwörter:** acm, alb, load balancer, zertifikat wechseln, change default, default certificate, modify-listener, sni, listener certificate, altes zertifikat wird noch ausgeliefert, ohne unterbruch

## Ziel
Der HTTPS-Listener von `web-alb` liefert ein neues Zertifikat aus. Der ALB läuft dabei weiter.

## Voraussetzungen
- ALB mit Listener HTTPS 443: [HTTPS-Listener](../elb/https-listener-mit-acm-und-umleitung.md).
- Neues Zertifikat, **Issued**, in derselben Region wie der ALB: [anfordern](zertifikat-anfordern-dns-validierung.md).

## Schritte in der Konsole
1. EC2 → **Load Balancers** → `web-alb`.
2. Tab **Listeners and rules** → Zeile HTTPS:443 anklicken.
3. Tab **Certificates** → **Change default**.
4. Neues Zertifikat wählen.
5. **Add previous default certificate to listener certificate list** abwählen, sonst liefert der ALB das alte weiter aus.
6. **Save as default**.
7. Steht das alte Zertifikat noch in der Liste: ankreuzen → **Remove** → `confirm` eintippen → **Remove**.

## Schritte mit der CLI
```bash
# 1. Neue ARN einsetzen
NEU_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555

# 2. Listener finden
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
LISTENER_ARN=$(aws elbv2 describe-listeners --load-balancer-arn $ALB_ARN \
  --query 'Listeners[?Port==`443`].ListenerArn' --output text)

# 3. Altes Zertifikat merken
ALT_ARN=$(aws elbv2 describe-listeners --listener-arns $LISTENER_ARN \
  --query 'Listeners[0].Certificates[0].CertificateArn' --output text)
echo "alt: $ALT_ARN"

# 4. Neues als Standard setzen
aws elbv2 modify-listener --listener-arn $LISTENER_ARN \
  --certificates CertificateArn=$NEU_ARN

# 5. Liste ansehen
aws elbv2 describe-listener-certificates --listener-arn $LISTENER_ARN \
  --query 'Certificates[].[IsDefault,CertificateArn]' --output text

# 6. Nur wenn das alte dort noch steht: entfernen
aws elbv2 remove-listener-certificates --listener-arn $LISTENER_ARN \
  --certificates CertificateArn=$ALT_ARN
```

## Prüfen, ob es geht
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)

openssl s_client -connect $ALB_DNS:443 -servername www.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -serial -enddate
aws acm describe-certificate --certificate-arn $NEU_ARN \
  --query 'Certificate.[Serial,NotAfter]' --output text
```
Erwartet: beide Seriennummern sind gleich (einmal mit, einmal ohne Doppelpunkte).

## Typische Fehler
- Altes Zertifikat kommt weiter → es steht noch in der Zertifikatsliste (SNI) → Schritt 6.
- `CertificateNotFound` → andere Region oder ARN vertippt → Zertifikat in der Region des ALB anfordern.
- Listener lehnt das Zertifikat ab → noch nicht **Issued** → Status prüfen.
- Browserwarnung → Name nicht im Zertifikat → `SubjectAlternativeNames` ansehen.

## Aufräumen
```bash
# Zurück auf das alte Zertifikat
aws elbv2 modify-listener --listener-arn $LISTENER_ARN \
  --certificates CertificateArn=$ALT_ARN

# ODER beim neuen bleiben und das alte löschen
aws acm delete-certificate --certificate-arn $ALT_ARN
```
Der ALB kostet laufend, auch ohne Verkehr.

## Mehr dazu
- [AWS: HTTPS-Listener aktualisieren](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-certificates.html)
- [AWS: Zertifikate am ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/https-listener-certificates.html)
- [Mehrere Zertifikate mit SNI](../elb/mehrere-zertifikate-mit-sni.md)
