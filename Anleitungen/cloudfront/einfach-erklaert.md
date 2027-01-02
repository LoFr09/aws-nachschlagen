[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudFront einfach erklärt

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
| S3 weltweit, Bucket privat | [Privates S3](privates-s3.md) |
| vor einem Load Balancer | [Mit Loadbalancer](mit-loadbalancer.md) |
| eigene Domain | [Eigene Domain](eigene-domain.md) |
| nur HTTPS | Behavior: **Redirect HTTP to HTTPS** |
| `/api` woanders hin | [Webseite & API](webseite-api.md) |
| alte Version sichtbar | [Cache leeren](cache-leeren.md) |
| länger oder kürzer behalten | [Cache Zeit](cache-zeit.md) |
| eigene Fehlerseite | [Fehlerseite](fehlerseite.md) |
| Startseite, Ordner | [Startseite](startseite.md) |
| alte Adresse umleiten | [Umleitung](umleitung.md) |
| nur bezahlte Benutzer | [Signed URL](signed-url.md) |
| Länder sperren | [Länder sperren](laender-sperren.md) |
| Ersatz bei Ausfall | [Ersatz Origin](ersatz-origin.md) |
| Angriffe abwehren | WAF im Tab **Security** (kostet) |

Auch da: [Security Headers](sicherheits-header.md), [Logs](access-logs.md).

## Neue Aufgabe? So gehst du vor
1. Woher kommen die Dateien? Das ist der Origin.
2. Distribution früh anlegen, es dauert Minuten.
3. Pro Satz fragen: ganze Distribution (**General**) oder ein Pfad (**Behaviors**)?

## Prüfen
`https://dxxxx.cloudfront.net` öffnen, wenn «Deploying» weg ist.

## Typische Fehler
- 403, 502, 504 → [Fehlersuche](hilfe-cloudfront.md).
- Zertifikat fehlt → es muss in **us-east-1** liegen.
- Änderung unsichtbar → warten, dann Invalidation.

---

**Dienst:** CloudFront · **Stichwörter:** cloudfront, cdn, einfach erklärt, überblick, distribution, origin, behavior, was nehme ich, unbekannte aufgabe
