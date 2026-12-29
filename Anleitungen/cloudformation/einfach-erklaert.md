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
| Vorlage hochladen | [Vorlage hochladen und Stack erstellen](vorlage-hochladen-und-stack-erstellen.md) |
| Name oder Umgebung wählbar | [Vorlage mit Fragen und Ergebnissen (Parameters, Outputs)](vorlage-mit-fragen-und-ergebnissen-parameters-outputs.md) |
| Test klein, Produktion gross | [Eine Vorlage für Test und Produktion (Conditions)](eine-vorlage-fuer-test-und-produktion-conditions.md) |
| Änderung zuerst ansehen | [Änderung zuerst ansehen, dann ausführen (Change Set)](aenderung-zuerst-ansehen-dann-ausfuehren-change-set.md) |
| Hat jemand von Hand geändert? | [Hat jemand etwas von Hand geändert? (Drift)](hat-jemand-etwas-von-hand-geaendert-drift.md) |
| Stack schlägt fehl | [Hilfe: Stack schlägt fehl (Rollback)](hilfe-stack-schlaegt-fehl-rollback.md) |
| Stack lässt sich nicht löschen | [Stack löschen, auch wenn er hängt](stack-loeschen-auch-wenn-er-haengt.md) |
| Daten beim Löschen behalten | [Daten behalten, wenn der Stack gelöscht wird](daten-behalten-wenn-der-stack-geloescht-wird.md) |
| Werte an anderen Stack geben | [Werte an einen anderen Stack geben (Export)](werte-an-einen-anderen-stack-geben-export.md) |
| Grosse Vorlage aufteilen | [Grosse Vorlage aufteilen (Nested Stacks)](grosse-vorlage-aufteilen-nested-stacks.md) |
| Bestehendes übernehmen | [Von Hand Erstelltes in einen Stack übernehmen (Import)](von-hand-erstelltes-in-einen-stack-uebernehmen-import.md) |
| Warten, bis der Server läuft | [Stack wartet, bis der Server läuft (cfn-init)](stack-wartet-bis-der-server-laeuft-cfn-init.md) |
| Mehrere Konten oder Regionen | StackSets |

## Neue Aufgabe? So gehst du vor
1. Ähnliche Vorlage nehmen: [VPC](fertige-vorlage-netz-mit-subnetzen-vpc.md), [S3](fertige-vorlage-s3-bucket.md), [Lambda](fertige-vorlage-lambda-mit-rolle.md), [Webserver](aufgaben/webserver-mit-einer-vorlage-bauen.md).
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
