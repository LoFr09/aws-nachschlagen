[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# API Gateway einfach erklärt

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
| Einfache, günstige API | [HTTP API](http-api.md) |
| REST API, Stage `prod` | [REST API](rest-api.md) |
| Schlüssel und Kontingent | [API Key](api-key.md) (REST) |
| Benutzer melden sich an | [Anmeldung (Cognito)](anmeldung-cognito.md) |
| Eigene Prüfung | [Lambda Authorizer](lambda-authorizer.md) |
| Nur AWS-Rollen | [IAM Zugang](iam-zugang.md) |
| Browser meldet CORS | [CORS](cors.md) |
| Anfragen bremsen | [Anfragen bremsen](anfragen-bremsen.md) |
| Eingaben prüfen | [Eingaben prüfen](eingaben-pruefen.md) (REST) |
| Feste Antwort ohne Code | [Feste Antwort](feste-antwort.md) (REST) |
| Eigener Name | [Eigene Domain](eigene-domain.md) |
| 20 % auf die neue Version | [Canary](canary.md) (REST) |
| Direkt in eine Queue | [API Queue](api-queue.md) |
| Firewall (WAF), Cache, nur im VPC | REST API |

## Neue Aufgabe? So gehst du vor
1. HTTP oder REST? Steht «(REST)» in der Tabelle, dann REST.
2. Routen aufschreiben.
3. Zuerst ohne Schutz testen.
4. REST: nach **jeder** Änderung **Deploy API**.

## Prüfen
Invoke URL plus Pfad im Browser öffnen.

## Typische Fehler
- `403`, `500`, `502` → [Fehlersuche](hilfe-api.md).
- `Not Found` → Pfad, Methode oder Stage falsch.
- Änderung wirkt nicht → nicht deployt.

---

**Dienst:** API Gateway · **Stichwörter:** api gateway, api, einfach erklärt, überblick, http api oder rest api, route, stage, welcher schutz, unbekannte aufgabe
