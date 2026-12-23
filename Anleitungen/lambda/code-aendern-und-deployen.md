[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Code ändern und neu deployen

**Dienst:** Lambda · **Stichwörter:** lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration

## Ziel
Neuen Python-Code in die bestehende Funktion `report-schreiber` laden und bei Bedarf Timeout, Speicher oder Handler anpassen.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).

## Schritte in der Konsole
1. Lambda → Functions → `report-schreiber` → Tab **Code**.
2. Code im Editor ändern.
3. **Deploy** klicken. Erst danach läuft der neue Code.
4. Timeout und Speicher: Tab **Configuration** → **General configuration** → **Edit** → Timeout und Memory setzen → **Save**.
5. Handler ändern (falls Datei oder Funktion anders heisst): Tab **Code** → Abschnitt **Runtime settings** → **Edit**.

## Schritte mit der CLI
```bash
FUNKTION=report-schreiber

# 1. Code ändern, dann zuerst lokal prüfen
python3 -m py_compile lambda_function.py && echo "Python ok"

# 2. Zip neu bauen (alte Datei vorher löschen, sonst landet Altes mit drin)
rm -f funktion.zip
zip funktion.zip lambda_function.py

# 3. Code hochladen
aws lambda update-function-code \
  --function-name $FUNKTION \
  --zip-file fileb://funktion.zip

# 4. Warten, bis das Update fertig ist. Vorher schlägt ein zweites Update fehl.
aws lambda wait function-updated-v2 --function-name $FUNKTION

# 5. Optional: Timeout (Sekunden), Speicher (MB) oder Handler ändern
aws lambda update-function-configuration \
  --function-name $FUNKTION \
  --timeout 30 \
  --memory-size 256 \
  --handler lambda_function.lambda_handler
aws lambda wait function-updated-v2 --function-name $FUNKTION
```

Mehrere Dateien oder ein Ordner mit Paketen: aus dem Ordner heraus zippen, damit die Dateien oben im Zip liegen.
```bash
cd mein_code/ && zip -r ../funktion.zip . && cd ..
```

## Prüfen, ob es geht
```bash
aws lambda get-function-configuration \
  --function-name report-schreiber \
  --query '{Stand:LastUpdateStatus,Timeout:Timeout,Speicher:MemorySize,Handler:Handler}'
```
Erwartet: `"Stand": "Successful"` und die neuen Werte. Danach mit einem Test-Aufruf prüfen, ob die neue Ausgabe kommt: [Test-Event und Logs prüfen](test-event-und-logs-pruefen.md).

## Typische Fehler
- `ResourceConflictException ... update is in progress` → das vorherige Update läuft noch → `aws lambda wait function-updated-v2` und dann erneut.
- Alte Ausgabe trotz neuem Code → in der Konsole nicht **Deploy** geklickt, oder in der CLI das alte Zip hochgeladen.
- `Unable to import module` → Datei im Zip in einem Unterordner → `unzip -l funktion.zip` prüfen.
- `Task timed out after ... seconds` → Timeout zu klein → Timeout erhöhen.

## Aufräumen
Nichts Eigenes. Die Funktion wird in [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md) gelöscht.

## Passende Policys
- [Code deployen dürfen](../../Policy/lambda/lambda-code-deployen.md)
