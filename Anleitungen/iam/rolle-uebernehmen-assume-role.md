[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Rolle übernehmen (Assume Role)

**Dienst:** IAM, STS · **Stichwörter:** assume role, sts, switch role, rolle wechseln, trust policy, temporäre zugangsdaten, profil, source_profile, get-caller-identity, AccessDenied sts:AssumeRole, MaxSessionDuration

## Ziel
Eine Rolle ist wie eine Jacke mit Rechten: anziehen, arbeiten, ausziehen. `anna` darf selbst wenig und wechselt in die Rolle `s3-leser-rolle`, um S3 zu lesen.

## Voraussetzungen
Ein Benutzer `anna` mit Konsolenzugang: [Benutzer anlegen](benutzer-und-gruppe-anlegen.md). Mit Root (dem Hauptbenutzer) geht der Wechsel nicht.

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **AWS account** → **This account** → **Next**.
2. `AmazonS3ReadOnlyAccess` ankreuzen → **Next**.
3. Name `s3-leser-rolle` → **Create role**.
4. **Users** → `anna` → **Add permissions** → **Create inline policy** → **JSON**, Policy unten einfügen → **Next**.
5. Name `darf-s3-leser-werden` → **Create policy**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::111122223333:role/s3-leser-rolle"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderes Konto | [Rolle für ein anderes Konto](rolle-fuer-anderes-konto.md) |
| nur mit MFA | [Trust Policy mit MFA](../../Policy/vertrauen/trust-eigenes-konto-mit-mfa.md) |
| länger als 1 Stunde | an der Rolle die maximale Sitzungsdauer erhöhen |
| ein Server statt ein Mensch | [Rolle für EC2](rolle-fuer-ec2-mit-instance-profile.md) |

## Prüfen
1. Als `anna` anmelden → Name oben rechts → **Switch role**.
2. Konto `111122223333`, Rolle `s3-leser-rolle` → **Switch Role**.
3. S3 öffnen: Die Buckets sind sichtbar. Zurück mit **Switch back**.

## Typische Fehler
- Wechsel scheitert → es braucht beides: Die Rolle vertraut dem Konto (Schritt 1), und `anna` darf wechseln (Schritt 4).
- Gleich nach dem Anlegen `AccessDenied` → ein paar Sekunden warten.
- Eigene Rechte sind weg → normal, in der Rolle gelten nur deren Rechte.

## Aufräumen
Inline Policy bei `anna` entfernen, dann die Rolle löschen.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Policy: Rolle übernehmen](../../Policy/iam/rolle-uebernehmen-duerfen.md) · [AWS: Rolle wechseln](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html)
