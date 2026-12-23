[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SMS senden und SMS-Sandbox

**Dienst:** SNS · **Stichwörter:** sns, sms, sandbox, telefonnummer, otp, verify phone number, E.164, transactional, promotional, spend limit, create-sms-sandbox-phone-number

## Ziel
Eine SMS an eine geprüfte Nummer senden.

## Voraussetzungen
- Ein Handy, das SMS empfängt. SMS kosten pro Stück.
- Neue Konten sind in der **SMS-Sandbox**: nur geprüfte Nummern, höchstens 10. Das gilt pro Region.
- Region mit SMS, z. B. `eu-central-1`. Manche Länder verlangen eine eigene Absendernummer (Origination ID).

## Schritte in der Konsole
1. SNS → Region **Europe (Frankfurt)** → **Text messaging (SMS)**.
2. **Sandbox destination phone numbers** → **Add phone number**.
3. Nummer mit Landesvorwahl und Sprache eingeben → **Add phone number**.
4. Code aus der SMS eingeben → **Verify phone number**.
5. **Publish text message** → Typ **Transactional**, Nummer und Text eingeben → **Publish message**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. In der Sandbox?
aws sns get-sms-sandbox-account-status

# 2. Nummer eingeben, Format +41... ohne Leerzeichen
read -r -p "Nummer: " NUMMER

# 3. Nummer anmelden, der Code kommt per SMS
aws sns create-sms-sandbox-phone-number --phone-number "$NUMMER" --language-code de-DE

# 4. Code bestätigen
read -r -p "Code: " CODE
aws sns verify-sms-sandbox-phone-number --phone-number "$NUMMER" --one-time-password "$CODE"

# 5. SMS senden. Transactional = für wichtige Meldungen.
cat > sms-attribute.json <<'EOF'
{
  "AWS.SNS.SMS.SMSType": { "DataType": "String", "StringValue": "Transactional" }
}
EOF
aws sns publish --phone-number "$NUMMER" --message "Test von SNS" \
  --message-attributes file://sms-attribute.json
```
Sandbox verlassen: **Text messaging (SMS)** → **Exit SMS sandbox**. Das ist eine Support-Anfrage, die Antwort kann 24 Stunden dauern.

## Prüfen, ob es geht
```bash
aws sns list-sms-sandbox-phone-numbers
```
Erwartet: Status `Verified`, und die SMS ist auf dem Handy. In der Schweiz steht ohne eigene Sender ID `NOTICE` als Absender.

## Typische Fehler
- Senden scheitert oder nichts kommt an → Konto ist in der Sandbox und die Nummer in dieser Region nicht geprüft.
- Nummer wird abgelehnt → Format falsch → `+` und Landesvorwahl, keine Leerzeichen.
- Plötzlich kommt nichts mehr → Monatslimit erreicht, Standard ist 1 USD → höheres Limit beim Support beantragen.

## Aufräumen
Geht erst 24 Stunden nach der Prüfung der Nummer:
```bash
aws sns delete-sms-sandbox-phone-number --phone-number "$NUMMER"
rm -f sms-attribute.json
```

## Mehr dazu
- [AWS: SMS-Sandbox](https://docs.aws.amazon.com/sns/latest/dg/sns-sms-sandbox.html)
- [AWS: Nummern prüfen](https://docs.aws.amazon.com/sns/latest/dg/sns-sms-sandbox-verifying-phone-numbers.html)
- [AWS: SMS-Einstellungen](https://docs.aws.amazon.com/sns/latest/dg/sms_preferences.html)
- [Pro Protokoll anderer Text](nachricht-pro-protokoll-anders.md)
