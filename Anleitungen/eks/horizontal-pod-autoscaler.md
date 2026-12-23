[Startseite](../../README.md) · [EKS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Horizontal Pod Autoscaler auf CPU einrichten (Vertiefung, Grundzüge)

**Dienst:** EKS · **Stichwörter:** eks, kubernetes, hpa, horizontal pod autoscaler, autoscaling, pods skalieren, cpu, metrics server, kubectl autoscale, kubectl get hpa, averageutilization, replicas, last erzeugen

> **Vertiefung.** Nur die Grundzüge. Der HPA skaliert **Pods**, nicht Nodes. Die Node Group skaliert nicht von selbst mit.

## Ziel

Das Deployment `webshop` skaliert zwischen 2 und 6 Pods und hält die durchschnittliche CPU-Auslastung bei 50 Prozent der angefragten CPU.

## Voraussetzungen

- Deployment mit `resources.requests.cpu`, siehe [deployment-und-service.md](deployment-und-service.md). Ohne CPU-Request kann der HPA keine Prozent ausrechnen.
- **Metrics Server** im Cluster. Er ist in EKS nicht vorinstalliert.

## Schritte in der Konsole

1. Metrics Server: EKS-Konsole, Cluster `webshop-eks`, **Add-ons**, **Get more add-ons**, unter Community add-ons **Metrics Server** wählen, Next, **Create**.
2. Den HPA legst du mit `kubectl` an (unten).

## Schritte mit der CLI

Metrics Server ohne Konsole (Manifest-Weg aus der EKS-Doku):

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl get deployment metrics-server -n kube-system
# erwartet: READY 1/1
kubectl top nodes
# erwartet: CPU- und Memory-Werte pro Node
```

HPA als Datei `webshop-hpa.yaml`:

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

```bash
kubectl apply -f webshop-hpa.yaml
```

Kurzweg ohne Datei: `kubectl autoscale deployment webshop -n webshop --cpu-percent=50 --min=2 --max=6`. In neueren kubectl-Versionen ist `--cpu-percent` durch `--cpu=50%` ersetzt. Die YAML-Datei funktioniert unabhängig davon.

## Prüfen, ob es geht

```bash
kubectl get hpa -n webshop
# erwartet: TARGETS z. B. 0%/50%, MINPODS 2, MAXPODS 6, REPLICAS 2

# Last erzeugen (in einem zweiten Terminal), Abbruch mit Ctrl+C
kubectl run -i --tty lastgenerator --rm --image=busybox --restart=Never -n webshop \
  -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://webshop; done"

# Im ersten Terminal mehrmals ansehen
kubectl get hpa webshop -n webshop
```

Erwartet: Unter Last steigt TARGETS über 50 Prozent und REPLICAS nach einer Weile über 2. Ohne Last sinkt REPLICAS wieder auf 2. Das Herunterskalieren wartet standardmässig fünf Minuten.

## Typische Fehler

- TARGETS zeigt `<unknown>/50%` → Metrics Server fehlt oder läuft nicht, oder das Deployment hat keinen CPU-Request → Metrics Server installieren, `resources.requests.cpu` setzen.
- `kubectl top nodes` meldet `Error from server (Forbidden)` → deine Kubernetes-Rechte reichen nicht zum Lesen der Metriken → Access Entry mit passender Access Policy.
- Es skaliert nicht über eine bestimmte Zahl → `maxReplicas` erreicht, oder die neuen Pods bleiben `Pending`, weil die Nodes voll sind → `kubectl get pods -n webshop`, ggf. Node Group vergrössern.
- HPA zeigt auf das falsche Ziel → `scaleTargetRef.name` und Namespace müssen genau zum Deployment passen.

## Aufräumen

1. `kubectl delete hpa webshop -n webshop`
2. Metrics Server: über die Konsole als Add-on entfernen, oder `kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`.
3. Danach Deployment und Cluster, siehe [deployment-und-service.md](deployment-und-service.md) und [cluster-und-node-group-anlegen.md](cluster-und-node-group-anlegen.md).

## Passende Policys

- [Verwaltete Policys](../../Policy/grundlagen/verwaltete-policys.md)
