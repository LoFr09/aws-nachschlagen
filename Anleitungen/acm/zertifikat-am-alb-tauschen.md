[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat am ALB tauschen

**Dienst:** ACM, ELB · **Stichwörter:** acm, alb, load balancer, zertifikat wechseln, change default, default certificate, modify-listener, sni, listener certificate, altes zertifikat wird noch ausgeliefert, ohne unterbruch

## Ziel
Der Load Balancer (ALB) zeigt ein neues Zertifikat (Ausweis für HTTPS). Er läuft dabei weiter.

## Voraussetzungen
- ALB `web-alb` mit [HTTPS auf Port 443](../elb/https-listener-mit-acm-und-umleitung.md).
- [Neues Zertifikat](zertifikat-anfordern-dns-validierung.md), Status **Issued**, in derselben Region.

## Schritte in der Konsole
1. EC2 → **Load Balancers** → `web-alb`.
2. Tab **Listeners and rules** → Zeile **HTTPS:443** anklicken.
3. Tab **Certificates** → **Change default**.
4. Neues Zertifikat wählen.
5. **Add previous default certificate to listener certificate list** abwählen.
6. **Save as default**.
7. Steht das alte noch in der Liste: ankreuzen → **Remove** → `confirm` eintippen → **Remove**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| zweite Domain dazu, alte bleibt | [Mehrere Zertifikate](../elb/mehrere-zertifikate-mit-sni.md) |
| Zertifikat ist importiert | besser [neu importieren](importiertes-zertifikat-erneuern.md), dann ist kein Tausch nötig |
| Zertifikat bei API Gateway | [dort tauschen](zertifikat-in-api-gateway-verwenden.md) |

## Prüfen
Seite in einem privaten Fenster öffnen → Schloss anklicken → Zertifikat ansehen. Das Ablaufdatum ist das neue.

## Typische Fehler
- Altes kommt noch → es steht noch in der Liste. Schritt 7.
- Neues fehlt in der Auswahl → andere Region oder nicht **Issued**.
- Browser warnt → der Name der Seite steht nicht im Zertifikat.

## Aufräumen
Läuft alles, das alte Zertifikat in ACM löschen. Der ALB kostet laufend, auch ohne Besucher.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · AWS: [Zertifikat wechseln](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-certificates.html), [Zertifikate am ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/https-listener-certificates.html)
