[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat finden und anzeigen, wo es verwendet wird

**Dienst:** ACM · **Stichwörter:** acm, suchen, liste, InUseBy, in use, verwendung, search-certificates, list-certificates, zertifikat fehlt, alle regionen, unbenutzt, ecdsa wird nicht angezeigt

## Ziel
Ein Zertifikat finden und sehen, wer es benutzt.

## Voraussetzungen
Leserechte: `acm:SearchCertificates`, `acm:ListCertificates`, `acm:DescribeCertificate`.

## Schritte in der Konsole
1. Oben rechts die Region wählen. Jede Region hat eine eigene Liste.
2. Certificate Manager → oben in der Leiste den Namen suchen.
3. Spalte **In use?** ansehen: **Yes** heisst benutzt.
4. Zertifikat öffnen. Dort stehen Domains, Ablauf (**Not after**) und die verbundenen Dienste.

Den Dienst erkennst du an der ARN (voller Name in AWS):

| ARN enthält | Dienst |
|---|---|
| `:elasticloadbalancing:` | Load Balancer |
| `:cloudfront:` | CloudFront |

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Tun |
|---|---|
| unbenutzte finden | in der Liste **In use?** = **No** |
| welches läuft bald ab | **Not after** vergleichen |
| Warnung vor Ablauf | [Alarm](ablauf-ueberwachen-mit-cloudwatch.md) |
| Zertifikat löschen | [so geht es](zertifikat-loeschen-trotz-in-use.md) |

## Prüfen
Name, Status **Issued** und Dienst passen zur Aufgabe.

## Typische Fehler
- Zertifikat fehlt → falsche Region. Für CloudFront liegt es in `us-east-1`.
- Dienst nicht zu finden → auch bei API Gateway unter **Custom domain names** nachsehen.
- Status ist alt → Änderungen brauchen bis zu mehreren Stunden.

## Aufräumen
Nichts, du hast nur gelesen.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · AWS: [Suchen](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-list.html), [Details](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-describe.html)
