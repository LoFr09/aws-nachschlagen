[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Scan-Ergebnis eines Images ansehen

**Dienst:** ECR · **Stichwörter:** ecr, image scan, scan on push, schwachstellen, vulnerabilities, cve, findings, severity, critical, high, basic scanning, describe-image-scan-findings

## Ziel

Für das Image `webshop:v1` sehen, ob der Scan fertig ist und wie viele Befunde es pro Schweregrad gibt.

## Voraussetzungen

- Image `webshop:v1` im Repository, siehe [repository-anlegen-image-pushen.md](repository-anlegen-image-pushen.md).
- Scan on push war beim Push an. Sonst den Scan von Hand starten (unten, Schritt 1 der CLI).

## Schritte in der Konsole

1. ECR-Konsole, Repository `webshop` öffnen.
2. Image mit Tag `v1` anklicken.
3. Im Bereich zum Scan stehen Status und Befunde (Vulnerabilities) mit Schweregrad. Steht dort kein Ergebnis, ist der Scan noch nicht fertig oder Scan on push war aus.
4. Scan nachträglich starten: in der Image-Liste das Image auswählen und den Scan von dort starten, oder per CLI (unten).

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1

# 1. Nur nötig, wenn Scan on push beim Push aus war: Scan von Hand starten
aws ecr start-image-scan --repository-name webshop --image-id imageTag=v1

# 2. Warten, bis der Scan fertig ist
aws ecr wait image-scan-complete --repository-name webshop --image-id imageTag=v1

# 3. Status und Anzahl Befunde pro Schweregrad
aws ecr describe-image-scan-findings --repository-name webshop --image-id imageTag=v1 \
  --query '{Status:imageScanStatus.status,Befunde:imageScanFindings.findingSeverityCounts}'

# 4. Einzelne Befunde auflisten (Name und Schweregrad)
aws ecr describe-image-scan-findings --repository-name webshop --image-id imageTag=v1 \
  --query 'imageScanFindings.findings[].[severity,name]' --output table
```

## Prüfen, ob es geht

Schritt 3 zeigt `"Status": "COMPLETE"`. Unter `Befunde` steht die Anzahl pro Schweregrad, z. B. `{"MEDIUM": 1}`. Ist dort nichts eingetragen, hat der Scan keine Befunde gemeldet.

Übersicht über alle Images mit Tag (`describe-images` liefert beim Basic Scanning keine Scan-Ergebnisse mehr):

```bash
for TAG in $(aws ecr list-images --repository-name webshop --filter tagStatus=TAGGED \
  --query 'imageIds[].imageTag' --output text); do
  echo $TAG
  aws ecr describe-image-scan-findings --repository-name webshop --image-id imageTag=$TAG \
    --query '{Status:imageScanStatus.status,Befunde:imageScanFindings.findingSeverityCounts}'
done
```

## Typische Fehler

- Kein Scan-Ergebnis → Scan on push war beim Push aus → Scan von Hand starten (Schritt 1). Für künftige Pushes Scan on push einschalten.
- `Befunde` leer, obwohl `COMPLETE` → der Scan hat nichts gefunden. Das ist ein gültiges Ergebnis, kein Fehler.
- Abfrage mit `--image-id imageTag=latest` findet nichts → das Tag gibt es nicht → mit `describe-images` die echten Tags nachsehen.

## Aufräumen

Nichts. Der Scan legt keine eigenen Ressourcen an.

## Passende Policys

- [ECR Pull](../../Policy/ecr/ecr-pull.md)
