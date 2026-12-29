[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# User Data läuft nicht: Fehler im Startskript finden

**Dienst:** EC2 · **Stichwörter:** user data, benutzerdaten, startskript, cloud-init, cloud-init-output.log, cloud-init status, skript läuft nicht, get-console-output, system log, dnf fehlgeschlagen, base64

## Ziel
User Data ist das Startskript einer Instanz (virtueller Server). Hier findest du heraus, warum es nicht geklappt hat.

## Der Reihe nach prüfen
1. EC2 → **Instances** → Instanz markieren → **Actions** → **Instance settings** → **Edit user data**. Ist es das richtige Skript? Die erste Zeile muss `#!/bin/bash` sein.
2. **Actions** → **Monitor and troubleshoot** → **Get system log**. Nach `error` und `failed` suchen.
3. **Connect** → **Session Manager** → **Connect** ([geht nicht?](../ssm/fehlersuche-instanz-erscheint-nicht.md)). Log lesen:
```bash
sudo cloud-init status --long
sudo tail -n 50 /var/log/cloud-init-output.log
```
4. Den **ersten** Fehler im Log beheben.
5. Neue Instanz mit dem korrigierten Skript starten. User Data läuft nur beim **ersten** Start.

| Symptom | Beheben |
|---|---|
| Kein Log vom Skript | `#!/bin/bash` ganz oben, keine Leerzeile davor |
| `Curl error` oder Timeout bei `dnf` | Kein Internet: öffentliche IP oder [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md), sonst [ohne Internet](webserver-im-privaten-subnetz-ohne-internet.md) |
| `Unable to locate credentials` | [Rolle](../iam/rolle-fuer-ec2-mit-instance-profile.md) fehlt. Neue Instanz mit Rolle starten. |
| `AccessDenied` | Der Rolle fehlt ein Recht |
| Skript bleibt stehen | Es wartet auf eine Antwort: `dnf install -y` |
| `command not found` | Tippfehler, oder das Programm ist nicht installiert |

## Prüfen
Auf der neuen Instanz zeigt `sudo cloud-init status` das Wort `done`, und `curl http://localhost` zeigt deine Seite.

## Typische Fehler
- Skript geändert und neu gebootet, nichts passiert → Neue Instanz starten.
- Auf dem Server geht alles, im Browser nicht → [Security Group](security-group-webserver-ohne-ssh.md) prüfen.

## Aufräumen
Die kaputte Instanz beenden: **Instance state** → **Terminate (delete) instance**. Sie kostet sonst weiter.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) · [AWS: System-Log](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/troubleshoot-unreachable-instance.html)
