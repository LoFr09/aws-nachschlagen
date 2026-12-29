[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# HTTPS-Endpunkt an ein SNS-Topic hängen

**Dienst:** SNS, Lambda · **Stichwörter:** sns, https, webhook, endpoint, SubscriptionConfirmation, SubscribeURL, PendingConfirmation, confirm-subscription, function url, x-amz-sns-message-type

## Ziel
SNS schickt jede Nachricht an eine Webadresse (Webhook). Diese Adresse muss das Abo zuerst bestätigen.

## Voraussetzungen
Ein Topic und eine Adresse mit öffentlichem Zertifikat. Hast du keinen eigenen Server, nimm zuerst den Empfänger unten.

## Schritte in der Konsole
1. SNS → **Topics** → Topic öffnen → **Create subscription**.
2. Protocol **HTTPS**.
3. Endpoint: ganze Adresse, z. B. `https://hook.example.com/sns` → **Create subscription**.
4. Bestätigt der Empfänger nicht selbst: In seiner ersten Nachricht `SubscribeURL` suchen und im Browser öffnen.

**Empfänger zum Testen (Lambda):**
1. Lambda → **Create function** → Name `sns-webhook`, Runtime Python. Code einfügen → **Deploy**.
2. **Configuration** → **Environment variables**: `TOPIC_ARN` = ARN deines Topics.
3. **Configuration** → **General configuration** → Timeout `10` Sekunden.
4. **Configuration** → **Function URL** → **Create function URL** → Auth type **NONE** → **Save**. Diese Adresse ist öffentlich.
```python
import base64, json, os, urllib.request

def lambda_handler(event, context):
    body = event.get("body") or "{}"
    if event.get("isBase64Encoded"):
        body = base64.b64decode(body).decode()
    daten = json.loads(body)
    if daten.get("TopicArn") != os.environ["TOPIC_ARN"]:
        return {"statusCode": 403}
    if daten["Type"] == "SubscriptionConfirmation":
        url = daten["SubscribeURL"]
        if not url.startswith("https://sns.eu-central-1.amazonaws.com/"):
            return {"statusCode": 403}
        urllib.request.urlopen(url, timeout=5).read()
    elif daten["Type"] == "Notification":
        print("Nachricht:", daten["Message"])
    return {"statusCode": 200}
```
Für den echten Betrieb auch die [Signatur prüfen](https://docs.aws.amazon.com/sns/latest/dg/sns-verify-signature-of-message.html).

## Prüfen
1. **Subscriptions**: Status ist **Confirmed**.
2. **Publish message**: Der Text steht im Log des Empfängers.

## Typische Fehler
- Bleibt **Pending confirmation** → `SubscribeURL` wurde nicht geöffnet.
- Nichts kommt an → Zertifikat ist selbst erstellt. Öffentliches nehmen.
- Antwort 403 → `TOPIC_ARN` ist falsch oder die Region im Code stimmt nicht.
- Nachricht kommt mehrmals → Empfänger braucht über 15 Sekunden. Sofort mit 200 antworten.

## Aufräumen
Abo, Topic, Funktion, Log Group und Rolle löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Function URL](../lambda/function-url.md) · [AWS: Endpunkt vorbereiten](https://docs.aws.amazon.com/sns/latest/dg/SendMessageToHttp.prepare.html)
