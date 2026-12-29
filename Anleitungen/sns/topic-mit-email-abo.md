[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SNS-Topic mit E-Mail-Abo anlegen

**Dienst:** SNS · **Stichwörter:** sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification

## Ziel
Ein Topic ist ein Verteiler: Eine Meldung geht hinein, alle Abonnenten bekommen sie. Hier bekommt eine Mailadresse alles, was an `bestellungen-alarm` geht.

## Voraussetzungen
Zugang zum Postfach. Ohne Klick auf den Link in der Mail ist das Abo nicht aktiv.

## Schritte in der Konsole
1. Amazon SNS → **Topics** → **Create topic**.
2. Type **Standard**, Name `bestellungen-alarm` → **Create topic**.
3. Im Topic **Create subscription** → Protocol **Email**, Endpoint = Mailadresse → **Create subscription**.
4. Im Postfach die Mail «AWS Notification - Subscription Confirmation» öffnen → **Confirm subscription**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Mehrere Personen | Schritt 3 und 4 pro Adresse wiederholen |
| SMS | [SMS senden](sms-senden-und-sandbox.md) |
| Funktion oder Queue | Protocol [Lambda](lambda-als-abonnent.md) oder [SQS](fanout-an-zwei-queues.md) |
| Mail bei hoher CPU-Last | dieses Topic im [CloudWatch-Alarm](../cloudwatch/alarm-mit-sns.md) wählen |
| Mail, wenn in AWS etwas passiert | [EventBridge-Regel](../eventbridge/aufgaben/mail-wenn-instanz-stoppt.md) mit diesem Topic als Ziel |

## Prüfen
1. **Subscriptions**: Status ist **Confirmed**.
2. Topic → **Publish message** → Text eingeben → **Publish message**. Die Mail kommt an.

## Typische Fehler
- Status **Pending confirmation** → Link in der Mail anklicken, auch im Spam suchen.
- Keine Bestätigungsmail → Adresse falsch. Abo neu anlegen.
- Testmail kommt, Meldung eines AWS-Dienstes nicht → [Topic Policy](topic-policy-fuer-aws-dienste.md) fehlt.

## Aufräumen
Zuerst das Abo löschen, dann das Topic.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Policy: veröffentlichen](../../Policy/sqs-sns/sns-veroeffentlichen.md) · [Fehlersuche](fehlersuche-mail-oder-nachricht-kommt-nicht.md)
