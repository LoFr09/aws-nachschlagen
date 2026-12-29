[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# CloudFront einfach erklärt

**Dienst:** CloudFront · **Stichwörter:** cloudfront, cdn, einfach erklärt, überblick, distribution, origin, behavior, was nehme ich, unbekannte aufgabe

## Ziel
CloudFront ist wie ein Kiosk in jeder Stadt. Er hat Kopien deiner Seite, darum geht es überall schnell.

## Wörter
| Wort | Heisst |
|---|---|
| Distribution | dein Kiosk, mit eigener Adresse |
| Origin | Quelle: S3 oder Server |
| Behavior | Regel für einen Pfad |
| Cache | Vorrat an Kopien |
| TTL | so lange bleibt eine Kopie |
| OAC | nur CloudFront darf den Bucket lesen |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| S3 weltweit, Bucket privat | [Distribution mit OAC](distribution-vor-privatem-s3-mit-oac.md) |
| vor einem Load Balancer | [Distribution vor ALB](distribution-vor-alb.md) |
| eigene Domain | [Domain und Zertifikat](eigene-domain-mit-acm-zertifikat.md) |
| nur HTTPS | Behavior: **Redirect HTTP to HTTPS** |
| `/api` woanders hin | [Zwei Origins](zwei-origins-mit-behaviors.md) |
| alte Version sichtbar | [Invalidation](invalidation.md) |
| länger oder kürzer behalten | [Cache Policy](cache-policy-und-ttl.md) |
| eigene Fehlerseite | [Fehlerseiten](eigene-fehlerseiten.md) |
| Startseite, Ordner | [Default root object](default-root-object-und-unterordner.md) |
| alte Adresse umleiten | [Function](cloudfront-function-umleitung.md) |
| nur bezahlte Benutzer | [Signed URLs](signed-urls-mit-key-group.md) |
| Länder sperren | [Länder](laender-sperren.md) |
| Ersatz bei Ausfall | [Origin Group](origin-failover-mit-origin-group.md) |
| Angriffe abwehren | WAF im Tab **Security** (kostet) |

Auch da: [Security Headers](response-headers-policy-sicherheit.md), [Logs](standard-logs-nach-s3.md).

## Neue Aufgabe? So gehst du vor
1. Woher kommen die Dateien? Das ist der Origin.
2. Distribution früh anlegen, es dauert Minuten.
3. Pro Satz fragen: ganze Distribution (**General**) oder ein Pfad (**Behaviors**)?

## Prüfen
`https://dxxxx.cloudfront.net` öffnen, wenn «Deploying» weg ist.

## Typische Fehler
- 403, 502, 504 → [Fehlersuche](fehlersuche-403-und-504.md).
- Zertifikat fehlt → es muss in **us-east-1** liegen.
- Änderung unsichtbar → warten, dann Invalidation.
