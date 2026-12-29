[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Signed URLs mit Key Group

**Dienst:** CloudFront · **Stichwörter:** cloudfront, signed url, signierte url, key group, public key, trusted key group, ablaufzeit, privater download, accessdenied, key-pair-id, aws cloudfront sign, openssl

## Ziel
Dateien in `/privat/` öffnen nur mit einem unterschriebenen Link, der abläuft. Der Rest bleibt offen. Ohne CloudFront ist die [Presigned URL](../s3/presigned-url.md) einfacher.

## Voraussetzungen
[Distribution mit privatem Bucket](distribution-vor-privatem-s3-mit-oac.md), Datei `privat/bericht.txt` darin.

## Schritte in der Konsole
1. CloudShell (Befehlszeile in der Konsole) öffnen, Schlüsselpaar machen:

```bash
openssl genrsa -out private_key.pem 2048
openssl rsa -pubout -in private_key.pem -out public_key.pem
cat public_key.pem
```

2. CloudFront → **Public keys** → **Create public key** → Name `firma-key`, ganze Ausgabe einfügen → **Create public key**. ID notieren.
3. **Key groups** → **Create key group** → Name `firma-keys`, `firma-key` wählen → **Create key group**.
4. Distribution → **Behaviors** → **Create behavior** → Path pattern `/privat/*`, Origin: der Bucket.
5. Restrict viewer access **Yes** → **Trusted key groups** → `firma-keys` → **Create behavior**. Warten.
6. Link machen, geht nicht in der Konsole. Adresse und ID anpassen:

```bash
aws cloudfront sign --url https://dxxxx.cloudfront.net/privat/bericht.txt \
  --key-pair-id K1ABCDEFGHIJKL --private-key file://private_key.pem \
  --date-less-than $(date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%S)
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 1 Tag gültig | `'+1 day'` |
| viele Dateien auf einmal | [Signed Cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-cookies.html) |

## Prüfen
Ohne Unterschrift: 403. Mit dem ganzen Link: Datei erscheint.

## Typische Fehler
- 403 mit Link → abgelaufen oder ID der Key Group statt des Public Keys.
- Ohne Link offen → `/privat/*` in der Liste nach oben schieben.
- Startseite statt 403 → Eintrag unter **Error pages** löschen.

## Aufräumen
Behavior, Key Group, Public Key, in dieser Reihenfolge. `private_key.pem` löschen, nie weitergeben.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · AWS: [Key Groups](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html), [Signed URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html)
