[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Mail verschicken (Topic mit E-Mail)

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
| SMS | [SMS senden](sms-schicken.md) |
| Funktion oder Queue | Protocol [Lambda](nachricht-startet-eine-funktion-lambda.md) oder [SQS](eine-nachricht-an-zwei-queues-fan-out.md) |
| Mail bei hoher CPU-Last | dieses Topic im [CloudWatch-Alarm](../cloudwatch/mail-bei-zu-hohem-wert-alarm.md) wählen |
| Mail, wenn in AWS etwas passiert | [EventBridge-Regel](../eventbridge/aufgaben/mail-wenn-ein-server-stoppt.md) mit diesem Topic als Ziel |

## Prüfen
1. **Subscriptions**: Status ist **Confirmed**.
2. Topic → **Publish message** → Text eingeben → **Publish message**. Die Mail kommt an.

## Typische Fehler
- Status **Pending confirmation** → Link in der Mail anklicken, auch im Spam suchen.
- Keine Bestätigungsmail → Adresse falsch. Abo neu anlegen.
- Testmail kommt, Meldung eines AWS-Dienstes nicht → [Topic Policy](aws-dienste-duerfen-nachrichten-schicken-topic-policy.md) fehlt.

## Aufräumen
Zuerst das Abo löschen, dann das Topic.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Policy: veröffentlichen](../../Policy/sqs-sns/darf-nachrichten-schicken-sns.md) · [Fehlersuche](hilfe-mail-oder-nachricht-kommt-nicht-an.md)

---

**Dienst:** SNS · **Stichwörter:** sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification, SNS-Topic, E-Mail-Abo
