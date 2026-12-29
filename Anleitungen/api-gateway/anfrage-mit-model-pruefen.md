[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Anfrage mit einem Model prüfen (REST API)

**Dienst:** API Gateway (REST API) · **Stichwörter:** request validation, request validator, model, json schema, 400 bad request, Invalid request body, Missing required request parameters, pflichtfeld, eingabe prüfen

## Ziel
Die API prüft die Eingabe selbst. Falsche Daten bekommen `400`, die Lambda läuft gar nicht. Geht nur mit REST API.

## Voraussetzungen
[REST API `bestellungen-rest`](rest-api-mit-methoden-und-stage.md) mit `POST /bestellungen` und Stage `prod`.

## Schritte in der Konsole
1. API öffnen → **Models** → **Create model**.
2. Name `Bestellung`, Content type `application/json`, dieses Model (Bauplan der Daten) → **Create**:
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "required": ["artikel", "menge"],
  "properties": {
    "artikel": { "type": "string", "minLength": 1 },
    "menge": { "type": "integer", "minimum": 1 }
  }
}
```
3. **Resources** → `/bestellungen` → `POST` → **Method request** → **Edit**.
4. **Request validator**: **Validate body**.
5. **Request body** → **Add model** → `application/json`, `Bestellung` → **Save**.
6. **Deploy API** → `prod` → **Deploy**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Feld ist freiwillig | nicht bei `required` eintragen |
| nur bestimmte Werte | `"enum": ["neu", "bezahlt"]` |
| höchstens 100 | `"maximum": 100` |
| Kommazahl, ja/nein | `"number"`, `"boolean"` |
| Pflicht in der Adresse, z. B. `?id=` | Query string als **Required**, Validator für Parameter |

## Prüfen
`POST` → Reiter **Test** → Body eingeben → **Test**:
1. `{"artikel":"A-100"}` → `400`. Der Grund steht unten im Log.
2. `{"artikel":"A-100","menge":2}` → `201`.

## Typische Fehler
- Falsches kommt durch → nicht deployt, oder anderer Content type. Model zusätzlich mit `$default` eintragen.
- `400` bei richtigen Daten → `"2"` ist Text, `2` ist eine Zahl.

## Aufräumen
Bei `POST` Validator und Model entfernen → **Save**, dann das Model löschen, **Deploy API**. Das Model kostet nichts.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [AWS: Prüfung](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-method-request-validation.html) · [AWS: Schritt für Schritt](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-validation-set-up.html)
