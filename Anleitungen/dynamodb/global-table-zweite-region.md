[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Tabelle in eine zweite Region replizieren (Global Table)

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, global table, globale tabelle, replica, zweite region, multi-region, replikation, disaster recovery, replica-updates, AWSServiceRoleForDynamoDBReplication, last writer wins

## Ziel
Dieselbe Tabelle in zwei Regionen (Standorten von AWS). Schreiben und lesen geht an beiden Orten, AWS gleicht ab.

**Achtung:** Die erste Tabelle lässt sich erst 24 Stunden nach dem Anlegen der Kopie löschen.

## Voraussetzungen
- [Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md) in `eu-central-1`, On-demand.
- In `eu-west-1` gibt es noch keine Tabelle mit diesem Namen.

## Schritte in der Konsole
1. DynamoDB → **Tables** → `Bestellungen` → Reiter **Global tables**.
2. **Create replica** (Kopie).
3. Region **Europe (Ireland)** → **Create replica**.
4. Warten, bis der Status **Active** ist.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| andere Region | in Schritt 3 wählen |
| drei Regionen | Schritte 2 bis 4 nochmals |
| nur Sicherung in anderer Region | [Restore dorthin](point-in-time-recovery.md) genügt |
| Datenbank ist RDS | [Read Replica](../rds/aufgaben/lesezugriffe-auf-read-replica.md) in der anderen Region |

## Prüfen
1. In Frankfurt einen Eintrag anlegen.
2. Oben rechts auf **Europe (Ireland)** wechseln → `Bestellungen` → **Explore table items**. Nach wenigen Sekunden ist er da.

## Typische Fehler
- Kopie geht nicht → in der Zielregion gibt es den Namen schon.
- `AccessDenied` auf `iam:CreateServiceLinkedRole` → deiner Rolle dieses Recht geben, nur beim ersten Mal nötig.
- Änderung verloren → beide Regionen änderten denselben Eintrag. Die letzte gewinnt.
- PITR oder Tags fehlen in Irland → dort selbst einschalten.

## Aufräumen
Reiter **Global tables** → Kopie wählen → löschen. Die erste Tabelle nach 24 Stunden. Jede Kopie kostet Speicher und Schreibzugriffe.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [AWS: Global Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html) · [AWS: Anleitung](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables.tutorial.html) · [AWS: Rechte](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/globaltables-security.html)
