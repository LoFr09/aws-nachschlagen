[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Systems Manager einfach erklärt

## Ziel
Systems Manager (SSM) ist die Fernbedienung für deine Server. Du steuerst sie, ohne einen Port zu öffnen.

## Wörter
| Wort | Heisst |
|---|---|
| SSM Agent | Programm auf dem Server, das Befehle annimmt |
| Online | Server ist verbunden und bereit |
| Document | gespeicherter Befehl |
| Runbook | Rezept für AWS-Aufgaben |
| Parameter | gespeicherte Einstellung |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| auf den Server ohne SSH | [Session Manager](session-manager.md) |
| Sitzungen aufzeichnen | [Sitzung aufzeichnen](sitzung-aufzeichnen.md) |
| Befehl auf vielen Servern | [Run Command](run-command.md) |
| eigenen Befehl speichern | [Eigener Befehl](eigener-befehl.md) |
| immer wieder prüfen | [State Manager](state-manager.md) |
| Updates installieren | [Updates](updates.md) |
| nur nachts, feste Zeit | [Wartungsfenster](wartungsfenster.md) |
| Instanz automatisch neu starten | [Automation](automation.md) |
| welche Programme sind wo? | [Software Liste](software-liste.md) |
| private Webseite auf dem PC | [Port weiterleiten](port-weiterleiten.md) |
| alle Server ohne eigene Rolle | [Alle Server](alle-server.md) |
| Einstellung speichern | [Wert speichern](../parameter-store/wert-speichern.md) |
| viele Einstellungen, alte Werte | [Mehrere Werte](../parameter-store/mehrere-werte.md) |

## Neue Aufgabe? So gehst du vor
1. Ist der Server **Online**? Das zeigt **Fleet Manager**.
2. Wenn nicht: Rolle mit `AmazonSSMManagedInstanceCore` und Port 443 hinaus.
3. Einmal, regelmässig oder in einem Zeitfenster? Danach das Werkzeug wählen.
4. Zuerst an einem Server testen, dann an allen.

## Prüfen
**Fleet Manager** zeigt **Online**, der Lauf zeigt **Success**.

## Typische Fehler
- Server fehlt → [Fehlersuche](hilfe-server.md).
- Tag findet nichts → `Test` ist nicht `test`.
- Falsche Uhrzeit → meist gilt UTC.

---

**Dienst:** Systems Manager, Parameter Store · **Stichwörter:** ssm, systems manager, parameter store, einfach erklärt, überblick, server verwalten, welches werkzeug, unbekannte aufgabe
