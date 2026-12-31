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
| [Lambda](Anleitungen/lambda/README.md) | Code ohne Server ausführen | 4 | 19 |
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

- [Webserver starten, den alle sehen (EC2)](Anleitungen/ablaeufe/webserver-starten-den-alle-sehen-ec2.md)
- [Eigenes Netz mit öffentlichem und privatem Server (VPC)](Anleitungen/ablaeufe/eigenes-netz-mit-oeffentlichem-und-privatem-server-vpc.md)
- [Einfache Webseite ohne Server (S3)](Anleitungen/ablaeufe/einfache-webseite-ohne-server-s3.md)
- [Funktion speichert Dateien in S3 (Lambda)](Anleitungen/ablaeufe/funktion-speichert-dateien-in-s3-lambda.md)
- [Eigene Namen nur im internen Netz (Route 53)](Anleitungen/ablaeufe/eigene-namen-nur-im-internen-netz-route-53.md)
- [Zwei Server mit Load Balancer, kaputte werden ersetzt](Anleitungen/ablaeufe/zwei-server-mit-load-balancer-kaputte-werden-ersetzt.md)
- [Bei viel Last: Mail schicken und Server dazunehmen](Anleitungen/ablaeufe/bei-viel-last-mail-schicken-und-server-dazunehmen.md)
- [Webseite im Container laufen lassen (Fargate)](Anleitungen/ablaeufe/webseite-im-container-laufen-lassen-fargate.md)

## Etwas geht nicht?

- [API meldet 403, 500 oder 502](Anleitungen/api-gateway/hilfe-api-meldet-403-500-oder-502.md)
- [Ablauf ist fehlgeschlagen](Anleitungen/step-functions/hilfe-ablauf-ist-fehlgeschlagen.md)
- [CloudFront meldet 403, 502 oder 504](Anleitungen/cloudfront/hilfe-cloudfront-meldet-403-502-oder-504.md)
- [Container stoppt sofort wieder](Anleitungen/ecs/hilfe-container-stoppt-sofort-wieder.md)
- [Es starten keine Server](Anleitungen/auto-scaling/hilfe-es-starten-keine-server.md)
- [Funktion gibt einen Fehler (Lambda)](Anleitungen/lambda/hilfe-funktion-gibt-einen-fehler.md)
- [Image hochladen oder holen geht nicht](Anleitungen/ecr/hilfe-image-hochladen-oder-holen-geht-nicht.md)
- [Load Balancer meldet 502, 503 oder 504](Anleitungen/elb/hilfe-load-balancer-meldet-502-503-oder-504.md)
- [Mail oder Nachricht kommt nicht an](Anleitungen/sns/hilfe-mail-oder-nachricht-kommt-nicht-an.md)
- [Nachrichten fehlen oder kommen doppelt](Anleitungen/sqs/hilfe-nachrichten-fehlen-oder-kommen-doppelt.md)
- [Name wird nicht gefunden](Anleitungen/route53/hilfe-name-wird-nicht-gefunden.md)
- [Passwort lässt sich nicht lesen](Anleitungen/secrets-manager/hilfe-passwort-laesst-sich-nicht-lesen.md)
- [Regel startet nicht](Anleitungen/eventbridge/hilfe-regel-startet-nicht.md)
- [Server erscheint nicht in der Liste](Anleitungen/ssm/hilfe-server-erscheint-nicht-in-der-liste.md)
- [Server ist nicht erreichbar](Anleitungen/vpc/hilfe-server-ist-nicht-erreichbar.md)
- [Server ist unhealthy (Health Check)](Anleitungen/elb/hilfe-server-ist-unhealthy-health-check.md)
- [Stack schlägt fehl (Rollback)](Anleitungen/cloudformation/hilfe-stack-schlaegt-fehl-rollback.md)
- [Startskript läuft nicht (User Data)](Anleitungen/ec2/hilfe-startskript-laeuft-nicht-user-data.md)
- [Zertifikat wird nicht fertig (Pending validation)](Anleitungen/acm/hilfe-zertifikat-wird-nicht-fertig-pending-validation.md)

## Alles durchsuchen

| Ordner | Inhalt |
|---|---|
| [Policy/](Policy/INDEX.md) | IAM-, Trust-, Bucket- und Key-Policys sowie Lambda-Code, nach Dienst sortiert. Jedes Muster mit Vorlage und ausgefülltem Beispiel. Einstieg: `Policy/INDEX.md`, mit Ctrl+F suchen. |
| [Anleitungen/](Anleitungen/README.md) | Kurze Anleitungen nach Dienst: Klicks in der Konsole, andere Werte, Prüfen, typische Fehler, Aufräumen. |

Die Policy-Muster wurden mit KI-Unterstützung (Claude) vorbereitet und sind nicht gegen ein AWS-Konto getestet. Vor dem Einsatz gegen die verlinkte AWS-Dokumentation prüfen.
