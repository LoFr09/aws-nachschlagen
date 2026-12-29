[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Scan-Ergebnis eines Images ansehen

**Dienst:** ECR · **Stichwörter:** ecr, image scan, scan on push, schwachstellen, vulnerabilities, cve, findings, severity, critical, high, basic scanning, describe-image-scan-findings

## Ziel
ECR prüft dein Image (Programm-Paket) auf bekannte Schwachstellen. Du siehst, wie viele es gibt und wie schlimm sie sind.

## Voraussetzungen
[Image `webshop:v1` in ECR](repository-anlegen-image-pushen.md)

## Schritte in der Konsole
1. ECR → **Repositories** → `webshop` öffnen.
2. Kein Ergebnis da? Image anhaken → **Scan**.
3. Kurz warten, Seite neu laden.
4. Auf das Tag `v1` klicken.
5. Status und Schwachstellen (Vulnerabilities) lesen. Sie sind nach Schweregrad sortiert.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Bei jedem Push automatisch | **Private registry** → **Scanning** → **Basic scanning** → bei **Scan on push filters** `webshop` eintragen |
| Laufend prüfen, auch Python- oder Node-Pakete | [Enhanced Scanning](enhanced-scanning-mit-inspector.md) |
| Nur `CRITICAL` nennen | in der Liste nach Schweregrad schauen |
| Schwachstellen beheben | neueres Basis-Image im `FROM` des Dockerfiles, neu bauen und pushen |

## Prüfen
Der Status ist **Complete**. Keine Einträge heisst: nichts gefunden. Das ist ein gültiges Ergebnis.

## Typische Fehler
- Kein Ergebnis → Scan on push war beim Hochladen aus. Von Hand starten.
- Zweiter Scan abgelehnt → ein Image lässt sich nur einmal in 24 Stunden prüfen.
- **Scan** geht nicht → Enhanced Scanning ist an, dort startet man nicht von Hand.

## Aufräumen
Nichts. Der Scan legt nichts an.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Von Hand scannen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/manual-scan.html) · [AWS: Ergebnis ansehen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/describe-scan-findings.html)
