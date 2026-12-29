[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigenes Command-Dokument schreiben

**Dienst:** SSM Run Command · **Stichwörter:** ssm dokument, command document, schemaVersion 2.2, aws:runShellScript, create-document, send-command, parameter, interpolationType, wiederverwendbares skript

## Ziel
Ein Dokument ist ein gespeicherter Befehl zum Wiederverwenden. Dieses hier installiert einen Webserver. Den Titel der Seite gibst du beim Start ein.

## Voraussetzungen
Amazon-Linux-Instanz, in Systems Manager **Online**: [Session Manager](session-manager-statt-ssh.md).

## Schritte in der Konsole
1. Systems Manager → **Documents** → **Create command or session**.
2. **Name** `Firma-WebserverInstallieren`, **Document type** **Command**.
3. **Content** → **YAML**, Text unten einfügen → **Create document**.
4. **Owned by me** → Dokument öffnen → **Run command**.
5. **Titel** eintragen, Instanz wählen → **Run**.

```yaml
schemaVersion: "2.2"
description: Apache installieren und Startseite schreiben
parameters:
  Titel:
    type: String
    default: Hallo
    allowedPattern: "^[a-zA-Z0-9 _-]{1,50}$"
mainSteps:
  - action: aws:runShellScript
    name: webserver
    inputs:
      runCommand:
        - set -e
        - dnf install -y httpd
        - echo '<h1>{{ Titel }}</h1>' > /var/www/html/index.html
        - systemctl enable --now httpd
```
`allowedPattern` stehen lassen. Es verhindert, dass jemand fremde Befehle eingibt.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| andere Befehle | Zeilen unter `runCommand` |
| kein Eingabefeld | `parameters` und `{{ Titel }}` weglassen |
| nur einmal nötig | [Run Command](run-command-ausfuehren.md) ohne Dokument |
| regelmässig | [State Manager](state-manager-association.md) mit diesem Dokument |

## Prüfen
Status **Success**. Auf der Instanz zeigt `curl localhost` deinen Titel.

## Typische Fehler
- `InvalidDocumentContent` → Einrückung falsch, oder `"2.2"` ohne Anführungszeichen.
- Änderung wirkt nicht → die neue Version ist noch nicht Default-Version.
- Titel abgelehnt → nur Buchstaben ohne Umlaute, Zahlen, Leerzeichen, `_` und `-`.
- `dnf` hängt → kein Weg zu den Paketen, NAT Gateway oder S3-Endpoint fehlt.

## Aufräumen
Dokument → **Delete**. Der Webserver bleibt auf der Instanz, weg geht er mit `sudo dnf remove -y httpd`.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: Dokument anlegen](https://docs.aws.amazon.com/systems-manager/latest/userguide/create-ssm-console.html) · [AWS: Inhalt schreiben](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-creating-content.html)
