[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat in API Gateway verwenden und tauschen

**Dienst:** ACM, API Gateway · **Stichwörter:** acm, api gateway, custom domain name, regional, edge-optimized, region, zertifikat tauschen, update-domain-name, create-domain-name, tls 1.2, AWSServiceRoleForAPIGateway

## Ziel
Deine API bekommt eine eigene Adresse mit HTTPS, z. B. `api.example.com`. Später kannst du das Zertifikat tauschen.

## Voraussetzungen
[Zertifikat](zertifikat-anfordern-dns-validierung.md) für diesen Namen, Status **Issued**, in der richtigen Region:

| Art (Endpoint type) | Region |
|---|---|
| **Regional**, bei HTTP API immer | wie die API |
| **Edge-optimized**, nur REST API | `us-east-1` |

## Schritte in der Konsole
1. API Gateway → **Custom domain names** → **Create**.
2. **Domain name**: `api.example.com`.
3. **Routing mode**: **API mappings only**. **API endpoint type**: **Regional**.
4. Zertifikat wählen → **Create**.
5. API und DNS verbinden: [Eigene Domain](../api-gateway/eigene-domain-mit-zertifikat.md).

**Zertifikat tauschen:**
1. Domain öffnen → Endpoint configuration bearbeiten.
2. Neues Zertifikat wählen → speichern.

## Prüfen
Domain öffnen: Status ist **Available** und das richtige Zertifikat steht da. Bei «Updating» warten.

## Typische Fehler
- Zertifikat fehlt in der Auswahl → falsche Region, siehe Tabelle.
- Anlegen geht nicht → Name steht nicht im Zertifikat, oder es ist nicht **Issued**.
- HTTP API lässt sich nicht verbinden → Domain ist edge-optimized. Als **Regional** neu anlegen.
- `api.example.com` lädt nicht → API oder DNS noch nicht verbunden, Schritt 5.

## Aufräumen
Zuerst die Domain in API Gateway löschen, dann das Zertifikat.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Policy: Zertifikat](../../Policy/acm/acm-zertifikat.md) · AWS: [Zertifikate für Domains](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-specify-certificate-for-custom-domain-name.html), [Regional](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-regional-api-custom-domain-create.html)
