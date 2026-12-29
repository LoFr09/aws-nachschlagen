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
| S3 weltweit, Bucket privat | [CloudFront vor einen privaten S3-Bucket stellen (OAC)](cloudfront-vor-einen-privaten-s3-bucket-stellen-oac.md) |
| vor einem Load Balancer | [CloudFront vor einen Load Balancer stellen](cloudfront-vor-einen-load-balancer-stellen.md) |
| eigene Domain | [Eigenen Namen für CloudFront benutzen](eigenen-namen-fuer-cloudfront-benutzen.md) |
| nur HTTPS | Behavior: **Redirect HTTP to HTTPS** |
| `/api` woanders hin | [Webseite und API unter einer Adresse](webseite-und-api-unter-einer-adresse.md) |
| alte Version sichtbar | [Alte Seite wird noch gezeigt: Cache leeren](alte-seite-wird-noch-gezeigt-cache-leeren.md) |
| länger oder kürzer behalten | [Wie lange Inhalte gespeichert bleiben (Cache, TTL)](wie-lange-inhalte-gespeichert-bleiben-cache-ttl.md) |
| eigene Fehlerseite | [Eigene Fehlerseite zeigen (404)](eigene-fehlerseite-zeigen-404.md) |
| Startseite, Ordner | [Startseite festlegen (index.html)](startseite-festlegen-index-html.md) |
| alte Adresse umleiten | [Alte Adresse auf neue umleiten (Function)](alte-adresse-auf-neue-umleiten-function.md) |
| nur bezahlte Benutzer | [Datei nur mit geheimem Link öffnen (Signed URL)](datei-nur-mit-geheimem-link-oeffnen-signed-url.md) |
| Länder sperren | [Länder sperren oder erlauben](laender-sperren-oder-erlauben.md) |
| Ersatz bei Ausfall | [Bei Ausfall Ersatzquelle benutzen (Origin Failover)](bei-ausfall-ersatzquelle-benutzen-origin-failover.md) |
| Angriffe abwehren | WAF im Tab **Security** (kostet) |

Auch da: [Security Headers](sicherheits-header-mitschicken.md), [Logs](alle-besuche-aufschreiben-logs-nach-s3.md).

## Neue Aufgabe? So gehst du vor
1. Woher kommen die Dateien? Das ist der Origin.
2. Distribution früh anlegen, es dauert Minuten.
3. Pro Satz fragen: ganze Distribution (**General**) oder ein Pfad (**Behaviors**)?

## Prüfen
`https://dxxxx.cloudfront.net` öffnen, wenn «Deploying» weg ist.

## Typische Fehler
- 403, 502, 504 → [Fehlersuche](hilfe-cloudfront-meldet-403-502-oder-504.md).
- Zertifikat fehlt → es muss in **us-east-1** liegen.
- Änderung unsichtbar → warten, dann Invalidation.

---

**Dienst:** CloudFront · **Stichwörter:** cloudfront, cdn, einfach erklärt, überblick, distribution, origin, behavior, was nehme ich, unbekannte aufgabe
