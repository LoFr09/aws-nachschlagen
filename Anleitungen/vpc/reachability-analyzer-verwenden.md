[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Reachability Analyzer: finden, was die Verbindung blockiert

**Dienst:** VPC · **Stichwörter:** vpc, reachability analyzer, network insights, erreichbarkeit, verbindung prüfen, security group blockiert, route fehlt, nacl, eni_sg_rules_mismatch, no_route_to_destination, subnet_acl_restriction, start-network-insights-analysis

## Ziel
Der Reachability Analyzer ist wie ein Navi. Er prüft den Weg von A nach B und sagt, wo er blockiert ist. Er liest nur Einstellungen.

**Kosten:** jede Analyse kostet.

## Voraussetzungen
Quelle und Ziel liegen in derselben Region.

## Schritte in der Konsole
1. **Network Manager** → **Reachability Analyzer** → **Create and analyze path**.
2. Source type **Internet Gateways** → dein Gateway.
3. Destination type **Instances** → deine Instanz.
4. Destination port `80`, Protocol **TCP**.
5. **Create and analyze path**, kurz warten, dann die Path ID anklicken.
6. **Reachability status** lesen. Bei **Not reachable**: **Explanations** → **Details** aufklappen.
7. Fehler beheben → **Analyze path** nochmals.

## Was heisst der Code?
| Code | Tun |
|---|---|
| `ENI_SG_RULES_MISMATCH` | Regel in der Security Group fehlt |
| `SUBNET_ACL_RESTRICTION` | Network ACL blockiert |
| `NO_ROUTE_TO_DESTINATION` | Route fehlt |
| `IGW_PUBLIC_IP_ASSOCIATION_FOR_EGRESS` | Instanz hat keine öffentliche IP |
| `IGW_PRIVATE_IP_ASSOCIATION_FOR_INGRESS` | keine öffentliche IP zur privaten Adresse des Ziels |

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Instanz zu Instanz | Source type **Instances** |
| Datenbank MySQL | Port `3306` |

## Prüfen
**Reachability status** steht auf **Reachable**.

## Typische Fehler
- Reachable, aber Seite lädt nicht → das Netz stimmt. Dienst auf dem Server prüfen: [Fehlersuche](fehlersuche-instanz-nicht-erreichbar.md).
- Immer noch rot → neu analysieren, vielleicht gibt es ein zweites Problem.
- Load Balancer mit kranken Zielen → das prüft er nicht: [Health Check](../elb/health-check-einstellen-und-fehler-finden.md).

## Aufräumen
Pfad markieren → **Actions** → **Delete path**.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [Flow Logs](flow-logs-aktivieren.md) · [AWS-Codes](https://docs.aws.amazon.com/vpc/latest/reachability/explanation-codes.html)
