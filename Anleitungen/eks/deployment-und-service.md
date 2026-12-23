[Startseite](../../README.md) · [EKS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Deployment und Service in EKS ausrollen (Vertiefung, Grundzüge)

**Dienst:** EKS · **Stichwörter:** eks, kubernetes, kubectl, deployment, service, clusterip, replicas, pod, manifest, yaml, kubectl apply, rollout status, namespace, ecr image

> **Vertiefung.** Nur die Grundzüge.

## Ziel

Im Namespace `webshop` läuft ein Deployment `webshop` mit 2 Pods aus dem ECR-Image `webshop:v1`. Ein Service `webshop` verteilt Anfragen im Cluster an die Pods.

## Voraussetzungen

- Cluster mit Node Group und verbundenem `kubectl`, siehe [cluster-und-node-group-anlegen.md](cluster-und-node-group-anlegen.md).
- Image in ECR, siehe [../ecr/repository-anlegen-image-pushen.md](../ecr/repository-anlegen-image-pushen.md). Die Node-Rolle hat `AmazonEC2ContainerRegistryPullOnly`, darum dürfen die Nodes aus ECR ziehen.

## Schritte in der Konsole

Kubernetes-Objekte legst du mit `kubectl` an (CloudShell oder Terminal). In der EKS-Konsole kannst du sie danach beim Cluster ansehen.

## Schritte mit der CLI

Datei `webshop.yaml`:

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
  labels:
    app: webshop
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
          limits:
            cpu: 250m
---
apiVersion: v1
kind: Service
metadata:
  name: webshop
  namespace: webshop
  labels:
    app: webshop
spec:
  selector:
    app: webshop
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

Die `resources.requests.cpu` braucht der Horizontal Pod Autoscaler später, um Prozent auszurechnen.

```bash
# 1. YAML prüfen (Syntax), dann anwenden
python3 -c "import yaml; list(yaml.safe_load_all(open('webshop.yaml'))); print('YAML ok')"
kubectl apply -f webshop.yaml

# 2. Warten, bis das Deployment ausgerollt ist
kubectl rollout status deployment/webshop -n webshop

# 3. Neues Image ausrollen: in webshop.yaml das Tag auf v2 ändern und erneut anwenden
kubectl apply -f webshop.yaml
kubectl rollout status deployment/webshop -n webshop
```

## Prüfen, ob es geht

```bash
kubectl get all -n webshop
# erwartet: 2 Pods Running, deployment.apps/webshop 2/2, service/webshop vom Typ ClusterIP

# Aufruf aus dem Cluster heraus (temporärer Pod, wird danach gelöscht)
kubectl run -i --tty testclient --rm --image=busybox --restart=Never -n webshop \
  -- /bin/sh -c "wget -q -O- http://webshop"
# erwartet: HTML deiner Seite
```

Der Service hat nur eine Cluster-interne IP. Für Zugriff von aussen braucht es den AWS Load Balancer Controller (ALB über Ingress oder NLB über Service). Das ist hier nicht abgedeckt.

## Typische Fehler

- Pods starten nicht, weil das Image nicht gezogen werden kann (Pod wartet, `kubectl get pods` zeigt keinen `Running`-Status) → Image-URI oder Tag falsch, oder Node-Rolle ohne ECR-Pull-Rechte → `kubectl describe pod <name> -n webshop`, unten bei Events steht der Grund.
- Pods bleiben `Pending` → sie lassen sich keinem Node zuteilen, meist zu wenig Ressourcen → `kubectl get nodes`, Events mit `kubectl describe pod` lesen, Requests senken oder Nodes hinzufügen.
- Service liefert nichts → `selector` passt nicht zu den Pod-Labels → `app: webshop` an beiden Stellen gleich schreiben. `kubectl describe service webshop -n webshop` zeigt unter Endpoints die Pod-IPs; leer heisst: kein Pod passt.
- `kubectl apply` meldet einen YAML-Fehler → Einrückung (nur Leerzeichen) oder fehlendes `---` zwischen den Objekten.
- Pods starten immer wieder neu (Spalte RESTARTS steigt) → Anwendung im Container stürzt ab → `kubectl logs <pod> -n webshop`.

## Aufräumen

1. `kubectl delete namespace webshop` (löscht Deployment, Pods und Service darin).

## Passende Policys

- [ECR Pull](../../Policy/ecr/ecr-pull.md)
