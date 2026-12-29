[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webhook aufrufen mit einer API Destination

**Dienst:** EventBridge · **Stichwörter:** eventbridge, api destination, webhook, http endpunkt, connection, api key, x-api-key, events:InvokeApiDestination, externer dienst, post, slack, https aufrufen

## Ziel
Bei jeder Bestellung ruft EventBridge eine fremde Webadresse auf (Webhook). Den Schlüssel dafür (API Key) speichert eine Connection.

## Voraussetzungen
Eine öffentliche HTTPS-Adresse, die in 5 Sekunden antwortet. Zum Testen reicht eine Lambda mit [Function URL](../lambda/function-url.md), Auth type **NONE**, die `print(event["body"])` ausführt.

## Schritte in der Konsole
1. EventBridge → **Integration** → **Connections** → **Create connection**.
2. Name `webhook-verbindung`, öffentlicher Endpunkt, **Custom configuration**, Authorization type **API key**.
3. Name `x-api-key`, Wert eintragen → **Create**. Warten, bis der Status **Authorized** ist.
4. **API destinations** → **Create API destination**: Name `bestell-webhook`, Adresse, HTTP method **POST**, Connection `webhook-verbindung` → **Create**.
5. **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**, Name `bestellung-an-webhook` → **Next**.
6. **Custom pattern (JSON editor)**, einfügen → **Next**.
   ```json
   { "source": ["firma.webshop"], "detail-type": ["Bestellung erstellt"] }
   ```
7. **EventBridge API destination** → `bestell-webhook`, **Create a new role for this specific resource** → **Next** bis **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Benutzer und Passwort | Authorization type **Basic** |
| Eigenes Format, z. B. Slack | [Input Transformer](input-transformer-lesbare-nachricht.md) am Ziel |

## Prüfen
**Event buses** → **Send events**: Source `firma.webshop`, Detail type `Bestellung erstellt`, Detail `{"id": "A-100"}`. Beim Empfänger kommt die Bestellung an.

## Typische Fehler
- Nichts kommt an → der Rolle fehlt `events:InvokeApiDestination`.
- Antwort 401 → Schlüssel oder Name des Headers falsch.
- Antwort 400 oder 404 → kein zweiter Versuch. Eine [DLQ](regel-mit-dlq-und-retry.md) zeigt den Grund.

## Aufräumen
Regel, API destination, Connection, Rolle und Testfunktion löschen.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [AWS: API Destinations](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-api-destinations.html) · [AWS: Connection anlegen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-target-connection-create.html)
