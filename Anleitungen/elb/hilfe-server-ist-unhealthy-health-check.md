[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Server ist unhealthy (Health Check)

## Ziel
Der Load Balancer ruft bei jedem Server regelmässig eine Seite auf. Kommt keine gute Antwort, ist der Server `unhealthy` und bekommt keine Besucher.

## Zuerst: den Grund finden
1. EC2 → **Target Groups** → deine Gruppe → Tab **Targets**.
2. **Health status details** lesen und unten suchen.

## Fall 1: Keine Antwort
```
Request timed out (Target.Timeout)
```
**Das heisst:** Die Firewall des Servers lässt den Load Balancer nicht durch.

**Das machst du:** Security Group des Servers öffnen. Den Port der Webseite erlauben, als Quelle die Security Group des Load Balancers.

## Fall 2: Falsche Antwort
```
Target.ResponseCodeMismatch
```
**Das heisst:** Der Server antwortet, aber nicht mit `200` (alles gut).

**Das machst du:** Bei `403` fehlt meistens `index.html`. Bei `404` gibt es die Seite nicht: Tab **Health checks** → **Edit** → **Health check path** korrigieren.

## Fall 3: Webserver läuft nicht
```
Target.FailedHealthChecks
```
**Das heisst:** Der Server läuft, aber das Webprogramm darauf nicht, oder auf einem anderen Port.

**Das machst du:** Webserver starten und den Port vergleichen. Kam er nie hoch: [Startskript prüfen](../ec2/hilfe-startskript-laeuft-nicht-user-data.md).

## Fall 4: Der Server wird nicht benutzt
```
Target.NotInUse
```
**Das heisst:** Der Load Balancer schickt niemanden zu dieser Gruppe.

**Das machst du:** Beim Load Balancer den Listener auf diese Gruppe zeigen lassen. Auch die Zone des Servers muss eingeschaltet sein.

## Seltener
- `Target.InvalidState`: Der Server ist gestoppt oder beendet.
- `Elb.InitialHealthChecking`: Die erste Prüfung läuft noch. Warten.

## Andere Werte in der Aufgabe?
Tab **Health checks** → **Edit** → **Advanced health check settings**:

| In der Aufgabe steht | Eintragen |
|---|---|
| alle 10 Sekunden prüfen | **Interval** `10` |
| nach 2 Fehlern krank | **Unhealthy threshold** `2` |
| Weiterleitung ist in Ordnung | **Success codes** `200-399` |

## Prüfen
Tab **Targets**: Alle Server sind `healthy`.

## Typische Fehler
- Grund unklar → Auf dem Server `curl -i http://localhost/` eingeben. Kommt `200`, ist die Firewall schuld.

## Aufräumen
Nichts angelegt. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)

---

**Dienst:** Elastic Load Balancing · **Stichwörter:** health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch, Group, Ziele
