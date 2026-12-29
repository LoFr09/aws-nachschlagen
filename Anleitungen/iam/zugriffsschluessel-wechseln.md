[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zugriffsschlüssel (Access Key) wechseln

**Dienst:** IAM · **Stichwörter:** access key, zugriffsschlüssel, rotieren, rotation, wechseln, deaktivieren, LimitExceeded, last used, schlüssel geleakt, create-access-key, update-access-key, delete-access-key

## Ziel
Ein Access Key ist Benutzername und Passwort für Programme. Du ersetzt einen alten Schlüssel, ohne dass das Programm ausfällt.

## Schritte in der Konsole
1. IAM → **Users** → `app-benutzer` → **Security credentials**.
2. **Access keys** → **Create access key** → **Other** → **Next** → **Create access key**.
3. Den geheimen Teil sicher ablegen, er kommt nur jetzt → **Done**.
4. Programm auf den neuen Schlüssel umstellen und testen.
5. Beim alten Schlüssel **Last used** (letzte Nutzung) ansehen.
6. Alter Schlüssel → **Actions** → **Deactivate** → bestätigen.
7. Läuft alles weiter: **Actions** → **Delete** → bestätigen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Schlüssel ist gestohlen oder im Git | zuerst Schritt 6, dann einen neuen anlegen |
| welche Schlüssel sind alt? | [Credential Report](credential-report-und-letzte-nutzung.md) |
| Programm läuft auf EC2 oder Lambda | kein Schlüssel, sondern eine [Rolle](rolle-fuer-ec2-mit-instance-profile.md) |
| Benutzer sollen es selbst tun | [diese Policy](../../Policy/iam/iam-eigene-zugriffsschluessel.md) |

## Prüfen
Unter **Access keys** steht nur noch der neue Schlüssel, aktiv. Nach dem Test des Programms zeigt er eine letzte Nutzung.

## Typische Fehler
- Zweiter Schlüssel geht nicht (`LimitExceeded`) → höchstens zwei pro Benutzer, den unbenutzten löschen.
- `InvalidClientTokenId` gleich nach dem Anlegen → ein paar Sekunden warten.
- Nach Schritt 6 geht etwas nicht mehr → alten Schlüssel unter **Actions** wieder aktivieren.

## Aufräumen
Nicht mehr nötige Schlüssel deaktivieren und löschen. Den geheimen Teil nie in Code oder Git speichern.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [AWS: Access Keys erneuern](https://docs.aws.amazon.com/IAM/latest/UserGuide/id-credentials-access-keys-update.html)
