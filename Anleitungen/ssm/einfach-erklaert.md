[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# Systems Manager einfach erklärt

**Dienst:** Systems Manager, Parameter Store · **Stichwörter:** ssm, systems manager, parameter store, einfach erklärt, überblick, server verwalten, welches werkzeug, unbekannte aufgabe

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
| auf den Server ohne SSH | [Session Manager](session-manager-statt-ssh.md) |
| Sitzungen aufzeichnen | [Session Logs](session-logs-nach-s3-und-cloudwatch.md) |
| Befehl auf vielen Servern | [Run Command](run-command-ausfuehren.md) |
| eigenen Befehl speichern | [Dokument](eigenes-command-dokument.md) |
| immer wieder prüfen | [State Manager](state-manager-association.md) |
| Updates installieren | [Patch Manager](patch-manager-scan-und-installation.md) |
| nur nachts, feste Zeit | [Wartungsfenster](maintenance-window-anlegen.md) |
| Instanz automatisch neu starten | [Automation](automation-runbook-ausfuehren.md) |
| welche Programme sind wo? | [Inventory](inventory-einschalten.md) |
| private Webseite auf dem PC | [Port Forwarding](port-forwarding-zur-instanz.md) |
| alle Server ohne eigene Rolle | [Default Host Management](default-host-management-einschalten.md) |
| Einstellung speichern | [Parameter Store](../ssm-parameter-store/string-und-securestring-anlegen-und-lesen.md) |
| viele Einstellungen, alte Werte | [Pfad und Versionen](../ssm-parameter-store/parameter-nach-pfad-lesen-und-versionen.md) |

## Neue Aufgabe? So gehst du vor
1. Ist der Server **Online**? Das zeigt **Fleet Manager**.
2. Wenn nicht: Rolle mit `AmazonSSMManagedInstanceCore` und Port 443 hinaus.
3. Einmal, regelmässig oder in einem Zeitfenster? Danach das Werkzeug wählen.
4. Zuerst an einem Server testen, dann an allen.

## Prüfen
**Fleet Manager** zeigt **Online**, der Lauf zeigt **Success**.

## Typische Fehler
- Server fehlt → [Fehlersuche](fehlersuche-instanz-erscheint-nicht.md).
- Tag findet nichts → `Test` ist nicht `test`.
- Falsche Uhrzeit → meist gilt UTC.
