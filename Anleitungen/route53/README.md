[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Route 53

Wofür: DNS, also Namen zu Adressen.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [DNS-Einträge für eine Domain anlegen (A, CNAME, MX, TXT)](aufgaben/a-cname-mx-txt-eintragen.md) | hosted zone, a record, cname, www, mx, mailserver, priorität, txt, verifizierung, apex, zonenspitze, dig, subdomain |
| [Interne Namen in der VPC mit Route 53 (A-Record und CNAME)](../ablaeufe/interne-dns-namen-route53.md) | route 53, private hosted zone, privat gehostete zone, interner name, a record, cname, zweiter name, ttl, dig, nslookup, enablednshostnames, enablednssupport, vpc dns, nxdomain |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Alias-Record auf Load Balancer oder CloudFront setzen](alias-auf-alb-oder-cloudfront.md) | route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns |
| [Health Check anlegen und Failover-Routing (Primary/Secondary) einrichten](health-check-und-failover-routing.md) | route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks |
| [Hosted Zone anlegen und A-Record eintragen (öffentlich und privat)](hosted-zone-und-a-record.md) | route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns |
