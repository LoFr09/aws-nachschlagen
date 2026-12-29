[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auto Scaling Group auf andere Launch-Template-Version stellen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** launch template version, $Latest, $Default, neue version, version wechseln, zurück zur alten version, rollback, update-auto-scaling-group, modify-launch-template

## Ziel
Ein Launch Template ist die Vorlage für neue Server. Du stellst die Gruppe auf eine neue Version um oder zurück auf eine alte.

| Version in der Gruppe | Die Gruppe nimmt |
|---|---|
| feste Nummer, z. B. `2` | immer diese, am sichersten |
| `Default` | die als Standard markierte |
| `Latest` | immer die neueste, auch eine kaputte |

## Voraussetzungen
[Auto Scaling Group `web-asg`](asg-mit-launch-template-hinter-alb.md) (Server-Gruppe) mit Vorlage `web-lt`.

## Schritte in der Konsole
1. EC2 → **Launch Templates** → `web-lt` → **Actions** → **Modify template (Create new version)**.
2. Wert ändern → **Create template version**.
3. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Details**.
4. **Launch template** → **Edit** → **Version** wählen → **Update**.
5. Laufende Server ersetzen: Tab **Instance refresh** → [Start instance refresh](instance-refresh.md).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| grösserer Server | Schritt 2: **Instance type** |
| neue Webseite | Schritt 2: **User data** (Startskript) |
| zurück zur alten Version | Schritte 3 bis 5 mit alter Nummer |

## Prüfen
Tab **Instance management**: Alle Instanzen zeigen die neue Versionsnummer.

## Typische Fehler
- Alte Server bleiben → Schritt 5 fehlt.
- Neue Version wirkt nicht → Gruppe steht auf `Default`. Launch Template → **Actions** → **Set default version**.
- `valid fully-formed launch template` → Die Meldung nennt am Ende den falschen Wert.

## Aufräumen
Launch Template → **Actions** → **Delete template version**, nie die benutzte. Server kosten weiter.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [Launch Template anlegen](../ec2/launch-template-anlegen.md) · [AWS: Gruppe ändern](https://docs.aws.amazon.com/autoscaling/ec2/userguide/update-auto-scaling-group.html)
