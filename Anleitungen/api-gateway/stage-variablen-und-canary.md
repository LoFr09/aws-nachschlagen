[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stage-Variablen und Canary Release (REST API)

**Dienst:** API Gateway (REST API) · **Stichwörter:** stage variable, stageVariables, canary, canary release, percentTraffic, stageVariableOverrides, promote canary, schrittweise ausrollen, neue version testen, lambda alias

## Ziel
Canary heisst: Nur 20 % der Anfragen bekommen die neue Version. Läuft sie gut, bekommen sie alle. Geht nur mit REST API.

Eine Stage-Variable ist ein Wert an der Stage, z. B. `version` = `v1`.

## Schritte in der Konsole
**Test-API bauen**
1. **Create API** → **REST API** → **Build** → `canary-api` → **Create API**.
2. **Create method** → `GET`, **Mock** → **Create method**.
3. **Integration request** → **Edit** → **Mapping templates** → `application/json`, Inhalt `{"statusCode": 200}` → **Save**.
4. **Integration response** → **Default - Response** → **Edit** → **Mapping templates** → `application/json`, Inhalt `{"version": "$stageVariables.version"}` → **Save**.
5. **Deploy API** → **New stage** `prod` → **Deploy**.
6. **Stages** → `prod` → **Stage variables** → **Edit** → **Add stage variable** → `version` = `v1` → **Save**.

**Canary**
1. `prod` → **Canary** → **Create canary**.
2. **Canary** `20`, **Canary override** `version` = `v2` → bestätigen.
3. Testen (siehe unten).
4. **Promote canary**, bestätigen. Jetzt gilt `v2` für alle.
5. Canary löschen, sonst bleibt er aktiv.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| neuer Code statt Variable | ändern → **Deploy API** geht nur in den Canary |
| zurück zur alten Version | Canary löschen, **ohne** Promote |

## Prüfen
**Invoke URL** 20 Mal im Browser laden: meistens `v1`, manchmal `v2`. Nach Promote nur `v2`.

## Typische Fehler
- Änderung nicht bei allen → Canary ist noch aktiv.
- `version` leer → Schritt 6 fehlt.

## Aufräumen
API löschen. Kostet nur pro Aufruf.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [AWS: Canary](https://docs.aws.amazon.com/apigateway/latest/developerguide/canary-release.html) · [AWS: Stage-Variablen](https://docs.aws.amazon.com/apigateway/latest/developerguide/stage-variables.html)
