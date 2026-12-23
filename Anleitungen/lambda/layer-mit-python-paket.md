[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Python-Paket als Layer bereitstellen

**Dienst:** Lambda · **Stichwörter:** lambda, layer, pip, requests, python paket, bibliothek, abhängigkeit, create-layer, publish-layer-version, no module named, Runtime.ImportModuleError, /opt/python

## Ziel
Das Paket `requests` liegt im Layer `python-pakete`. Die Funktion `report-schreiber` kann es importieren.

## Voraussetzungen
- Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md). Hier Runtime Python 3.12, x86_64.
- `pip` und `zip` lokal oder in der CloudShell.

## Schritte in der Konsole
1. Zip bauen: CLI-Schritt 1 unten.
2. Lambda → **Layers** → **Create layer**.
3. Name `python-pakete` → **Upload a .zip file** → `layer.zip`.
4. Compatible architectures **x86_64**, Compatible runtimes **Python 3.12** → **Create**.
5. Lambda → `report-schreiber` → ganz unten **Layers** → **Add a layer**.
6. **Custom layers** → `python-pakete` → Version wählen → **Add**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
FUNKTION=report-schreiber
LAYER=python-pakete

# 1. Paket in den Ordner python/ installieren und zippen.
#    Der Ordner muss genau python heissen. Version und Plattform wie bei der Funktion.
rm -rf python layer.zip
pip install requests -t python/ \
  --platform manylinux2014_x86_64 --python-version 3.12 --only-binary=:all:
zip -r layer.zip python/

# 2. Layer veröffentlichen. Jeder Aufruf erzeugt eine neue Version.
LAYER_ARN=$(aws lambda publish-layer-version \
  --layer-name $LAYER \
  --zip-file fileb://layer.zip \
  --compatible-runtimes python3.12 \
  --compatible-architectures x86_64 \
  --query LayerVersionArn --output text)
echo $LAYER_ARN

# 3. An die Funktion hängen. Der Befehl ersetzt die ganze Layer-Liste.
aws lambda update-function-configuration --function-name $FUNKTION --layers $LAYER_ARN
aws lambda wait function-updated-v2 --function-name $FUNKTION

# 4. Testcode, der das Paket braucht
cat > lambda_function.py <<'EOF'
import requests


def lambda_handler(event, context):
    return {"requests": requests.__version__, "pfad": requests.__file__}
EOF
rm -f funktion.zip && zip funktion.zip lambda_function.py
aws lambda update-function-code --function-name $FUNKTION --zip-file fileb://funktion.zip
aws lambda wait function-updated-v2 --function-name $FUNKTION
```
AWS empfiehlt, den Layer vorher mit `aws lambda create-layer` anzulegen, etwa für Tags. CLI 2.37.12 kennt den Befehl noch nicht. Lehnt AWS Schritt 2 deshalb ab: Layer in der Konsole anlegen, `LAYER_ARN` samt Versionsnummer dort kopieren, weiter bei Schritt 3.

## Prüfen, ob es geht
```bash
aws lambda invoke --function-name $FUNKTION antwort.json
cat antwort.json
```
Erwartet: kein `FunctionError`, `pfad` beginnt mit `/opt/python/`.

## Typische Fehler
- `No module named 'requests'` → der Ordner im Zip muss `python` heissen, mit `unzip -l layer.zip` prüfen.
- `No module named` bei numpy oder pandas → `--python-version` und `--platform` an die Funktion anpassen, neu bauen.
- Andere Layer sind plötzlich weg → bei `--layers` immer alle ARNs angeben, mit Leerzeichen getrennt.
- Neuer Inhalt kommt nicht an → die ARN der neuen Version anhängen.
- Anhängen wird abgelehnt → höchstens 5 Layer, mit dem Code zusammen höchstens 250 MB entpackt.

## Aufräumen
```bash
aws lambda update-function-configuration --function-name $FUNKTION --layers []
aws lambda delete-layer-version --layer-name $LAYER --version-number ${LAYER_ARN##*:}
```
Mehrere Versionen veröffentlicht: jede Nummer einzeln löschen.

## Mehr dazu
- [AWS: Layer für Python](https://docs.aws.amazon.com/lambda/latest/dg/python-layers.html)
- [AWS: Layer anlegen und löschen](https://docs.aws.amazon.com/lambda/latest/dg/layers-resource.html)
- [Container-Image als Funktion](container-image-als-funktion.md)
