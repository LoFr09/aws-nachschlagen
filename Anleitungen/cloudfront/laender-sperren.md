[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Länder sperren oder erlauben (Geographic Restrictions)

**Dienst:** CloudFront · **Stichwörter:** cloudfront, geo restriction, geoblocking, geographic restrictions, land sperren, whitelist, blacklist, allow list, block list, 403, country, schweiz, ch

## Ziel
Nur Besucher aus bestimmten Ländern sehen die Seite. Alle anderen bekommen den Fehler 403.

## Voraussetzungen
Eine [Distribution](distribution-vor-privatem-s3-mit-oac.md). Die Sperre gilt immer für die ganze Distribution, nicht für einzelne Seiten.

## Schritte in der Konsole
1. CloudFront → Distribution → Tab **Security** → **Geographic restrictions** → **Edit**.
2. **Allow list** wählen: Nur diese Länder dürfen.
3. **Switzerland** und **Liechtenstein** hinzufügen → **Save changes**.
4. Warten, bis die Distribution fertig ist.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| alle ausser diesen Ländern | **Block list** |
| eigene Seite für Gesperrte | [Fehlerseite](eigene-fehlerseiten.md) für 403 |
| andere Seite je nach Land | [Geolocation in Route 53](../route53/geolocation-routing.md) |

## Prüfen
1. Die Seite geht in der Schweiz auf.
2. Unter **Security** stehen die richtigen Länder und die richtige Liste.

## Typische Fehler
- Du bist selbst gesperrt → dein VPN steht in einem anderen Land.
- Einzelne kommen trotzdem durch → kennt CloudFront das Land nicht, zeigt es die Seite.
- Direkt auf den Server geht es noch → [ALB sperren](distribution-vor-alb.md).
- Statt 403 kommt die Startseite → unter **Error pages** ist 403 umgeleitet.

## Aufräumen
**Geographic restrictions** → **Edit** → Sperre ausschalten.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [AWS: Länder einschränken](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/georestrictions.html)
