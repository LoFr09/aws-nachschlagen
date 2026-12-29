[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Express-Workflow mit CloudWatch Logs

**Dienst:** Step Functions, CloudWatch Logs · **Stichwörter:** step functions, express, standard oder express, logging, cloudwatch logs, start-sync-execution, vendedlogs, logging-configuration, log level all error fatal, logs:CreateLogDelivery, not authorized to access the Log Destination

## Ziel
Ein Express-Ablauf ist für sehr viele kurze Läufe gemacht. Was passiert ist, liest du in CloudWatch Logs (Sammelstelle für Logs).

| | Standard | Express |
|---|---|---|
| Dauer höchstens | 1 Jahr | 5 Minuten |
| Verlauf | in Step Functions | in CloudWatch Logs |
| Warten auf Job oder Token | ja | nein |
| Direkte Antwort | nein | ja |

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `schnell-ablauf`, Typ **Express** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen durch den Code unten.
4. Auf **Config** wechseln: Log Level **ALL**, **Include execution data** einschalten.
5. **Create** → **Confirm**. Die Konsole legt Rolle und Log Group an.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Rechnen",
  "States": {
    "Rechnen": {
      "Type": "Pass",
      "Output": { "total": "{% $states.input.menge * $states.input.preis %}" },
      "End": true
    }
  }
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur Fehler loggen | Log Level **ERROR** |
| Keine Kundendaten im Log | **Include execution data** aus |
| Antwort an eine Webseite | [API Gateway](start-ueber-api-gateway.md) mit `StartSyncExecution` |

## Prüfen
1. **Start execution** mit `{"menge": 3, "preis": 20}`.
2. CloudWatch → **Log groups** → Gruppe mit `schnell-ablauf` im Namen: Dort stehen `ExecutionSucceeded` und `60`.

## Typische Fehler
- «not authorized to access the Log Destination» → eigene Rolle ohne Log-Rechte. [Diese Rechte](https://docs.aws.amazon.com/step-functions/latest/dg/cw-logs.html) ergänzen, `Resource` muss `*` sein.
- Schritt läuft doppelt → Express kann etwas mehrmals ausführen. Wo das schadet, Standard nehmen.

## Aufräumen
State Machine, Rolle und Log Group löschen. Logs kosten nach Menge.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [AWS: Standard oder Express](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)
