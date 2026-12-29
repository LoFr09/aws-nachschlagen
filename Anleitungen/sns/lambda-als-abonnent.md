[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda startet bei jeder SNS-Nachricht

**Dienst:** SNS, Lambda · **Stichwörter:** sns, lambda, trigger, abo, subscription, protocol lambda, add-permission, lambda:InvokeFunction, sns.amazonaws.com, resource policy

## Ziel
Jede Nachricht an das Topic (Verteiler) `bestellungen-topic` startet die Funktion `sns-leser`.

## Schritte in der Konsole
1. SNS → **Topics** → **Create topic** → **Standard** → Name `bestellungen-topic` → **Create topic**.
2. Lambda → **Create function** → Name `sns-leser`, Runtime Python → **Create function**.
3. Diesen Code einfügen → **Deploy**.
```python
def lambda_handler(event, context):
    for record in event["Records"]:
        print("Betreff:", record["Sns"].get("Subject"))
        print("Nachricht:", record["Sns"]["Message"])
```
4. **Configuration** → **Triggers** → **Add trigger** → **SNS** → Topic wählen → **Add**.

Die Konsole legt das Abo und das Recht zum Starten selbst an.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur bestimmte Nachrichten | am Abo eine [Filter Policy](filter-policy-auf-nachrichteninhalt.md) setzen |
| Nichts darf verloren gehen | [DLQ für das Abo](dlq-fuer-ein-abo.md) oder eine Queue dazwischen |
| FIFO-Topic | geht nicht direkt. Zuerst [FIFO-Queue](fifo-topic-mit-fifo-queue.md), dann Lambda an die Queue |

## Prüfen
1. Topic → **Publish message**: Subject `Test`, Message `A-100`.
2. Lambda → **Monitor** → **View CloudWatch logs**: Dort steht `Nachricht: A-100`.

## Typische Fehler
- Funktion startet nie → Trigger zeigt auf ein anderes Topic. Löschen und neu hinzufügen.
- `KeyError: 'body'` → das ist Code für SQS. Bei SNS steht der Text in `record["Sns"]["Message"]`.

## Aufräumen
Topic mit Abo, Funktion, Log Group und Rolle löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Policy: Lambda sendet an SNS](../../Policy/lambda/lambda-sns-senden.md) · [AWS: Lambda mit SNS](https://docs.aws.amazon.com/lambda/latest/dg/with-sns.html)
