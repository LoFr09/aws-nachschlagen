[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudFront vor einem Application Load Balancer

**Dienst:** CloudFront · **Stichwörter:** cloudfront, alb, load balancer, custom origin, distribution, prefix list, com.amazonaws.global.cloudfront.origin-facing, custom header, x-origin-verify, direkter zugriff sperren, cachingdisabled, allviewer, 502, 504

## Ziel
Besucher kommen über CloudFront auf den Load Balancer (ALB).

## Voraussetzungen
[ALB](../elb/alb-mit-target-group-anlegen.md) `webshop-alb`, **internet-facing**, Port 80. Kostet laufend.

## Schritte in der Konsole
1. CloudFront → **Create distribution** → Name `webshop` → **Single website or app** → **Next**.
2. **Elastic Load Balancer** → `webshop-alb`.
3. **Customize origin settings** → Protocol **HTTP only**.
4. Custom header `X-Origin-Verify` = langer Zufallstext.
5. Cache policy **CachingDisabled**, Origin request policy **AllViewer**, Allowed methods mit POST → **Next**.
6. WAF (kostet) nur, wenn verlangt → **Next** → **Create distribution**.

Direkten Zugriff sperren, wenn verlangt:

7. EC2 → **Load Balancers** → `webshop-alb` → `HTTP:80` → **Add rule** → **Add condition** → **HTTP header** `X-Origin-Verify` = Zufallstext.
8. **Forward to target groups** → deine Gruppe → **Next** → Priority `1` → **Next** → **Create**.
9. Default-Regel → **Actions** → **Edit rule** → **Return fixed response** `403` → **Save changes**.
10. Security Group → **Edit inbound rules** → `0.0.0.0/0` löschen, **HTTP** von `com.amazonaws.global.cloudfront.origin-facing` erlauben → **Save rules**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ALB ist privat | [VPC Origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) |
| nur `/api` zum ALB | [Zwei Origins](zwei-origins-mit-behaviors.md) |

## Prüfen
`https://dxxxx.cloudfront.net` zeigt die Seite. Der DNS-Name des ALB lädt nicht.

## Typische Fehler
- 504 → Security Group sperrt CloudFront oder ALB `internal`.
- 502 → **HTTP only** wählen. 403 → Zufallstext ist nicht gleich.
- Regel abgelehnt → zählt als 55 Regeln. Eigene Security Group nehmen.

## Aufräumen
[Distribution löschen](distribution-vor-privatem-s3-mit-oac.md#aufräumen), dann den ALB. Bleibt er, Regel und Security Group zurückstellen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-403-und-504.md) · [AWS: ALB sperren](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
