[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Reachability Analyzer: finden, was die Verbindung blockiert

**Dienst:** VPC · **Stichwörter:** vpc, reachability analyzer, network insights, erreichbarkeit, verbindung prüfen, security group blockiert, route fehlt, nacl, eni_sg_rules_mismatch, no_route_to_destination, subnet_acl_restriction, start-network-insights-analysis

## Ziel
AWS prüft den Weg von A nach B anhand der Konfiguration und nennt das blockierende Teil (Security Group, NACL, Route …). Es werden keine Pakete geschickt.

**Kosten:** jede Analyse kostet einen Betrag.

## Voraussetzungen
Quelle und Ziel in derselben Region. Beispiel: vom Internet Gateway auf Port 80 einer Instanz.

## Schritte in der Konsole
1. **Network Manager** öffnen → **Reachability Analyzer**.
2. **Create and analyze path**.
3. Source type **Internet Gateways** → dein Internet Gateway.
4. Destination type **Instances** → deine Instanz.
5. Destination port `80`, Protocol **TCP**.
6. **Create and analyze path**.
7. Warten, dann auf die Path ID klicken → **Reachability status** lesen.
8. Bei **Not reachable**: **Explanations** → **Details** aufklappen. Dort steht das blockierende Teil.
9. Fehler beheben → **Analyze path** nochmals.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
QUELLE=igw-0123456789abcdef0    # Internet Gateway, Instanz (i-…) oder Netzwerkkarte (eni-…)
ZIEL=i-0123456789abcdef0

# 1. Pfad anlegen
PFAD=$(aws ec2 create-network-insights-path --source $QUELLE --destination $ZIEL \
  --protocol tcp --destination-port 80 \
  --query NetworkInsightsPath.NetworkInsightsPathId --output text)

# 2. Analyse starten und warten
ANALYSE=$(aws ec2 start-network-insights-analysis --network-insights-path-id $PFAD \
  --query NetworkInsightsAnalysis.NetworkInsightsAnalysisId --output text)
while [ "$(aws ec2 describe-network-insights-analyses --network-insights-analysis-ids $ANALYSE \
  --query 'NetworkInsightsAnalyses[0].Status' --output text)" = "running" ]; do sleep 5; done

# 3. Ergebnis
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids $ANALYSE \
  --query 'NetworkInsightsAnalyses[0].{Status:Status,Erreichbar:NetworkPathFound,Grund:Explanations[].ExplanationCode}'
```

## Prüfen, ob es geht
Erwartet: `"Status": "succeeded"`. `"Erreichbar": true` heisst, der Weg ist offen.

Bei `false` steht unter `Grund` ein Code:

| Code | Was tun |
|---|---|
| `ENI_SG_RULES_MISMATCH` | Regel in der Security Group fehlt |
| `SUBNET_ACL_RESTRICTION` | Network ACL blockiert |
| `NO_ROUTE_TO_DESTINATION` | Route in der Route Table fehlt |
| `IGW_PUBLIC_IP_ASSOCIATION_FOR_EGRESS` | Instanz hat keine öffentliche IP |
| `IGW_PRIVATE_IP_ASSOCIATION_FOR_INGRESS` | Keine öffentliche IP zur privaten Adresse des Ziels |

Betroffene Security Group anzeigen:
```bash
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids $ANALYSE \
  --query 'NetworkInsightsAnalyses[0].Explanations[].[ExplanationCode,Direction,SecurityGroups[].Id]'
```

## Typische Fehler
- Erreichbar, aber die Seite lädt nicht → das Netz stimmt. Dienst auf dem Server prüfen (`systemctl status httpd`), Firewall im Betriebssystem ebenfalls.
- Nach der Korrektur immer noch rot → neue Analyse starten. Sie nennt manchmal ein zweites Problem.
- IPv6 fehlt im Ergebnis → es wird nur IPv4 geprüft.
- Load Balancer im Weg, Ziel ungesund → der Zustand der Targets wird nicht geprüft. Siehe [Health Check](../elb/health-check-einstellen-und-fehler-finden.md).

## Aufräumen
```bash
aws ec2 delete-network-insights-analysis --network-insights-analysis-id $ANALYSE
aws ec2 delete-network-insights-path --network-insights-path-id $PFAD
```

## Mehr dazu
- AWS: [Erste Schritte mit der CLI](https://docs.aws.amazon.com/vpc/latest/reachability/getting-started-cli.html)
- AWS: [Alle Codes](https://docs.aws.amazon.com/vpc/latest/reachability/explanation-codes.html)
- [Instanz nicht erreichbar](fehlersuche-instanz-nicht-erreichbar.md)
- [Flow Logs aktivieren](flow-logs-aktivieren.md) (zeigt echten Verkehr)
