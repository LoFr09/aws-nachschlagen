[Startseite](../../../README.md) · [ECR](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Image von Docker Hub über ECR holen (Pull-Through-Cache)

**Dienst:** ECR · **Stichwörter:** pull through cache, docker hub, registry-1.docker.io, ecr-pullthroughcache, access token, secret, batchimportupstreamimage, createrepository, rate limit, traefik whoami

## Aufgabe

ECS soll ein Image (Programm-Paket) von Docker Hub benutzen, es aber über das eigene ECR holen. ECR lädt es beim ersten Mal selbst und behält eine Kopie.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. **Docker Hub:** im eigenen Konto ein Access Token (Ersatz-Passwort) mit Leserecht erstellen.
2. **ECR → Private registry → Pull through cache → Add rule:** Quelle **Docker Hub**.
3. **Create an AWS secret:** Name, E-Mail und Token eintragen. Ein eigenes Secret muss mit `ecr-pullthroughcache/` beginnen und in derselben Region und im selben Konto liegen.
4. **Präfix** `docker-hub` → **Create**. So beginnt später der Repository-Name.
5. **IAM:** Dieses Recht an die **Execution Role** des Tasks hängen, sonst scheitert der erste Abruf:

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

6. **Task Definition:** diese Image-Adresse eintragen:

```
111122223333.dkr.ecr.eu-central-1.amazonaws.com/docker-hub/traefik/whoami:latest
```

- Offizielle Images wie `nginx` brauchen `library`: `docker-hub/library/nginx:latest`.
- Verlangt die Aufgabe einen festen Namen, nimm ihn als Präfix.
- ECR Public, Kubernetes und Quay brauchen kein Token.

</details>

## Prüfen

Nach dem ersten Abruf erscheint `docker-hub/traefik/whoami` von selbst in ECR. Vorher fehlt es, das ist richtig.

## Wenn es nicht geht

- `CannotPullContainerError` → Recht aus Schritt 5 fehlt oder Token ist falsch.
- Privates Subnetz → der erste Abruf braucht einen Weg ins Internet, auch mit VPC Endpoint.
- Secret nicht auswählbar → Name beginnt nicht mit `ecr-pullthroughcache/`.

## Aufräumen

Regel, Repository und Secret löschen. Das Token in Docker Hub widerrufen. Secret und Images kosten laufend.

Weiter mit: [Zwei Tasks hinter einem Load Balancer](../../ecs/aufgaben/zwei-tasks-hinter-load-balancer.md)

Quelle: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache-creating-rule.html>
