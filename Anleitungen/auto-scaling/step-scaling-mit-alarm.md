[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Step Scaling mit eigenen CloudWatch-Alarmen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** step scaling, stufenweise skalieren, scaling policy, cloudwatch alarm, StepScaling, step adjustments, MetricIntervalLowerBound, execute-policy, scale out, scale in

## Ziel
Ab 60 % CPU kommt ein Server dazu, ab 80 % zwei, bis 30 % geht einer weg. Ohne Stufen ist [Target Tracking](target-tracking-cpu.md) einfacher.

## Voraussetzungen
[Auto Scaling Group `web-asg`](asg-mit-launch-template-hinter-alb.md) (Server-Gruppe) mit Min 1, Max 4.

## Schritte in der Konsole
**1. Alarm bei viel Last:**
1. CloudWatch → **All alarms** → **Create alarm** → **Select metric**.
2. **EC2** → **By Auto Scaling Group** → `web-asg`, `CPUUtilization` → **Select metric**.
3. **Static**, **Greater/Equal** `60` → **Next**.
4. Notification: **Remove** → **Next**.
5. Name `web-cpu-hoch` → **Next** → **Create alarm**.

**2. Mehr Server:**
1. EC2 → **Auto Scaling Groups** → `web-asg` → **Automatic scaling** → **Create dynamic scaling policy**.
2. Step scaling, Name `cpu-hoch`, Alarm `web-cpu-hoch`.
3. **Take the action:** Add `1` capacity units, von 60 bis 80.
4. **Add step:** Add `2`, ab 80.
5. **Instance warmup** (Aufwärmzeit) `120` → **Create**.

**3. Weniger Server:**
1. Zweiter Alarm: **Lower/Equal** `30`, Name `web-cpu-tief`.
2. Zweite Policy: Name `cpu-tief`, Alarm `web-cpu-tief`, Remove `1` → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «um 50 % vergrössern» | **percent of group** statt capacity units |
| «genau 4 Server» | **Set to** statt Add |

## Prüfen
[Last erzeugen](skalierung-mit-last-testen.md): Im Tab **Activity** startet ein neuer Server.

## Typische Fehler
- Alarm da, nichts passiert → Alarm in der Policy prüfen, Max erhöhen.
- Fehler bei den Stufen → Ende einer Stufe = Anfang der nächsten.
- Dauernd rauf und runter → Grenzen weiter auseinander.

## Aufräumen
Policys löschen, dann Alarme. Zusätzliche Server kosten.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Step Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/step-scaling-create-scale-out-policy.html)
