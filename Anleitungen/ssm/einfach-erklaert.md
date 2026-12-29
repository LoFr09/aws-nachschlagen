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
| auf den Server ohne SSH | [Auf den Server ohne SSH (Session Manager)](auf-den-server-ohne-ssh-session-manager.md) |
| Sitzungen aufzeichnen | [Aufzeichnen, was auf dem Server getippt wird](aufzeichnen-was-auf-dem-server-getippt-wird.md) |
| Befehl auf vielen Servern | [Befehl auf vielen Servern ausführen (Run Command)](befehl-auf-vielen-servern-ausfuehren-run-command.md) |
| eigenen Befehl speichern | [Eigenen Befehl als Vorlage speichern (Dokument)](eigenen-befehl-als-vorlage-speichern-dokument.md) |
| immer wieder prüfen | [Einstellung immer wieder herstellen (State Manager)](einstellung-immer-wieder-herstellen-state-manager.md) |
| Updates installieren | [Updates prüfen und installieren (Patch Manager)](updates-pruefen-und-installieren-patch-manager.md) |
| nur nachts, feste Zeit | [Wartung zu festen Zeiten (Maintenance Window)](wartung-zu-festen-zeiten-maintenance-window.md) |
| Instanz automatisch neu starten | [Fertigen AWS-Ablauf ausführen (Automation)](fertigen-aws-ablauf-ausfuehren-automation.md) |
| welche Programme sind wo? | [Welche Software ist wo installiert? (Inventory)](welche-software-ist-wo-installiert-inventory.md) |
| private Webseite auf dem PC | [Port vom Server auf den eigenen PC holen](port-vom-server-auf-den-eigenen-pc-holen.md) |
| alle Server ohne eigene Rolle | [Alle Server automatisch verwalten](alle-server-automatisch-verwalten.md) |
| Einstellung speichern | [Wert speichern und lesen (Parameter Store)](../ssm-parameter-store/wert-speichern-und-lesen-parameter-store.md) |
| viele Einstellungen, alte Werte | [Mehrere gespeicherte Werte lesen (Pfad)](../ssm-parameter-store/mehrere-gespeicherte-werte-lesen-pfad.md) |

## Neue Aufgabe? So gehst du vor
1. Ist der Server **Online**? Das zeigt **Fleet Manager**.
2. Wenn nicht: Rolle mit `AmazonSSMManagedInstanceCore` und Port 443 hinaus.
3. Einmal, regelmässig oder in einem Zeitfenster? Danach das Werkzeug wählen.
4. Zuerst an einem Server testen, dann an allen.

## Prüfen
**Fleet Manager** zeigt **Online**, der Lauf zeigt **Success**.

## Typische Fehler
- Server fehlt → [Fehlersuche](hilfe-server-erscheint-nicht-in-der-liste.md).
- Tag findet nichts → `Test` ist nicht `test`.
- Falsche Uhrzeit → meist gilt UTC.

---

**Dienst:** Systems Manager, Parameter Store · **Stichwörter:** ssm, systems manager, parameter store, einfach erklärt, überblick, server verwalten, welches werkzeug, unbekannte aufgabe
