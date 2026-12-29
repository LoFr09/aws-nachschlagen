[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Reserved und Provisioned Concurrency setzen

**Dienst:** Lambda · **Stichwörter:** lambda, concurrency, reserved concurrency, provisioned concurrency, throttling, TooManyRequestsException, Rate Exceeded, 429, cold start, kaltstart, gleichzeitige aufrufe, UnreservedConcurrentExecution

## Ziel
Concurrency heisst: So viele Aufrufe laufen gleichzeitig. Reserved setzt eine Obergrenze. Provisioned hält die Funktion vorgewärmt, damit der erste Aufruf schnell ist (kein Cold Start).

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md)

## Schritte in der Konsole
Obergrenze (Reserved, ohne Zusatzkosten):
1. Lambda → `report-schreiber` → **Configuration** → **Concurrency** → **Edit**.
2. **Reserve concurrency** → `5` → **Save**.

Vorwärmen (Provisioned, kostet laufend):

3. Tab **Versions** → **Publish new version** → **Publish**.
4. Tab **Aliases** → **Create alias** → Name `live`, Version wählen → **Save**.
5. **Configuration** → **Concurrency** → **Provisioned concurrency configurations** → **Add configuration**.
6. Alias `live`, Wert `1` → **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Datenbank schützen, Plätze garantieren | nur Schritte 1 und 2 |
| Funktion sofort stoppen | Reserved `0` |
| Kein Cold Start, schnelle Antwort | nur Schritte 3 bis 6 |
| Schneller Start mit Python 3.12+, Java oder .NET | [SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html) |

## Prüfen
**Configuration** → **Concurrency** zeigt `5`. Beim Alias steht Provisioned nach kurzer Zeit auf bereit (Ready).

## Typische Fehler
- Reservieren abgelehnt → im Konto müssen 100 Plätze frei bleiben. Kleineren Wert nehmen oder Limit in Service Quotas erhöhen.
- `TooManyRequestsException` → Reserved erhöhen.
- Funktion läuft gar nicht → Reserved steht auf `0`.
- Trotzdem Cold Start → der Trigger muss `report-schreiber:live` aufrufen.

## Aufräumen
Provisioned zuerst löschen, es kostet auch ohne Aufrufe. Dann Reserved, Alias und Version.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Versionen und Alias](versionen-und-alias.md) · [AWS: Reserved](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html) · [AWS: Provisioned](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)
