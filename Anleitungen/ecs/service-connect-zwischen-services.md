[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service Connect: ein Service ruft den anderen per Name auf

**Dienst:** ECS · **Stichwörter:** ecs, service connect, service discovery, namespace, cloud map, clientAliases, portName, dnsName, microservices, interner aufruf, bad address, could not resolve host

## Ziel
Service `aufrufer` erreicht Service `web` über `http://web`, ohne Load Balancer.

## Voraussetzungen
[Zwei Task Definitions](cluster-und-task-definition-fargate.md) (Rezepte für Container), [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)

## Schritte in der Konsole
1. Task Definition von `web` öffnen → **Create new revision**. Das Port Mapping (Container port `80`) braucht einen Namen: `web` → **Create**.
2. EC2 → **Security Groups** → `connect-sg` anlegen, danach Inbound **HTTP** (80) von `connect-sg` ergänzen.
3. ECS → **Create cluster** → `connect-cluster`, **Service Connect defaults** → Default namespace (gemeinsamer Namensraum) `intern` → **Create**.
4. Service `web` anlegen, mit `connect-sg`.
5. **Service Connect** → **Turn on Service Connect** → **Client and server**.
6. Port alias `web`, DNS `web`, Port `80` → **Create**.
7. Wenn `web` läuft: Service `aufrufer` anlegen, mit `connect-sg` → **Turn on Service Connect** → **Client side only** → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Name `api`, Port 8080 | DNS `api`, Port und Regel `8080` |
| Aufruf aus dem Internet | [Load Balancer](service-hinter-alb-zwei-az.md) |
| «Service Discovery» | **Service discovery** → **Use service discovery** |

## Prüfen
Im `aufrufer` eine [Shell öffnen](ecs-exec-shell-im-container.md), `wget -qO- http://web` eingeben: Seite erscheint.

## Typische Fehler
- `bad address 'web'` → `aufrufer` startete zuerst. **Update service** → **Force new deployment**.
- Name unbekannt in einem einzelnen Task → geht nur in Services.
- Kein Port auswählbar → Name aus Schritt 1 fehlt.
- Timeout → Schritt 2 prüfen.

## Aufräumen
Beide Services, Cluster, dann in AWS Cloud Map den Namespace `intern` (zuerst seine Services), `connect-sg`.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [AWS: Bestandteile](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-connect-concepts-deploy.html) · [AWS: Beispiel](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-service-connect.html)
