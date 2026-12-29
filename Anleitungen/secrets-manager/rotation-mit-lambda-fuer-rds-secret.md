[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Rotation für ein selbst angelegtes RDS-Secret mit Lambda einrichten

**Dienst:** Secrets Manager · **Stichwörter:** rotation, secret rotieren, rotation function, lambda rotation, edit rotation, automatic rotation, single user, alternating users, rotate-secret, rotation-lambda-arn, rds secret, schedule expression, rotation fehlgeschlagen

## Ziel
Ein Datenbank-Passwort wechselt automatisch (Rotation). Eine Lambda-Funktion ändert es in der Datenbank **und** im Secret.

Einfacher, wenn erlaubt: [RDS macht es selbst](rds-masterpasswort-von-secrets-manager-verwalten.md).

## Voraussetzungen
- RDS-Datenbank läuft. Du darfst IAM-Rollen anlegen.
- Secret besteht. Beim Anlegen als **Secret type** den für RDS-Zugangsdaten wählen, dann Benutzer, Passwort und Datenbank.

## Schritte in der Konsole
1. Secrets Manager → Secret öffnen → **Rotation configuration** → **Edit rotation**.
2. **Automatic rotation** einschalten.
3. **Rotation schedule**: alle 30 Tage. Zeiten sind UTC.
4. **Rotate immediately when the secret is stored** angekreuzt lassen.
5. **Rotation function** → **Create a new Lambda function** → Name eingeben.
6. **Rotation strategy** → **Single user** → **Save**.
7. Security Group (Firewall) der Datenbank: Port der Datenbank von der Security Group der Lambda erlauben.
8. Privates Netz ohne Internet: [Endpoint für Secrets Manager](zugriff-ueber-vpc-endpoint.md) anlegen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «alle 10 Tage» | `rate(10 days)` bei **Schedule expression** |
| zwei Benutzer im Wechsel | **Alternating users**, braucht ein Admin-Secret |

## Prüfen
Secret öffnen: Rotation ist an, das letzte Wechseldatum ist heute. Mit dem neuen Passwort anmelden.

## Typische Fehler
Den Grund zeigt CloudWatch → Log Group `/aws/lambda/<funktionsname>`.
- Zeitüberschreitung bei Secrets Manager → Schritt 8, oder NAT Gateway fehlt.
- Keine Verbindung → Schritt 7.
- Felder fehlen im Secret → es braucht `engine`, `host`, `username`, `password`.

## Aufräumen
Rotation ausschalten, Secret löschen, dann Lambda samt Rolle. Endpoint löschen, er kostet laufend.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [Policy: Rotation](../../Policy/lambda/lambda-secret-rotation.md) · [AWS: Rotation einschalten](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html)
