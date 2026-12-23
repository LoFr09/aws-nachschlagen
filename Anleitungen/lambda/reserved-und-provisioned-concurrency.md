[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Reserved und Provisioned Concurrency setzen

**Dienst:** Lambda · **Stichwörter:** lambda, concurrency, reserved concurrency, provisioned concurrency, throttling, TooManyRequestsException, Rate Exceeded, 429, cold start, kaltstart, gleichzeitige aufrufe, UnreservedConcurrentExecution

## Ziel
`report-schreiber` läuft höchstens 5-mal gleichzeitig. Eine Umgebung ist immer vorgewärmt.

| Aufgabe verlangt | Nimm |
|---|---|
| Obergrenze, Datenbank schützen, Plätze garantieren | Reserved (kostet nichts extra) |
| kein Cold Start, schnelle erste Antwort | Provisioned (kostet laufend) |
| Funktion sofort stoppen | Reserved auf `0` |

## Voraussetzungen
- Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).
- Im Konto müssen nach dem Reservieren 100 Plätze frei bleiben. Neue Konten haben oft ein kleineres Limit, darum zuerst CLI-Schritt 1.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → **Configuration** → **Concurrency** → **Edit**.
2. **Reserve concurrency** → `5` → **Save**.
3. Tab **Versions** → **Publish new version** → **Publish**.
4. Tab **Aliases** → **Create alias** → Name `live`, Version wählen → **Save**.
5. **Configuration** → **Concurrency** → **Provisioned concurrency configurations** → **Add configuration**.
6. Alias `live`, Wert `1` → **Save**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
FUNKTION=report-schreiber

# 1. Wie viel ist frei? Unreserviert muss mindestens 105 sein.
aws lambda get-account-settings \
  --query 'AccountLimit.{Total:ConcurrentExecutions,Unreserviert:UnreservedConcurrentExecutions}'

# 2. Reserved: höchstens 5 gleichzeitig
aws lambda put-function-concurrency --function-name $FUNKTION \
  --reserved-concurrent-executions 5

# 3. Provisioned geht nur auf Version oder Alias, nicht auf $LATEST
VERSION=$(aws lambda publish-version --function-name $FUNKTION --query Version --output text)
aws lambda create-alias --function-name $FUNKTION --name live --function-version $VERSION

# 4. Eine Umgebung vorwärmen. Nicht mehr als Reserved.
aws lambda put-provisioned-concurrency-config --function-name $FUNKTION \
  --qualifier live --provisioned-concurrent-executions 1
```

## Prüfen, ob es geht
```bash
aws lambda get-function-concurrency --function-name $FUNKTION
aws lambda get-provisioned-concurrency-config --function-name $FUNKTION --qualifier live \
  --query '{Status:Status,Bereit:AvailableProvisionedConcurrentExecutions}'
```
Erwartet: `5`. Danach `Status` `READY` und `Bereit` `1`. Bei `IN_PROGRESS` kurz warten.

Der vorgewärmte Platz wirkt nur, wenn der Alias aufgerufen wird:
```bash
aws lambda invoke --function-name $FUNKTION --qualifier live antwort.json
```

## Typische Fehler
- Reservieren abgelehnt, `UnreservedConcurrentExecution` unter dem Minimum → kleineren Wert nehmen oder Limit in Service Quotas erhöhen.
- `TooManyRequestsException` → Reserved erhöhen.
- Funktion läuft gar nicht mehr → Reserved steht auf `0`, erhöhen oder löschen.
- Trotzdem Cold Start → der Trigger muss `report-schreiber:live` aufrufen.
- Alias `live` gibt es schon → `update-alias` statt `create-alias`: [Versionen und Alias](versionen-und-alias.md).

## Aufräumen
```bash
aws lambda delete-provisioned-concurrency-config --function-name $FUNKTION --qualifier live
aws lambda delete-function-concurrency --function-name $FUNKTION
aws lambda delete-alias --function-name $FUNKTION --name live
aws lambda delete-function --function-name $FUNKTION --qualifier $VERSION
```
Provisioned zuerst, es kostet auch ohne Aufrufe.

## Mehr dazu
- [AWS: Reserved Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html)
- [AWS: Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)
- [Versionen und Alias](versionen-und-alias.md)
