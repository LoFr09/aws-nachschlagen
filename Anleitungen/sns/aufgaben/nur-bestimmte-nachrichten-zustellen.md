[Startseite](../../../README.md) · [SNS](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Jeder Empfänger bekommt nur seine Nachrichten

**Dienst:** SNS · **Stichwörter:** filter policy, filterrichtlinie, message attributes, messagebody, abonnement, sqs, fanout, bestellung, retoure

## Aufgabe

Ein Shop schickt alle Meldungen an ein Thema. Die Queue `versand` soll nur Bestellungen bekommen, die Queue `retouren` nur Retouren.

## Lösung

1. **SNS:** Standard-Thema `shop-ereignisse`.
2. **SQS:** zwei Queues. Jede Queue Policy erlaubt SNS das Senden, siehe [Fanout an zwei Queues](../fanout-an-zwei-queues.md).
3. Beide Queues abonnieren. Bei jedem Abo eine **Filterrichtlinie** eintragen:

```json
{ "typ": ["bestellung"] }
```

4. **Filterbereich** passend wählen: **Nachrichtenattribute** (Standard) oder **Nachrichtentext** (dann muss der Text JSON sein).

```bash
aws sns set-subscription-attributes --subscription-arn ABO-ARN \
  --attribute-name FilterPolicy --attribute-value '{"typ":["bestellung"]}'
```

## Prüfen

```bash
aws sns publish --topic-arn arn:aws:sns:eu-central-1:111122223333:shop-ereignisse \
  --message "Bestellung 17" \
  --message-attributes '{"typ":{"DataType":"String","StringValue":"bestellung"}}'
```

Die Nachricht liegt nur in `versand`, nicht in `retouren`.

## Wenn es nicht geht

- Niemand bekommt etwas → Attribut fehlt beim Senden oder der Filterbereich passt nicht.
- Alle bekommen alles → beim Abo ist kein Filter gespeichert.
- Änderung wirkt nicht sofort → einige Minuten warten.

## Aufräumen

Abos, Thema, Queues.
