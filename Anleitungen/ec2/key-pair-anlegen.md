[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Key Pair anlegen, importieren und löschen

**Dienst:** EC2 · **Stichwörter:** key pair, schlüsselpaar, ssh key, pem, ppk, rsa, ed25519, create-key-pair, import-key-pair, private key, chmod 400

## Ziel
Ein Key Pair anlegen oder einen eigenen öffentlichen Schlüssel importieren, wenn eine Aufgabe das verlangt. Verlangt die Aufgabe «kein SSH» oder «kein Key Pair», legst du keins an und startest die Instanz mit «Proceed without a key pair».

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. EC2 → Network & Security → **Key Pairs** → **Create key pair**.
2. **Name:** `web-key`.
3. **Key pair type:** RSA oder ED25519.
4. **Private key file format:** `.pem` (für OpenSSH unter Linux und macOS) oder `.ppk` (für PuTTY).
5. **Create key pair**. Der Browser lädt die private Datei sofort herunter. AWS speichert sie nicht, ein zweiter Download ist nicht möglich.

Importieren: **Actions** → **Import key pair**, Namen eingeben, Inhalt der `.pub`-Datei einfügen.

## Schritte mit der CLI
```bash
# Anlegen. Den privaten Schlüssel direkt in eine Datei schreiben, nicht anzeigen lassen.
aws ec2 create-key-pair --key-name web-key --key-type ed25519 --key-format pem \
  --tag-specifications 'ResourceType=key-pair,Tags=[{Key=Name,Value=web-key}]' \
  --query KeyMaterial --output text > web-key.pem
chmod 400 web-key.pem

# Alternative: eigenen öffentlichen Schlüssel importieren (privater bleibt bei dir)
ssh-keygen -t ed25519 -f ./web-key-eigen -N ""
aws ec2 import-key-pair --key-name web-key-eigen \
  --public-key-material fileb://web-key-eigen.pub
```
Beim Instanzstart gibst du den Namen mit `--key-name web-key` an.

## Prüfen, ob es geht
```bash
aws ec2 describe-key-pairs --key-names web-key --query 'KeyPairs[0].[KeyName,KeyType]' --output text
```
Erwartet: `web-key  ed25519`.

## Typische Fehler
- `UNPROTECTED PRIVATE KEY FILE` bei `ssh` → Datei zu offen → `chmod 400 web-key.pem`.
- Private Datei verloren → lässt sich nicht neu herunterladen → neues Key Pair anlegen. An laufende Instanzen kommst du dann über Session Manager.
- Aufgabe verlangt «kein Key Pair», Instanz hat trotzdem eins → beim Start nicht «Proceed without a key pair» gewählt → neue Instanz ohne Key Pair starten, alte beenden.
- Private Schlüsseldatei landet im Git-Repo → nie im Projektordner ablegen, sofort löschen und Key Pair ersetzen.

## Aufräumen
```bash
aws ec2 delete-key-pair --key-name web-key
rm -f web-key.pem
```
Laufende Instanzen behalten den öffentlichen Schlüssel, auch wenn das Key Pair in EC2 gelöscht ist.

## Passende Policys
- [../../Policy/ec2/ec2-instance-connect.md](../../Policy/ec2/ec2-instance-connect.md)
