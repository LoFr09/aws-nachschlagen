[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Inventar einschalten: welche Software ist wo installiert?

**Dienst:** SSM Inventory · **Stichwörter:** inventory, inventar, AWS-GatherSoftwareInventory, installierte software, version, list-inventory-entries, get-inventory, association

## Ziel
Eine Inventarliste zeigt, welche Programme in welcher Version auf deinen Servern installiert sind. AWS sammelt das automatisch.

## Voraussetzungen
Die Instanzen sind in Systems Manager **Online**: [Session Manager](session-manager-statt-ssh.md).

## Schritte in der Konsole
1. Systems Manager → **Inventory** → **Setup Inventory**.
2. **Targets**: alle Instanzen im Konto.
3. **Schedule**: jeden Tag.
4. **Parameters**: gewünschte Arten einschalten, z. B. Programme und Netzwerk.
5. **Setup Inventory**.
6. Einige Minuten warten. Dann **Fleet Manager** → Instanz öffnen → **Inventory**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur Test-Server | bei Schritt 2 ein Tag (Etikett) angeben, z. B. `Umgebung` = `test` |
| nur ein Server | bei Schritt 2 von Hand wählen |
| Updates fehlen? | [Patch Manager](patch-manager-scan-und-installation.md) |

## Prüfen
1. **State Manager**: `AWS-GatherSoftwareInventory` zeigt **Success**.
2. **Fleet Manager** → Instanz → **Inventory**: Die Liste der Programme ist da, z. B. `openssl`.

## Typische Fehler
- Liste ist leer → die erste Sammlung läuft noch.
- **Failed** → die Instanz hat schon eine andere Inventar-Regel. Nur eine pro Instanz ist erlaubt.
- Neues Programm fehlt → es erscheint erst nach der nächsten Sammlung.
- Instanz fehlt ganz → [Fehlersuche](fehlersuche-instanz-erscheint-nicht.md).

## Aufräumen
**State Manager** → die Regel mit `AWS-GatherSoftwareInventory` löschen.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [State Manager](state-manager-association.md) · [AWS: Inventory einrichten](https://docs.aws.amazon.com/systems-manager/latest/userguide/inventory-collection.html)
