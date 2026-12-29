[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Python-Paket als Layer bereitstellen

**Dienst:** Lambda · **Stichwörter:** lambda, layer, pip, requests, python paket, bibliothek, abhängigkeit, create-layer, publish-layer-version, no module named, Runtime.ImportModuleError, /opt/python

## Ziel
Ein Layer ist ein Zusatzpaket für deine Funktion. Hier enthält er das Python-Paket `requests`.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md) mit Python 3.12 und x86_64.

## Schritte in der Konsole
1. CloudShell öffnen (Terminal in der Konsole, Symbol `>_`) und das Zip bauen. Der Ordner muss `python` heissen:

```bash
pip install requests -t python/ \
  --platform manylinux2014_x86_64 --python-version 3.12 --only-binary=:all:
zip -r layer.zip python/
```

2. CloudShell → **Actions** → **Download file** → `layer.zip`.
3. Lambda → **Layers** → **Create layer** → Name `python-pakete`.
4. **Upload a .zip file** → `layer.zip`.
5. Architectures **x86_64**, Runtimes **Python 3.12** → **Create**.
6. Funktion öffnen → ganz unten **Layers** → **Add a layer**.
7. **Custom layers** → `python-pakete` → Version wählen → **Add**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Anderes Paket | `requests` im Befehl ersetzen |
| Python 3.14 | `--python-version 3.14` und Runtime anpassen |
| arm64 | `manylinux2014_aarch64` und Architecture **arm64** |
| Fertiger Layer mit ARN (eindeutige Adresse) | **Specify an ARN** |

## Prüfen
Im Code oben `import requests` ergänzen → **Deploy** → **Test**. Es kommt kein Fehler.

## Typische Fehler
- `No module named 'requests'` → im Zip fehlt der Ordner `python`.
- `No module named` bei numpy oder pandas → Python-Version und Architektur passen nicht zur Funktion.
- Neuer Inhalt fehlt → neue Layer-Version bei der Funktion wählen.
- Anhängen abgelehnt → höchstens 5 Layer, mit Code zusammen 250 MB entpackt.

## Aufräumen
Funktion → **Layers** → **Edit** → Layer entfernen → **Save**. Die Layer-Version löschst du laut AWS-Doku per Befehl in der CloudShell:

```bash
aws lambda delete-layer-version --layer-name python-pakete --version-number 1
```

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Container-Image als Funktion](container-image-als-funktion.md) · [AWS: Layer für Python](https://docs.aws.amazon.com/lambda/latest/dg/python-layers.html) · [AWS: Layer verwalten](https://docs.aws.amazon.com/lambda/latest/dg/layers-resource.html)
