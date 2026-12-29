[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Erste State Machine anlegen und starten

**Dienst:** Step Functions · **Stichwörter:** step functions, state machine, zustandsautomat, workflow, asl, amazon states language, pass, succeed, start-execution, create-state-machine, workflow studio, standard, querylanguage, jsonata, erste schritte

## Ziel
Eine State Machine ist ein Ablauf mit mehreren Schritten, geschrieben als JSON. Diese hier macht aus einem Namen eine Begrüssung.

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `hallo-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen durch den Code unten.
4. **Create** → **Confirm**. Die Konsole legt die Rolle (Rechte des Ablaufs) an.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Begruessen",
  "States": {
    "Begruessen": {
      "Type": "Pass",
      "Output": { "text": "{% 'Hallo ' & $states.input.name %}" },
      "Next": "Fertig"
    },
    "Fertig": { "Type": "Succeed" }
  }
}
```
So liest du den Code: `StartAt` ist der erste Schritt, `Next` der nächste. In `{% ... %}` steht etwas, das berechnet wird.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Funktion aufrufen | [Lambda](lambda-aufrufen.md) |
| Entscheidung | [Choice](choice-verzweigung.md) |
| Sehr viele kurze Abläufe | Typ [Express](express-workflow-mit-logs.md) |
| Ablauf ändern | State Machine öffnen → **Edit** → speichern |

## Prüfen
**Start execution** → Input `{"name": "Mia"}` → **Start execution**. Alle Schritte sind grün, der Output ist `{"text": "Hallo Mia"}`.

## Typische Fehler
- Speichern geht nicht → Komma oder Klammer fehlt, oder ein `Next` zeigt auf einen Schritt, den es nicht gibt.
- Output ist nur `Hallo ` → das Feld `name` fehlt im Input.
- Falscher Typ gewählt → lässt sich nicht ändern, neu anlegen.

## Aufräumen
State Machine löschen, dann ihre Rolle in IAM.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Rolle selbst anlegen](../../Policy/vertrauen/trust-step-functions.md) · [AWS: Erste State Machine](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-creating-lambda-state-machine.html)
