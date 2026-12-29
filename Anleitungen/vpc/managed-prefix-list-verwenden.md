[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Managed Prefix List in Security Group und Route Table verwenden

**Dienst:** VPC · **Stichwörter:** vpc, prefix list, managed prefix list, pl-, ip-liste, security group, cloudfront origin-facing, com.amazonaws.global.cloudfront.origin-facing, max entries, rulespersecuritygrouplimitexceeded, create-managed-prefix-list

## Ziel
Eine Prefix List ist eine Liste mit IP-Bereichen. Die Security Group (Firewall der Instanz) zeigt auf die Liste. Änderst du die Liste, gilt das überall.

## Voraussetzungen
Eine Security Group, z. B. [für einen Webserver](../ec2/security-group-webserver-ohne-ssh.md).

## Schritte in der Konsole
1. VPC → **Managed prefix lists** → **Create prefix list**.
2. Name `buero-netze`, **Max entries** `5`, **Address family** IPv4.
3. **Add new entry** → `203.0.113.0/24`. Nochmals → `198.51.100.0/24`.
4. **Create prefix list**.
5. EC2 → **Security Groups** → deine Gruppe → **Edit inbound rules** → **Add rule**.
6. **HTTPS**, Source **Custom** → `pl-` tippen → `buero-netze` → **Save rules**.

**Max entries** klein halten: So viele Regeln zählt die Security Group.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur CloudFront darf herein | nur Schritte 5 und 6, dort `com.amazonaws.global.cloudfront.origin-facing` |
| neues Büro dazu | Liste → **Actions** → **Modify prefix list** → **Add new entry** |
| Liste ist voll | **Actions** → **Resize prefix list** |
| Liste als Ziel einer Route | **Route tables** → **Edit routes** → Destination `pl-…` |

## Prüfen
Liste öffnen. **Entries** zeigt beide Bereiche, **Associations** deine Security Group.

## Typische Fehler
- `RulesPerSecurityGroupLimitExceeded` → Standard sind 60 Regeln pro Gruppe, die CloudFront-Liste zählt 55. Eigene Gruppe dafür anlegen.
- Liste fehlt → sie gilt nur in ihrer Region.

## Aufräumen
Zuerst Regeln und Routen mit der Liste entfernen, dann die Liste löschen. Listen von AWS bleiben.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [CloudFront vor dem Load Balancer](../cloudfront/distribution-vor-alb.md) · [AWS: Eigene Prefix Lists](https://docs.aws.amazon.com/vpc/latest/userguide/work-with-cust-managed-prefix-lists.html)
