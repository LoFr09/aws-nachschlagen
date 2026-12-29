[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# S3 einfach erklärt

**Dienst:** S3 · **Stichwörter:** s3, einfach erklärt, überblick, bucket, speicher, dateien ablegen, was nehme ich, unbekannte aufgabe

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
| privat, verschlüsselt, Versionen | [Bucket privat](bucket-privat-versioning-verschluesselung.md) |
| Webseite | [Website](static-website-hosting.md), mit HTTPS [CloudFront](../cloudfront/distribution-vor-privatem-s3-mit-oac.md) |
| ein Ordner öffentlich | [Lesezugriff gezielt](oeffentlicher-lesezugriff-gezielt.md) |
| Link für kurze Zeit | [Presigned URL](presigned-url.md) |
| nur HTTPS | [Policy](bucket-policy-nur-https.md) |
| anderes Konto | [Zugriff geben](zugriff-aus-anderem-konto.md) |
| günstiger, nach Tagen löschen | [Lifecycle](lifecycle-regel.md), [Klassen](speicherklassen-waehlen-und-wechseln.md) |
| Kopie in andere Region | [Replikation](replikation.md) |
| darf nicht gelöscht werden | [Object Lock](object-lock-gegen-loeschen.md) |
| neue Datei startet etwas | [Event Notification](event-notification-lambda-sqs.md) |
| wer hat zugegriffen | [Access Logs](server-access-logs.md) |
| Browser meldet CORS | [CORS](cors-einrichten.md) |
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
