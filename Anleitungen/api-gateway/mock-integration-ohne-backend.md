[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Mock-Integration: Antwort ohne Backend

**Dienst:** API Gateway (REST API) · **Stichwörter:** mock, mock integration, ohne lambda, feste antwort, platzhalter, health check, statusCode, mapping template, put-integration-response, integration response

## Ziel
Die API antwortet immer gleich, ohne Lambda dahinter (Mock). Gut als Platzhalter oder zum Testen. Geht nur mit REST API.

## Schritte in der Konsole
1. API Gateway → **Create API** → **REST API** → **Build** → Name `mock-api`, **Regional** → **Create API**.
2. **Create resource** → Name `status` → **Create resource**.
3. **Create method** → `GET`, **Mock** → **Create method**.
4. **Integration request** → **Edit** → **Mapping templates** → `application/json`, Inhalt:
```json
{"statusCode": 200}
```
5. **Save**.
6. **Integration response** → **Default - Response** → **Edit** → **Mapping templates** → `application/json`, Inhalt:
```json
{"status": "ok"}
```
7. **Save**.
8. **Deploy API** → **New stage**, Name `prod` → **Deploy**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderer Text | Inhalt in Schritt 6 |
| anderer Pfad | Name in Schritt 2 |
| später echte Antwort | Integration auf [Lambda](rest-api-mit-methoden-und-stage.md) umstellen |

## Prüfen
**Stages** → `prod` → Invoke URL plus `/status` im Browser öffnen: `{"status": "ok"}`.

## Typische Fehler
- `500` → in Schritt 4 fehlt `statusCode`.
- `Missing Authentication Token` → `/prod/status` falsch geschrieben oder nicht deployt.
- Alte Antwort → nochmals **Deploy API**.

## Aufräumen
API löschen. Kosten entstehen nur pro Aufruf.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [AWS: Mock](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-mock-integration.html) · [AWS: In der Konsole](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-mock-integration-console.html)
