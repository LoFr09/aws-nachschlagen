[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Zertifikat löschen, wenn es noch in Verwendung ist

**Dienst:** ACM · **Stichwörter:** acm, löschen, ResourceInUseException, in use, InUseBy, delete-certificate, listener, distribution, custom domain, zertifikat lässt sich nicht löschen

## Ziel
Ein Zertifikat löschen, bei dem `ResourceInUseException` kommt. Du löst es zuerst von jeder Ressource.

## Voraussetzungen
Klären, ob die Seite noch gebraucht wird. Wenn ja, zuerst ein neues Zertifikat bereitstellen, dann [tauschen](zertifikat-am-alb-tauschen.md) statt lösen.

## Schritte in der Konsole
1. Certificate Manager → Zertifikat öffnen → verbundene Ressourcen ansehen.
2. **ALB**: EC2 → Load Balancers → Listener HTTPS:443 → Tab **Certificates** → anderes Zertifikat setzen oder den Listener löschen.
3. **CloudFront**: Distribution → Domain und Zertifikat entfernen → warten auf Deployed.
4. **API Gateway**: **Custom domain names** → Domain löschen oder Zertifikat tauschen.
5. Certificate Manager → Zertifikat ankreuzen → **Delete**.

## Schritte mit der CLI
```bash
REGION=eu-central-1
CERT_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555

# 1. Wer benutzt es?
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query Certificate.InUseBy
```

**ALB oder NLB**: Listener suchen.
```bash
for LB in $(aws elbv2 describe-load-balancers --region $REGION \
    --query 'LoadBalancers[].LoadBalancerArn' --output text); do
  for L in $(aws elbv2 describe-listeners --region $REGION --load-balancer-arn $LB \
      --query 'Listeners[].ListenerArn' --output text); do
    aws elbv2 describe-listener-certificates --region $REGION --listener-arn $L \
      --query "Certificates[?CertificateArn=='$CERT_ARN'].IsDefault" --output text \
      | sed "s|^|$L Standard: |"
  done
done

# Gefundenen Listener einsetzen
LISTENER_ARN=arn:aws:elasticloadbalancing:eu-central-1:111122223333:listener/app/web-alb/1111111111111111/2222222222222222

# Standard: False -> aus der Liste nehmen
aws elbv2 remove-listener-certificates --region $REGION --listener-arn $LISTENER_ARN \
  --certificates CertificateArn=$CERT_ARN

# Standard: True -> Listener löschen (oder Zertifikat tauschen)
aws elbv2 delete-listener --region $REGION --listener-arn $LISTENER_ARN
```

**CloudFront**: Distribution suchen.
```bash
aws cloudfront list-distributions --output text \
  --query "DistributionList.Items[?ViewerCertificate.ACMCertificateArn=='$CERT_ARN'].[Id,DomainName]"
```
Lösen: [Distribution, Aufräumen](../cloudfront/eigene-domain-mit-acm-zertifikat.md).

**API Gateway**: Domain suchen und löschen.
```bash
aws apigatewayv2 get-domain-names --region $REGION --output text \
  --query "Items[?DomainNameConfigurations[0].CertificateArn=='$CERT_ARN'].DomainName"
aws apigatewayv2 delete-domain-name --region $REGION --domain-name api.example.com
```

Zum Schluss das Zertifikat:
```bash
aws acm delete-certificate --region $REGION --certificate-arn $CERT_ARN
```

## Prüfen, ob es geht
```bash
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN
```
Erwartet: `ResourceNotFoundException`. In der Liste kann es noch kurz sichtbar sein.

## Typische Fehler
- `ResourceInUseException`, obwohl alles gelöst ist → ACM merkt es verzögert → ein paar Minuten warten, `InUseBy` nochmals ansehen.
- In `InUseBy` steht ein Load Balancer, den du nicht findest → auch API Gateway Custom Domains prüfen.
- CloudFront noch nicht fertig → warten, bis die Distribution **Deployed** ist.

## Aufräumen
Den Validierungs-CNAME in Route 53 löschen, wenn kein anderes Zertifikat denselben Namen benutzt.

## Mehr dazu
- [AWS: Zertifikat löschen](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-delete.html)
- [Zertifikat finden und Verwendung anzeigen](zertifikat-finden-und-verwendung-anzeigen.md)
