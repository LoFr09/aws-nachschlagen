[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Befehl auf vielen Servern ausführen (Run Command)

## Ziel
Du führst einen Befehl auf einem oder vielen Servern gleichzeitig aus, ohne dich anzumelden.

## Voraussetzungen
Die Instanzen sind in Systems Manager **Online**: [Session Manager](auf-den-server-ohne-ssh-session-manager.md).

## Schritte in der Konsole
1. Systems Manager → **Run Command** → **Run command**.
2. **Command document** (fertige Vorlage) → `AWS-RunShellScript` suchen und wählen.
3. **Command parameters** → **Commands**, pro Zeile ein Befehl:
```bash
hostname
systemctl is-active httpd
```
4. **Target selection**: Instanzen von Hand wählen.
5. **Run**.
6. Instanz in der Liste wählen → **View output**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| alle Server mit Tag `Name=web-asg` | bei Schritt 4 Tags wählen, `Name` = `web-asg` |
| Windows | Vorlage `AWS-RunPowerShellScript` |
| Ausgabe speichern | **Output options** → S3 oder CloudWatch Logs |
| nicht alle gleichzeitig | **Rate control** → **Concurrency** `1` |
| regelmässig | [State Manager](einstellung-immer-wieder-herstellen-state-manager.md) |
| eigene Vorlage | [Command-Dokument](eigenen-befehl-als-vorlage-speichern-dokument.md) |

## Prüfen
Status **Success**, und die Ausgabe zeigt den Namen des Servers und `active`.

## Typische Fehler
- Instanz nicht wählbar → [Fehlersuche](hilfe-server-erscheint-nicht-in-der-liste.md).
- **Failed** → der Befehl selbst ist gescheitert. Fehlertext unter **View output** lesen.
- Kein Server gefunden → Tag genau gleich schreiben, `Web` ist nicht `web`.
- Ausgabe abgeschnitten → nach S3 schreiben. Die Rolle der Instanz braucht dafür `s3:PutObject`.

`sudo` brauchst du nicht, die Befehle laufen schon als Admin.

## Aufräumen
Nichts. Der Befehl legt in AWS nichts an.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [Policy: Run Command](../../Policy/secrets-ssm-kms/darf-befehle-auf-servern-ausfuehren-run-command.md) · [AWS: Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/running-commands-console.html)

---

**Dienst:** SSM · **Stichwörter:** run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh
