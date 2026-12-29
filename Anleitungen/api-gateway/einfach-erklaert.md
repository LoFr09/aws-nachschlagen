[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# API Gateway einfach erklärt

**Dienst:** API Gateway · **Stichwörter:** api gateway, api, einfach erklärt, überblick, http api oder rest api, route, stage, welcher schutz, unbekannte aufgabe

## Ziel
API Gateway ist der Empfang im Haus. Es nimmt Anfragen an und schickt sie weiter, meist zu einer Lambda.

## Wörter
| Wort | Heisst |
|---|---|
| Route | Methode und Pfad, z. B. `GET /items` |
| Integration | was dahinter antwortet |
| Stage | veröffentlichte Fassung, z. B. `prod` |
| Deploy | Änderung veröffentlichen |
| Authorizer | Türsteher |
| CORS | andere Webseiten dürfen aufrufen |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Einfache, günstige API | [HTTP API](http-api-mit-lambda.md) |
| REST API, Stage `prod` | [REST API](rest-api-mit-methoden-und-stage.md) |
| Schlüssel und Kontingent | [API Key](api-key-und-usage-plan.md) (REST) |
| Benutzer melden sich an | [JWT mit Cognito](jwt-authorizer-mit-cognito.md) |
| Eigene Prüfung | [Lambda Authorizer](lambda-authorizer-http-api.md) |
| Nur AWS-Rollen | [IAM](iam-authentifizierung.md) |
| Browser meldet CORS | [CORS](cors-einrichten.md) |
| Anfragen bremsen | [Throttling](throttling-einstellen.md) |
| Eingaben prüfen | [Model](anfrage-mit-model-pruefen.md) (REST) |
| Feste Antwort ohne Code | [Mock](mock-integration-ohne-backend.md) (REST) |
| Eigener Name | [Domain](eigene-domain-mit-zertifikat.md) |
| 20 % auf die neue Version | [Canary](stage-variablen-und-canary.md) (REST) |
| Direkt in eine Queue | [SQS](direkt-in-sqs-schreiben.md) |
| Firewall (WAF), Cache, nur im VPC | REST API |

## Neue Aufgabe? So gehst du vor
1. HTTP oder REST? Steht «(REST)» in der Tabelle, dann REST.
2. Routen aufschreiben.
3. Zuerst ohne Schutz testen.
4. REST: nach **jeder** Änderung **Deploy API**.

## Prüfen
Invoke URL plus Pfad im Browser öffnen.

## Typische Fehler
- `403`, `500`, `502` → [Fehlersuche](fehlersuche-403-500-502.md).
- `Not Found` → Pfad, Methode oder Stage falsch.
- Änderung wirkt nicht → nicht deployt.
