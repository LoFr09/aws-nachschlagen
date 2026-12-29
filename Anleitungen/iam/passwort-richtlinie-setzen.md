[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Passwort-Richtlinie für IAM-Benutzer setzen

**Dienst:** IAM · **Stichwörter:** password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen

## Ziel
Du legst fest, wie Passwörter aussehen müssen. Das gilt für alle IAM-Benutzer im Konto, nicht für Root (den Hauptbenutzer).

## Schritte in der Konsole
1. IAM → **Account settings**.
2. Bei **Password policy** → **Edit**.
3. **Custom** wählen.
4. Mindestlänge `14` eintragen.
5. Gross- und Kleinbuchstaben, Zahl und Sonderzeichen ankreuzen.
6. Ablauf nach `90` Tagen, die letzten `5` Passwörter sperren.
7. Ankreuzen, dass Benutzer ihr eigenes Passwort ändern dürfen.
8. **Save changes** → **Set custom**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Möglich |
|---|---|
| Mindestlänge | 6 bis 128 Zeichen |
| Ablauf | 1 bis 1095 Tage |
| alte Passwörter sperren | 1 bis 24 |
| «nur der Admin setzt abgelaufene Passwörter zurück» | die Option dafür zusätzlich ankreuzen, sonst weglassen |
| kein Ablauf | Ablauf nicht ankreuzen |

## Prüfen
**Account settings** → **Password policy**: Jede Zeile mit der Aufgabe vergleichen.

## Typische Fehler
- Alte kurze Passwörter gehen noch → normal, Länge und Zeichen gelten erst beim nächsten Ändern.
- Viele müssen sofort das Passwort ändern → der Ablauf gilt sofort, auch für alte Passwörter.
- Benutzer kann sein Passwort nicht ändern → Schritt 7 fehlt.
- Neuer Benutzer wird abgelehnt → sein Passwort passt nicht zu den Regeln.

## Aufräumen
**Password policy** → **Edit** → **IAM default** → **Save changes** → **Set default**.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Benutzer anlegen](benutzer-und-gruppe-anlegen.md) · [Policy: eigenes Passwort ändern](../../Policy/iam/iam-eigenes-passwort.md)
