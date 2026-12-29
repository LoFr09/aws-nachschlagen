[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CPU-Alarm, der eine Mail schickt und eine Instanz dazunimmt

**Dienst:** CloudWatch, SNS, EC2 Auto Scaling · **Stichwörter:** cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300

## Ziel
Haben deine Server zu viel zu tun, kommt eine Mail und ein Server mehr.

## Voraussetzungen
Eine laufende Auto-Scaling-Gruppe (verwaltet gleiche Server): [Load Balancer mit Auto Scaling](load-balancer-mit-auto-scaling.md). Das Maximum muss höher sein als die gewünschte Zahl.

## Schritte
1. **SNS > Themen** (Verteiler für Nachrichten): Standard-Thema erstellen, Abonnement mit Protokoll **E-Mail** anlegen.
2. **Mail öffnen und bestätigen.** Vorher kommt nichts an.
3. **CloudWatch > Alarme > Alarm erstellen:** Metrik EC2 > **Nach Auto-Scaling-Gruppe** > `CPUUtilization` deiner Gruppe.
4. Statistik **Durchschnitt**, Zeitraum **5 Minuten**, grösser als z. B. `60`.
5. Aktion: im Zustand **Alarm** an das SNS-Thema senden. Alarm erstellen.
6. **EC2 > Auto-Scaling-Gruppen > Gruppe > Automatische Skalierung:** dynamische Richtlinie, Typ **Einfache Skalierung**, den Alarm wählen, `1` Kapazitätseinheit **hinzufügen**.
7. Kontrolle: **Alarm > Tab Aktionen** zeigt SNS **und** Skalierung.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur Mail, keine Skalierung | Schritt 6 weglassen |
| wieder verkleinern bei wenig Last | zweiter Alarm «kleiner als», Richtlinie mit **entfernen** |
| CPU immer bei etwa 50 % halten | [Target Tracking](../auto-scaling/target-tracking-cpu.md) statt Schritte 3 bis 6 |
| schneller als 5 Minuten reagieren | detailliertes Monitoring der Instanzen einschalten, kostet |

## Prüfen
1. Alarm bearbeiten, Schwelle kurz auf fast `0` setzen. Warten, bis «Alarm» steht.
2. Die Mail ist da.
3. Auto-Scaling-Gruppe > Aktivität: eine neue Instanz startet.
4. Schwelle **zurück auf den richtigen Wert** setzen.

## Typische Fehler
- Keine Mail → Abonnement steht auf «Bestätigung ausstehend». Auch im Spam schauen.
- Alarm, aber keine neue Instanz → Maximum erreicht, oder Schritt 6 fehlt.
- «Unzureichende Daten» → 5 Minuten warten, oder falsche Gruppe gewählt.
- Immer mehr Instanzen → Schwelle nach dem Test nicht zurückgestellt.

## Aufräumen
Alarm, Skalierungsrichtlinie, Abonnement und Thema löschen. Danach die Auto-Scaling-Gruppe, ihre Instanzen kosten laufend.

## Mehr dazu
[CloudWatch einfach erklärt](../cloudwatch/einfach-erklaert.md) · [Alarm mit SNS](../cloudwatch/alarm-mit-sns.md) · [Skalierung mit echter Last testen](../auto-scaling/skalierung-mit-last-testen.md)
