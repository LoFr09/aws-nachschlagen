# Session Server

**Stichwörter:** ec2, ssm, session manager, kein ssh, port 22 zu, AmazonSSMManagedInstanceCore, Zugriff, Server ist ohne SSH erreichbar (Session Manager)

## Wofür

Instanz ohne offenen Port 22 verwalten.

## Vorlage

Verwaltete Policy `AmazonSSMManagedInstanceCore` an die EC2-Rolle hängen (Trust Policy: [EC2](../rollen/ec2.md)).

## Darauf achten

Die Instanz braucht Internet (Public IP oder NAT) oder VPC Endpoints für ssm, ssmmessages und ec2messages. Nach dem Anhängen der Rolle ein paar Minuten warten.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
