[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda mit Test-Event aufrufen und Logs prüfen

**Dienst:** Lambda, CloudWatch Logs · **Stichwörter:** lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied

## Ziel
Die Funktion `report-schreiber` mit einem eigenen Event aufrufen und im Log sehen, was passiert ist. Ein gescheiterter Test ist ein Befund: sofort ins Log schauen.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md). Die Rolle hat Log-Rechte (`AWSLambdaBasicExecutionRole`), sonst gibt es kein Log.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Test**.
2. **Create new event**, Event name z. B. `test1`, im Feld **Event JSON** das Event eintragen, z. B. `{"bestellung": "A-100"}`.
3. **Save**, dann **Test**.
4. Ergebnis aufklappen: Response, Function Logs, Request ID.
5. Ausführliche Logs: Tab **Monitor** → **View CloudWatch logs**. Oder CloudWatch → Log groups → `/aws/lambda/report-schreiber` → neuester Log Stream.

## Schritte mit der CLI
```bash
FUNKTION=report-schreiber

# 1. Event als Datei, dann JSON prüfen
cat > event.json <<'EOF'
{
  "bestellung": "A-100",
  "menge": 3
}
EOF
python3 -m json.tool event.json > /dev/null && echo "JSON ok"

# 2. Aufrufen. --cli-binary-format braucht es bei CLI v2, sonst wird das JSON als base64 gelesen.
aws lambda invoke \
  --function-name $FUNKTION \
  --cli-binary-format raw-in-base64-out \
  --payload file://event.json \
  antwort.json
cat antwort.json

# 3. Logs der letzten 10 Minuten anzeigen
aws logs tail /aws/lambda/$FUNKTION --since 10m

# 4. Logs live mitlesen (Abbruch mit Ctrl+C)
aws logs tail /aws/lambda/$FUNKTION --follow

# 5. Nur Zeilen mit ERROR
aws logs tail /aws/lambda/$FUNKTION --since 1h --filter-pattern ERROR
```

## Prüfen, ob es geht
Ausgabe von `invoke`: `"StatusCode": 200`. Steht dort zusätzlich `"FunctionError": "Unhandled"`, ist die Funktion abgestürzt. Den Grund zeigt `antwort.json` (`errorMessage`, `errorType`) und das Log.

Im Log stehen pro Aufruf eine Zeile `START RequestId: ...`, deine `print`-Ausgaben, `END` und `REPORT` mit Dauer und Speicher.

## Typische Fehler
- `Invalid base64` oder unlesbares Event → `--cli-binary-format raw-in-base64-out` fehlt.
- Log Group `/aws/lambda/report-schreiber` gibt es nicht → Funktion wurde noch nie aufgerufen, oder der Rolle fehlen die Log-Rechte.
- `AccessDeniedException` im Log → die Meldung nennt Rolle und fehlende Action → genau diese Action in die Policy der Rolle aufnehmen.
- Test mit ID aus dem Response-Body schlägt fehl (z. B. 404) → ID mit `\"` aus dem Body kopiert → ID aus der Log-Zeile oder aus der Tabelle kopieren.
- `Task timed out` → Timeout erhöhen: [Code ändern und deployen](code-aendern-und-deployen.md).

## Aufräumen
Test-Events in der Konsole löschen sich mit der Funktion. Log Group: `aws logs delete-log-group --log-group-name /aws/lambda/report-schreiber`.

## Passende Policys
- [Lambda-Logs](../../Policy/lambda/lambda-logs.md)
- [Logs lesen](../../Policy/cloudwatch/logs-lesen.md)
- [Lambda aufrufen dürfen](../../Policy/lambda/lambda-aufrufen-duerfen.md)
