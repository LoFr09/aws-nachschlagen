[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SMS senden und SMS-Sandbox

**Dienst:** SNS · **Stichwörter:** sns, sms, sandbox, telefonnummer, otp, verify phone number, E.164, transactional, promotional, spend limit, create-sms-sandbox-phone-number

## Ziel
Eine SMS senden. Neue Konten sind in der **SMS-Sandbox** (Testbereich): Du kannst nur an geprüfte Nummern senden, höchstens 10. Das gilt pro Region.

## Voraussetzungen
Ein Handy. SMS kosten pro Stück. Manche Länder verlangen eine eigene Absendernummer (Origination ID).

## Schritte in der Konsole
1. SNS → Region **Europe (Frankfurt)** → **Text messaging (SMS)**.
2. **Sandbox destination phone numbers** → **Add phone number**.
3. Nummer mit Landesvorwahl und Sprache eingeben → **Add phone number**.
4. Code aus der SMS eingeben → **Verify phone number**.
5. **Publish text message** → Typ **Transactional**, Nummer und Text eingeben → **Publish message**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Wichtige Meldung, Code, Alarm | Typ **Transactional** |
| Werbung | Typ **Promotional** |
| SMS bei Alarm | Topic → **Create subscription** → Protocol **SMS** |
| An alle Nummern senden | **Exit SMS sandbox**. Das ist eine Support-Anfrage, eine erste Antwort kommt innert 24 Stunden. |

## Prüfen
Die Nummer steht auf **Verified**, und die SMS ist da. In der Schweiz ist der Absender ohne eigene Sender ID `NOTICE`.

## Typische Fehler
- Nichts kommt an → Nummer ist in dieser Region nicht geprüft.
- Nummer abgelehnt → mit `+` und Landesvorwahl, ohne Leerzeichen.
- Plötzlich kommt nichts mehr → Monatslimit erreicht, Standard ist 1 USD. Höheres Limit beim Support beantragen.

## Aufräumen
Nummer in der Sandbox löschen. Das geht erst 24 Stunden nach der Prüfung.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [AWS: SMS-Sandbox](https://docs.aws.amazon.com/sns/latest/dg/sns-sms-sandbox.html) · [AWS: Nummern prüfen](https://docs.aws.amazon.com/sns/latest/dg/sns-sms-sandbox-verifying-phone-numbers.html) · [AWS: Einstellungen](https://docs.aws.amazon.com/sns/latest/dg/sms_preferences.html)
