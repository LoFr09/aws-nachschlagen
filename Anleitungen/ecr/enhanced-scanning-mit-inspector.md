[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Enhanced Scanning mit Amazon Inspector einschalten

**Dienst:** ECR, Inspector · **Stichwörter:** ecr, enhanced scanning, inspector, schwachstellen, vulnerability, cve, continuous scan, scan on push, SCAN_ELIGIBILITY_EXPIRED, put-registry-scanning-configuration

## Ziel
Images (Programm-Pakete) werden laufend auf Schwachstellen geprüft. Der Dienst Inspector schaut dabei ins Betriebssystem und in Programmpakete.

## Voraussetzungen
[Repository `webshop`](repository-anlegen-image-pushen.md). Achtung: Es kostet und die Einstellung gilt für **alle** Repositories der Region. Oft reicht der [einfache Scan](scan-ergebnis-ansehen.md).

## Schritte in der Konsole
1. ECR → **Private registry** → **Settings** → Scanning configuration öffnen. Alte Einstellung notieren.
2. **Scan type** → **Enhanced scanning**.
3. **Continuously scan all repositories** abwählen.
4. Filter `webshop` → **Add filter**.
5. **Save**.
6. Ein Image nach `webshop` pushen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle Repositories | Schritte 3 und 4 weglassen |
| Nur beim Hochladen prüfen | Filter bei Scan on push eintragen |
| Kostenlos oder «Basic» | [Einfacher Scan](scan-ergebnis-ansehen.md) |

## Prüfen
`webshop` öffnen → Tag anklicken: Funde mit Schweregrad erscheinen. Der erste Scan braucht einige Minuten.

## Typische Fehler
- Noch kein Ergebnis → einige Minuten warten.
- `SCAN_ELIGIBILITY_EXPIRED` → Image ist zu alt (30 Tage beim Einschalten), neu pushen.
- Repository wird nicht geprüft → Filter vergleichen.
- `AccessDenied` beim Einschalten → `inspector2:Enable` und `iam:CreateServiceLinkedRole` ergänzen.

## Aufräumen
Gleicher Weg: **Scan type** auf **Basic scanning**, alte Einstellung eintragen. War Inspector vorher aus und braucht ihn niemand: Inspector → **General settings** → **Deactivate Inspector**. Das löscht alle Funde.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Einschalten](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-enhanced-enabling.html) · [AWS: Rechte](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-enhanced-iam.html)
