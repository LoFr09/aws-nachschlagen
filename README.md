# AWS nachschlagen

Meine Nachschlagesammlung für AWS.

**Unbekannte Aufgabe?** Unten den Dienst öffnen, dann «einfach erklärt» lesen. Dort steht, was du bei welchem Satz in der Aufgabe nimmst.

<!-- dienste:start -->
## Dienst öffnen

Alle 24 Dienste der Regio-Liste (Entwurf auf skills53.ch, Stand 22.12.2026, endgültig spätestens am 22.02.2027).

**Rechnen und Container**

| Dienst | Wofür | Aufgaben | Anleitungen |
|---|---|---|---|
| [EC2](Anleitungen/ec2/README.md) | virtuelle Server | 3 | 17 |
| [EC2 Auto Scaling](Anleitungen/auto-scaling/README.md) | Anzahl Server automatisch anpassen | 3 | 17 |
| [Elastic Load Balancing](Anleitungen/elb/README.md) | Last auf mehrere Ziele verteilen | 2 | 16 |
| [Lambda](Anleitungen/lambda/README.md) | Code ohne Server ausführen | 4 | 18 |
| [ECS (Fargate)](Anleitungen/ecs/README.md) | Container laufen lassen | 3 | 16 |
| [ECR](Anleitungen/ecr/README.md) | Container-Images ablegen | 1 | 16 |

**Netz und Auslieferung**

| Dienst | Wofür | Aufgaben | Anleitungen |
|---|---|---|---|
| [VPC](Anleitungen/vpc/README.md) | eigenes Netz | 2 | 17 |
| [Route 53](Anleitungen/route53/README.md) | DNS, also Namen zu Adressen | 6 | 17 |
| [CloudFront](Anleitungen/cloudfront/README.md) | Inhalte weltweit schnell ausliefern | 1 | 16 |
| [Certificate Manager (ACM)](Anleitungen/acm/README.md) | Zertifikate für HTTPS | 1 | 16 |
| [API Gateway](Anleitungen/api-gateway/README.md) | HTTP-Schnittstelle vor Lambda | 1 | 16 |

**Daten**

| Dienst | Wofür | Aufgaben | Anleitungen |
|---|---|---|---|
| [S3](Anleitungen/s3/README.md) | Dateien ablegen | 3 | 16 |
| [RDS](Anleitungen/rds/README.md) | relationale Datenbank | 1 | 16 |
| [DynamoDB](Anleitungen/dynamodb/README.md) | NoSQL-Tabellen | 1 | 16 |

**Abläufe und Nachrichten**

| Dienst | Wofür | Aufgaben | Anleitungen |
|---|---|---|---|
| [Step Functions](Anleitungen/step-functions/README.md) | mehrere Schritte zu einem Ablauf verbinden | 2 | 16 |
| [EventBridge und Scheduler](Anleitungen/eventbridge/README.md) | auf Ereignisse oder Zeiten reagieren | 2 | 16 |
| [SQS](Anleitungen/sqs/README.md) | Warteschlange für Nachrichten | 1 | 16 |
| [SNS](Anleitungen/sns/README.md) | Nachrichten an viele verteilen | 2 | 16 |

**Sicherheit, Betrieb, Vorlagen**

| Dienst | Wofür | Aufgaben | Anleitungen |
|---|---|---|---|
| [IAM](Anleitungen/iam/README.md) | wer darf was | 2 | 16 |
| [Secrets Manager](Anleitungen/secrets-manager/README.md) | Passwörter sicher ablegen | 1 | 16 |
| [Systems Manager (SSM)](Anleitungen/ssm/README.md) | Server verwalten ohne SSH | 1 | 16 |
| [CloudWatch](Anleitungen/cloudwatch/README.md) | Metriken, Logs und Alarme | 3 | 16 |
| [CloudTrail](Anleitungen/cloudtrail/README.md) | wer hat was im Konto gemacht | 2 | 16 |
| [CloudFormation](Anleitungen/cloudformation/README.md) | Infrastruktur als Vorlage | 1 | 16 |

<!-- dienste:end -->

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
| [Anleitungen/](Anleitungen/README.md) | Kurze Anleitungen nach Dienst: Klicks in der Konsole, andere Werte, Prüfen, typische Fehler, Aufräumen. |

Die Policy-Muster wurden mit KI-Unterstützung (Claude) vorbereitet und sind nicht gegen ein AWS-Konto getestet. Vor dem Einsatz gegen die verlinkte AWS-Dokumentation prüfen.
