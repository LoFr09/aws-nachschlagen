[Startseite](../../../README.md) · [Elastic Load Balancing](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Zwei Anwendungen hinter einem Load Balancer (nach Pfad)

**Dienst:** Elastic Load Balancing · **Stichwörter:** pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header

## Aufgabe

Unter einer Adresse laufen zwei Anwendungen. `/api/...` geht an die Gruppe `api`, alles andere an die Gruppe `web`.

## Lösung

1. **Zwei Target Groups:** `web` und `api`, je mit eigenem Health Check.
2. **ALB** mit Listener 80, **Standardaktion** an `web`.
3. **Listener > Regel hinzufügen:** Bedingung **Pfad** ist `/api/*`, weiterleiten an `api`, Priorität `10`.

```bash
aws elbv2 create-rule --listener-arn LISTENER-ARN --priority 10 \
  --conditions Field=path-pattern,Values='/api/*' \
  --actions Type=forward,TargetGroupArn=TG-API-ARN
```

- Kleinere Zahl wird zuerst geprüft. Die Standardaktion kommt immer zuletzt.
- `/api/*` trifft **nicht** auf `/api` ohne Schrägstrich zu. Dafür beide Werte eintragen.
- Der Load Balancer schneidet den Pfad **nicht** ab. Die Anwendung bekommt `/api/test`, nicht `/test`.

## Prüfen

```bash
curl http://DNS-NAME-DES-LB/           # Antwort von web
curl http://DNS-NAME-DES-LB/api/test   # Antwort von api
```

## Wenn es nicht geht

- `404` unter `/api` → die Anwendung kennt den Pfad mit `/api` davor nicht. Auf einem Webserver den Ordner `/var/www/html/api/` anlegen.
- Alles landet bei `web` → Muster oder Priorität prüfen.
- `503` nur unter `/api` → die Gruppe `api` hat keine gesunden Ziele.

## Aufräumen

Regel, Listener, Load Balancer, Target Groups.
