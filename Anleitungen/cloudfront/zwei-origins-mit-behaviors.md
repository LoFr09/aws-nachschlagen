[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwei Origins: Webseite aus S3, /api/* vom Load Balancer

**Dienst:** CloudFront · **Stichwörter:** cloudfront, zwei origins, behavior, cache behavior, path pattern, /api/*, s3 und alb, mehrere ziele, reihenfolge, precedence, pfad, routing

## Ziel
Eine Adresse, zwei Quellen: `/api/*` geht zum Load Balancer (ALB), alles andere kommt aus S3. Ein Behavior ist die Regel «dieser Pfad geht dorthin».

## Voraussetzungen
- [Distribution mit Bucket](distribution-vor-privatem-s3-mit-oac.md).
- [ALB](../elb/alb-mit-target-group-anlegen.md) `webshop-alb`, internet-facing, Port 80. Er kostet laufend.

## Schritte in der Konsole
1. CloudFront → Distribution → Tab **Origins** → **Create origin**.
2. Origin domain `webshop-alb`, Protocol **HTTP only** → **Create origin**.
3. Tab **Behaviors** → **Create behavior**.
4. Path pattern `/api/*`, Origin: der ALB.
5. **Redirect HTTP to HTTPS**, Allowed HTTP methods mit **POST**.
6. Cache policy **CachingDisabled**, Origin request policy **AllViewer** → **Create behavior**.
7. `/api/*` muss in der Liste **über** Default (`*`) stehen. Der erste Treffer gewinnt.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Bilder aus zweitem Bucket | Origin: dieser Bucket mit OAC, Pfad `/bilder/*`, **CachingOptimized**, ohne AllViewer |
| API Gateway statt ALB | Origin: dessen Adresse, **HTTPS only**, statt AllViewer **AllViewerExceptHostHeader** |
| Ersatz bei Ausfall | [Origin Group](origin-failover-mit-origin-group.md) |

## Prüfen
`/index.html` kommt aus S3. `/api/…` zeigt die Antwort deiner Anwendung.

## Typische Fehler
- 404 von der Anwendung → sie bekommt den ganzen Pfad mit `/api/` und muss ihn kennen.
- Statt der API kommt `index.html` → Eintrag unter **Error pages** gilt auch für die API.
- 504 → Security Group des ALB: [CloudFront erlauben](distribution-vor-alb.md).
- POST gibt 403 → Allowed methods ohne POST.

## Aufräumen
Behavior löschen, dann Origin, dann ALB.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [Behavior](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html), [Origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesOrigin.html)
