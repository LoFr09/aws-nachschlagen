[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# HTTPS-Listener mit ACM-Zertifikat und Umleitung von HTTP auf HTTPS

**Dienst:** Elastic Load Balancing · **Stichwörter:** https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert

## Ziel
Die Webseite läuft verschlüsselt (HTTPS). `http://` wird automatisch umgeleitet.

## Voraussetzungen
- [Load Balancer `web-alb`](alb-mit-target-group-anlegen.md) mit HTTP, `alb-sg` (Firewall) erlaubt Port 443
- Eigene Domain

## Schritte in der Konsole
**1. Zertifikat**, in **derselben Region** wie der Load Balancer:
1. Certificate Manager → **Request a certificate** → **Request a public certificate** → **Next**.
2. Name `www.example.com`, **DNS validation** → **Request**.
3. Zertifikat öffnen → **Create records in Route 53** → **Create records**.
4. Warten auf `Issued`.

**2. HTTPS:**
1. EC2 → **Load Balancers** → `web-alb` → **Listeners and rules** → **Add listener**.
2. HTTPS, Port 443, Forward to target groups → `web-tg`.
3. **Default SSL/TLS certificate:** From ACM → dein Zertifikat → **Add listener**.

**3. Umleiten:**
1. **HTTP:80** wählen → **Edit listener**.
2. **Redirect to URL** → HTTPS, Port 443, Status **301** → speichern.

**4. Name:** [Alias](../route53/alias-auf-alb-oder-cloudfront.md) `www.example.com` auf den Load Balancer.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Domain nicht in Route 53 | [CNAME von Hand eintragen](../acm/validierung-mit-cname-in-fremdem-dns.md) |
| keine Domain | Befehl unten, dann **Import certificate**. Der Browser warnt. |
| mehrere Domains | [Mehrere Zertifikate](mehrere-zertifikate-mit-sni.md) |

```bash
# Nur ohne eigene Domain: Zertifikat selbst erstellen
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout alb.key -out alb.crt -subj "/CN=www.example.com"
```
`alb.key` nach dem Import löschen.

## Prüfen
`http://www.example.com` öffnen: Es wird `https://`, ohne Warnung.

## Typische Fehler
- Zertifikat nicht wählbar → Falsche Region oder noch nicht `Issued`.
- HTTPS lädt endlos → Port 443 in `alb-sg` fehlt.
- Warnung im Browser → Die Domain aufrufen, nicht den DNS-Namen des ALB.

## Aufräumen
HTTPS-Listener, Zertifikat, CNAME löschen. Der ALB kostet.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: HTTPS-Listener](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html)
