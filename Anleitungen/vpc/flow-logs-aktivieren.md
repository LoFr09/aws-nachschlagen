[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC Flow Logs in eine CloudWatch Log Group schreiben

**Dienst:** VPC · **Stichwörter:** flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk

## Ziel
Flow Logs schreiben auf, wer in deinem Netz mit wem spricht und was blockiert wurde. Die Einträge landen in CloudWatch Logs (Sammelstelle für Logs).

## Schritte in der Konsole
**Rolle (Erlaubnis zum Schreiben)**
1. IAM → **Policies** → **Create policy** → **JSON** → Text aus [Flow-Logs-Rechte](../../Policy/vpc/flow-logs-rolle.md) → Name `flowlogs-schreiben`.
2. **Roles** → **Create role** → **Custom trust policy** → Text aus [Trust Policy](../../Policy/vertrauen/trust-vpc-flow-logs.md).
3. `flowlogs-schreiben` ankreuzen → Name `firma-flowlogs-rolle` → **Create role**.

**Log Group und Flow Log**

4. CloudWatch → **Log groups** → **Create log group** → `firma-flowlogs`.
5. VPC → **Your VPCs** → VPC wählen → Reiter **Flow logs** → **Create flow log**.
6. Filter **All**.
7. Destination **Send to CloudWatch Logs**, Log Group `firma-flowlogs`, Rolle `firma-flowlogs-rolle`.
8. **Create flow log**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur blockierter Verkehr | Filter **Reject** |
| nur erlaubter Verkehr | Filter **Accept** |
| nur ein Subnetz | Schritt 5 bei **Subnets** |
| nur eine Netzwerkkarte | EC2 → **Network Interfaces** → **Actions** → **Create flow log** |
| nach S3 speichern | Destination S3, keine Rolle nötig |

## Prüfen
CloudWatch → **Log groups** → `firma-flowlogs`. Nach einigen Minuten gibt es Log Streams mit `ACCEPT` oder `REJECT`. Es braucht Verkehr, z. B. eine laufende Instanz.

## Typische Fehler
- Bleibt leer → Trust Policy oder Log-Rechte der Rolle falsch.

## Aufräumen
Flow Log, Log Group, Rolle und Policy löschen. Gespeicherte Logs kosten.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [Policy: Logs lesen](../../Policy/cloudwatch/logs-lesen.md) · [AWS: Flow Log anlegen](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-cwl-create-flow-log.html)
