[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Ablauf zusammenklicken (Weiche, Funktionen, Fehler)

## Ziel
Ein Ablauf ist eine Kette von Kästchen. Jedes Kästchen macht etwas und gibt seine Daten dem nächsten weiter. Hier baust du so eine Kette mit der Maus.

Beispiel: Eine Bestellung kommt herein. Ist die Ware da, bekommt der Kunde eine Zusage, sonst eine Absage.

## Schritte in der Konsole
Ablauf öffnen → **Bearbeiten** → **Entwerfen**.

### 1. Eine Funktion aufrufen
Zieh **AWS Lambda Invoke** ins Bild und wähl rechts die Funktion aus.

### 2. Die Daten behalten
Sonst bleibt nur die Antwort der Funktion übrig, und die Bestellung ist weg. Kommt noch ein Kästchen danach, öffne **Eingabe/Ausgabe**:
- **OutputPath:** Haken weg.
- **ResultPath:** Haken setzen und `$.lager` eintragen. Die Antwort liegt dann im Fach `lager`, neben der Bestellung. Den Namen wählst du.

### 3. Nachschauen, wo der Wert liegt
Speichern, **Ausführen**, Kästchen anklicken, Ausgabe lesen:
```
{ "kunde": "Mia", "lager": { "Payload": { "da": true } } }
```
Geh von aussen nach innen. `$` ist der Anfang, jeder Punkt öffnet ein Fach: `$.lager.Payload.da`.

### 4. Eine Frage stellen
Zieh **Choice** darunter. Öffne Rule #1 → **Bedingungen bearbeiten** und trag ein: `$.lager.Payload.da`, **is equal to**, **Boolean constant**, `true`.

Rule #1 ist der Weg für Ja, **Default** der für alles andere. Häng an beide ein Kästchen.

### 5. Einen Notausgang bauen
Bei einem Fehler bricht der ganze Ablauf ab. Soll er weitergehen, öffne beim Kästchen **Fehlerbehandlung** → neuer Catcher:
- **Errors:** `States.ALL` (jeder Fehler)
- **Fallback state:** das Kästchen, das dann kommt
- **ResultPath:** `$.error`, damit die Daten bleiben

## Andere Werte in der Aufgabe?
Manchmal darf `Payload` nicht dazwischen liegen. Dann setz bei **ResultSelector** den Haken und passe das Wort `da` an:
```json
{ "da.$": "$.Payload.da" }
```
Links steht der Name, rechts der Weg. Das `.$` gehört immer dazu.

## Prüfen
Führ jeden Weg einmal aus: Ja, Nein und Fehler.

## Typische Fehler
- Beim nächsten Kästchen fehlen Daten → **OutputPath** hat noch einen Haken.
- «Invalid JSON» → die Frage steht im falschen Feld. Sie gehört in **Bedingungen bearbeiten**.
- Du findest diese Felder nicht → sie gibt es nur, wenn beim Kästchen **JSONPath** steht.

## Aufräumen
Nichts nötig.

## Mehr dazu
[Einfach erklärt](einfach-erklaert.md) · [Weiche als Code](wenn-dann-weg-waehlen-choice.md) · [Hilfe: Ablauf ist fehlgeschlagen](hilfe-ablauf-ist-fehlgeschlagen.md) · [AWS: Eingabe und Ausgabe](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-input-output-filtering.html)

---

**Dienst:** Step Functions, Lambda · **Stichwörter:** step functions, jsonpath, choice, resultpath, resultselector, outputpath, payload, catch, catcher, fallback state, States.ALL, nutzlast, entwerfen, workflow studio, daten verloren
