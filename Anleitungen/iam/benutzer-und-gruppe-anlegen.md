[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# IAM-Benutzer und Gruppe anlegen, Rechte über die Gruppe geben

**Dienst:** IAM · **Stichwörter:** iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege

## Ziel
Eine Person kann sich in der Konsole anmelden. Die Rechte bekommt sie über eine Gruppe, nicht direkt.

## Schritte in der Konsole
1. IAM → **User groups** → neue Gruppe anlegen, Name `entwickler`.
2. Unten die Policy (Liste von Rechten) ankreuzen, z. B. `ReadOnlyAccess` → Gruppe erstellen.
3. **Users** → **Create user** → **User name** `dev-benutzer1`.
4. Konsolenzugang ankreuzen, Passwort automatisch erzeugen lassen.
5. **User must create a new password at next sign-in (recommended)** angekreuzt lassen → **Next**.
6. Benutzer zu einer Gruppe hinzufügen → `entwickler` ankreuzen → **Next**.
7. **Create user**. Das Passwort jetzt notieren, es kommt nur einmal.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur bestimmte Rechte | zuerst [eigene Policy](eigene-policy-anlegen-und-anhaengen.md) anlegen |
| Passwort mit Regeln | zuerst [Passwort-Richtlinie](passwort-richtlinie-setzen.md) setzen |
| Zugriff für ein Programm von aussen | [Access Key](zugriffsschluessel-wechseln.md) anlegen |
| Programm auf EC2 oder Lambda | [Rolle](rolle-fuer-ec2-mit-instance-profile.md) statt Benutzer |
| mit MFA | [MFA einschalten](mfa-fuer-benutzer-aktivieren.md) |

## Prüfen
1. Benutzer öffnen → **Groups**: `entwickler` steht dort.
2. In einem privaten Browserfenster als dieser Benutzer anmelden.

## Typische Fehler
- Benutzer darf nichts → Policy fehlt an der Gruppe, oder er ist nicht in der Gruppe.
- Passwort abgelehnt → es passt nicht zur Passwort-Richtlinie.
- Zu viele Rechte → `AdministratorAccess` nur geben, wenn die Aufgabe es verlangt.

## Aufräumen
Aktive Access Keys zuerst deaktivieren. Dann Benutzer ankreuzen → **Delete**, danach die Gruppe.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Fertige AWS-Policys](../../Policy/grundlagen/verwaltete-policys.md) · [Policy: eigenes Passwort ändern](../../Policy/iam/iam-eigenes-passwort.md)
