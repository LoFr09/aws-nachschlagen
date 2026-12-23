[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Befehl mit Run Command auf Instanzen ausführen

**Dienst:** SSM · **Stichwörter:** run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh

## Ziel
Einen Shell-Befehl auf einer oder mehreren Instanzen ausführen, ohne dich anzumelden, und die Ausgabe ansehen. Gut für Prüfungen und kleine Änderungen auf vielen Instanzen gleichzeitig.

## Voraussetzungen
- Instanz ist bei SSM `Online`: [session-manager-statt-ssh.md](session-manager-statt-ssh.md) (gleiche Voraussetzungen: Agent, Rolle, Port 443 ausgehend)

## Schritte in der Konsole
1. Systems Manager → **Run Command** → **Run command**.
2. **Command document:** `AWS-RunShellScript` suchen und wählen.
3. **Command parameters** → **Commands:** z. B.
   ```
   hostname
   systemctl is-active httpd
   ```
4. **Target selection:** Instanzen von Hand wählen oder über Tags (z. B. `Name` = `web-asg`).
5. Unter **Output options** kann S3 oder CloudWatch Logs aktiviert werden. Für kurze Ausgaben nicht nötig.
6. **Run**. Danach in der Liste die Instanz wählen → **View output**.

## Schritte mit der CLI
```bash
# Auf einer Instanz
CMD_ID=$(aws ssm send-command \
  --instance-ids "$INSTANCE_ID" \
  --document-name "AWS-RunShellScript" \
  --comment "Webserver pruefen" \
  --parameters 'commands=["hostname","systemctl is-active httpd","curl -s localhost | head -5"]' \
  --query Command.CommandId --output text)

# Warten, bis der Befehl fertig ist, dann Ergebnis abholen
aws ssm wait command-executed --command-id "$CMD_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$CMD_ID" --instance-id "$INSTANCE_ID" \
  --query '[Status,ResponseCode,StandardOutputContent,StandardErrorContent]' --output text

# Auf allen Instanzen mit einem Tag
CMD_ID=$(aws ssm send-command \
  --targets "Key=tag:Name,Values=web-asg" \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["cat /var/www/html/index.html"]' \
  --query Command.CommandId --output text)

# Ergebnis pro Instanz
aws ssm list-command-invocations --command-id "$CMD_ID" --details \
  --query 'CommandInvocations[].[InstanceId,Status,CommandPlugins[0].Output]' --output text
```

## Prüfen, ob es geht
`get-command-invocation` zeigt `Success`, `ResponseCode` = `0` und die erwartete Ausgabe, z. B. `active` für httpd.

## Typische Fehler
- Instanz nicht als Ziel wählbar → nicht bei SSM angemeldet → [session-manager-statt-ssh.md](session-manager-statt-ssh.md) durchgehen.
- `get-command-invocation` meldet direkt nach dem Senden einen Fehler oder `Pending` → zu früh abgefragt → kurz warten und noch einmal.
- Status `Failed`, `ResponseCode` ungleich 0 → der Befehl selbst ist gescheitert → `StandardErrorContent` lesen.
- Befehl braucht Root → Run Command läuft bereits als root, `sudo` ist nicht nötig.
- Kein Treffer über Tags → Tag-Schlüssel mit `tag:` schreiben (`Key=tag:Name`), Gross-/Kleinschreibung des Werts prüfen.
- Lange Ausgabe abgeschnitten → in der Konsole Ausgabe nach S3 oder CloudWatch Logs schicken.

## Aufräumen
Nichts. Run Command legt keine Ressourcen an.

## Passende Policys
- [../../Policy/secrets-ssm-kms/ssm-run-command.md](../../Policy/secrets-ssm-kms/ssm-run-command.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
