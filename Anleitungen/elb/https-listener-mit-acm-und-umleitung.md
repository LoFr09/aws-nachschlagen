[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# HTTPS-Listener mit ACM-Zertifikat und Umleitung von HTTP auf HTTPS

**Dienst:** Elastic Load Balancing · **Stichwörter:** https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert

## Ziel
Der ALB nimmt HTTPS auf Port 443 mit einem Zertifikat aus ACM an und leitet an die Target Group weiter. Der HTTP-Listener auf Port 80 leitet dauerhaft (301) auf HTTPS um.

## Voraussetzungen
- ALB, Target Group und HTTP-Listener: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)
- `alb-sg` erlaubt eingehend Port 443.
- Für ein öffentliches ACM-Zertifikat: ein Domainname, dessen DNS du ändern kannst (z. B. eine Hosted Zone in Route 53). Im Beispiel `www.example.com`.
- Ohne eigene Domain: selbstsigniertes Zertifikat in ACM importieren (Variante B unten). Der Browser warnt dann, HTTPS funktioniert aber.
- Das Zertifikat muss in der Region des ALB liegen, hier `eu-central-1`. (Nur CloudFront verlangt `us-east-1`.)

## Schritte in der Konsole
**Zertifikat (Variante A, öffentlich):**
1. Certificate Manager → **Request a certificate** → **Request a public certificate** → **Next**.
2. **Fully qualified domain name:** `www.example.com`. **Validation method:** DNS validation → **Request**.
3. Zertifikat öffnen. Liegt die Domain in Route 53: **Create records in Route 53** → **Create records**. Sonst den angezeigten CNAME beim DNS-Anbieter eintragen.
4. Warten, bis Status `Issued`.

**HTTPS-Listener:**
5. EC2 → **Load Balancers** → `web-alb` → Tab **Listeners and rules** → **Add listener**.
6. **Protocol:** HTTPS, Port 443. **Routing action:** Forward to target groups → `web-tg`.
7. **Security policy:** empfohlene Vorgabe lassen. **Default SSL/TLS certificate:** From ACM → dein Zertifikat.
8. **Add listener**.

**HTTP auf HTTPS umleiten:**
9. Listener **HTTP:80** wählen → Default-Regel bearbeiten (**Edit listener**).
10. **Routing action:** Redirect to URL → URI parts, **Protocol** HTTPS, **Port** 443, **Status code** 301 (permanent) → speichern.

## Schritte mit der CLI
**Variante A: öffentliches Zertifikat mit DNS-Validierung über Route 53**
```bash
CERT_ARN=$(aws acm request-certificate --domain-name www.example.com \
  --validation-method DNS --query CertificateArn --output text)

# Den CNAME holen, den ACM sehen will (kann ein paar Sekunden dauern, bis er da ist)
aws acm describe-certificate --certificate-arn "$CERT_ARN" \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord' --output json
CNAME_NAME=$(aws acm describe-certificate --certificate-arn "$CERT_ARN" \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord.Name' --output text)
CNAME_WERT=$(aws acm describe-certificate --certificate-arn "$CERT_ARN" \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord.Value' --output text)

# Hosted Zone der Domain finden
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)

# CNAME in Route 53 eintragen
cat > validierung.json <<EOF
{ "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "$CNAME_NAME", "Type": "CNAME", "TTL": 300,
    "ResourceRecords": [ { "Value": "$CNAME_WERT" } ] } } ] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
  --change-batch file://validierung.json

aws acm wait certificate-validated --certificate-arn "$CERT_ARN"
```

**Variante B: selbstsigniertes Zertifikat importieren (keine eigene Domain)**
```bash
# Schlüssel und Zertifikat lokal erzeugen (RSA 2048, ohne Passwort, 30 Tage gültig)
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout alb.key -out alb.crt -subj "/CN=www.example.com"

# fileb:// damit die CLI die Dateien unverändert liest
CERT_ARN=$(aws acm import-certificate \
  --certificate fileb://alb.crt --private-key fileb://alb.key \
  --query CertificateArn --output text)

# Den privaten Schlüssel danach nicht im Projektordner liegen lassen
rm -f alb.key
```

