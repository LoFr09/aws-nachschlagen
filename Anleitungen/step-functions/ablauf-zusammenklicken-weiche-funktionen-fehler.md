[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Ablauf zusammenklicken (Weiche, Funktionen, Fehler)

## Ziel
Ein Ablauf ruft Funktionen auf und entscheidet, wie es weitergeht. Die Daten vom Anfang bleiben dabei erhalten. Gilt, wenn beim Schritt **JSONPath** steht.

## Schritte in der Konsole
1. Ablauf öffnen → **Bearbeiten** → **Entwerfen**.
2. **AWS Lambda Invoke** hineinziehen, Funktion wählen. Nutzlast: **Zustandseingabe als Nutzlast verwenden**.
3. Kommt danach noch ein Schritt? Reiter **Eingabe/Ausgabe**:

| Einstellung | Wert |
|---|---|
| OutputPath | Haken **weg**, sonst gehen die Daten verloren |
| ResultPath | Haken, `$.antwort` (Name vom neuen Fach) |

4. **Choice** darunterziehen → Rule #1 → **Bedingungen bearbeiten**: `$.antwort.Payload.frei` · is equal to · Boolean constant · `true`.
5. An jeden Weg die passende Funktion hängen.
6. **Speichern** → **Ausführen**.

## So findest du den Weg zu einem Wert
Ausführen, Schritt anklicken, Ausgabe lesen. `$` ist der Anfang, jeder Punkt öffnet ein Fach:
```
{ "antwort": { "Payload": { "frei": true } } }
```
Das ergibt `$.antwort.Payload.frei`.

## Andere Werte in der Aufgabe?
**`Payload` stört?** Haken bei **ResultSelector**. Links der Name, den du brauchst, rechts der Weg:
```json
{ "nummer.$": "$.Payload.nummer" }
```
Das `.$` heisst: Hol den Wert. Ohne steht dort nur der Text.

**Bei einem Fehler trotzdem weiter?** Reiter **Fehlerbehandlung** → neuer Catcher:

| Feld | Wert |
|---|---|
| Errors | `States.ALL` |
| Fallback state | der Schritt, der dann kommt |
| ResultPath | `$.error` |

## Prüfen
Jeden Weg einmal ausführen, auch den mit dem Fehler.

## Typische Fehler
- Dem nächsten Schritt fehlen Daten → OutputPath hat noch einen Haken.
- «Invalid JSON» bei der Choice → Bedingung steht bei **Zugewiesene Variablen**.

## Aufräumen
Nichts nötig.

## Mehr dazu
[Weiche als Code](wenn-dann-weg-waehlen-choice.md) · [Hilfe: Ablauf ist fehlgeschlagen](hilfe-ablauf-ist-fehlgeschlagen.md) · [AWS: Eingabe und Ausgabe](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-input-output-filtering.html)

---

**Dienst:** Step Functions, Lambda · **Stichwörter:** step functions, jsonpath, choice, resultpath, resultselector, outputpath, payload, catch, catcher, fallback state, States.ALL, nutzlast, entwerfen, workflow studio, daten verloren
