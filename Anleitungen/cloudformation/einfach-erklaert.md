[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# CloudFormation einfach erklärt

**Dienst:** CloudFormation · **Stichwörter:** cloudformation, einfach erklärt, überblick, infrastructure as code, vorlage lesen, unbekannte aufgabe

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
| Vorlage hochladen | [Stack erstellen](stack-aus-vorlage-erstellen.md) |
| Name oder Umgebung wählbar | [Parameters](vorlage-mit-parametern-und-outputs.md) |
| Test klein, Produktion gross | [Conditions](bedingungen-und-mappings.md) |
| Änderung zuerst ansehen | [Change Set](stack-mit-change-set-aktualisieren.md) |
| Hat jemand von Hand geändert? | [Drift](drift-erkennen.md) |
| Stack schlägt fehl | [Fehlersuche](fehlersuche-rollback.md) |
| Stack lässt sich nicht löschen | [Löschen](stack-loeschen.md) |
| Daten beim Löschen behalten | [DeletionPolicy](deletion-policy-daten-behalten.md) |
| Werte an anderen Stack geben | [Export](exports-und-imports-zwischen-stacks.md) |
| Grosse Vorlage aufteilen | [Nested Stacks](nested-stacks.md) |
| Bestehendes übernehmen | [Import](bestehende-ressource-importieren.md) |
| Warten, bis der Server läuft | [cfn-init](cfn-init-und-creation-policy.md) |
| Mehrere Konten oder Regionen | StackSets |

## Neue Aufgabe? So gehst du vor
1. Ähnliche Vorlage nehmen: [VPC](vpc-als-vorlage.md), [S3](s3-bucket-mit-policy-als-vorlage.md), [Lambda](lambda-mit-rolle-als-vorlage.md), [Webserver](aufgaben/webserver-als-vorlage.md).
2. Pro Satz der Aufgabe eine Ressource oder Eigenschaft ergänzen.
3. Hochladen. Bei Fehlern den ersten roten Eintrag lesen.

## Prüfen
Der Stack steht auf `CREATE_COMPLETE`.

## Typische Fehler
- Vorlage abgelehnt → Einrückung. Nur Leerzeichen, keine Tabs.
- `ROLLBACK_COMPLETE` → Stack löschen und neu erstellen.
- Name schon vergeben → festen Namen weglassen.
