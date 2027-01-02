[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# S3 einfach erklärt

## Ziel
S3 ist ein grosser Lagerraum für Dateien. Ein Bucket ist ein Regal darin. Du bestimmst, wer hineindarf.

## Wörter
| Wort | Heisst |
|---|---|
| Bucket | Regal, Name weltweit einmalig |
| Object | eine Datei |
| Prefix | Ordner, z. B. `reports/` |
| Bucket Policy | Regeln, wer was darf |
| Block Public Access | Sperre gegen Zugriff von aussen |
| Versioning | alte Fassungen bleiben |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| privat, verschlüsselt, Versionen | [Bucket erstellen](bucket-erstellen.md) |
| Webseite | [Webseite](webseite.md), mit HTTPS [Privates S3](../cloudfront/privates-s3.md) |
| ein Ordner öffentlich | [Ordner veröffentlichen](ordner-veroeffentlichen.md) |
| Link für kurze Zeit | [Presigned URL](presigned-url.md) |
| nur HTTPS | [HTTPS erzwingen](https-erzwingen.md) |
| anderes Konto | [Anderes Konto](anderes-konto.md) |
| günstiger, nach Tagen löschen | [Lifecycle](lifecycle.md), [Speicherklasse](speicherklasse.md) |
| Kopie in andere Region | [Replikation](replikation.md) |
| darf nicht gelöscht werden | [Object Lock](object-lock.md) |
| neue Datei startet etwas | [Datei Auslöser](datei-ausloeser.md) |
| wer hat zugegriffen | [Access Logs](access-logs.md) |
| Browser meldet CORS | [CORS](cors.md) |
| schneller Upload von weit weg | **Properties** → **Transfer acceleration** |
| Empfänger zahlt den Download | **Properties** → **Requester pays** |

## Neue Aufgabe? So gehst du vor
1. Name und Region aufschreiben.
2. Öffentlich oder privat? Im Zweifel privat.
3. Suchen: Zugriff steht unter **Permissions**, Einstellungen unter **Properties**, Regeln unter **Management**.

## Prüfen
Datei hochladen und so öffnen, wie es die Aufgabe verlangt.

## Typische Fehler
- `AccessDenied` → Policy, Rolle, Sperre, KMS-Key ansehen.
- Rechte auf Dateien brauchen `/*` am Ende, `s3:ListBucket` nicht.
- Name vergeben → Kürzel anhängen.

---

**Dienst:** S3 · **Stichwörter:** s3, einfach erklärt, überblick, bucket, speicher, dateien ablegen, was nehme ich, unbekannte aufgabe
