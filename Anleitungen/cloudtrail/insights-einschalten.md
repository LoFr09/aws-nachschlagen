[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudTrail Insights einschalten (ungewöhnliche Aktivität)

**Dienst:** CloudTrail · **Stichwörter:** insights, anomalie, ApiCallRateInsight, ApiErrorRateInsight, put-insight-selectors, ungewöhnliche aktivität, InsightNotEnabledException, CloudTrail-Insight

## Ziel
Insights meldet, wenn plötzlich viel mehr Aufrufe oder Fehler vorkommen als üblich.

## Voraussetzungen
- [Trail](trail-fuer-alle-regionen.md) (dauerhafte Aufzeichnung) `konto-trail` mit **Read** und **Write**.
- Insights kosten extra.
- Das erste Ergebnis kann **36 Stunden** dauern.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **Insights events** auf **Edit**.
3. **Event type:** **Insights events** ankreuzen.
4. **Management events** wählen.
5. **Insights types:** **API call rate** und **API error rate** ankreuzen.
6. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur ungewöhnlich viele Aufrufe | nur **API call rate** |
| Nur ungewöhnlich viele Fehler | nur **API error rate** |
| Zugriffe auf Dateien | **Data events** statt **Management events** |
| Sofort melden | [EventBridge](event-an-eventbridge-weiterleiten.md) oder [Alarm](alarm-bei-security-group-aenderung.md) |

## Prüfen
Im Trail stehen bei **Insights events** beide Typen. Auffälligkeiten erscheinen links unter **Insights**. Am Anfang ist die Seite leer.

## Typische Fehler
- Keine Ergebnisse → normal, wenn nichts auffällig war oder noch keine 36 Stunden vorbei sind.
- Nichts zur Aufrufrate → der Trail zeichnet **Write** nicht auf.

## Aufräumen
Bei **Insights events** auf **Edit**, Häkchen entfernen, speichern. Sonst kostet es weiter.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Abgelehnte Zugriffe](fehlgeschlagene-zugriffe-finden.md) · [AWS: Insights](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/insights-events-enable.html)
