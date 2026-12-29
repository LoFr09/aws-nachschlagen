[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instanzen patchen: zuerst prüfen, dann installieren

**Dienst:** SSM Patch Manager, EC2 · **Stichwörter:** patch, update, scan, install, AWS-RunPatchBaseline, patch baseline, missing patches, reboot, NoReboot, describe-instance-patch-states, compliance

## Ziel
Patches sind Updates, die Sicherheitslücken schliessen. Du siehst zuerst, was fehlt, und installierst es dann.

## Voraussetzungen
- Die Instanz ist in Systems Manager **Online**: [Session Manager](session-manager-statt-ssh.md).
- Sie kann Pakete laden: Internet, NAT Gateway oder bei Amazon Linux ein S3-Endpoint.

## Schritte in der Konsole
**Nur prüfen**
1. Systems Manager → **Patch Manager** → **Patch now**.
2. **Patching operation** → **Scan**.
3. **Instances to patch** → **Patch only the target instances I specify** → Instanz wählen.
4. **Patch now** und das Ergebnis ansehen.

**Installieren**
1. Nochmals **Patch now**, jetzt **Scan and install**.
2. **Reboot option** → **Reboot if needed**. Die Instanz ist dann kurz weg.
3. Instanz wählen → **Patch now**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «ohne Neustart» | **Don't reboot my instances** |
| Neustart erst nachts | **Schedule a reboot time** |
| alle Server | **Patch all instances** |
| jede Woche automatisch | [Wartungsfenster](maintenance-window-anlegen.md) |

## Prüfen
**Patch Manager** → **Compliance reporting**: Bei der Instanz fehlt nichts mehr und nichts ist gescheitert.

## Typische Fehler
- **Failed** → Instanz kann keine Pakete laden. NAT Gateway oder Endpoint prüfen.
- Ganz neues Update fehlt in der Liste → bei Amazon Linux 2023 wartet AWS 7 Tage damit.
- Neustart steht noch aus → Instanz neu starten und nochmals **Scan**.

## Aufräumen
Nichts. Die Updates bleiben installiert.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: Patch now](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-patch-now-on-demand.html)
