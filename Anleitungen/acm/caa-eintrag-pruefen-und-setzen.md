[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CAA-Eintrag prüfen und setzen

**Dienst:** ACM, Route 53 · **Stichwörter:** caa, certification authority authorization, issue, issuewild, amazon.com, amazontrust.com, CAA error, one or more domain names have failed validation, dig, zertifikat failed

## Ziel
Ein CAA-Eintrag im DNS sagt, wer Zertifikate für deine Domain ausstellen darf. Du erlaubst Amazon. **Gibt es keinen CAA-Eintrag, darf jeder. Das ist auch gut.**

## Voraussetzungen
Öffentliche Zone (DNS-Liste) `example.com` in Route 53.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com`.
2. Nach Typ **CAA** suchen. Gibt es einen, diesen bearbeiten. Sonst **Create record**.
3. **Record name** leer lassen, **Record type** `CAA`.
4. **Value**, pro Zeile einer. Zeilen, die schon da sind, stehen lassen:

```text
0 issue "amazon.com"
0 issuewild "amazon.com"
```

5. **Create records**, beim Bearbeiten **Save**.

Auch `amazontrust.com`, `awstrust.com` und `amazonaws.com` stehen für Amazon.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur für `shop.example.com` | Record name `shop` |
| keine Stern-Zertifikate | `0 issuewild ";"` |
| zweiter Aussteller | eigene Zeile: `0 issue "ca.example.net"` |

## Prüfen
1. Zone öffnen: Der CAA-Eintrag zeigt die richtigen Zeilen.
2. [Zertifikat anfordern](zertifikat-anfordern-dns-validierung.md). Es wird **Issued**.

## Typische Fehler
- Zertifikat scheitert mit «CAA error» → Amazon fehlt. Eintragen und **neu** anfordern.
- Nur Zertifikate mit `*` scheitern → `issuewild` ist da, aber ohne Amazon. Zeile ergänzen.
- Route 53 lehnt ab → `amazon.com` braucht Anführungszeichen.
- Eigener Name hat keinen CAA → dann gilt der Eintrag der Domain darüber.

## Aufräumen
Eigene Zeilen wieder entfernen. Fremde bleiben.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · AWS: [CAA einrichten](https://docs.aws.amazon.com/acm/latest/userguide/setup.html), [Probleme](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-caa.html), [Format](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
