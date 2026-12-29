[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Route 53

Wofür: DNS, also Namen zu Adressen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [Route 53 einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [DNS-Einträge für eine Domain anlegen (A, CNAME, MX, TXT)](aufgaben/a-cname-mx-txt-eintragen.md) | hosted zone, a record, cname, www, mx, mailserver, priorität, txt, verifizierung, apex, zonenspitze, dig, subdomain |
| [DNS für eine Bäckerei: eigene Mailserver und Telefon](aufgaben/b-eintraege-unter-einer-subdomain.md) | subdomain, a record, ttl, cname, mx, spf, txt, srv, mailserver, telefon, sip, udp |
| [DNS für eine Arztpraxis: Mail bei einem Anbieter (SPF, DKIM, DMARC)](aufgaben/c-mail-beim-anbieter-spf-dkim-dmarc.md) | apex, zonenspitze, mx, mailanbieter, spf include, dkim, _domainkey, dmarc, _dmarc, txt, cname, leerer name |
| [DNS für ein Festival: IPv6, Wildcard, zwei Server und CAA](aufgaben/d-ipv6-wildcard-caa.md) | aaaa, ipv6, wildcard, sternchen, zwei ip adressen, caa, zertifikat, acm, keine mail, null spf, subdomain |
| [DNS-Fehlersuche beim Velokurier: sieben Fehler finden](aufgaben/e-fehler-in-dns-eintraegen-finden.md) | fehlersuche, cname falsch, mx reihenfolge, spf doppelt, softfail, srv name, ttl, datensatzname, nicht berechtigt |
| [Interne Namen in der VPC mit Route 53 (A-Record und CNAME)](../ablaeufe/interne-dns-namen-route53.md) | route 53, private hosted zone, privat gehostete zone, interner name, a record, cname, zweiter name, ttl, dig, nslookup, enablednshostnames, enablednssupport, vpc dns, nxdomain |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Route 53 einfach erklärt](einfach-erklaert.md) | route53, dns, einfach erklärt, überblick, welcher eintrag, welches routing, hosted zone, unbekannte aufgabe |
| [Alias-Record auf Load Balancer oder CloudFront setzen](alias-auf-alb-oder-cloudfront.md) | route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns |
| [DNS-Einträge eintragen, ganz einfach (A, CNAME, MX, TXT, SPF, SRV)](dns-eintraege-verstehen-und-eintragen.md) | route53, dns, a record, cname, mx, txt, spf, srv, datensatzname, datensatz erstellen, subdomain, changeresourcerecordsets, not authorized, nicht berechtigt, mail1, mail2, sip, www |
| [Domain bei einem anderen Registrar: Name Server auf Route 53 umstellen](domain-extern-registriert-nameserver-umstellen.md) | route53, registrar, domain extern, name server, nameserver umstellen, ns, zonendatei importieren, zone file, bind, dnssec, ds record, servfail, dns umzug, whois |
| [Fehlersuche: DNS-Name löst nicht auf](fehlersuche-dns-loest-nicht-auf.md) | route53, fehlersuche, dns, nxdomain, servfail, name or service not known, could not resolve host, falsche ip, alte ip, dig, nslookup, name server, private hosted zone, ttl, cache |
| [Geolocation Routing: Antwort nach Land oder Kontinent](geolocation-routing.md) | route53, geolocation, geo routing, land, kontinent, countrycode, continentcode, default record, schweiz, ch, eu, sprache, test-dns-answer, edns0, noerror ohne antwort |
| [Health Check anlegen und Failover-Routing (Primary/Secondary) einrichten](health-check-und-failover-routing.md) | route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks |
| [Hosted Zone anlegen und A-Record eintragen (öffentlich und privat)](hosted-zone-und-a-record.md) | route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns |
| [Latency Routing: Benutzer zur schnellsten Region](latency-routing.md) | route53, latency, latency routing, latenz, region, schnellste region, multi region, setidentifier, zwei regionen, alb, alias, evaluatetargethealth, invalidchangebatch |
| [Multivalue Answer: mehrere IPs, nur gesunde](multivalue-answer.md) | route53, multivalue, multivalue answer, mehrere ips, health check, dns round robin, lastverteilung ohne load balancer, multivalueanswer, setidentifier, acht records |
| [Private Hosted Zone in mehreren VPCs nutzen](private-hosted-zone-mehrere-vpcs.md) | route53, private hosted zone, privat gehostete zone, mehrere vpcs, vpc verknüpfen, associate-vpc-with-hosted-zone, anderes konto, cross account, create-vpc-association-authorization, notauthorizedexception, interner name, nxdomain |
| [DNS-Abfragen protokollieren (Query Logging)](query-logging-einschalten.md) | route53, query logging, dns log, abfragen protokollieren, cloudwatch logs, us-east-1, resource policy, resolver query logging, vpc dns log, insufficientcloudwatchlogsresourcepolicy, create-query-logging-config |
| [Resolver Endpoints: DNS zwischen VPC und Firmennetz](resolver-endpoint-inbound-outbound.md) | route53, resolver, vpc resolver, inbound endpoint, outbound endpoint, forwarding rule, hybrid dns, on-premises, firmennetz, vpn, weiterleitung, port 53, create-resolver-endpoint, create-resolver-rule |
| [Subdomain an eine eigene Hosted Zone delegieren](subdomain-an-andere-zone-delegieren.md) | route53, subdomain, delegieren, delegation, ns record, name server, eigene zone, anderes konto, dev.example.com, nxdomain, hosted zone, parent zone |
| [TTL vor einem Umzug senken](ttl-vor-umzug-senken.md) | route53, ttl, time to live, umzug, migration, dns cache, neue ip, schnell umschalten, alte ip bleibt, 300, 60, 172800, ns ttl |
| [Weighted Routing: Verkehr nach Prozent aufteilen](weighted-routing.md) | route53, weighted, weighted routing, gewichtet, gewicht, weight, setidentifier, prozent, canary, blue green, neue version testen, lastverteilung dns, invalidchangebatch, change-resource-record-sets |
| [Hosted Zone exportieren und in eine neue Zone kopieren](zone-exportieren-und-kopieren.md) | route53, export, backup, sichern, zone kopieren, zone migrieren, anderes konto, jq, list-resource-record-sets, change-batch, import, zonendatei |
