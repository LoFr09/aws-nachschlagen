[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat löschen, wenn es noch in Verwendung ist

**Dienst:** ACM · **Stichwörter:** acm, löschen, ResourceInUseException, in use, InUseBy, delete-certificate, listener, distribution, custom domain, zertifikat lässt sich nicht löschen

## Ziel
Ein Zertifikat lässt sich nicht löschen, weil es noch benutzt wird (`ResourceInUseException`). Du löst es zuerst überall.

## Voraussetzungen
Klären: Braucht es die Seite noch? Dann nicht lösen, sondern [tauschen](zertifikat-am-alb-tauschen.md). Ohne Zertifikat geht HTTPS nicht mehr.

## Schritte in der Konsole
1. Certificate Manager → Zertifikat öffnen → verbundene Dienste ansehen.
2. Bei jedem Dienst lösen:

| Dienst | So lösen |
|---|---|
| Load Balancer | EC2 → **Load Balancers** → **HTTPS:443** → Tab **Certificates** → anderes wählen, oder den Listener (Eingang) löschen |
| CloudFront | Distribution → **General** → **Edit** → Domain und Zertifikat entfernen → warten, bis fertig |
| API Gateway | **Custom domain names** → Domain löschen oder Zertifikat tauschen |

3. Certificate Manager → Zertifikat ankreuzen → **Delete**.

## Prüfen
Das Zertifikat ist nicht mehr in der Liste. Es kann noch kurz sichtbar sein.

## Typische Fehler
- Immer noch in use → ACM merkt es verspätet. Ein paar Minuten warten.
- Load Balancer nicht zu finden → auch bei API Gateway unter **Custom domain names** nachsehen.
- CloudFront noch «Deploying» → warten.
- Zertifikat gehört zu einem Stack (CloudFormation) → den Stack löschen, nicht das Zertifikat.

## Aufräumen
Den CNAME (DNS-Eintrag mit `_` am Anfang) in Route 53 löschen, wenn kein anderes Zertifikat denselben Namen hat.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Verwendung anzeigen](zertifikat-finden-und-verwendung-anzeigen.md) · [AWS: Zertifikat löschen](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-delete.html)
