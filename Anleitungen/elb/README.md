[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Elastic Load Balancing

Wofür: Last auf mehrere Ziele verteilen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [Elastic Load Balancing einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Zwei Anwendungen hinter einem Load Balancer (nach Pfad)](aufgaben/zwei-anwendungen-ein-load-balancer.md) | pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header |
| [Load Balancer mit Auto Scaling über zwei Zonen](../ablaeufe/load-balancer-mit-auto-scaling.md) | alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Load Balancer einfach erklärt](einfach-erklaert.md) | elb, load balancer, alb, nlb, einfach erklärt, überblick, welcher load balancer, unbekannte aufgabe |
| [Access Logs des ALB nach S3 schreiben](access-logs-nach-s3.md) | access logs, zugriffsprotokoll, s3, bucket policy, logdelivery.elasticloadbalancing.amazonaws.com, access_logs.s3.enabled, Access Denied for bucket, ELBAccessLogTestFile |
| [Application Load Balancer mit Target Group und HTTP-Listener anlegen](alb-mit-target-group-anlegen.md) | alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung |
| [Deregistration Delay einstellen (Connection Draining)](deregistration-delay-einstellen.md) | deregistration delay, connection draining, draining, ziel entfernen dauert, deployment langsam, 300 sekunden, deregistration_delay.timeout_seconds, unused |
| [Fehlersuche: ALB meldet 502, 503 oder 504](fehlersuche-502-503-504.md) | 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout |
| [ALB: feste Antwort und Umleitung ohne Server](feste-antwort-und-umleitung.md) | fixed-response, feste antwort, wartungsseite, 503, redirect, umleitung, 301, 302, pfad sperren, 403, listener rule |
| [Blue/Green mit gewichteten Target Groups](gewichtete-target-groups-blue-green.md) | blue green deployment, canary, weighted target groups, gewichtung, forward config, neue version ausrollen, rollback, modify-listener, AWSALBTG |
| [Health Check der Target Group einstellen und unhealthy Ziele finden](health-check-einstellen-und-fehler-finden.md) | health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch |
| [ALB: Anfragen nach Hostname verteilen](host-regeln-anlegen.md) | host-header, host regel, host based routing, subdomain, mehrere domains, ein load balancer, listener rule, create-rule, wildcard |
| [HTTPS-Listener mit ACM-Zertifikat und Umleitung von HTTP auf HTTPS](https-listener-mit-acm-und-umleitung.md) | https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert |
| [Internen Application Load Balancer anlegen](interner-load-balancer.md) | internal load balancer, interner alb, scheme internal, private subnetze, backend, app tier, mehrschichtige architektur, nicht aus dem internet erreichbar |
| [Lambda-Funktion als Ziel hinter dem ALB](lambda-als-ziel.md) | lambda target group, target-type lambda, alb lambda, add-permission, elasticloadbalancing.amazonaws.com, 502 bad gateway, statusCode, isBase64Encoded, serverless |
| [Mehrere Zertifikate auf einem HTTPS-Listener (SNI)](mehrere-zertifikate-mit-sni.md) | sni, mehrere zertifikate, mehrere domains, https, acm, add-listener-certificates, zertifikatswarnung, NET::ERR_CERT_COMMON_NAME_INVALID, server name indication |
| [Network Load Balancer für TCP anlegen](network-load-balancer-tcp.md) | network load balancer, nlb, tcp, layer 4, feste ip, elastic ip, cross-zone, client ip, create-load-balancer type network, target group tcp |
| [ALB: Anfragen nach Pfad verteilen](pfad-regeln-anlegen.md) | path-pattern, pfad regel, path based routing, listener rule, create-rule, priority, url rewrite, /api, PriorityInUse, 404 |
| [Sticky Sessions beim ALB einschalten](sticky-sessions.md) | sticky sessions, session affinity, stickiness, cookie, AWSALB, lb_cookie, app_cookie, login verloren, warenkorb weg, modify-target-group-attributes |
