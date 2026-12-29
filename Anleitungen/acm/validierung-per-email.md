[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Validierung per E-Mail (wird eingestellt) und Wechsel auf DNS

**Dienst:** ACM · **Stichwörter:** acm, email validation, e-mail validierung, eingestellt, deprecated, admin@, postmaster@, wechsel auf dns, update-certificate-options, list-certificate-domain-validations, resend-validation-email, No Available Contacts

## Ziel
**AWS STELLT DIE E-MAIL-VALIDIERUNG EIN. Neue Zertifikate nur noch mit DNS anfordern.**

- Ab 31. März 2027: keine neuen mit E-Mail.
- Ab 30. September 2027: bestehende werden nicht mehr erneuert.

Hier stellst du ein **bestehendes** Zertifikat von E-Mail auf DNS um. Load Balancer und CloudFront laufen weiter.

## Voraussetzungen
Zertifikat mit Status **Issued**. Du darfst das DNS der Domain ändern. Zurück auf E-Mail geht nicht.

## Schritte in der Konsole
1. Certificate Manager → Zertifikat öffnen.
2. **Actions** → **Migrate to DNS validation**. Der Knopf kann auch anders heissen, z. B. **Update validation method**.
3. **Create records in Route 53** und bestätigen. Bei anderem Anbieter die CNAMEs (DNS-Einträge) [dort eintragen](validierung-mit-cname-in-fremdem-dns.md).
4. **Migrate**.
5. Warten. Du hast 72 Stunden für die Einträge.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| neues Zertifikat | [mit DNS anfordern](zertifikat-anfordern-dns-validierung.md) |
| alle mit E-Mail finden | in der Liste filtern: **Validation method = Email** |

## Prüfen
Zertifikat öffnen: Als Validierung steht **DNS**.

## Typische Fehler
- Nach 72 Stunden noch E-Mail → Eintrag fehlt oder ist falsch. Korrigieren und neu starten.
- Mail kommt nicht → sie geht nur an `admin@`, `administrator@`, `hostmaster@`, `postmaster@`, `webmaster@` der Domain. Auch Spam prüfen.
- `No Available Contacts` → die Domain hat keinen MX (Mail-Eintrag). DNS nehmen.

## Aufräumen
Nichts. Die CNAMEs **stehen lassen**, ACM braucht sie zum Erneuern.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · AWS: [Umstellen](https://docs.aws.amazon.com/acm/latest/userguide/email-to-dns-migrate.html), [Termine](https://aws.amazon.com/blogs/security/aws-certificate-manager-will-discontinue-email-validation-to-prove-domain-validation-for-certificates/), [Email validation](https://docs.aws.amazon.com/acm/latest/userguide/email-validation.html)
