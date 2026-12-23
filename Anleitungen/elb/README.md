[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Elastic Load Balancing

Wofür: Last auf mehrere Ziele verteilen.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Zwei Anwendungen hinter einem Load Balancer (nach Pfad)](aufgaben/zwei-anwendungen-ein-load-balancer.md) | pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header |
| [Load Balancer mit Auto Scaling über zwei Zonen](../ablaeufe/load-balancer-mit-auto-scaling.md) | alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Application Load Balancer mit Target Group und HTTP-Listener anlegen](alb-mit-target-group-anlegen.md) | alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung |
| [Health Check der Target Group einstellen und unhealthy Ziele finden](health-check-einstellen-und-fehler-finden.md) | health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch |
| [HTTPS-Listener mit ACM-Zertifikat und Umleitung von HTTP auf HTTPS](https-listener-mit-acm-und-umleitung.md) | https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert |
