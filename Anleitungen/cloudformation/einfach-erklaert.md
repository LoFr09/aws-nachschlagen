[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudFormation einfach erklärt

## Ziel
CloudFormation ist wie ein Bauplan. Du schreibst auf, was du willst, und AWS baut alles in einem Zug.

## Wörter
| Wort | Heisst |
|---|---|
| Vorlage (Template) | der Bauplan, eine YAML-Datei |
| Stack | alles, was daraus gebaut wurde |
| Resources | was gebaut wird |
| Parameters | Fragen beim Erstellen |
| Outputs | Ergebnisse, z. B. die Adresse |
| `!Ref`, `!GetAtt` | Wert einer anderen Ressource holen |
| Rollback | bei einem Fehler alles zurück |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Vorlage hochladen | [Stack erstellen](stack-erstellen.md) |
| Name oder Umgebung wählbar | [Parameter & Outputs](parameter-outputs.md) |
| Test klein, Produktion gross | [Bedingungen (Conditions)](bedingungen-conditions.md) |
| Änderung zuerst ansehen | [Change Set](change-set.md) |
| Hat jemand von Hand geändert? | [Drift](drift.md) |
| Stack schlägt fehl | [Hilfe: Stack](hilfe-stack.md) |
| Stack lässt sich nicht löschen | [Stack löschen](stack-loeschen.md) |
| Daten beim Löschen behalten | [Daten behalten](daten-behalten.md) |
| Werte an anderen Stack geben | [Export](export.md) |
| Grosse Vorlage aufteilen | [Nested Stacks](nested-stacks.md) |
| Bestehendes übernehmen | [Import](import.md) |
| Warten, bis der Server läuft | [Server abwarten](server-abwarten.md) |
| Mehrere Konten oder Regionen | StackSets |

## Neue Aufgabe? So gehst du vor
1. Ähnliche Vorlage nehmen: [VPC](netz-vorlage.md), [S3](s3-vorlage.md), [Lambda](lambda-vorlage.md), [Webserver](aufgaben/webserver.md).
2. Pro Satz der Aufgabe eine Ressource oder Eigenschaft ergänzen.
3. Hochladen. Bei Fehlern den ersten roten Eintrag lesen.

## Prüfen
Der Stack steht auf `CREATE_COMPLETE`.

## Typische Fehler
- Vorlage abgelehnt → Einrückung. Nur Leerzeichen, keine Tabs.
- `ROLLBACK_COMPLETE` → Stack löschen und neu erstellen.
- Name schon vergeben → festen Namen weglassen.

---

**Dienst:** CloudFormation · **Stichwörter:** cloudformation, einfach erklärt, überblick, infrastructure as code, vorlage lesen, unbekannte aufgabe
