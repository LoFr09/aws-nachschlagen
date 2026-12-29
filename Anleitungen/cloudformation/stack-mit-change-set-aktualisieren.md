[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack mit einem Change Set aktualisieren

**Dienst:** CloudFormation · **Stichwörter:** change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete

## Ziel
Ein Change Set ist eine Vorschau. Du siehst, was sich am Stack ändert, bevor es passiert.

## Voraussetzungen
Ein Stack, z. B. `firma-reports-stack`: [Stack erstellen](stack-aus-vorlage-erstellen.md).

## Schritte in der Konsole
1. Vorlage ändern und speichern. Beispiel, beim Bucket unter `Properties` ergänzen:
   ```yaml
         LifecycleConfiguration:
           Rules:
             - Id: AlteVersionenLoeschen
               Status: Enabled
               NoncurrentVersionExpiration:
                 NoncurrentDays: 30
   ```
2. CloudFormation → **Stacks** → Stack wählen → **Stack actions** → **Create a change set**.
3. **Replace existing template** → **Upload a template file** → Datei wählen → **Next**.
4. Name `lifecycle-dazu` → **Next**.
5. Häkchen bei **Capabilities** setzen, falls verlangt → **Next** → **Submit**.
6. Reiter **Changes** lesen, siehe Tabelle.
7. **Execute change set**.

| Es steht | Heisst |
|---|---|
| `Add` / `Modify` / `Remove` | neu / geändert / gelöscht |
| Replacement `False` | wird nur angepasst |
| Replacement `True` | wird **neu gebaut, die alte wird gelöscht. Daten weg!** |

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur einen Parameter ändern | **Use existing template**, dann neuen Wert eingeben |
| Ohne Vorschau ändern | Stack → **Update** |

## Prüfen
Der Stack steht auf `UPDATE_COMPLETE`.

## Typische Fehler
- Change Set `FAILED` → meist hat sich nichts geändert. Nur Outputs zu ändern zählt nicht.
- `True` bei einer Datenbank oder einem Bucket → nicht ausführen, zuerst Daten sichern.
- `OBSOLETE` → der Stack wurde inzwischen geändert. Neues Change Set anlegen.
- `UPDATE_ROLLBACK_COMPLETE` → [Fehlersuche](fehlersuche-rollback.md).

## Aufräumen
Nicht ausgeführte Change Sets im Reiter **Change sets** löschen.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Policy: Lifecycle](../../Policy/s3/s3-lifecycle-regel.md) · [AWS: Change Set](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets-create.html)
