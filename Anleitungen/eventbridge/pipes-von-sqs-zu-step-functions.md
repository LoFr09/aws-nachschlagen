[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Pipe: von SQS zu Step Functions

**Dienst:** EventBridge Pipes, SQS, Step Functions · **Stichwörter:** eventbridge pipes, pipe, sqs, step functions, fire_and_forget, create-pipe, pipes.amazonaws.com, queue startet workflow, ohne lambda, filter

## Ziel
Eine Pipe ist eine Leitung von einer Quelle zu einem Ziel, ohne Code. Hier startet jede Nachricht in `auftrag-queue` den Ablauf `auftrag-ablauf`.

## Voraussetzungen
- SQS-Queue (Warteschlange) `auftrag-queue`, Typ **Standard**.
- State Machine (Ablauf) `auftrag-ablauf`, Typ **Standard**, angelegt wie in [dieser Anleitung](../step-functions/erste-state-machine-anlegen.md), mit diesem Code:
```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Lesen",
  "States": {
    "Lesen": {
      "Type": "Pass",
      "Output": "{% $parse($states.input[0].body) %}",
      "End": true
    }
  }
}
```
Die Pipe liefert immer eine Liste, darum `[0]`.

## Schritte in der Konsole
1. EventBridge → **Pipes** → **Create pipe**, Name `auftrag-pipe`.
2. **Build pipe**: Source **SQS** → `auftrag-queue`, Batch size `1`.
3. Filtering und Enrichment überspringen.
4. Target **Step Functions state machine** → `auftrag-ablauf`, Aufruf asynchron (**FIRE_AND_FORGET**).
5. Reiter **Pipe settings**: **Create a new role for this specific resource** → **Create pipe**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur Express-Aufträge | Filtering: `{"body": {"typ": ["express"]}}`. Andere Nachrichten löscht die Pipe. |
| Daten vorher ergänzen | Enrichment: Lambda wählen |
| Quelle DynamoDB oder Kinesis | andere Source wählen |

## Prüfen
1. Warten, bis die Pipe **Running** ist.
2. In `auftrag-queue` senden: `{"id": "A-100", "typ": "express"}`.
3. Step Functions → `auftrag-ablauf`: neue Ausführung **Succeeded** mit `A-100`.

## Typische Fehler
- Pipe scheitert beim Anlegen → der Rolle fehlt ein Recht.
- `REQUEST_RESPONSE` abgelehnt → geht nur mit Express.
- Feld nicht gefunden → `[0]` oder `$parse` fehlt.
- Nachricht kommt immer wieder → [DLQ](../sqs/queue-mit-dead-letter-queue.md) an `auftrag-queue` einrichten.

## Aufräumen
Pipe, State Machine, Queue und beide Rollen löschen.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [AWS: SQS als Quelle](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes-sqs.html) · [AWS: Rechte](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes-permissions.html)
