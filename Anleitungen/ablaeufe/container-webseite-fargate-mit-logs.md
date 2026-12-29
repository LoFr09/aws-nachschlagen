[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Container-Webseite auf Fargate mit Logs in CloudWatch

**Dienst:** ECS, VPC, CloudWatch · **Stichwörter:** ecs, fargate, container, webseite, öffentliches image, httpd, task definition, aufgabendefinition, einstiegspunkt, entrypoint, befehl, command, awslogs, protokollgruppe, log group, öffentliche ip, service, ohne load balancer

## Ziel
Ein Container (fertig verpacktes Programm) zeigt im Internet eine Seite mit deinem Text. Fargate startet ihn ohne eigene Server. Seine Logs landen in CloudWatch.

## Wörter
| Wort | Heisst |
|---|---|
| Cluster | der Rahmen für alles |
| Aufgabendefinition (Task Definition) | das Rezept: Image, CPU, Port, Logs |
| Aufgabe (Task) | der laufende Container |
| Service | startet eine neue Aufgabe, wenn eine stirbt |

## Schritte
1. **VPC:** VPC, Subnetz und Internet Gateway erstellen. Gateway anfügen, Route `0.0.0.0/0` zum Gateway, Route Table dem Subnetz zuordnen.
2. **EC2 > Sicherheitsgruppen:** in dieser VPC, eingehend HTTP Port 80 von `0.0.0.0/0`. Ausgehend alles offen lassen.
3. **CloudWatch > Protokollgruppen:** `/ecs/webseite` erstellen. Fehlt sie, startet die Aufgabe nicht.
4. **ECS > Cluster:** erstellen, nur Fargate.
5. **ECS > Aufgabendefinitionen:** Fargate, Linux/X86_64, 0,25 vCPU, 0,5 GB, Ausführungsrolle `ecsTaskExecutionRole`, Container-Port 80, Protokollerfassung ein. Werte unten eintragen.
6. **ECS > Cluster > Services > Erstellen:** Fargate, 1 gewünschte Aufgabe, deine VPC, Subnetz und Sicherheitsgruppe, **öffentliche IP ein**.

**Werte für Schritt 5**

| Feld | Wert |
|---|---|
| Image-URI | `public.ecr.aws/docker/library/httpd:latest` |
| Einstiegspunkt | `sh,-c` |
| `awslogs-group` | `/ecs/webseite` |
| `awslogs-region` | `eu-central-1` |
| `awslogs-stream-prefix` | `ecs` |

Befehl (`MEIN-TEXT` ersetzen):
```
echo MEIN-TEXT > /usr/local/apache2/htdocs/index.html && httpd-foreground
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| eigenes Image | Image-URI aus [ECR](../ecr/repository-anlegen-image-pushen.md), Einstiegspunkt und Befehl leer |
| zwei Kopien und feste Adresse | [Service hinter Load Balancer](../ecs/service-hinter-alb-zwei-az.md) |

## Prüfen
1. Service zeigt **1/1** Aufgaben.
2. Aufgabe öffnen, öffentliche IP kopieren, `http://IP` zeigt deinen Text.
3. Protokollgruppe `/ecs/webseite` hat Einträge.

## Typische Fehler
- Seite lädt ewig → Port 80 oder Route fehlt. Auch prüfen: `http`, nicht `https`.
- Image wird nicht geladen → öffentliche IP war aus oder die Route fehlt.
- `failed to initialize logging driver` → Protokollgruppe fehlt oder heisst anders.
- Stoppt sofort → Einstiegspunkt oder Befehl falsch. Stoppgrund in der gestoppten Aufgabe lesen.

Eine neue Aufgabe hat eine neue IP.

## Aufräumen
Service auf 0 setzen und löschen (er kostet laufend). Dann Cluster, Aufgabendefinition, Protokollgruppe, Sicherheitsgruppe, VPC.

## Mehr dazu
[Aufgaben stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md) · [Aufgabendefinition im Detail](../ecs/cluster-und-task-definition-fargate.md) · [Policy der Ausführungsrolle](../../Policy/ecs/ecs-task-execution-role.md)
