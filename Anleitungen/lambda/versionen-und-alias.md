[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Version veröffentlichen und Alias darauf zeigen lassen

**Dienst:** Lambda · **Stichwörter:** lambda, version, alias, publish-version, create-alias, update-alias, $LATEST, qualifier, weighted alias, routing-config, canary, rollback, traffic aufteilen

## Ziel
Eine Version ist ein eingefrorener Stand deiner Funktion. Ein Alias ist ein Name, der auf eine Version zeigt. So testest du Neues zuerst mit wenigen Aufrufen.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md)

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Versions** → **Publish new version** → **Publish**. Das ist die alte Version.
2. Tab **Aliases** → **Create alias** → Name `live`, **Version** = diese Nummer → **Save**.
3. Tab **Code** → Code ändern → **Deploy**.
4. Tab **Versions** → **Publish new version** → **Publish**.
5. Alias `live` bearbeiten → **Weighted alias** aufklappen.
6. **Additional version** = neue Nummer, **Weight** `10` → **Save**.
7. Läuft alles gut: Alias bearbeiten → **Version** = neue Nummer, Additional version entfernen → **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Halb alt, halb neu | **Weight** `50` |
| Sofort alles auf neu | Schritt 7 direkt |
| Zurück auf die alte Version | **Version** = alte Nummer |
| Trigger soll den Alias benutzen | zuerst Alias `live` öffnen, dann **Add trigger** |

## Prüfen
Alias `live` öffnen: Nummern und Prozente stimmen.

## Typische Fehler
- Keine neue Nummer → zuerst den Code ändern und **Deploy** klicken.
- Gewichtung abgelehnt → beide Versionen brauchen dieselbe Rolle und dieselbe DLQ (Queue für Fehler). `$LATEST` (der aktuelle Arbeitsstand) geht nicht.
- Falscher Code läuft → der Aufruf muss auf `report-schreiber:live` gehen.

## Aufräumen
Zuerst den Alias löschen, dann die Versionen einzeln. Nicht die ganze Funktion löschen.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Concurrency](reserved-und-provisioned-concurrency.md) · [AWS: Versionen](https://docs.aws.amazon.com/lambda/latest/dg/configuration-versions.html) · [AWS: Alias mit Gewichtung](https://docs.aws.amazon.com/lambda/latest/dg/configuring-alias-routing.html)
