# AWS nachschlagen

Meine Nachschlagesammlung für AWS.

**Unbekannte Aufgabe?** Unten den Dienst öffnen, dann «einfach erklärt» lesen. Dort steht, was du bei welchem Satz in der Aufgabe nimmst.

**Knöpfe heissen bei dir anders?** Die meisten Anleitungen nennen die englischen Namen. In AWS oben rechts auf das Zahnrad ⚙ klicken und bei Sprache (Language) **English (US)** wählen.

<!-- dienste:start -->
## Dienst öffnen

Alle 24 Dienste der Regio-Liste (Entwurf auf skills53.ch, Stand 22.12.2026, endgültig spätestens am 22.02.2027).

**Rechnen und Container**

| Dienst | Wofür | Üben | Anleitungen |
|---|---|---|---|
| [EC2](Anleitungen/ec2/README.md) | virtuelle Server | 3 | 17 |
| [EC2 Auto Scaling](Anleitungen/auto-scaling/README.md) | Anzahl Server automatisch anpassen | 3 | 17 |
| [Elastic Load Balancing](Anleitungen/elb/README.md) | Anfragen auf mehrere Server verteilen | 2 | 16 |
| [Lambda](Anleitungen/lambda/README.md) | Code ohne Server ausführen | 4 | 20 |
| [ECS (Fargate)](Anleitungen/ecs/README.md) | Container laufen lassen | 3 | 16 |
| [ECR](Anleitungen/ecr/README.md) | Container-Images ablegen | 1 | 16 |

**Netz und Auslieferung**

| Dienst | Wofür | Üben | Anleitungen |
|---|---|---|---|
| [VPC](Anleitungen/vpc/README.md) | eigenes Netz | 2 | 17 |
| [Route 53](Anleitungen/route53/README.md) | DNS, also Namen zu Adressen | 6 | 17 |
| [CloudFront](Anleitungen/cloudfront/README.md) | Inhalte weltweit schnell ausliefern | 1 | 16 |
| [Certificate Manager (ACM)](Anleitungen/acm/README.md) | Zertifikate für HTTPS | 1 | 16 |
| [API Gateway](Anleitungen/api-gateway/README.md) | Webadresse für deine Funktion (API) | 1 | 16 |

**Daten**

| Dienst | Wofür | Üben | Anleitungen |
|---|---|---|---|
| [S3](Anleitungen/s3/README.md) | Dateien ablegen | 3 | 16 |
| [RDS](Anleitungen/rds/README.md) | Datenbank mit SQL | 1 | 16 |
| [DynamoDB](Anleitungen/dynamodb/README.md) | einfache, schnelle Tabellen | 1 | 16 |

**Abläufe und Nachrichten**

| Dienst | Wofür | Üben | Anleitungen |
|---|---|---|---|
| [Step Functions](Anleitungen/step-functions/README.md) | mehrere Schritte zu einem Ablauf verbinden | 2 | 17 |
| [EventBridge und Scheduler](Anleitungen/eventbridge/README.md) | auf Ereignisse oder Zeiten reagieren | 2 | 16 |
| [SQS](Anleitungen/sqs/README.md) | Warteschlange für Nachrichten | 1 | 16 |
| [SNS](Anleitungen/sns/README.md) | Nachrichten an viele verteilen | 2 | 16 |

**Sicherheit, Betrieb, Vorlagen**

| Dienst | Wofür | Üben | Anleitungen |
|---|---|---|---|
| [IAM](Anleitungen/iam/README.md) | wer darf was | 2 | 16 |
| [Secrets Manager](Anleitungen/secrets-manager/README.md) | Passwörter sicher ablegen | 1 | 16 |
| [Systems Manager (SSM)](Anleitungen/ssm/README.md) | Server verwalten ohne SSH | 1 | 16 |
| [CloudWatch](Anleitungen/cloudwatch/README.md) | Messwerte, Logs und Alarme | 3 | 17 |
| [CloudTrail](Anleitungen/cloudtrail/README.md) | wer hat was im Konto gemacht | 2 | 16 |
| [CloudFormation](Anleitungen/cloudformation/README.md) | alles mit einer Vorlage bauen | 1 | 16 |

<!-- dienste:end -->

## Was soll ich bauen?

- [Webserver](Anleitungen/ablaeufe/webserver.md)
- [Eigenes Netz](Anleitungen/ablaeufe/eigenes-netz.md)
- [S3 Webseite](Anleitungen/ablaeufe/s3-webseite.md)
- [Funktion S3](Anleitungen/ablaeufe/funktion-s3.md)
- [Interne Namen](Anleitungen/ablaeufe/interne-namen.md)
- [Zwei Server](Anleitungen/ablaeufe/zwei-server.md)
- [Last Alarm](Anleitungen/ablaeufe/last-alarm.md)
- [Container Webseite](Anleitungen/ablaeufe/container-webseite.md)

## Etwas geht nicht?

- [Ablauf](Anleitungen/step-functions/hilfe-ablauf.md)
- [API](Anleitungen/api-gateway/hilfe-api.md)
- [Auto Scaling](Anleitungen/auto-scaling/hilfe-server.md)
- [CloudFront](Anleitungen/cloudfront/hilfe-cloudfront.md)
- [Container](Anleitungen/ecs/hilfe-container.md)
- [DNS](Anleitungen/route53/hilfe-dns.md)
- [Funktion](Anleitungen/lambda/hilfe-funktion.md)
- [Image](Anleitungen/ecr/hilfe-image.md)
- [Loadbalancer](Anleitungen/elb/hilfe-loadbalancer.md)
- [Nachricht](Anleitungen/sns/hilfe-nachricht.md)
- [Passwort](Anleitungen/secrets-manager/hilfe-passwort.md)
- [Queue](Anleitungen/sqs/hilfe-queue.md)
- [Regel](Anleitungen/eventbridge/hilfe-regel.md)
- [SSM Server](Anleitungen/ssm/hilfe-server.md)
- [Stack](Anleitungen/cloudformation/hilfe-stack.md)
- [Startskript](Anleitungen/ec2/hilfe-startskript.md)
- [Unhealthy](Anleitungen/elb/hilfe-unhealthy.md)
- [Verbindung](Anleitungen/vpc/hilfe-verbindung.md)
- [Zertifikat](Anleitungen/acm/hilfe-zertifikat.md)

## Alles durchsuchen

| Ordner | Inhalt |
|---|---|
| [Policy/](Policy/INDEX.md) | IAM-, Trust-, Bucket- und Key-Policys sowie Lambda-Code, nach Dienst sortiert. Jedes Muster mit Vorlage und ausgefülltem Beispiel. Einstieg: `Policy/INDEX.md`, mit Ctrl+F suchen. |
| [Anleitungen/](Anleitungen/README.md) | Kurze Anleitungen nach Dienst: Klicks in der Konsole, andere Werte, Prüfen, typische Fehler, Aufräumen. |

Die Policy-Muster wurden mit KI-Unterstützung (Claude) vorbereitet und sind nicht gegen ein AWS-Konto getestet. Vor dem Einsatz gegen die verlinkte AWS-Dokumentation prüfen.
