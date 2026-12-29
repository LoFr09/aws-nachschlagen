[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Einstellung immer wieder herstellen (State Manager)

## Ziel
Der State Manager sorgt dafür, dass ein Zustand bleibt. Hier: Der Webserver Apache ist auf allen Test-Servern installiert und läuft. Alle 30 Minuten wird das geprüft, auch bei neuen Servern.

## Voraussetzungen
Amazon-Linux-Instanzen mit Tag (Etikett) `Umgebung` = `test`, in Systems Manager **Online**: [Session Manager](auf-den-server-ohne-ssh-session-manager.md).

## Schritte in der Konsole
1. Systems Manager → **State Manager** → **Create association**.
2. **Name** `webserver-laeuft`.
3. **Document** `AWS-RunShellScript`.
4. **Parameters** → **Commands**:
```bash
rpm -q httpd || dnf install -y httpd
systemctl enable --now httpd
```
5. **Targets**: Tags wählen, `Umgebung` = `test`.
6. **Specify schedule** → **On Schedule** → **Rate** → 30 Minuten.
7. **Create Association**. Sie läuft sofort zum ersten Mal.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| jeden Sonntag 02:00 | Cron `cron(0 2 ? * SUN *)`, Zeit in UTC |
| anderes Programm | Namen in beiden Befehlen, z. B. `nginx` |
| nur einmal | [Run Command](befehl-auf-vielen-servern-ausfuehren-run-command.md) |
| Updates nachts, mit Endzeit | [Wartungsfenster](wartung-zu-festen-zeiten-maintenance-window.md) |

## Prüfen
1. Association öffnen → **Execution history**: **Success**.
2. Auf dem Server `sudo systemctl stop httpd`, dann in der Association **Apply association now**. Kurz danach zeigt `systemctl is-active httpd` wieder `active`.

## Typische Fehler
- Kein Lauf zu sehen → kein Server trägt das Tag. `Test` ist nicht `test`.
- `InvalidSchedule` → kürzer als 30 Minuten geht nicht.
- Falsche Uhrzeit → UTC, nicht Schweizer Zeit.
- **Failed** → unter **Execution history** den Lauf öffnen und die Ausgabe lesen.

## Aufräumen
Association löschen. Apache bleibt auf den Servern installiert.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: Association anlegen](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-associations-creating.html) · [AWS: Cron und Rate](https://docs.aws.amazon.com/systems-manager/latest/userguide/reference-cron-and-rate-expressions.html)

---

**Dienst:** SSM State Manager · **Stichwörter:** association, state manager, regelmässig ausführen, zeitplan, create-association, cron, rate, tag target, soll-zustand, AWS-RunShellScript, start-associations-once
