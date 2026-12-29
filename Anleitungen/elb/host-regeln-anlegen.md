[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ALB: Anfragen nach Hostname verteilen

**Dienst:** Elastic Load Balancing · **Stichwörter:** host-header, host regel, host based routing, subdomain, mehrere domains, ein load balancer, listener rule, create-rule, wildcard

## Ziel
Mehrere Webseiten hinter einem Load Balancer: `shop.example.com` geht an die Shop-Server, alle anderen Namen an die normalen.

## Voraussetzungen
- [Load Balancer `web-alb`](alb-mit-target-group-anlegen.md)
- Server `shop-1`. Seine Firewall erlaubt Port 80 von `alb-sg`.
- [DNS-Eintrag](../route53/alias-auf-alb-oder-cloudfront.md) von `shop.example.com` auf den Load Balancer

## Schritte in der Konsole
1. EC2 → **Target Groups** (Zielliste) → **Create target group**: **Instances**, `shop-tg`, HTTP `80`, `firma-vpc` → **Next**.
2. `shop-1` markieren → **Include as pending below** → **Create target group**.
3. **Load Balancers** → `web-alb` → **Listeners and rules** → `HTTP:80` anklicken. Mit HTTPS: `HTTPS:443`.
4. **Add rule**, Name `shop`.
5. **Add condition** → **Host header** → `shop.example.com` → **Confirm**.
6. **Forward to target groups** → `shop-tg`.
7. **Priority** `20` → **Next** → **Add rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| alle Subdomains | `*.example.com` |
| auch die Domain selbst | zusätzlich `example.com` |
| Name und Pfad | zweite Bedingung **Path** |
| nur nach Pfad | [Pfad-Regel](pfad-regeln-anlegen.md) |

## Prüfen
`http://shop.example.com` zeigt den Shop. Ohne DNS-Eintrag im Terminal testen: `curl -H "Host: shop.example.com" http://DNS-NAME-DES-ALB/`.

## Typische Fehler
- Geht nur mit HTTP → Regel auch bei `HTTPS:443` anlegen.
- Falsche Seite → Eine Regel mit kleinerer Zahl passt zuerst. Priorität ändern.
- Warnung bei HTTPS → [Weiteres Zertifikat](mehrere-zertifikate-mit-sni.md).
- `503` → `shop-tg` ist leer.

## Aufräumen
Regel, dann `shop-tg` löschen. Server und Load Balancer kosten weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Bedingungen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html)
