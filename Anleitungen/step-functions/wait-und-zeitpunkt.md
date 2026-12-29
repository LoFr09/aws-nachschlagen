[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Warten: Sekunden oder bis zu einem Zeitpunkt

**Dienst:** Step Functions · **Stichwörter:** step functions, wait, warten, pause, seconds, timestamp, zeitpunkt, verzögerung, delay, utc, iso 8601

## Ziel
Der Ablauf macht eine Pause: zuerst einige Sekunden, dann bis zu einem bestimmten Zeitpunkt. Beide Werte kommen aus dem Input.

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `warte-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen durch den Code unten.
4. **Create** → **Confirm**.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "SekundenWarten",
  "States": {
    "SekundenWarten": {
      "Type": "Wait",
      "Seconds": "{% $states.input.sekunden %}",
      "Next": "BisZeitpunkt"
    },
    "BisZeitpunkt": {
      "Type": "Wait",
      "Timestamp": "{% $states.input.zeitpunkt %}",
      "Next": "Fertig"
    },
    "Fertig": { "Type": "Succeed" }
  }
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Immer 10 Sekunden | `"Seconds": 10` |
| 2 Stunden | `"Seconds": 7200` |
| Festes Datum | `"Timestamp": "2027-03-01T09:00:00+01:00"` |
| Warten, bis jemand zustimmt | [Task Token](auf-bestaetigung-warten-mit-task-token.md) |
| Zu einer Uhrzeit starten | [Zeitplan](start-per-eventbridge-und-zeitplan.md) |

## Prüfen
1. **Start execution** mit einem Zeitpunkt in etwa zwei Minuten:
   ```json
   {"sekunden": 5, "zeitpunkt": "2027-03-01T09:00:00+01:00"}
   ```
2. Der Status ist zuerst **Running**, nach dem Zeitpunkt **Succeeded**.

## Typische Fehler
- Eine oder zwei Stunden daneben → `Z` am Schluss heisst UTC (Weltzeit). Für die Schweiz `+01:00` im Winter, `+02:00` im Sommer.
- Zeitpunkt ungültig → grosses `T` zwischen Datum und Zeit, am Schluss `Z` oder `+01:00`.
- Sekunden ungültig → Zahl ohne Anführungszeichen schreiben.
- Express bricht ab → Express läuft höchstens 5 Minuten. Standard nehmen.

## Aufräumen
State Machine und Rolle löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [AWS: Wait](https://docs.aws.amazon.com/step-functions/latest/dg/state-wait.html)
