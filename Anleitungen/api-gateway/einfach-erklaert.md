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
| Einfache, günstige API | [Einfache API mit einer Funktion dahinter (HTTP API)](einfache-api-mit-einer-funktion-dahinter-http-api.md) |
| REST API, Stage `prod` | [API mit mehr Funktionen erstellen (REST API)](api-mit-mehr-funktionen-erstellen-rest-api.md) |
| Schlüssel und Kontingent | [API mit Schlüssel und Limit pro Kunde (API Key)](api-mit-schluessel-und-limit-pro-kunde-api-key.md) (REST) |
| Benutzer melden sich an | [Benutzer müssen sich an der API anmelden (Cognito)](benutzer-muessen-sich-an-der-api-anmelden-cognito.md) |
| Eigene Prüfung | [Zugang zur API selber prüfen (Lambda Authorizer)](zugang-zur-api-selber-pruefen-lambda-authorizer.md) |
| Nur AWS-Rollen | [Nur AWS-Benutzer dürfen die API aufrufen (IAM)](nur-aws-benutzer-duerfen-die-api-aufrufen-iam.md) |
| Browser meldet CORS | [Webseite darf die API aufrufen (CORS)](webseite-darf-die-api-aufrufen-cors.md) |
| Anfragen bremsen | [Zu viele Anfragen bremsen (Throttling)](zu-viele-anfragen-bremsen-throttling.md) |
| Eingaben prüfen | [Falsche Eingaben an die API abweisen (Model)](falsche-eingaben-an-die-api-abweisen-model.md) (REST) |
| Feste Antwort ohne Code | [API gibt eine feste Antwort (Mock)](api-gibt-eine-feste-antwort-mock.md) (REST) |
| Eigener Name | [API unter eigenem Namen erreichbar machen](api-unter-eigenem-namen-erreichbar-machen.md) |
| 20 % auf die neue Version | [Neue API-Version zuerst für wenige (Canary)](neue-api-version-zuerst-fuer-wenige-canary.md) (REST) |
| Direkt in eine Queue | [API legt Anfragen direkt in eine Queue](api-legt-anfragen-direkt-in-eine-queue.md) |
| Firewall (WAF), Cache, nur im VPC | REST API |

## Neue Aufgabe? So gehst du vor
1. HTTP oder REST? Steht «(REST)» in der Tabelle, dann REST.
2. Routen aufschreiben.
3. Zuerst ohne Schutz testen.
4. REST: nach **jeder** Änderung **Deploy API**.

## Prüfen
Invoke URL plus Pfad im Browser öffnen.

## Typische Fehler
- `403`, `500`, `502` → [Fehlersuche](hilfe-api-meldet-403-500-oder-502.md).
- `Not Found` → Pfad, Methode oder Stage falsch.
- Änderung wirkt nicht → nicht deployt.

---

**Dienst:** API Gateway · **Stichwörter:** api gateway, api, einfach erklärt, überblick, http api oder rest api, route, stage, welcher schutz, unbekannte aufgabe
