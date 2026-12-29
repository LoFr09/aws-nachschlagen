[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DynamoDB direkt schreiben und lesen, ohne Lambda

**Dienst:** Step Functions, DynamoDB · **Stichwörter:** step functions, dynamodb putitem, getitem, updateitem, arn:aws:states:::dynamodb:putItem, ohne lambda, ConditionalCheckFailedException, dynamodb:PutItem, attribute_not_exists, eintrag speichern

## Ziel
Der Ablauf speichert eine Bestellung in DynamoDB (Datenbank) und liest sie wieder. Gibt es die ID schon, endet er mit einem Fehler. Dafür brauchst du keine Lambda.

## Schritte in der Konsole
1. DynamoDB → **Create table** → Name `bestellungen`, Partition key `id`, Typ **String** → **Create table**.
2. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
3. Name `speicher-ablauf`, Typ **Standard** → **Continue**.
4. Auf **Code** wechseln, alles ersetzen durch den Code unten.
5. **Create** → **Confirm**. Die Konsole legt die Rolle mit den Rechten an.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Speichern",
  "States": {
    "Speichern": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:putItem",
      "Arguments": {
        "TableName": "bestellungen",
        "Item": {
          "id": { "S": "{% $states.input.id %}" },
          "menge": { "N": "{% $string($states.input.menge) %}" },
          "status": { "S": "neu" }
        },
        "ConditionExpression": "attribute_not_exists(id)"
      },
      "Output": "{% $states.input %}",
      "Catch": [
        { "ErrorEquals": ["DynamoDB.ConditionalCheckFailedException"], "Next": "SchonDa" }
      ],
      "Next": "Lesen"
    },
    "Lesen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:getItem",
      "Arguments": {
        "TableName": "bestellungen",
        "Key": { "id": { "S": "{% $states.input.id %}" } },
        "ConsistentRead": true
      },
      "Output": {
        "id": "{% $states.result.Item.id.S %}",
        "menge": "{% $number($states.result.Item.menge.N) %}"
      },
      "End": true
    },
    "SchonDa": { "Type": "Fail", "Error": "BestellungSchonDa" }
  }
}
```
`S` heisst Text, `N` heisst Zahl.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Bestehendes überschreiben | Zeile `ConditionExpression` löschen, Komma davor auch |
| Nur speichern | `"End": true` statt `"Next": "Lesen"`, Schritt `Lesen` löschen |
| Ändern oder löschen | `updateItem` oder `deleteItem` |

## Prüfen
**Start execution** mit `{"id": "A-100", "menge": 2}`. In der Tabelle steht unter **Explore table items** der Eintrag. Nochmals starten: **Failed**.

## Typische Fehler
- `AccessDeniedException` → der Rolle fehlt das Recht, z. B. `dynamodb:PutItem`.
- Fehler bei `N` → Zahl muss als Text kommen, darum `$string(...)`.
- `ValidationException` → Name oder Typ des Partition Key stimmt nicht.

## Aufräumen
State Machine, Rolle und Tabelle löschen. Die Daten sind dann weg.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Policy: eine Tabelle](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md) · [AWS: DynamoDB](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ddb.html)
