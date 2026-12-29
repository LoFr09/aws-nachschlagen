[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwischen On-demand und Provisioned umstellen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, kapazität, capacity mode, on-demand, provisioned, billing mode, PAY_PER_REQUEST, rcu, wcu, auto scaling, throttling, ProvisionedThroughputExceededException, application-autoscaling

## Ziel
Du wählst, wie du bezahlst: pro Zugriff (On-demand) oder eine feste Menge (Provisioned).

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md)

## Schritte in der Konsole
1. DynamoDB → **Tables** → `Bestellungen` → Reiter **Additional settings**.
2. **Read/write capacity** → **Edit**.
3. **Capacity mode**: **Provisioned**.
4. Für Read und Write: **Auto scaling** **On**, Minimum `1`, Maximum `10`, Ziel `70` %. So wächst die Menge mit.
5. Dieselben Einstellungen auch für den Index (GSI) übernehmen.
6. **Save changes**. Das dauert einige Minuten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Last unbekannt oder schwankend | **On-demand** |
| Last gleichmässig, günstig | **Provisioned** mit Auto Scaling |
| genau 5 lesen, 5 schreiben | **Auto scaling** **Off**, je `5` |
| Kosten begrenzen | Maximum tief setzen |

## Prüfen
**Additional settings** zeigt den gewählten Modus. Die Tabelle ist wieder **Active**.

## Typische Fehler
- `ProvisionedThroughputExceededException` → Menge zu klein. Maximum erhöhen oder On-demand.
- Index bremst → er hat eigene Werte, auch dort erhöhen.
- Kurze Spitze wird abgewiesen → Auto Scaling braucht Minuten. Dafür On-demand.
- Wechsel auf On-demand abgelehnt → höchstens 4 Mal in 24 Stunden.

## Aufräumen
Zurück auf **On-demand**. Provisioned kostet laufend, auch ohne Zugriffe.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [AWS: Modus wechseln](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-switching-capacity-modes.html) · [AWS: Auto Scaling in der Konsole](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AutoScaling.Console.html)
