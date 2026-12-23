[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudTrail Insights einschalten (ungewöhnliche Aktivität)

**Dienst:** CloudTrail · **Stichwörter:** insights, anomalie, ApiCallRateInsight, ApiErrorRateInsight, put-insight-selectors, ungewöhnliche aktivität, InsightNotEnabledException, CloudTrail-Insight

## Ziel
CloudTrail meldet, wenn plötzlich viel mehr API-Aufrufe oder Fehler vorkommen als üblich.

## Voraussetzungen
- Trail läuft und zeichnet Management Events mit **Read** und **Write** auf: [Trail für alle Regionen](trail-fuer-alle-regionen.md).
- Insights kosten extra.
- Die ersten Ergebnisse können bis zu **36 Stunden** dauern, und nur bei auffälliger Aktivität.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **Insights events** auf **Edit**.
3. **Event type:** **Insights events** ankreuzen.
4. **Management events** wählen.
5. **Insights types:** **API call rate** und **API error rate** ankreuzen.
6. **Save changes**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
TRAIL=konto-trail

aws cloudtrail put-insight-selectors --trail-name $TRAIL \
  --insight-selectors '[
    {"InsightType": "ApiCallRateInsight", "EventCategories": ["Management"]},
    {"InsightType": "ApiErrorRateInsight", "EventCategories": ["Management"]}
  ]'
```

## Prüfen, ob es geht
```bash
aws cloudtrail get-insight-selectors --trail-name $TRAIL \
  --query 'InsightSelectors[].InsightType'

# Gefundene Auffälligkeiten (am Anfang leer)
aws cloudtrail lookup-events --event-category insight \
  --query 'Events[].CloudTrailEvent' --output json \
  | jq '.[] | fromjson | {eventTime, zustand: .insightDetails.state,
        aktion: .insightDetails.eventName, art: .insightDetails.insightType}'
```
Erwartet: beide Typen. Bei einer Auffälligkeit ein Eintrag mit `Start` und einer mit `End`.

## Typische Fehler
- `InsightNotEnabledException` → Insights sind auf diesem Trail nicht eingeschaltet.
- Keine Ergebnisse → normal, wenn nichts auffällig war oder keine 36 Stunden vorbei sind.
- Keine Einträge zur Aufrufrate → der Trail zeichnet **Write** nicht auf.
- Dauert zu lange → schnelle Meldung geht mit [EventBridge](event-an-eventbridge-weiterleiten.md) oder einem [Alarm](alarm-bei-security-group-aenderung.md).

## Aufräumen
```bash
aws cloudtrail put-insight-selectors --trail-name $TRAIL --insight-selectors '[]'
```

## Mehr dazu
- AWS: [Insights mit der CLI](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/insights-events-CLI-enable.html), [in der Konsole](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/insights-events-enable.html)
- [Fehlgeschlagene Zugriffe finden](fehlgeschlagene-zugriffe-finden.md)
