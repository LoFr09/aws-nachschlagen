[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# MFA für einen IAM-Benutzer aktivieren und erzwingen

**Dienst:** IAM · **Stichwörter:** mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials

## Ziel

Einem IAM-Benutzer ein virtuelles MFA-Gerät (Authenticator-App) zuweisen. Optional per Policy erzwingen, dass er ohne MFA nichts darf.

## Voraussetzungen

Der Benutzer existiert ([benutzer-und-gruppe-anlegen.md](benutzer-und-gruppe-anlegen.md)). Eine Authenticator-App auf dem Handy, die sechsstellige Codes erzeugt. Laut AWS muss man dazu das Gerät in der Hand haben, auf dem die App läuft.

## Schritte in der Konsole

1. IAM öffnen, links **Users**, den Benutzer anklicken.
2. Reiter **Security credentials**. Unter **Multi-factor authentication (MFA)** **Assign MFA device**.
3. **Device name** eintragen, z. B. `dev-benutzer1-handy`. **Authenticator app** wählen, **Next**.
4. **Show QR code** und mit der App scannen (oder **Show secret key** und von Hand eintragen).
5. Ersten Code aus der App bei **MFA code 1** eintragen. Auf den nächsten Code warten und bei **MFA code 2** eintragen.
6. Sofort **Add MFA** klicken. Wer zu lange wartet, hat ein Gerät, das nicht synchron ist.

## Schritte mit der CLI

```bash
# 1. Virtuelles MFA-Geraet anlegen. Der QR-Code landet als PNG in der Datei.
MFA_ARN=$(aws iam create-virtual-mfa-device \
  --virtual-mfa-device-name dev-benutzer1-handy \
  --outfile mfa-qr.png \
  --bootstrap-method QRCodePNG \
  --query VirtualMFADevice.SerialNumber --output text)
echo "$MFA_ARN"   # arn:aws:iam::111122223333:mfa/dev-benutzer1-handy

# 2. mfa-qr.png mit der App scannen. Danach die PNG-Datei loeschen, sie enthaelt den Schluessel.

# 3. Zwei aufeinanderfolgende Codes aus der App eintragen
aws iam enable-mfa-device \
  --user-name dev-benutzer1 \
  --serial-number "$MFA_ARN" \
  --authentication-code1 123456 \
  --authentication-code2 654321
rm -f mfa-qr.png
```

Statt `QRCodePNG` geht auch `Base32StringSeed`, dann steht der Schlüssel als Text in der Datei.

**MFA erzwingen:** Eine Policy mit `Deny` und der Bedingung `"BoolIfExists": {"aws:MultiFactorAuthPresent": "false"}` an die Gruppe hängen. Vorlage siehe Passende Policys. Testen mit dem Policy Simulator und dem Context Key `aws:MultiFactorAuthPresent` ([policy-mit-simulator-pruefen.md](policy-mit-simulator-pruefen.md)).

## Prüfen, ob es geht

```bash
aws iam list-mfa-devices --user-name dev-benutzer1
# erwartet: ein Eintrag mit SerialNumber arn:aws:iam::111122223333:mfa/dev-benutzer1-handy

# Alle virtuellen MFA-Geraete, auch nicht zugewiesene
aws iam list-virtual-mfa-devices
```

In der Konsole: Benutzer → **Security credentials** → unter MFA steht das Gerät.

## Typische Fehler

- `enable-mfa-device` lehnt die Codes ab → zweimal derselbe Code eingegeben oder die Codes sind zu alt → zwei frische, aufeinanderfolgende Codes nehmen und sofort abschicken.
- Benutzer kann nach Erzwingen nichts mehr, auch MFA nicht einrichten → die Deny-Policy sperrt auch die IAM-Aktionen für das eigene MFA-Gerät → in der Vorlage die Ausnahmen für das eigene MFA (z. B. mit `NotAction`) übernehmen.
- QR-Code-Datei liegt noch herum → sie enthält das Geheimnis → löschen.
- MFA-Gerät angelegt, aber nicht zugewiesen → `create-virtual-mfa-device` allein reicht nicht → `enable-mfa-device` ausführen.

## Aufräumen

```bash
aws iam deactivate-mfa-device --user-name dev-benutzer1 --serial-number "$MFA_ARN"
aws iam delete-virtual-mfa-device --serial-number "$MFA_ARN"
```

Erst danach lässt sich der Benutzer per CLI löschen.

## Passende Policys

- [../../Policy/iam/nur-mit-mfa.md](../../Policy/iam/nur-mit-mfa.md)
- [../../Policy/vertrauen/trust-eigenes-konto-mit-mfa.md](../../Policy/vertrauen/trust-eigenes-konto-mit-mfa.md)
- [../../Policy/iam/iam-user-sich-selbst.md](../../Policy/iam/iam-user-sich-selbst.md)
- [../../Policy/grundlagen/condition-operatoren.md](../../Policy/grundlagen/condition-operatoren.md)
