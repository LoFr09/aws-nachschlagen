[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Step Functions einfach erklärt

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
| Mehrere Schritte nacheinander | [Ersten Ablauf erstellen (State Machine)](ersten-ablauf-erstellen-state-machine.md) |
| Funktion aufrufen | [Funktion im Ablauf aufrufen (Lambda)](funktion-im-ablauf-aufrufen-lambda.md) |
| «Wenn, dann» | [Wenn, dann: Weg wählen (Choice)](wenn-dann-weg-waehlen-choice.md) |
| Gleichzeitig | [Mehrere Schritte gleichzeitig (Parallel)](mehrere-schritte-gleichzeitig-parallel.md) |
| Für jeden Eintrag | [Jeden Eintrag einer Liste verarbeiten (Map)](jeden-eintrag-einer-liste-verarbeiten-map.md) |
| Pause | [Im Ablauf warten (Wait)](im-ablauf-warten-wait.md) |
| Bei Fehler nochmals oder melden | [Bei Fehler nochmals versuchen](aufgaben/bei-fehler-nochmals-versuchen.md) |
| Jemand muss zustimmen | [Warten, bis jemand Ja sagt (Task Token)](warten-bis-jemand-ja-sagt-task-token.md) |
| Mail oder Queue | [Nachricht schicken ohne Lambda (SNS, SQS)](nachricht-schicken-ohne-lambda-sns-sqs.md) |
| In Datenbank speichern | [In eine Tabelle schreiben ohne Lambda](in-eine-tabelle-schreiben-ohne-lambda.md) |
| Container starten | [Container starten und auf das Ende warten](container-starten-und-auf-das-ende-warten.md) |
| Automatisch starten | [Ablauf automatisch starten (Ereignis, Zeitplan)](ablauf-automatisch-starten-ereignis-zeitplan.md) |
| Viele kurze Läufe | [Kurzer, günstiger Ablauf (Express)](kurzer-guenstiger-ablauf-express.md) |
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
- Sonst → [Fehlersuche](hilfe-ablauf-ist-fehlgeschlagen.md).

---

**Dienst:** Step Functions · **Stichwörter:** step functions, einfach erklärt, überblick, state machine, ablauf, workflow, mehrere schritte, orchestrierung, standard oder express, serverless, unbekannte aufgabe
