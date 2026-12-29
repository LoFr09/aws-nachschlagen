[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instanz vor Scale-in schützen oder auf Standby setzen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** scale-in protection, instance protection, standby, enter-standby, exit-standby, wartung, instanz aus gruppe nehmen, set-instance-protection, ProtectedFromScaleIn

## Ziel
- **Schutz:** Die Gruppe beendet diesen Server (Instanz) nicht, wenn sie kleiner wird (Scale-in).
- **Standby:** Du nimmst einen Server für Arbeiten heraus, ohne dass er ersetzt wird.

## Voraussetzungen
[Auto Scaling Group `web-asg`](asg-mit-launch-template-hinter-alb.md) (Server-Gruppe) mit mindestens 2 Instanzen, Min 1.

## Schritte in der Konsole
**Schutz:**
1. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Instance management**.
2. Instanz markieren → **Actions** → **Set scale-in protection** → bestätigen.

**Standby:**
1. Instanz markieren → **Actions** → **Set to Standby**.
2. **Replace instance** abwählen, sonst startet ein Ersatz.
3. `standby` eintippen → **Set to Standby**.
4. Arbeit am Server machen.
5. Instanz markieren → **Actions** → **Set to InService** → bestätigen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| alle neuen Server schützen | Tab **Details** → **Advanced configurations** → **Edit** → **Instance scale-in protection** |
| auch gegen Löschen von Hand | [Termination Protection](../ec2/termination-protection-und-stop-schutz.md) |
| während der Arbeit gleich viele Server | bei Standby **Replace instance** angekreuzt lassen |

## Prüfen
Tab **Instance management**: Die Instanz ist als geschützt markiert. Bei Wartung steht `Standby`, danach wieder `InService`.

## Typische Fehler
- Standby geht nicht → Desired würde kleiner als Min. Min senken.
- Zurück in Betrieb geht nicht → Desired würde grösser als Max. Max erhöhen.
- Geschützter Server wurde ersetzt → Er war krank, davor schützt es nicht.
- Gruppe wird nicht kleiner → Zu viele Server sind geschützt.

## Aufräumen
Instanz → **Actions** → **Remove scale-in protection**. Server im Standby kosten weiter.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Schutz](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-instance-protection.html) · [AWS: Standby](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-enter-exit-standby.html)
