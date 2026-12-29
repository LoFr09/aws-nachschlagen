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
| privat, verschlüsselt, Versionen | [Privaten Bucket erstellen (Versionen, Verschlüsselung)](privaten-bucket-erstellen-versionen-verschluesselung.md) |
| Webseite | [Webseite direkt aus S3 zeigen](webseite-direkt-aus-s3-zeigen.md), mit HTTPS [CloudFront vor einen privaten S3-Bucket stellen (OAC)](../cloudfront/cloudfront-vor-einen-privaten-s3-bucket-stellen-oac.md) |
| ein Ordner öffentlich | [Nur einen Ordner öffentlich machen](nur-einen-ordner-oeffentlich-machen.md) |
| Link für kurze Zeit | [Link, der nach einer Zeit abläuft (Presigned URL)](link-der-nach-einer-zeit-ablaeuft-presigned-url.md) |
| nur HTTPS | [Bucket nur mit HTTPS erlauben](bucket-nur-mit-https-erlauben.md) |
| anderes Konto | [Bucket für ein anderes Konto freigeben](bucket-fuer-ein-anderes-konto-freigeben.md) |
| günstiger, nach Tagen löschen | [Alte Dateien automatisch löschen oder verschieben (Lifecycle)](alte-dateien-automatisch-loeschen-oder-verschieben-lifecycle.md), [Günstiger speichern (Speicherklasse)](guenstiger-speichern-speicherklasse.md) |
| Kopie in andere Region | [Dateien automatisch in zweiten Bucket kopieren (Replikation)](dateien-automatisch-in-zweiten-bucket-kopieren-replikation.md) |
| darf nicht gelöscht werden | [Dateien gegen Löschen sperren (Object Lock)](dateien-gegen-loeschen-sperren-object-lock.md) |
| neue Datei startet etwas | [Bei neuer Datei etwas starten (Event)](bei-neuer-datei-etwas-starten-event.md) |
| wer hat zugegriffen | [Wer hat auf den Bucket zugegriffen? (Access Logs)](wer-hat-auf-den-bucket-zugegriffen-access-logs.md) |
| Browser meldet CORS | [Andere Webseite darf Dateien laden (CORS)](andere-webseite-darf-dateien-laden-cors.md) |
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
