[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene Domain für eine HTTP API

**Dienst:** API Gateway, ACM, Route 53 · **Stichwörter:** custom domain name, eigene domain, api.example.com, api mapping, base path, alias record, regional, zertifikat, disable execute-api endpoint, 403, 404

## Ziel
Die API ist unter deinem eigenen Namen erreichbar: `https://api.example.com/bestellungen`.

## Voraussetzungen
- [HTTP API](http-api-mit-lambda.md) mit Stage `$default`.
- [Zertifikat](../acm/zertifikat-anfordern-dns-validierung.md) (Ausweis für HTTPS) für `api.example.com`, Status **Issued**, in **derselben Region** wie die API.
- Zone `example.com` in Route 53.

## Schritte in der Konsole
1. API Gateway → **Custom domain names** → **Create**.
2. **Domain name** `api.example.com`, **Routing mode** **API mappings only**.
3. **Regional**, Zertifikat wählen → **Create**.
4. **API mappings** → **Configure API mappings** → **Add new mapping**.
5. API `bestellungen-api`, Stage `$default`, Path leer → **Save**.
6. Route 53 → `example.com` → **Create record** → Name `api`, Typ **A**, **Alias** an.
7. **Alias to API Gateway API** → Region → deine Domain → **Create records**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| `api.example.com/shop/…` | Path `shop` |
| zwei APIs, ein Name | zwei Mappings mit verschiedenen Paths |
| REST API | Stage `prod` im Mapping |
| alte Adresse abschalten | API → **API details** → **Edit** → Standard-Endpoint aus |

## Prüfen
`https://api.example.com/bestellungen` im Browser: Antwort kommt, keine Zertifikatswarnung.

## Typische Fehler
- Zertifikat nicht wählbar → falsche Region oder noch nicht **Issued**.
- `Not Found` → Path im Mapping leer lassen, keine Stage in die Adresse schreiben.
- `403` → Mapping fehlt, oder du nutzt die abgeschaltete alte Adresse.

## Aufräumen
Zuerst den Eintrag in Route 53, dann Mapping, Domain und Zertifikat. Die Zone in Route 53 kostet monatlich.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Zertifikat tauschen](../acm/zertifikat-in-api-gateway-verwenden.md) · [AWS: Eigene Domain](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-regional-api-custom-domain-create.html) · [AWS: Mappings](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-mappings.html)
