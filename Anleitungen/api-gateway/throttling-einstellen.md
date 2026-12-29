[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Throttling einstellen

**Dienst:** API Gateway · **Stichwörter:** throttling, rate limit, burst, 429, Too Many Requests, drosseln, begrenzen, ThrottlingRateLimit, ThrottlingBurstLimit, stage, route, überlast

## Ziel
Du begrenzt, wie viele Anfragen pro Sekunde durchkommen (Throttling). Der Rest bekommt `429`.

**Rate** = pro Sekunde. **Burst** = kurze Spitze.

## Voraussetzungen
[HTTP API](http-api-mit-lambda.md) oder [REST API](rest-api-mit-methoden-und-stage.md).

## Schritte in der Konsole
**HTTP API**
1. API öffnen → links **Throttling**.
2. Stage `$default` → **Edit**.
3. Bei `GET /bestellungen`: Burst `10`, Rate `5` → **Save**.

**REST API**
1. API → **Stages** → `prod` → **Stage details** → **Edit**.
2. **Throttling** an, Rate `5`, Burst `10` → **Continue** → **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ganze API begrenzen | HTTP API: Standardwert der Stage statt der Route |
| nur eine Methode (REST) | Stage aufklappen → Methode → **Method overrides** → **Edit** → **Throttling** |
| pro Kunde oder pro Monat | [API Key und Usage Plan](api-key-und-usage-plan.md) |
| Angriffe von einer IP | AWS WAF mit Rate-Regel an der REST API |

## Prüfen
In CloudShell, mit deiner Adresse. Das sind 200 Anfragen, 50 gleichzeitig:
```bash
URL=https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen
seq 200 | xargs -P 50 -I{} curl -s -o /dev/null -w '%{http_code}\n' $URL | sort | uniq -c
```
Es kommen einige `200` und viele `429`. Bei REST gehört `/prod` in die Adresse.

## Typische Fehler
- Nur `200` → kurz warten, dann nochmals. Die Werte sind keine exakte Grenze.
- `429` ohne eigene Einstellung → Limit des Kontos erreicht, es gilt für alle APIs der Region.
- `500` statt `429` → die [Lambda ist am Limit](../lambda/reserved-und-provisioned-concurrency.md).

## Aufräumen
Werte am selben Ort entfernen. Throttling kostet nichts.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [AWS: HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html) · [AWS: REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
