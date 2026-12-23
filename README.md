# AWS nachschlagen

Meine Nachschlagesammlung für AWS.

## Was soll ich bauen?

| Aufgabe | Anleitung |
|---|---|
| Webserver auf einer Instanz, ohne SSH | [Webserver auf EC2](Anleitungen/ablaeufe/webserver-ec2-oeffentlich.md) |
| Eigenes Netz, eine Instanz öffentlich, eine privat | [VPC öffentlich und privat](Anleitungen/ablaeufe/vpc-oeffentliche-und-private-instanz.md) |
| Webseite ohne Server, mit Fehlerseite | [Statische Webseite auf S3](Anleitungen/ablaeufe/statische-webseite-s3-mit-fehlerseite.md) |
| Funktion, die Dateien ablegt | [Lambda schreibt in S3](Anleitungen/ablaeufe/lambda-schreibt-in-s3.md) |
| Interne Namen in der VPC | [Route 53 privat](Anleitungen/ablaeufe/interne-dns-namen-route53.md) |
| Last auf zwei Zonen verteilen, kranke Instanzen ersetzen | [Load Balancer mit Auto Scaling](Anleitungen/ablaeufe/load-balancer-mit-auto-scaling.md) |
| Bei hoher CPU Mail schicken und Instanz dazunehmen | [Alarm mit Mail und Skalierung](Anleitungen/ablaeufe/alarm-mit-mail-und-skalierung.md) |
| Container ohne Server, mit Logs | [Container auf Fargate](Anleitungen/ablaeufe/container-webseite-fargate-mit-logs.md) |

Etwas geht nicht? [Instanz nicht erreichbar](Anleitungen/vpc/fehlersuche-instanz-nicht-erreichbar.md) · [Load Balancer unhealthy](Anleitungen/elb/health-check-einstellen-und-fehler-finden.md) · [ECS-Tasks stoppen](Anleitungen/ecs/fehlersuche-tasks-stoppen-sofort.md)

## Alles durchsuchen

| Ordner | Inhalt |
|---|---|
| [Policy/](Policy/INDEX.md) | IAM-, Trust-, Bucket- und Key-Policys sowie Lambda-Code, nach Dienst sortiert. Jedes Muster mit Vorlage und ausgefülltem Beispiel. Einstieg: `Policy/INDEX.md`, mit Ctrl+F suchen. |
| [Anleitungen/](Anleitungen/README.md) | Schritt-für-Schritt-Anleitungen nach Dienst (Konsole und CLI, Prüfen, typische Fehler, Aufräumen). |

Die Policy-Muster wurden mit KI-Unterstützung (Claude) vorbereitet und sind nicht gegen ein AWS-Konto getestet. Vor dem Einsatz gegen die verlinkte AWS-Dokumentation prüfen.
