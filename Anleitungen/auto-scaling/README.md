[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EC2 Auto Scaling

Wofür: Anzahl Server automatisch anpassen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [EC2 Auto Scaling einfach erklärt](einfach-erklaert.md)**

## Üben

- [Zu festen Zeiten mehr Instanzen laufen lassen](aufgaben/feste-zeiten-skalieren.md)
- [Load Balancer mit Auto Scaling über zwei Zonen](../ablaeufe/load-balancer-mit-auto-scaling.md)
- [CPU-Alarm, der eine Mail schickt und eine Instanz dazunimmt](../ablaeufe/alarm-mit-mail-und-skalierung.md)

## Anleitungen

- [Auto Scaling Group mit Launch Template hinter einem ALB](asg-mit-launch-template-hinter-alb.md)
- [Auto Scaling Group ohne Load Balancer](asg-ohne-load-balancer.md)
- [Mail, wenn die Auto Scaling Group Instanzen startet oder beendet](benachrichtigung-bei-skalierung.md)
- [ELB Health Check in der Auto Scaling Group einschalten](elb-health-check-einschalten.md)
- [Fehlersuche: Auto Scaling Group startet keine Instanzen](fehlersuche-instanzen-starten-nicht.md)
- [Instance Refresh: laufende Instanzen auf neue Launch-Template-Version bringen](instance-refresh.md)
- [Instanz vor Scale-in schützen oder auf Standby setzen](instanz-schutz-und-standby.md)
- [Auto Scaling Group auf andere Launch-Template-Version stellen](launch-template-version-wechseln.md)
- [Lifecycle Hook: Instanz erst nach fertigem Setup in Betrieb nehmen](lifecycle-hook-beim-starten.md)
- [Auto Scaling Group mit mehreren Instanztypen und Spot](mixed-instances-mit-spot.md)
- [Skalierung mit künstlicher CPU-Last testen](skalierung-mit-last-testen.md)
- [Skalieren nach Anfragen pro Instanz (ALBRequestCountPerTarget)](skalierung-nach-anfragen-pro-ziel.md)
- [Worker nach Länge der SQS-Queue skalieren](skalierung-nach-queue-laenge.md)
- [Step Scaling mit eigenen CloudWatch-Alarmen](step-scaling-mit-alarm.md)
- [Target Tracking Scaling Policy auf CPU-Auslastung](target-tracking-cpu.md)
- [Warm Pool: vorbereitete Instanzen für schnelles Hochskalieren](warm-pool.md)
