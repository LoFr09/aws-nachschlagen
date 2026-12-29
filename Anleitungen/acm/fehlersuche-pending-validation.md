[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Zertifikat bleibt auf Pending validation

**Dienst:** ACM · **Stichwörter:** acm, pending validation, validation timed out, failed, hängt, wartet, cname, ns, delegation, private hosted zone, caa, 72 stunden, create records in route 53 fehlt

## Ziel
Herausfinden, warum das Zertifikat nicht **Issued** (ausgestellt) wird. Bis zu 30 Minuten Warten ist normal.

## Der Reihe nach prüfen
Certificate Manager → Zertifikat öffnen → **Domains**. Jeder Name braucht **Success**. Für den, der hängt:

| Nachsehen | Falsch, wenn | Beheben |
|---|---|---|
| Route 53 → Zone → Eintrag mit `_` am Anfang | er fehlt | **Create records in Route 53** im Zertifikat |
| Name des Eintrags | Domain doppelt: `….example.com.example.com` | löschen, neu anlegen |
| Art der Zone | **Private** | öffentliche Zone nehmen |
| Zone: Eintrag NS (zuständige Server) | andere Server als beim Anbieter der Domain | [Nameserver umstellen](../route53/domain-extern-registriert-nameserver-umstellen.md) |
| zwei Zonen mit gleichem Namen | Eintrag in der falschen | in die mit den passenden NS |
| CAA-Eintrag | nur andere Aussteller | [Amazon erlauben](caa-eintrag-pruefen-und-setzen.md) |
| Validierung | E-Mail | Link in der Mail klicken, besser [DNS](validierung-per-email.md) |

## Prüfen
Nach der Korrektur warten. Der Status wechselt auf **Issued**.

## Typische Fehler
- Validation timed out → 72 Stunden sind vorbei. Löschen, korrigieren, neu anfordern.
- Failed → lässt sich nicht wiederholen. Ursache beheben, neu anfordern.
- Domain gehört dir nicht → geht nie. [Selbst machen](aufgaben/eigenes-zertifikat-importieren.md).
- Knopf **Create records** fehlt → Zone in anderem Konto, keine Rechte oder Name schon bestätigt.

## Aufräumen
Gescheiterte Anfragen löschen.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Fehlersuche DNS](../route53/fehlersuche-dns-loest-nicht-auf.md) · AWS: [DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-DNS-validation.html), [Anfrage scheitert](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-cert-requests.html)
