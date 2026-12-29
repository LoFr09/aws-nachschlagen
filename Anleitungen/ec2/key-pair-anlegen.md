[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Key Pair anlegen, importieren und löschen

**Dienst:** EC2 · **Stichwörter:** key pair, schlüsselpaar, ssh key, pem, ppk, rsa, ed25519, create-key-pair, import-key-pair, private key, chmod 400

## Ziel
Ein Key Pair (Schlüsselpaar) brauchst du für die Anmeldung per SSH und für das Windows-Passwort. «Kein SSH» in der Aufgabe? Dann beim Start «Proceed without a key pair» wählen.

## Schritte in der Konsole
1. EC2 → Network & Security → **Key Pairs** → **Create key pair**.
2. **Name:** `web-key`.
3. **Key pair type:** RSA oder ED25519.
4. **Private key file format:** `.pem`.
5. **Create key pair**. Die Datei wird heruntergeladen. **Das geht nur einmal.**
6. Beim Start der Instanz (Server) unter **Key pair (login)** `web-key` wählen.
7. Datei schützen (Linux, macOS): `chmod 400 web-key.pem`.
8. Anmelden: `ssh -i web-key.pem ec2-user@203.0.113.10` (IP deiner Instanz).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Windows-Server | Typ **RSA**, ED25519 geht nicht |
| PuTTY | Format `.ppk` |
| eigenen Schlüssel verwenden | **Actions** → **Import key pair** → Inhalt der `.pub`-Datei einfügen |
| Ubuntu statt Amazon Linux | Benutzer `ubuntu` statt `ec2-user` |

## Prüfen
EC2 → **Key Pairs**: `web-key` steht mit dem richtigen Typ in der Liste.

## Typische Fehler
- `UNPROTECTED PRIVATE KEY FILE` → `chmod 400 web-key.pem`.
- Datei verloren → Neues Key Pair anlegen. Auf die alte Instanz mit [Session Manager](../ssm/session-manager-statt-ssh.md).
- Instanz soll kein Key Pair haben → Neue Instanz ohne starten.
- Datei liegt in einem Git-Repo → Löschen und Key Pair ersetzen.

## Aufräumen
Key Pair markieren → **Actions** → **Delete**. Laufende Instanzen kennen den Schlüssel weiterhin.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [SSH geht nicht](aufgaben/ssh-geht-nicht.md) · [Policy: Instance Connect](../../Policy/ec2/ec2-instance-connect.md) · [AWS: Key Pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html)
