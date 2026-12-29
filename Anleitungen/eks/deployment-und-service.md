[Startseite](../../README.md) · [EKS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Deployment und Service in EKS ausrollen (Vertiefung, Grundzüge)

**Dienst:** EKS · **Stichwörter:** eks, kubernetes, kubectl, deployment, service, clusterip, replicas, pod, manifest, yaml, kubectl apply, rollout status, namespace, ecr image

## Ziel
Ein Deployment sagt: «Es laufen immer 2 Kopien meines Containers.» Ein Service gibt ihnen eine gemeinsame Adresse im Cluster. Eine Kopie heisst Pod.

## Voraussetzungen
- [Cluster mit Nodes](cluster-und-node-group-anlegen.md), `kubectl` verbunden.
- [Image in ECR](../ecr/repository-anlegen-image-pushen.md).

## Schritte in der Konsole
Das geht nur mit `kubectl`, dem Befehl für Kubernetes.

1. CloudShell öffnen → `nano webshop.yaml`.
2. Text einfügen, Kontonummer anpassen, speichern:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: webshop
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webshop
  namespace: webshop
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webshop
  template:
    metadata:
      labels:
        app: webshop
    spec:
      containers:
      - name: webshop
        image: 111122223333.dkr.ecr.eu-central-1.amazonaws.com/webshop:v1
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
---
apiVersion: v1
kind: Service
metadata:
  name: webshop
  namespace: webshop
spec:
  selector:
    app: webshop
  ports:
  - port: 80
    targetPort: 80
```
3. Starten:
```bash
kubectl apply -f webshop.yaml
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 4 Kopien | `replicas: 4` |
| neue Version | Tag bei `image`, dann Schritt 3 nochmals |
| Container hört auf 8080 | `containerPort` und `targetPort` |

## Prüfen
```bash
kubectl get all -n webshop
kubectl run test -i --rm --image=busybox --restart=Never -n webshop -- wget -q -O- http://webshop
```
Erwartet: 2 Pods `Running` und deine Seite. Von aussen ist sie nicht erreichbar.

## Typische Fehler
- Pod läuft nicht → `kubectl describe pod NAME -n webshop`, Grund steht unten bei Events.
- `Pending` → Nodes sind voll.
- Startet immer neu → `kubectl logs NAME -n webshop`.
- Service leer → `app: webshop` überall gleich schreiben.

## Aufräumen
`kubectl delete namespace webshop`, danach den [Cluster](cluster-und-node-group-anlegen.md#aufräumen). Er kostet laufend.

## Mehr dazu
[Automatisch skalieren](horizontal-pod-autoscaler.md) · [Policy: ECR Pull](../../Policy/ecr/ecr-pull.md)
