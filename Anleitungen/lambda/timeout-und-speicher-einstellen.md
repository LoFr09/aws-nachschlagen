[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Timeout und Speicher einstellen

**Dienst:** Lambda · **Stichwörter:** lambda, timeout, memory, speicher, memory-size, task timed out, Runtime.OutOfMemory, signal killed, max memory used, report zeile, langsam, cpu, 128 mb

## Ziel
`report-schreiber` bekommt 30 Sekunden Timeout und 512 MB Speicher.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).

## Schritte in der Konsole
1. Lambda → `report-schreiber` → **Configuration** → **General configuration** → **Edit**.
2. **Memory** `512`.
3. **Timeout** `0 min 30 sec`.
4. **Save**.

| Wert | Standard | Bereich |
|---|---|---|
| Timeout | 3 s | 1 bis 1800 s |
| Speicher | 128 MB | 128 bis 10240 MB |

Mehr Speicher gibt auch mehr CPU. Bei 1769 MB ist es eine ganze vCPU.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
FUNKTION=report-schreiber

aws lambda update-function-configuration --function-name $FUNKTION \
  --timeout 30 --memory-size 512
aws lambda wait function-updated-v2 --function-name $FUNKTION
```

## Prüfen, ob es geht
```bash
aws lambda get-function-configuration --function-name $FUNKTION \
  --query '{Timeout:Timeout,Speicher:MemorySize,Stand:LastUpdateStatus}'
```
Erwartet: `30`, `512`, `Successful`.

Echten Verbrauch ablesen:
```bash
aws lambda invoke --function-name $FUNKTION --log-type Tail \
  --query LogResult --output text antwort.json | base64 -d | grep REPORT
```
Erwartet: eine Zeile mit `Duration`, `Memory Size: 512 MB` und `Max Memory Used`.
- `Duration` nahe am Timeout → Timeout erhöhen.
- `Max Memory Used` nahe an `Memory Size` → Speicher erhöhen.

## Typische Fehler
- `Task timed out after 3.00 seconds` → Timeout erhöhen. In einer VPC zuerst prüfen, ob das Ziel erreichbar ist: [Lambda in VPC](lambda-in-vpc.md).
- `Runtime.OutOfMemory` oder `signal: killed` → Speicher erhöhen.
- SQS-Trigger verarbeitet Nachrichten doppelt → Visibility Timeout der Queue erhöhen: [Visibility Timeout](../sqs/visibility-timeout-richtig-setzen.md).
- CLI bricht ab, die Funktion läuft weiter → `aws lambda invoke` mit `--cli-read-timeout 0`.

## Aufräumen
Auf die Standardwerte zurück:
```bash
aws lambda update-function-configuration --function-name $FUNKTION \
  --timeout 3 --memory-size 128
```

## Mehr dazu
- [AWS: Timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html)
- [AWS: Speicher](https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html)
- [Test-Event und Logs prüfen](test-event-und-logs-pruefen.md)
