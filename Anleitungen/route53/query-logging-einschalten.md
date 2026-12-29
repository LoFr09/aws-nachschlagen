[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DNS-Abfragen protokollieren (Query Logging)

**Dienst:** Route 53 · **Stichwörter:** route53, query logging, dns log, abfragen protokollieren, cloudwatch logs, us-east-1, resource policy, resolver query logging, vpc dns log, insufficientcloudwatchlogsresourcepolicy, create-query-logging-config

## Ziel
Aufschreiben, wer nach welchen Namen fragt:
- **A, öffentliche Zone:** Wer fragt aus dem Internet nach `example.com`?
- **B, VPC:** Welche Namen fragen deine Instanzen ab?

Die Einträge landen in einer Log Group (Ordner für Logs in CloudWatch).

## Voraussetzungen
A: öffentliche [Hosted Zone](hosted-zone-und-a-record.md). B: VPC mit Instanz.

## Schritte in der Konsole
**A: Öffentliche Zone**
1. Route 53 → **Hosted zones** → `example.com` → **Hosted zone details** → **Configure query logging**.
2. **Create log group** → `/aws/route53/example.com`. Sie muss in `us-east-1` liegen.
3. Hinweis zu Rechten? **Grant permissions**.
4. **Create**.

**B: VPC**
1. Route 53 → **Resolver** → **Query logging** → Region der VPC wählen.
2. **Configure query logging** → Name `vpc-dns-log`.
3. **CloudWatch Logs log group** → neue Gruppe `/aws/vendedlogs/route53resolver/firma`.
4. VPC hinzufügen → **Configure query logging**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| private Zone aufzeichnen | B nehmen, A geht nur öffentlich |
| Logs nach S3 | B, bei Schritt 3 S3 bucket |

## Prüfen
A: `nslookup www.example.com` auf dem PC. B: `getent hosts example.org` auf der Instanz. Nach einigen Minuten steht die Abfrage in der Log Group (A: Region `us-east-1`).

## Typische Fehler
- `InsufficientCloudWatchLogsResourcePolicy` → **Grant permissions** fehlt.
- `NoSuchCloudWatchLogsLogGroup` → Log Group für A liegt nicht in `us-east-1`.
- B: keine Berechtigung → dein Benutzer braucht `logs:CreateLogDelivery`, `logs:PutResourcePolicy`, `logs:DescribeResourcePolicies`, `logs:DescribeLogGroups`.
- Abfragen fehlen → gemerkte Antworten (Cache) erscheinen nicht.

## Aufräumen
Zuerst Query Logging löschen (bei B vorher VPC entfernen), dann Log Group. Logs kosten.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: A](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/query-logs.html) · [AWS: B](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logging-configurations-managing.html)
