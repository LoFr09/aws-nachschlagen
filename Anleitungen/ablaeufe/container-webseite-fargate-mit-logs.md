[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Container-Webseite auf Fargate mit Logs in CloudWatch

**Dienst:** ECS, VPC, CloudWatch · **Stichwörter:** ecs, fargate, container, webseite, öffentliches image, httpd, task definition, aufgabendefinition, einstiegspunkt, entrypoint, befehl, command, awslogs, protokollgruppe, log group, öffentliche ip, service, ohne load balancer

## Ziel

Ein Container läuft ohne eigene Server, zeigt im Internet eine Seite mit deinem Text und schreibt seine Logs nach CloudWatch.

## So hängt es zusammen

- **Cluster:** der Rahmen, in dem alles läuft.
- **Task Definition (Aufgabendefinition):** das Rezept. Image, CPU, Memory, Port, Logs.
- **Task (Aufgabe):** der laufende Container.
- **Service:** sorgt dafür, dass immer 1 Task läuft. Stirbt sie, startet er eine neue.
- **Execution Role:** damit darf ECS Images aus ECR holen und Logs schreiben.

## Schritte

1. **VPC:** VPC, Subnetz und Internet Gateway erstellen. Gateway an die VPC anfügen. Route `0.0.0.0/0` zum Gateway, Route Table dem Subnetz zuordnen.
   *Warum:* Ohne diesen Weg lädt der Container kein Image und niemand erreicht die Seite.
2. **EC2 > Sicherheitsgruppen:** in der eigenen VPC, eingehend HTTP Port 80 von `0.0.0.0/0`. Ausgehend alles offen lassen.
3. **CloudWatch > Protokollgruppen:** `/ecs/webseite` erstellen (oder den Namen aus der Aufgabe).
   *Warum zuerst:* Die Standard-Policy der Execution Role darf keine Log Group anlegen. Fehlt sie, startet die Task nicht.
4. **ECS > Cluster:** erstellen, nur Fargate.
5. **ECS > Aufgabendefinitionen:** Fargate, Linux/X86_64, 0,25 vCPU, 0,5 GB, Ausführungsrolle `ecsTaskExecutionRole`, Container-Port 80. Protokollerfassung ein. Dazu die Werte unten.
6. **ECS > Cluster > Services > Erstellen:** Starttyp Fargate, 1 gewünschte Aufgabe, eigene VPC, Subnetz und Sicherheitsgruppe, **öffentliche IP ein**.
7. **Testen:** siehe unten.

## Werte für Schritt 5

Image-URI:

```
public.ecr.aws/docker/library/httpd:latest
```

Einstiegspunkt:

```
sh,-c
```

Befehl (`MEIN-TEXT` ersetzen):

```
echo MEIN-TEXT > /usr/local/apache2/htdocs/index.html && httpd-foreground
```

*Warum:* Der Befehl schreibt zuerst die Seite und startet dann den Webserver. So brauchst du kein eigenes Image. `httpd-foreground` muss am Schluss stehen, sonst endet der Container sofort.

Protokollerfassung:

| Schlüssel | Wert |
|---|---|
| `awslogs-group` | `/ecs/webseite` |
| `awslogs-region` | `eu-central-1` |
| `awslogs-stream-prefix` | `ecs` |

## Prüfen, ob es geht

1. Service zeigt **1/1** Aufgaben, die Aufgabe steht auf «Wird ausgeführt».
2. Aufgabe öffnen, öffentliche IP kopieren, `http://IP` aufrufen. Es muss `http` sein, nicht `https`.
3. CloudWatch > Protokollgruppen > `/ecs/webseite`: ein Log Stream mit Einträgen.

```bash
curl -i http://203.0.113.10/
# erwartet: HTTP/1.1 200 OK und dein Text
```

## Typische Fehler

- Seite lädt ewig → Sicherheitsgruppe ohne Port 80 oder keine Route zum Internet Gateway.
- Task stoppt, Image kann nicht geladen werden → öffentliche IP war aus oder die Route fehlt.
- Task stoppt mit `failed to initialize logging driver` → Log Group fehlt oder ist anders geschrieben.
- Task stoppt sofort wieder → Einstiegspunkt oder Befehl falsch. In der gestoppten Aufgabe den Stoppgrund lesen.
- IP geht plötzlich nicht mehr → der Service hat eine neue Task gestartet. Neue Task heisst neue IP.
- Im Log steht `AH00558: Could not reliably determine the server's fully qualified domain name` → nur ein Hinweis, kein Fehler.

## Aufräumen

*Warum:* Eine laufende Fargate-Task kostet pro Stunde. Der Service startet gestoppte Tasks neu, darum muss zuerst der Service weg.

1. Service auf 0 Aufgaben setzen, dann löschen. Warten, bis keine Task mehr läuft.
2. Cluster löschen.
3. Aufgabendefinition deregistrieren.
4. Protokollgruppe löschen.
5. Sicherheitsgruppe löschen, dann VPC mit Subnetz und Internet Gateway.

## Mehr dazu

- [Cluster und Task Definition im Detail, mit CLI](../ecs/cluster-und-task-definition-fargate.md)
- [Service hinter Load Balancer](../ecs/service-hinter-alb-zwei-az.md)
- [Fehlersuche: Tasks stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md)
- [Policy der Execution Role](../../Policy/ecs/ecs-task-execution-role.md)
