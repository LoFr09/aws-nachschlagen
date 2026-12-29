[Startseite](../../../README.md) · [ECS (Fargate)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Container-Service mit zwei Tasks hinter einem Load Balancer

**Dienst:** ECS · **Stichwörter:** fargate, service, zwei tasks, desired count 2, alb, target group ip, zwei az, hochverfügbar, whoami, health check 404

## Aufgabe

Ein Container läuft zweimal auf Fargate (ohne eigene Server), in zwei Zonen. Ein Load Balancer verteilt HTTP auf beide. Von aussen kommt man nur über den Load Balancer an die Container.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. **Zwei öffentliche Subnetze** in zwei Zonen.
2. **Zwei Security Groups** (Firewalls): Load Balancer mit Port 80 von `0.0.0.0/0`. Tasks mit dem Container-Port, Quelle nur die Gruppe des Load Balancers.
3. **Target Group:** Typ **IP-Adressen**, Port des Containers, ein Pfad, der wirklich 200 liefert. Keine Ziele eintragen.
4. **Application Load Balancer:** internetfähig, beide Subnetze, Listener 80 auf die Target Group.
5. **Task Definition:** Fargate, Port, Logs.
6. **Service:** 2 Aufgaben, beide Subnetze, Security Group der Tasks, öffentliche IP ein, vorhandenen Load Balancer und Target Group wählen.

Warum so?
- Fargate-Tasks sind keine Instanzen. Darum Typ IP.
- Ohne NAT Gateway holt der Task sein Image über die öffentliche IP. Die Security Group hält ihn trotzdem zu.

Jeder Klick einzeln: [Task Definition](../cluster-und-task-definition-fargate.md), dann [Service hinter ALB](../service-hinter-alb-zwei-az.md).

</details>

## Prüfen

1. Target Group: 2 Ziele `healthy`.
2. DNS-Namen des Load Balancers im Browser mehrmals neu laden. Zeigt das Image seinen Hostnamen (zum Beispiel `traefik/whoami`), erscheinen zwei verschiedene.

## Wenn es nicht geht

- Tasks starten und stoppen immer wieder → Pfad und Port des Health Checks prüfen.
- `503` → keine gesunden Ziele.
- `504` → Security Group der Tasks lässt den Load Balancer nicht zu.
- Task startet nicht → [Fehlersuche](../fehlersuche-tasks-stoppen-sofort.md).

## Aufräumen

Service auf 0 und löschen, Load Balancer, Target Group, Cluster, Task Definition, Log Group, Security Groups. Tasks und Load Balancer kosten laufend.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/container-orchestration/>
