[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# MFA für einen IAM-Benutzer aktivieren und erzwingen

**Dienst:** IAM · **Stichwörter:** mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials

## Ziel
MFA heisst: Zum Passwort braucht es noch einen Code vom Handy. Du schaltest das ein und kannst es auch erzwingen.

## Voraussetzungen
Eine Authenticator-App (zeigt sechsstellige Codes) auf dem Handy.

## Schritte in der Konsole
**Einschalten**
1. IAM → **Users** → Benutzer öffnen → **Security credentials**.
2. **Multi-factor authentication (MFA)** → **Assign MFA device**.
3. **Device name** `dev-benutzer1-handy` → **Authenticator app** → **Next**.
4. **Show QR code** → mit der App scannen.
5. Code bei **MFA code 1** eintragen. Den nächsten Code abwarten, bei **MFA code 2** eintragen.
6. Sofort **Add MFA**.

**Erzwingen**
1. **Policies** → **Create policy** → **JSON** → [diese Vorlage](../../Policy/iam/nur-mit-mfa.md) einfügen → **Next**.
2. Name `nur-mit-mfa` → **Create policy**.
3. An die Gruppe hängen: **Actions** → **Attach**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur eine Rolle braucht MFA | [Trust Policy mit MFA](../../Policy/vertrauen/trust-eigenes-konto-mit-mfa.md) |
| wer hat kein MFA? | [Credential Report](credential-report-und-letzte-nutzung.md) |

## Prüfen
1. Unter **Security credentials** steht das Gerät.
2. Abmelden und neu anmelden: AWS fragt nach dem Code.

## Typische Fehler
- Codes abgelehnt → zwei verschiedene, frische Codes nacheinander nehmen.
- Benutzer ist ausgesperrt → die Vorlage samt der Ausnahmen bei `NotAction` übernehmen.
- Nie zuerst am eigenen Admin testen.

## Aufräumen
Policy von der Gruppe nehmen und löschen. Beim Benutzer das Gerät wählen → **Remove**.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Rechte testen](policy-mit-simulator-pruefen.md) · [Bedingungen in Policys](../../Policy/grundlagen/condition-operatoren.md)
