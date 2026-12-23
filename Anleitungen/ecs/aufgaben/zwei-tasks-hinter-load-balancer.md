[Startseite](../../../README.md) · [ECS (Fargate)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Container-Service mit zwei Tasks hinter einem Load Balancer

**Dienst:** ECS · **Stichwörter:** fargate, service, zwei tasks, desired count 2, alb, target group ip, zwei az, hochverfügbar, whoami, health check 404

## Aufgabe

Ein Container läuft zweimal auf Fargate, in zwei Zonen. Ein Load Balancer verteilt HTTP auf beide. Von aussen kommt man nur über den Load Balancer an die Container.

## Lösung

1. **Zwei öffentliche Subnetze** in zwei Zonen.
2. **Zwei Security Groups:** Load Balancer mit Port 80 von `0.0.0.0/0`, Tasks mit Container-Port **nur von der Gruppe des Load Balancers**.
3. **Target Group:** Typ **IP-Adressen**, Port des Containers, Health-Check-Pfad, der wirklich 200 liefert. Keine Ziele eintragen.
   *Warum IP:* Fargate-Tasks sind keine Instanzen. Mit Typ «Instances» geht es nicht.
4. **Application Load Balancer:** internetfähig, beide Subnetze, Listener 80 auf die Target Group.
5. **Task Definition:** Fargate, Port, Logs. Siehe [Cluster und Task Definition](../cluster-und-task-definition-fargate.md).
6. **Service:** 2 Aufgaben, beide Subnetze, Security Group der Tasks, öffentliche IP ein, vorhandenen Load Balancer und Target Group wählen.
   *Warum öffentliche IP:* Ohne NAT Gateway holt die Task so ihr Image. Von aussen bleibt sie wegen der Security Group zu.

## Prüfen

1. Target Group: 2 Ziele `healthy`.
2. Mehrmals aufrufen. Zeigt das Image seinen Hostnamen (z. B. `traefik/whoami`), müssen zwei verschiedene erscheinen:

```bash
for i in 1 2 3 4 5 6; do curl -s http://DNS-NAME-DES-LB/ | grep Hostname; done
```

## Wenn es nicht geht

- Tasks starten und stoppen immer wieder → Health Check schlägt fehl. Pfad und Port prüfen.
- `503` → keine gesunden Ziele.
- `504` → Security Group der Tasks lässt den Load Balancer nicht zu.
- Task startet nicht → [Fehlersuche](../fehlersuche-tasks-stoppen-sofort.md).

## Aufräumen

Service auf 0 und löschen, Load Balancer, Target Group, Cluster, Task Definition, Log Group, Security Groups.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/container-orchestration/>
