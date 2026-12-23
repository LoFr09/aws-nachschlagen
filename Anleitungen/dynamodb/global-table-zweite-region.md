[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Tabelle in eine zweite Region replizieren (Global Table)

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, global table, globale tabelle, replica, zweite region, multi-region, replikation, disaster recovery, replica-updates, AWSServiceRoleForDynamoDBReplication, last writer wins

## Ziel
`Bestellungen` gibt es auch in `eu-west-1`. Geschrieben und gelesen wird in beiden Regionen.

**Achtung:** Die Quelltabelle lässt sich erst 24 Stunden nach dem Anlegen der Replica löschen.

## Voraussetzungen
- Tabelle `Bestellungen` in `eu-central-1`, On-demand: [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).
- In `eu-west-1` gibt es keine Tabelle mit diesem Namen.
- Beim ersten Mal im Konto braucht deine Rolle `iam:CreateServiceLinkedRole`.
- Jede Replica kostet Speicher und Schreibzugriffe.

## Schritte in der Konsole
1. DynamoDB → **Tables** → `Bestellungen` → Tab **Global tables**.
2. **Create replica**.
3. Region **Europe (Ireland)** → **Create replica**.
4. Warten, bis der Status **Active** ist.

## Schritte mit der CLI
```bash
TABELLE=Bestellungen
ZWEITE=eu-west-1

# 1. Stream (Liste der Änderungen) einschalten. Fehler "already has an enabled stream": weiter mit 2.
aws dynamodb update-table --table-name $TABELLE \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES
aws dynamodb wait table-exists --table-name $TABELLE

# 2. Replica anlegen
aws dynamodb update-table --table-name $TABELLE \
  --replica-updates "[{\"Create\":{\"RegionName\":\"$ZWEITE\"}}]"

# 3. Warten, bis ACTIVE steht (einige Minuten)
until [ "$(aws dynamodb describe-table --table-name $TABELLE \
  --query "Table.Replicas[?RegionName=='$ZWEITE'].ReplicaStatus" --output text)" = ACTIVE ]
do sleep 15; done
```

## Prüfen, ob es geht
```bash
# In Frankfurt schreiben
aws dynamodb put-item --table-name $TABELLE \
  --item '{"kundeId":{"S":"K-9"},"bestellId":{"S":"B-900"},"status":{"S":"neu"}}'

# Nach wenigen Sekunden in Irland lesen
aws dynamodb get-item --region $ZWEITE --table-name $TABELLE \
  --key '{"kundeId":{"S":"K-9"},"bestellId":{"S":"B-900"}}'
# erwartet: dasselbe Item
```

## Typische Fehler
- Replica lässt sich nicht anlegen → in der Zielregion gibt es schon eine Tabelle mit dem Namen.
- `AccessDenied` auf `iam:CreateServiceLinkedRole` → Recht ergänzen, nur beim ersten Mal nötig.
- Item in Irland fehlt noch → Replikation läuft verzögert, kurz warten. `--consistent-read` hilft hier nicht.
- Änderung verloren → beide Regionen haben dasselbe Item geändert, der letzte Schreibzugriff gewinnt.
- PITR oder Tags fehlen in Irland → werden nicht repliziert, dort selbst einrichten.

## Aufräumen
```bash
# 1. Testdaten und Replica entfernen
aws dynamodb delete-item --table-name $TABELLE \
  --key '{"kundeId":{"S":"K-9"},"bestellId":{"S":"B-900"}}'
aws dynamodb update-table --table-name $TABELLE \
  --replica-updates "[{\"Delete\":{\"RegionName\":\"$ZWEITE\"}}]"

# 2. Erst nach 24 Stunden möglich, nur falls die Tabelle ganz weg soll
# aws dynamodb delete-table --table-name $TABELLE
```

## Mehr dazu
- [AWS: Global Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)
- [AWS: Tutorial Global Table](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables.tutorial.html)
- [AWS: Rechte für Global Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/globaltables-security.html)
