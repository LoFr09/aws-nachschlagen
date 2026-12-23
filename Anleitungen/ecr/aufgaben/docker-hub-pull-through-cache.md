[Startseite](../../../README.md) · [ECR](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Image von Docker Hub über ECR holen (Pull-Through-Cache)

**Dienst:** ECR · **Stichwörter:** pull through cache, docker hub, registry-1.docker.io, ecr-pullthroughcache, access token, secret, batchimportupstreamimage, createrepository, rate limit, traefik whoami

## Aufgabe

ECS soll ein Image von Docker Hub benutzen, es aber über das eigene ECR beziehen. ECR holt es beim ersten Mal selbst und behält eine Kopie.

## Lösung

1. **Docker Hub:** im eigenen Konto ein Access Token mit Leserecht erstellen. Docker Hub verlangt hier eine Anmeldung.
2. **ECR > Private registry > Pull through cache > Regel erstellen:** Quelle **Docker Hub**.
3. Zugangsdaten: neues Secret anlegen lassen. Der Name **muss** mit `ecr-pullthroughcache/` beginnen und das Secret muss in derselben Region und im selben Konto liegen.
4. **Präfix** wählen, z. B. `docker-hub`. Das Präfix wird der Anfang des Repository-Namens.
5. **Execution Role** der Task ergänzen, sonst scheitert der erste Abruf:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ecr:BatchImportUpstreamImage", "ecr:CreateRepository"],
      "Resource": "arn:aws:ecr:eu-central-1:111122223333:repository/docker-hub/*"
    }
  ]
}
```

6. Image-Adresse in der Task Definition:

```
111122223333.dkr.ecr.eu-central-1.amazonaws.com/docker-hub/traefik/whoami:latest
```

Aufbau: `REGISTRY/PRÄFIX/BENUTZER/IMAGE:TAG`. Bei offiziellen Images (z. B. `nginx`) steht `library` als Benutzer: `docker-hub/library/nginx:latest`.

*Verlangt die Aufgabe einen festen Namen,* nimm ihn als Präfix. Mit dem Präfix `mein-name` entsteht das Repository `mein-name/traefik/whoami`.

```bash
aws ecr create-pull-through-cache-rule --ecr-repository-prefix docker-hub \
  --upstream-registry-url registry-1.docker.io \
  --credential-arn arn:aws:secretsmanager:eu-central-1:111122223333:secret:ecr-pullthroughcache/docker-hub-AbCdEf
aws ecr validate-pull-through-cache-rule --ecr-repository-prefix docker-hub
```

## Prüfen

Nach dem ersten Abruf erscheint das Repository `docker-hub/traefik/whoami` von selbst in ECR. Vorher ist es nicht da, das ist richtig so.

## Wenn es nicht geht

- `CannotPullContainerError` → Rechte aus Schritt 5 fehlen oder Token falsch.
- Erster Abruf scheitert in einem privaten Subnetz → der erste Abruf braucht einen Weg ins Internet, auch mit VPC Endpoint.
- Secret erscheint nicht in der Auswahl → Name beginnt nicht mit `ecr-pullthroughcache/`.

## Aufräumen

Regel, Repository, Secret. Das Token in Docker Hub widerrufen.

Weiter mit: [Zwei Tasks hinter einem Load Balancer](../../ecs/aufgaben/zwei-tasks-hinter-load-balancer.md)

Quelle: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache-creating-rule.html>
