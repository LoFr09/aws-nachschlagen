[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# API Key und Usage Plan (REST API)

**Dienst:** API Gateway (REST API) · **Stichwörter:** api key, usage plan, x-api-key, quota, throttle, rate, burst, 403 forbidden, 429, Limit Exceeded, apiKeyRequired, kontingent, kunde

## Ziel
Jeder Kunde bekommt einen Schlüssel (API Key) und ein Kontingent (Usage Plan).

Ein API Key ist **kein** Login. Für echten Schutz: [JWT](jwt-authorizer-mit-cognito.md) oder [IAM](iam-authentifizierung.md).

## Voraussetzungen
[REST API `bestellungen-rest`](rest-api-mit-methoden-und-stage.md) mit Stage `prod`. Mit HTTP APIs geht das nicht.

## Schritte in der Konsole
1. API öffnen → **Resources** → `GET` → **Method request** → **Edit**.
2. **API key required** ankreuzen → **Save**.
3. **Deploy API** → `prod` → **Deploy**.
4. Links **API keys** → **Create API key** → Name `kunde-a`, **Auto generate** → **Save**.
5. Links **Usage plans** → **Create usage plan** → Name `standard`.
6. Rate `5` (pro Sekunde), Burst `10` (kurze Spitze), Quota `1000` pro Monat → **Create usage plan**.
7. Plan öffnen → **Associated stages** → **Add stage** → API und `prod` → **Add to usage plan**.
8. **Associated API keys** → **Add API key** → **Add existing key** → `kunde-a` → **Add API key**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 100 pro Tag | Quota `100` pro Tag |
| Gratis und Premium | zwei Usage Plans |
| Limit für alle zusammen | [Throttling](throttling-einstellen.md) |

## Prüfen
In CloudShell, mit deinen Werten:
```bash
URL=https://abc123.execute-api.eu-central-1.amazonaws.com/prod/bestellungen
curl -i $URL                               # 403
curl -i -H "x-api-key: DEIN-SCHLUESSEL" $URL    # 200
```

## Typische Fehler
- `403` trotz Schlüssel → Schritt 7 oder 8 fehlt. Neue Schlüssel brauchen einige Minuten.
- Geht auch ohne Schlüssel → nicht deployt.
- `429` → Limit erreicht.

## Aufräumen
Im Plan Schlüssel und Stage entfernen, dann Plan und Schlüssel löschen. **API key required** aus, **Deploy API**. Kostet nichts extra.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [AWS: Usage Plans](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html) · [AWS: Einrichten](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-create-usage-plans.html)
