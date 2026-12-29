[Startseite](../../README.md) · [EKS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Horizontal Pod Autoscaler auf CPU einrichten (Vertiefung, Grundzüge)

**Dienst:** EKS · **Stichwörter:** eks, kubernetes, hpa, horizontal pod autoscaler, autoscaling, pods skalieren, cpu, metrics server, kubectl autoscale, kubectl get hpa, averageutilization, replicas, last erzeugen

## Ziel
Der Horizontal Pod Autoscaler (HPA) startet bei viel Last mehr Kopien deines Containers (Pods) und räumt sie danach wieder ab. Neue Server startet er nicht.

## Voraussetzungen
Das [Deployment `webshop`](deployment-und-service.md) mit `requests: cpu`.

## Schritte in der Konsole
1. EKS → `webshop-eks` → **Add-ons** → **Get more add-ons** → **Metrics Server** (misst die CPU) → Next → **Create**.
2. Der Rest geht nur mit `kubectl`. CloudShell öffnen → `nano webshop-hpa.yaml` → Text einfügen:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webshop
  namespace: webshop
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webshop
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```
3. Starten:
```bash
kubectl apply -f webshop-hpa.yaml
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 3 bis 10 Kopien | `minReplicas`, `maxReplicas` |
| ab 70 % CPU | `averageUtilization: 70` |
| anderes Deployment | `scaleTargetRef: name` und `namespace` |

## Prüfen
Last erzeugen, mit Ctrl+C beenden:
```bash
kubectl run last -i --tty --rm --image=busybox --restart=Never -n webshop \
  -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://webshop; done"
```
In einem zweiten Terminal:
```bash
kubectl get hpa -n webshop
```
Erwartet: TARGETS steigt über 50 %, REPLICAS über 2. Ohne Last geht es nach etwa fünf Minuten zurück.

## Typische Fehler
- `<unknown>/50%` → Metrics Server fehlt, oder das Deployment hat kein `requests: cpu`.
- Nicht mehr Pods → `maxReplicas` erreicht, oder Pods sind `Pending`, weil die Nodes voll sind.

## Aufräumen
`kubectl delete hpa webshop -n webshop`, Add-on entfernen, dann den [Cluster](cluster-und-node-group-anlegen.md#aufräumen). Er kostet laufend.

## Mehr dazu
[AWS: Horizontal Pod Autoscaler](https://docs.aws.amazon.com/eks/latest/userguide/horizontal-pod-autoscaler.html)
