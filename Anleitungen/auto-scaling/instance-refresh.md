[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instance Refresh: laufende Instanzen auf neue Launch-Template-Version bringen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen

## Ziel
Eine neue Version der Server-Vorlage (Launch Template) ändert laufende Server nicht. Ein Instance Refresh ersetzt sie nacheinander, und die Webseite bleibt erreichbar.

## Voraussetzungen
- [Auto Scaling Group `web-asg`](asg-mit-launch-template-hinter-alb.md) (Server-Gruppe), am besten mit 2 oder mehr Servern
- [Neue Version des Launch Templates](../ec2/launch-template-anlegen.md)

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Instance refresh** → **Start instance refresh**.
2. **Instance replacement method:** **Launch before terminating**. So startet zuerst der neue Server.
3. **Instance warmup** (Aufwärmzeit): `120`.
4. **Enable skip matching** eingeschaltet lassen. Passende Server bleiben dann stehen.
5. **Desired configuration** → **Update launch template** ankreuzen → neue Version wählen.
6. **Start instance refresh**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nie mehr Server als jetzt | **Terminate and launch**, **Min** `50` (Prozent gesunde Server) |
| alle Server ersetzen, auch gleiche | Skip matching ausschalten |
| bei Fehler automatisch zurück | **Rollback settings** einschalten. Geht nur mit fester Versionsnummer, nicht mit `$Latest`. |
| zuerst nur 10 % der Besucher | [Blue/Green](../elb/gewichtete-target-groups-blue-green.md) |

## Prüfen
1. Tab **Instance refresh**: `Successful`, 100 %.
2. Die Webseite zeigt den neuen Inhalt.

## Typische Fehler
- Es wird nichts ersetzt → Bei Schritt 5 die neue Version wählen.
- Refresh hängt oder scheitert → Neue Server werden nicht gesund. Startskript und [Health Check](../elb/health-check-einstellen-und-fehler-finden.md) prüfen.
- Es läuft schon einer → Warten oder **Actions** → **Cancel**.

## Aufräumen
Nichts angelegt. Die Server kosten weiter wie vorher.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [Version wechseln](launch-template-version-wechseln.md) · [AWS: Instance Refresh starten](https://docs.aws.amazon.com/autoscaling/ec2/userguide/start-instance-refresh.html)
