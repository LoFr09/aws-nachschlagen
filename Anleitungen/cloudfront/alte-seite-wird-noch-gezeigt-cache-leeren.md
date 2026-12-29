[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Alte Seite wird noch gezeigt: Cache leeren

## Ziel
Du hast eine Datei geändert, aber Besucher sehen die alte. Eine Invalidation löscht die alte Kopie bei CloudFront.

## Voraussetzungen
Die neue Datei ist schon hochgeladen. Es gibt eine [Distribution](cloudfront-vor-einen-privaten-s3-bucket-stellen-oac.md).

## Schritte in der Konsole
1. CloudFront → Distribution → Tab **Invalidations** → **Create invalidation**.
2. Pro Zeile einen Pfad eintragen, z. B. `/index.html`.
3. **Create invalidation**. Abbrechen geht nicht mehr.
4. Warten, bis **Completed** steht.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Eintragen |
|---|---|
| alles neu | `/*` |
| ein Ordner | `/bilder/*` |
| Startseite | `/index.html` |
| soll automatisch schneller neu sein | kürzere [TTL](wie-lange-inhalte-gespeichert-bleiben-cache-ttl.md) |

## Prüfen
Seite in einem privaten Browserfenster öffnen. Der neue Inhalt erscheint.

## Typische Fehler
- Datei bleibt alt → Pfad genau wie in S3 schreiben. Gross und klein zählt.
- Stern wirkt nicht → `*` gehört ganz ans Ende.
- Immer noch alt → der Browser hat eine Kopie. Privates Fenster nehmen.

## Aufräumen
Nichts. 1000 Pfade pro Monat sind gratis, `/*` zählt als einer.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [Policy: Invalidation](../../Policy/cloudfront/darf-den-cache-leeren.md) · [AWS: Dateien erneuern](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html)

---

**Dienst:** CloudFront · **Stichwörter:** cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /*
