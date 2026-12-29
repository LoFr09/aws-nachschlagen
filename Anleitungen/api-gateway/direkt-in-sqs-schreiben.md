[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# API Gateway schreibt direkt in SQS

**Dienst:** API Gateway (HTTP API), SQS · **Stichwörter:** sqs, SQS-SendMessage, first-class integration, ohne lambda, aws service integration, integration-subtype, credentials-arn, queue, entkoppeln, MessageBody

## Ziel
Die API legt jede Anfrage direkt in eine Queue (Warteschlange, SQS). Ohne Lambda dazwischen.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `bestellungen-queue` → **Create queue**. URL und ARN kopieren.
2. IAM → **Roles** → **Create role** → **Custom trust policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "apigateway.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```
3. **Next** → **Next** → Name `apigw-sqs-rolle` → **Create role**.
4. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON**, dann **Next** → Name `sqs-senden` → **Create policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestellungen-queue"
  }]
}
```
5. API Gateway → **Create API** → **HTTP API** → **Build** → Name `sqs-api` → dreimal **Next** → **Create**.
6. **Routes** → **Create** → `POST` `/bestellungen` → **Create**.
7. **Integrations** → **Manage integrations** → **Create** → diese Route wählen.
8. **Amazon SQS**, Aktion **SendMessage**.
9. `QueueUrl` = URL der Queue, `MessageBody` = `$request.body`, Rolle = ARN von `apigw-sqs-rolle` → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| FIFO-Queue | dazu `MessageGroupId`, z. B. `bestellungen` |
| Step Functions starten | [diese Anleitung](../step-functions/start-ueber-api-gateway.md) |
| Nachrichten verarbeiten | [Lambda an die Queue](../lambda/sqs-trigger.md) |

## Prüfen
1. In CloudShell, mit deiner Adresse. Es kommt `200`:
```bash
curl -i -X POST https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen -H 'content-type: application/json' -d '{"artikel":"A-100"}'
```
2. SQS → Queue → **Send and receive messages** → **Poll for messages**: Die Nachricht ist da.

## Typische Fehler
- `500` oder `AccessDenied` → neue Rolle braucht kurz. Sonst beide Policys prüfen.
- `400` → der Inhalt ist leer.
- `iam:PassRole` fehlt → deiner Rolle [dieses Recht](../../Policy/iam/iam-passrole.md) geben.

## Aufräumen
API, Rolle, Queue löschen. Kosten entstehen nur pro Aufruf.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Trust Policy](../../Policy/vertrauen/trust-api-gateway.md) · [AWS: Dienste direkt anbinden](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-aws-services.html) · [AWS: Parameter](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-aws-services-reference.html)
