[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ELB Health Check in der Auto Scaling Group einschalten

**Dienst:** EC2 Auto Scaling · **Stichwörter:** health check type, elb health check, health-check-type ELB, grace period, unhealthy instanz ersetzen, webserver abgestürzt, selbstheilung

## Ziel
Normal ersetzt die Gruppe einen Server (Instanz) nur, wenn er selbst ausfällt. Mit dieser Einstellung auch dann, wenn nur die Webseite nicht mehr antwortet.

## Voraussetzungen
[Auto Scaling Group `web-asg`](asg-mit-launch-template-hinter-alb.md) (Server-Gruppe) mit Load Balancer und Target Group (Zielliste) `web-tg`.

## Schritte in der Konsole
1. EC2 → **Target Groups** → `web-tg` → Tab **Targets**: Alle müssen `healthy` sein. Sonst ersetzt die Gruppe gleich alles.
2. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Details**.
3. **Health checks** → **Edit**.
4. **Turn on Elastic Load Balancing health checks** ankreuzen.
5. **Health check grace period** (Schonzeit nach dem Start) `300` → **Update**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Installation dauert 10 Minuten | Schonzeit länger, z. B. `900` |
| andere Prüfseite, z. B. `/health` | [Health Check der Target Group](../elb/health-check-einstellen-und-fehler-finden.md) |
| defekte Festplatte erkennen | **Turn on Amazon EBS health checks** ankreuzen |

## Prüfen
1. Auf einem Server (**Connect** → **Session Manager**) `sudo systemctl stop httpd` eingeben.
2. Nach einigen Minuten steht im Tab **Activity** «Terminating EC2 instance», danach startet ein neuer.

## Typische Fehler
- Server werden endlos ersetzt → Häkchen wieder weg und [Ursache suchen](../elb/health-check-einstellen-und-fehler-finden.md).
- Neue Server sterben kurz nach dem Start → Schonzeit erhöhen.
- Kaputter Server bleibt → Schonzeit abwarten.
- Server ist weg, bevor du ihn ansehen kannst → Vorher auf [Standby](instanz-schutz-und-standby.md) setzen.

## Aufräumen
Häkchen bei Schritt 4 entfernen. Die Server kosten weiter, solange die Gruppe da ist.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Load Balancer und Health Checks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/attach-load-balancer-asg.html)
