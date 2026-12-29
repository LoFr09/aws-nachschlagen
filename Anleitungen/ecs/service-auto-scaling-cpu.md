[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service Auto Scaling auf CPU einrichten (Target Tracking)

**Dienst:** ECS · **Stichwörter:** ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy

## Ziel
Bei viel Last startet ECS mehr Tasks (laufende Container), bei wenig Last weniger. Ziel sind 50 % CPU, mit 2 bis 4 Tasks.

## Voraussetzungen
[Laufender Service `webshop-api`](service-hinter-alb-zwei-az.md)

## Schritte in der Konsole
1. ECS → `webshop-cluster` → Service `webshop-api` → **Update service**.
2. **Service auto scaling** aufklappen und einschalten.
3. Minimum `2`, Maximum `4`.
4. Policy type **Target tracking** (Zielwert halten), Name `cpu50`.
5. Metrik `ECSServiceAverageCPUUtilization`, Zielwert `50`.
6. **Update**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nach Speicher | `ECSServiceAverageMemoryUtilization` |
| Nach Anfragen pro Task | `ALBRequestCountPerTarget` |
| In Stufen, eigene Schwelle | zuerst [Alarm](../cloudwatch/alarm-mit-sns.md) anlegen, dann Policy type **Step Scaling** |
| Langsamer oder schneller | Cooldown (Wartezeit in Sekunden) |
| EC2-Instanzen skalieren | [Auto Scaling Group](../auto-scaling/target-tracking-cpu.md) |

## Prüfen
1. Service öffnen: Minimum 2, Maximum 4 und `cpu50` sind sichtbar.
2. CloudWatch → **Alarms**: zwei Alarme mit `TargetTracking`. Diese nie von Hand ändern.

## Typische Fehler
- «No scalable resources» → du bist im Dienst AWS Auto Scaling. Richtig ist der Service in ECS.
- Skaliert nicht herunter → während eines Deployments (Ausrollen) macht ECS das nicht. Warten.
- Bleibt bei 4 trotz Last → Maximum erhöhen.

## Aufräumen
**Update service** → **Service auto scaling** ausschalten → **Update**. Danach den [Service löschen](service-hinter-alb-zwei-az.md). Jeder Task kostet laufend.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Policy: CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md) · [AWS: Target Tracking für ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/target-tracking-create-policy.html)
