[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Passwort-Richtlinie für IAM-Benutzer setzen

**Dienst:** IAM · **Stichwörter:** password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen

## Ziel

Für alle IAM-Benutzer im Konto Regeln für Passwörter festlegen: Mindestlänge, Zeichenarten, Ablauf, keine Wiederverwendung.

## Voraussetzungen

Keine. Die Richtlinie gilt für das ganze Konto, nicht für einen einzelnen Benutzer. Sie gilt nicht für den Root-Benutzer und nicht für Access Keys.

## Schritte in der Konsole

1. IAM öffnen, links **Account settings**.
2. Im Abschnitt **Password policy** **Edit**.
3. **Custom** wählen.
4. Die geforderten Optionen setzen: Mindestlänge, Gross- und Kleinbuchstaben, Zahl, Sonderzeichen, Passwortablauf, Wiederverwendung verhindern, Benutzer dürfen eigenes Passwort ändern.
5. **Save changes**, dann mit **Set custom** bestätigen.

## Schritte mit der CLI

Wichtig: Der Befehl setzt die **ganze** Richtlinie neu. Was du weglässt, fällt auf den Standardwert zurück. Also immer alle geforderten Optionen in einem Befehl angeben.

```bash
# Beispiel: mind. 14 Zeichen, alle Zeichenarten, Ablauf nach 90 Tagen,
# die letzten 5 Passwoerter gesperrt, Benutzer duerfen eigenes Passwort aendern
aws iam update-account-password-policy \
  --minimum-password-length 14 \
  --require-uppercase-characters \
  --require-lowercase-characters \
  --require-numbers \
  --require-symbols \
  --max-password-age 90 \
  --password-reuse-prevention 5 \
  --allow-users-to-change-password
```

Gültige Bereiche laut CLI-Hilfe: Mindestlänge 6 bis 128, Ablauf 1 bis 1095 Tage, Wiederverwendung 1 bis 24.

Mit `--hard-expiry` können Benutzer ein abgelaufenes Passwort nicht mehr selbst ändern, nur ein Admin kann es zurücksetzen. Nur setzen, wenn die Aufgabe es verlangt.

## Prüfen, ob es geht

```bash
aws iam get-account-password-policy
```

Erwartet: `MinimumPasswordLength: 14`, `RequireSymbols: true`, `RequireNumbers: true`, `RequireUppercaseCharacters: true`, `RequireLowercaseCharacters: true`, `MaxPasswordAge: 90`, `PasswordReusePrevention: 5`, `AllowUsersToChangePassword: true`.

## Typische Fehler

- Nach einem zweiten `update-account-password-policy` sind frühere Einstellungen weg → der Befehl ersetzt alles → immer alle Optionen zusammen angeben.
- Bestehende Benutzer haben trotzdem kurze Passwörter → Länge und Zeichenarten greifen laut AWS erst bei der nächsten Passwortänderung. Der Ablauf (`max-password-age`) greift dagegen sofort.
- Benutzer kann sein Passwort nicht selbst ändern → `--allow-users-to-change-password` vergessen, oder eine eigene Policy dafür fehlt.
- Neuer Benutzer kann nicht angelegt werden, Passwort wird abgelehnt → das Passwort erfüllt die neue Richtlinie nicht.

## Aufräumen

```bash
# Zurueck auf die AWS-Standardrichtlinie
aws iam delete-account-password-policy
```

In der Konsole: **Account settings** → **Password policy** → **Edit** → **IAM default** → **Save changes** → **Set default**.

## Passende Policys

- [../../Policy/iam/iam-eigenes-passwort.md](../../Policy/iam/iam-eigenes-passwort.md)
- [../../Policy/iam/iam-user-sich-selbst.md](../../Policy/iam/iam-user-sich-selbst.md)
