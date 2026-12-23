[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# User Data läuft nicht: Fehler im Startskript finden

**Dienst:** EC2 · **Stichwörter:** user data, benutzerdaten, startskript, cloud-init, cloud-init-output.log, cloud-init status, skript läuft nicht, get-console-output, system log, dnf fehlgeschlagen, base64

## Ziel
Herausfinden, warum das User-Data-Skript (Startskript) nicht funktioniert hat, und es korrigiert neu laufen lassen.

## Voraussetzungen
- Eine Instanz mit User Data, Name-Tag `web-1`: [webserver-mit-user-data-und-imdsv2.md](webserver-mit-user-data-und-imdsv2.md)
- Zugang über Session Manager (Rolle mit `AmazonSSMManagedInstanceCore`): [../ssm/session-manager-statt-ssh.md](../ssm/session-manager-statt-ssh.md). Ohne Zugang gehen nur Schritt 1 und 2.

## Schritte in der Konsole
1. EC2 → **Instances** → `web-1` → **Actions** → **Instance settings** → **Edit user data**. Steht das richtige Skript da und beginnt es mit `#!/bin/bash`?
2. **Actions** → **Monitor and troubleshoot** → **Get system log**. Nach `cloud-init` und `error` suchen.
3. **Connect** → **Session Manager** → **Connect**.
4. Auf der Instanz das Log lesen:
   ```bash
   sudo cloud-init status --long
   sudo tail -n 50 /var/log/cloud-init-output.log
   ```
5. Den **ersten** Fehler im Log beheben.
6. Neue Instanz mit dem korrigierten Skript [starten](webserver-mit-user-data-und-imdsv2.md). User Data läuft nur beim **ersten** Start.

## Schritte mit der CLI
```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=web-1 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

# 1. Welches Skript hat die Instanz wirklich bekommen?
aws ec2 describe-instance-attribute --instance-id "$INSTANCE_ID" --attribute userData \
  --query UserData.Value --output text | base64 -d

# 2. System-Log ohne Anmeldung lesen
aws ec2 get-console-output --instance-id "$INSTANCE_ID" --latest --query Output --output text | tail -n 60

# 3. Log auf der Instanz über Run Command lesen
CMD_ID=$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["cloud-init status","tail -n 50 /var/log/cloud-init-output.log"]' \
  --query Command.CommandId --output text)
aws ssm wait command-executed --command-id "$CMD_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$CMD_ID" --instance-id "$INSTANCE_ID" \
  --query StandardOutputContent --output text
```
Dann Schritt 5 und 6 von oben.

## Prüfen, ob es geht
Auf der neuen Instanz:
```bash
sudo cloud-init status
systemctl is-active httpd
curl -s http://localhost
```
Erwartet: `status: done`, `active` und deine Startseite.

## Typische Fehler
- Skript lief gar nicht → erste Zeile muss `#!/bin/bash` sein, ohne Leerzeile davor.
- `Curl error` oder Timeout bei `dnf` → kein Internet, öffentliche IP oder [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md) geben.
- `Unable to locate credentials` → Rolle anhängen, neue Instanz starten.
- Skript bleibt hängen → es wartet auf eine Eingabe, `dnf install -y` statt `dnf install`.
- User Data geändert, nichts passiert → neue Instanz starten.

## Aufräumen
Die kaputte Instanz beenden, wenn die neue läuft:
```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
```

## Mehr dazu
- [AWS: User Data bei EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [AWS: Konsolen-Log einer Instanz](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/troubleshoot-unreachable-instance.html)
- [Webserver im privaten Subnetz ohne Internet](webserver-im-privaten-subnetz-ohne-internet.md)

