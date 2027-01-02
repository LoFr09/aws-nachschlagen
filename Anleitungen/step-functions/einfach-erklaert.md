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
| Mehrere Schritte nacheinander | [Ablauf erstellen](ablauf-erstellen.md) |
| Funktion aufrufen | [Lambda aufrufen](lambda-aufrufen.md) |
| «Wenn, dann» | [Entscheidung (Choice)](entscheidung-choice.md) |
| Gleichzeitig | [Gleichzeitig (Parallel)](gleichzeitig-parallel.md) |
| Für jeden Eintrag | [Liste (Map)](liste-map.md) |
| Pause | [Warten](warten.md) |
| Bei Fehler nochmals oder melden | [Nochmals versuchen](aufgaben/nochmals-versuchen.md) |
| Jemand muss zustimmen | [Freigabe abwarten](freigabe-abwarten.md) |
| Mail oder Queue | [Nachricht senden](nachricht-senden.md) |
| In Datenbank speichern | [DynamoDB schreiben](dynamodb-schreiben.md) |
| Container starten | [Container starten](container-starten.md) |
| Automatisch starten | [Automatisch starten](automatisch-starten.md) |
| Viele kurze Läufe | [Express](express.md) |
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
- Sonst → [Fehlersuche](hilfe-ablauf.md).

---

**Dienst:** Step Functions · **Stichwörter:** step functions, einfach erklärt, überblick, state machine, ablauf, workflow, mehrere schritte, orchestrierung, standard oder express, serverless, unbekannte aufgabe
