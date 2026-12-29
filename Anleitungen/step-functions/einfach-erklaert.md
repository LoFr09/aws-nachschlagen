[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# Step Functions einfach erklärt

**Dienst:** Step Functions · **Stichwörter:** step functions, einfach erklärt, überblick, state machine, ablauf, workflow, mehrere schritte, orchestrierung, standard oder express, serverless, unbekannte aufgabe

## Ziel
Step Functions ist wie ein Kochrezept: zuerst dies, dann das, und wenn etwas schiefgeht, jenes. Es ruft Dienste der Reihe nach auf.

## Wörter
| Wort | Heisst |
|---|---|
| State Machine | das ganze Rezept, als JSON |
| State | ein Schritt |
| Execution | einmal kochen, ein Durchlauf |
| Task | Schritt, der einen Dienst aufruft |
| Input / Output | was hinein- und herauskommt |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Mehrere Schritte nacheinander | [Erste State Machine](erste-state-machine-anlegen.md) |
| Funktion aufrufen | [Lambda](lambda-aufrufen.md) |
| «Wenn, dann» | [Choice](choice-verzweigung.md) |
| Gleichzeitig | [Parallel](parallel-ausfuehren.md) |
| Für jeden Eintrag | [Map](map-ueber-liste.md) |
| Pause | [Wait](wait-und-zeitpunkt.md) |
| Bei Fehler nochmals oder melden | [Retry, Catch](aufgaben/fehler-abfangen-und-wiederholen.md) |
| Jemand muss zustimmen | [Task Token](auf-bestaetigung-warten-mit-task-token.md) |
| Mail oder Queue | [SNS, SQS](sns-und-sqs-direkt-aufrufen.md) |
| In Datenbank speichern | [DynamoDB](dynamodb-direkt-schreiben.md) |
| Container starten | [ECS](ecs-task-starten-und-warten.md) |
| Automatisch starten | [Ereignis, Zeitplan](start-per-eventbridge-und-zeitplan.md) |
| Viele kurze Läufe | [Express](express-workflow-mit-logs.md) |
| Nur ein Schritt | Lambda reicht |

## Neue Aufgabe? So gehst du vor
1. Schritte auf Papier zeichnen, mit Pfeilen.
2. Jeden Dienst zuerst einzeln anlegen und testen.
3. Schritt für Schritt anfügen und testen.
4. Standard nehmen, ausser die Aufgabe verlangt Express.

## Prüfen
**Start execution**. Alle Schritte auf dem Weg sind grün.

## Typische Fehler
- `AccessDeniedException` → der Rolle des Ablaufs fehlt ein Recht.
- Feld nicht gefunden → Input des roten Schritts ansehen.
- Speichern geht nicht → `Next` oder `End` falsch.
- Sonst → [Fehlersuche](fehlersuche-ausfuehrung-fehlgeschlagen.md).
