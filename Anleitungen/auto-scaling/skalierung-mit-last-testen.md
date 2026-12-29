[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Skalierung mit künstlicher CPU-Last testen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht

## Ziel
Du lässt die Server (Instanzen) absichtlich viel rechnen und siehst zu, wie neue dazukommen.

## Voraussetzungen
- [Auto Scaling Group mit CPU-Regel](target-tracking-cpu.md), Max grösser als Desired
- Die Server sind in [Systems Manager](../ssm/run-command-ausfuehren.md) sichtbar

## Schritte in der Konsole
1. Systems Manager → **Run Command** → **Run command** → `AWS-RunShellScript`.
2. Bei **Commands** einfügen (10 Minuten Last, hört von selbst auf):
```bash
timeout 600 bash -c 'for i in $(seq $(nproc)); do yes > /dev/null & done; wait'
```
3. **Targets:** Tag `Name` = `web-asg` → **Run**.
4. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Activity** offen lassen und ab und zu neu laden.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Last sofort stoppen | Run Command mit `pkill yes` |
| länger testen | `600` (Sekunden) erhöhen |
| schneller reagieren | Im Launch Template (Vorlage) **Detailed CloudWatch monitoring** einschalten, kostet extra |

## Prüfen
1. Nach einigen Minuten steht im Tab **Activity** «Launching a new EC2 instance».
2. CloudWatch → **Alarms**: `AlarmHigh` geht auf `In alarm`.
3. Nach dem Test fällt die Zahl langsam zurück. Abbauen dauert länger als Aufbauen.

## Typische Fehler
- Nichts passiert → 5 bis 10 Minuten warten, Messwerte kommen nur alle 5 Minuten.
- CPU bleibt tief → Run Command hat keinen Server erreicht. Tag prüfen.
- `In alarm`, aber keine neuen Server → Max ist erreicht.
- Neue Server werden gleich ersetzt → [Health Check prüfen](../elb/health-check-einstellen-und-fehler-finden.md).

## Aufräumen
Warten, bis Desired wieder unten ist, oder im Tab **Details** → **Group details** → **Edit** auf `2` setzen. Zusätzliche Server kosten.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [Policy: Run Command](../../Policy/secrets-ssm-kms/ssm-run-command.md) · [AWS: Detailed Monitoring](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/manage-detailed-monitoring.html)
