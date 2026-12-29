[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Credential Report und letzte Nutzung

**Dienst:** IAM · **Stichwörter:** credential report, audit, letzte nutzung, last accessed, unbenutzte benutzer, mfa fehlt, alter schlüssel, password_last_used, access_key_1_last_used_date, get-service-last-accessed-details, zu viele rechte

## Ziel
Eine Liste aller Benutzer zeigt dir, wer kein MFA (Code vom Handy) hat und welche Schlüssel alt sind. **Last Accessed** zeigt, welche Rechte niemand braucht.

## Schritte in der Konsole
**Benutzer prüfen**
1. IAM → **Credential report** → **Download Report**.
2. Die CSV-Datei als Tabelle öffnen und die Spalten unten ansehen.

**Unbenutzte Rechte finden**
1. **Roles**, **Users** oder **Policies** → Eintrag öffnen → Tab **Last Accessed**.
2. Dienste ohne Zugriff aus der Policy entfernen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Spalte ansehen |
|---|---|
| wer hat kein MFA? | `password_enabled` ist wahr und `mfa_active` falsch |
| Schlüssel älter als 90 Tage | `access_key_1_last_rotated`, auch bei `access_key_2` |
| unbenutzte Schlüssel | `access_key_1_last_used_date`, auch bei `access_key_2` |
| wer meldet sich nie an? | `password_last_used` |

Danach: [MFA einschalten](mfa-fuer-benutzer-aktivieren.md) oder [Schlüssel wechseln](zugriffsschluessel-wechseln.md).

## Prüfen
Die Datei beginnt mit `user,arn,…`. Die erste Zeile danach ist `<root_account>`, der Hauptbenutzer. Auch er braucht MFA.

## Typische Fehler
- Neuer Benutzer fehlt → AWS erstellt den Report höchstens alle 4 Stunden neu. Bis dahin unter **Users** nachsehen.
- `AccessDenied` → dir fehlen `iam:GenerateCredentialReport` und `iam:GetCredentialReport`.
- `iam:PassRole` erscheint nicht als benutzt → AWS erfasst das nicht. Deshalb nicht einfach entfernen.

## Aufräumen
Die CSV-Datei vom PC löschen. In AWS hast du nur gelesen.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [AWS: Credential Report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html) · [AWS: Last accessed](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed.html)
