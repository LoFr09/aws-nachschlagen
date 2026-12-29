[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Code ändern und neu deployen

**Dienst:** Lambda · **Stichwörter:** lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration

## Ziel
Du änderst den Code einer Funktion. Mit **Deploy** (aktiv schalten) läuft die neue Fassung.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md)

## Schritte in der Konsole
1. Lambda → **Functions** → `report-schreiber` → Tab **Code**.
2. Code im Editor ändern.
3. **Deploy** klicken.
4. Warten, bis oben die Erfolgsmeldung steht.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Code als Zip-Datei | Tab **Code** → **Upload from** → **.zip file** |
| Datei oder Funktion heisst anders | **Runtime settings** → **Edit** → **Handler**, Form `datei.funktion` |
| Mehr Zeit oder Speicher | [Timeout und Speicher](timeout-und-speicher-einstellen.md) |
| Zusätzliches Python-Paket | [Layer](layer-mit-python-paket.md) |
| Alte Fassung behalten | [Version und Alias](versionen-und-alias.md) |

Zip selbst bauen: Die `.py`-Datei liegt ganz oben im Zip, nicht in einem Ordner.

## Prüfen
Tab **Test** → **Test**. Die neue Ausgabe erscheint.

## Typische Fehler
- Alte Ausgabe → **Deploy** vergessen, oder der Aufruf geht auf einen Alias mit alter Version.
- `update is in progress` → kurz warten, nochmals versuchen.
- `Unable to import module` → Datei liegt im Zip in einem Unterordner.
- `SyntaxError` → Zeile steht in der Meldung, oft stimmt die Einrückung nicht.

## Aufräumen
Nichts. Die Funktion löschst du mit [ihrer Anleitung](funktion-mit-eigener-rolle-erstellen.md).

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Testen und Logs](test-event-und-logs-pruefen.md) · [Policy: Code deployen](../../Policy/lambda/lambda-code-deployen.md) · [AWS: Zip-Pakete](https://docs.aws.amazon.com/lambda/latest/dg/configuration-function-zip.html)
