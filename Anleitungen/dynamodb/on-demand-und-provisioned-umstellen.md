[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwischen On-demand und Provisioned umstellen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, kapazität, capacity mode, on-demand, provisioned, billing mode, PAY_PER_REQUEST, rcu, wcu, auto scaling, throttling, ProvisionedThroughputExceededException, application-autoscaling

## Ziel
Die Tabelle `Bestellungen` läuft mit fester Kapazität und Auto Scaling und lässt sich wieder auf On-demand stellen.

| Last | Modus |
|---|---|
| unbekannt, schwankend, neu | On-demand |
| gleichmässig, planbar | Provisioned mit Auto Scaling |

## Voraussetzungen
Tabelle `Bestellungen` mit GSI `status-index`: [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md). Provisioned kostet laufend, auch ohne Zugriffe.

## Schritte in der Konsole
1. DynamoDB → **Tables** → `Bestellungen` → Tab **Additional settings**.
2. **Read/write capacity** → **Edit**.
3. **Capacity mode**: **Provisioned** oder **On-demand**.
4. Bei Provisioned: Auto scaling **On** für Read und Write, Minimum `1`, Maximum `10`, Ziel `70` %.
5. **Save changes**. Das dauert einige Minuten.

## Schritte mit der CLI
**1. Auf Provisioned stellen.** Jeder GSI braucht eigene Werte.
```bash
TABELLE=Bestellungen

aws dynamodb update-table --table-name $TABELLE \
  --billing-mode PROVISIONED \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5 \
  --global-secondary-index-updates \
  '[{"Update":{"IndexName":"status-index","ProvisionedThroughput":{"ReadCapacityUnits":5,"WriteCapacityUnits":5}}}]'
aws dynamodb wait table-exists --table-name $TABELLE
```
**2. Auto Scaling für Lesen und Schreiben**
```bash
for ART in Read Write; do
  cat > ziel-$ART.json <<EOF
{
  "TargetValue": 70.0,
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "DynamoDB${ART}CapacityUtilization"
  }
}
EOF
  for ID in table/$TABELLE table/$TABELLE/index/status-index; do
    TYP=table
    case $ID in */index/*) TYP=index ;; esac
    aws application-autoscaling register-scalable-target --service-namespace dynamodb \
      --resource-id $ID --scalable-dimension dynamodb:$TYP:${ART}CapacityUnits \
      --min-capacity 1 --max-capacity 10
    aws application-autoscaling put-scaling-policy --service-namespace dynamodb \
      --resource-id $ID --scalable-dimension dynamodb:$TYP:${ART}CapacityUnits \
      --policy-name ziel-70-$TYP-$ART --policy-type TargetTrackingScaling \
      --target-tracking-scaling-policy-configuration file://ziel-$ART.json
  done
done
```
**Zurück auf On-demand:** siehe Aufräumen.

## Prüfen, ob es geht
```bash
aws dynamodb describe-table --table-name $TABELLE \
  --query 'Table.[TableStatus,BillingModeSummary.BillingMode,ProvisionedThroughput.ReadCapacityUnits]'
# erwartet: ACTIVE, PROVISIONED, eine Zahl. Bei On-demand: PAY_PER_REQUEST und 0

aws application-autoscaling describe-scalable-targets --service-namespace dynamodb \
  --query 'ScalableTargets[].[ResourceId,ScalableDimension,MinCapacity,MaxCapacity]' --output table
# erwartet: vier Zeilen
```

## Typische Fehler
- `ValidationException` beim Umstellen → Kapazität für den GSI fehlt.
- `ProvisionedThroughputExceededException` → Kapazität zu klein, erhöhen oder auf On-demand stellen.
- Auto Scaling reagiert nicht auf eine kurze Spitze → es braucht einige Minuten, für Spitzen On-demand nehmen.
- Umstellen auf On-demand abgelehnt → höchstens 4 Mal in 24 Stunden.

## Aufräumen
```bash
for ART in Read Write; do
  aws application-autoscaling deregister-scalable-target --service-namespace dynamodb \
    --resource-id table/$TABELLE --scalable-dimension dynamodb:table:${ART}CapacityUnits
  aws application-autoscaling deregister-scalable-target --service-namespace dynamodb \
    --resource-id table/$TABELLE/index/status-index \
    --scalable-dimension dynamodb:index:${ART}CapacityUnits
done
aws dynamodb update-table --table-name $TABELLE --billing-mode PAY_PER_REQUEST
```

## Mehr dazu
- [AWS: Modus wechseln](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-switching-capacity-modes.html)
- [AWS: Auto Scaling mit der CLI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AutoScaling.CLI.html)