**HTTPS-Listener und Umleitung**
```bash
# HTTPS 443 → Target Group
LISTENER_HTTPS=$(aws elbv2 create-listener --load-balancer-arn "$ALB_ARN" \
  --protocol HTTPS --port 443 \
  --certificates CertificateArn="$CERT_ARN" \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
  --default-actions Type=forward,TargetGroupArn="$TG_ARN" \
  --query 'Listeners[0].ListenerArn' --output text)

# HTTP-Listener umbauen: statt forward jetzt redirect auf HTTPS 443, 301
aws elbv2 modify-listener --listener-arn "$LISTENER_HTTP" \
  --default-actions '[{"Type":"redirect","RedirectConfig":{"Protocol":"HTTPS","Port":"443","Host":"#{host}","Path":"/#{path}","Query":"#{query}","StatusCode":"HTTP_301"}}]'
```
`Port` ist im JSON ein Text (`"443"`), keine Zahl. `#{host}`, `#{path}` und `#{query}` übernehmen die Teile der ursprünglichen Adresse.

## Prüfen, ob es geht
```bash
# HTTP muss mit 301 auf https:// zeigen
curl -sI "http://$ALB_DNS" | grep -i -E '^HTTP|^location'

# HTTPS muss die Seite liefern (-k nur beim selbstsignierten Zertifikat
# oder wenn du über den ALB-DNS-Namen statt über die Domain gehst)
curl -sk "https://$ALB_DNS" | grep -o 'i-[0-9a-f]*'

aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query 'Listeners[].[Port,Protocol,DefaultActions[0].Type]' --output table
```
Erwartet: `HTTP/1.1 301` mit einer `Location`, die mit `https://` beginnt, HTTPS liefert eine Instance-ID, Listener 80 `redirect`, 443 `forward`.

Mit Variante A zeigt zusätzlich ein Eintrag in Route 53 (Alias `www.example.com` → ALB) auf den Load Balancer, sonst passt der Name im Zertifikat nicht zum Aufruf.

## Typische Fehler
- Zertifikat nicht in der Auswahl → in einer anderen Region angelegt oder noch nicht `Issued` → in `eu-central-1` anlegen, Validierung abwarten.
- Zertifikat bleibt `Pending validation` → CNAME fehlt oder falsch eingetragen → Name und Wert exakt aus `describe-certificate` übernehmen.
- HTTPS lädt endlos → `alb-sg` erlaubt Port 443 nicht → Regel ergänzen.
- Browser-Warnung zum Zertifikat → selbstsigniert, oder Aufruf über den ALB-DNS-Namen statt über die Domain im Zertifikat → bei Variante A über die Domain aufrufen.
- Umleitungsschleife oder Fehler beim Speichern → Redirect auf denselben Port und dasselbe Protokoll → Protocol HTTPS, Port 443 setzen.
- `create-listener` scheitert wegen fehlender Security Policy oder Zertifikat → bei HTTPS sind beide Pflicht.

## Aufräumen
Reihenfolge: HTTPS-Listener löschen (oder gleich den ganzen ALB), dann das Zertifikat, dann den Validierungs-CNAME.
```bash
aws elbv2 delete-listener --listener-arn "$LISTENER_HTTPS"
aws acm delete-certificate --certificate-arn "$CERT_ARN"
```
Ein Zertifikat, das noch an einem Listener hängt, lässt sich nicht löschen.

## Passende Policys
- [../../Policy/acm/acm-zertifikat.md](../../Policy/acm/acm-zertifikat.md)
- [../../Policy/route53/route53-eintraege-aendern.md](../../Policy/route53/route53-eintraege-aendern.md)
