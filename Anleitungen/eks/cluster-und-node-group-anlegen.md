[Startseite](../../README.md) · [EKS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EKS-Cluster und Managed Node Group anlegen, kubectl verbinden (Vertiefung, Grundzüge)

**Dienst:** EKS · **Stichwörter:** eks, kubernetes, k8s, cluster, node group, managed node group, kubectl, update-kubeconfig, cluster role, node role, AmazonEKSClusterPolicy, AmazonEKSWorkerNodePolicy, access entry, worker nodes

> **Vertiefung.** Nur die Grundzüge. EKS-Cluster brauchen einige Minuten zum Erstellen, Node Groups ebenfalls. Im Zeitdruck früh starten und parallel anderes machen.

## Ziel

Ein EKS-Cluster `webshop-eks` mit einer Managed Node Group `webshop-nodes` (2 Nodes in 2 AZ). `kubectl get nodes` zeigt beide Nodes als `Ready`.

## Voraussetzungen

- VPC mit zwei öffentlichen Subnetzen in zwei AZ, siehe [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md). Die öffentlichen Subnetze müssen «auto-assign public IPv4» an haben (`MapPublicIpOnLaunch`), sonst treten die Nodes dem Cluster nicht bei.
- `kubectl` installiert (in CloudShell oder lokal). Die kubectl-Version darf höchstens eine Minor-Version von der Cluster-Version abweichen.
- AWS CLI 2.12.3 oder neuer.

## Schritte in der Konsole

1. **Cluster-Rolle** (IAM): Rolle für den Dienst EKS (Trust `eks.amazonaws.com`) mit `AmazonEKSClusterPolicy`, Name `webshop-eks-cluster-role`.
2. **Node-Rolle** (IAM): Trusted entity AWS service, Use case **EC2**. Policys `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryPullOnly` und `AmazonEKS_CNI_Policy`. Name `webshop-eks-node-role`. Nicht dieselbe Rolle wie beim Cluster.
3. **Cluster**: EKS-Konsole, **Add cluster**, **Create**. Configuration options **Custom configuration**, **Use EKS Auto Mode** aus.
   - Name `webshop-eks`, Cluster IAM role `webshop-eks-cluster-role`, Kubernetes version: neueste.
   - Cluster access: Bootstrap cluster administrator access eingeschaltet lassen (du als Ersteller bist Admin).
   - Networking: deine VPC, mindestens zwei Subnetze in zwei AZ.
   - Add-ons: die vorausgewählten (VPC CNI, CoreDNS, kube-proxy) lassen.
   - **Create**. Warten, bis Status `Active`.
4. **Node Group**: Cluster öffnen, **Compute**, Reiter **Node groups**, **Add node group**.
   - Name `webshop-nodes`, Node IAM role `webshop-eks-node-role`.
   - AMI type: Amazon Linux 2023 für x86_64 (Standard), Capacity type On-Demand, Instance type z. B. `t3.medium`.
   - Desired `2`, Minimum `2`, Maximum `3`.
   - Subnets: beide öffentlichen Subnetze.
   - **Create**. Warten, bis Status `Active`.
5. **kubectl verbinden** (CloudShell oder Terminal): Befehle unten ab Schritt 6.

## Schritte mit der CLI

Trust Policys: Cluster-Rolle mit Principal `eks.amazonaws.com` als `trust-eks.json`, Node-Rolle mit Principal `ec2.amazonaws.com` (siehe [../../Policy/vertrauen/trust-ec2.md](../../Policy/vertrauen/trust-ec2.md)) als `trust-ec2.json`.

```bash
export AWS_REGION=eu-central-1
# Aus der VPC-Anleitung: PUB_A, PUB_B

# 1. Cluster-Rolle
aws iam create-role --role-name webshop-eks-cluster-role \
  --assume-role-policy-document file://trust-eks.json
aws iam attach-role-policy --role-name webshop-eks-cluster-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSClusterPolicy
CLUSTER_ROLE=$(aws iam get-role --role-name webshop-eks-cluster-role --query Role.Arn --output text)

# 2. Node-Rolle
aws iam create-role --role-name webshop-eks-node-role \
  --assume-role-policy-document file://trust-ec2.json
aws iam attach-role-policy --role-name webshop-eks-node-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
aws iam attach-role-policy --role-name webshop-eks-node-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPullOnly
aws iam attach-role-policy --role-name webshop-eks-node-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
NODE_ROLE=$(aws iam get-role --role-name webshop-eks-node-role --query Role.Arn --output text)

# 3. Cluster anlegen (mind. zwei Subnetze in zwei AZ). Ohne --kubernetes-version nimmt EKS die Standardversion.
aws eks create-cluster --name webshop-eks --role-arn $CLUSTER_ROLE \
  --resources-vpc-config subnetIds=$PUB_A,$PUB_B

# 4. Warten, bis ACTIVE (dauert einige Minuten)
aws eks wait cluster-active --name webshop-eks

# 5. Managed Node Group
aws eks create-nodegroup --cluster-name webshop-eks --nodegroup-name webshop-nodes \
  --node-role $NODE_ROLE --subnets $PUB_A $PUB_B \
  --scaling-config minSize=2,maxSize=3,desiredSize=2 \
  --instance-types t3.medium --ami-type AL2023_x86_64_STANDARD
aws eks wait nodegroup-active --cluster-name webshop-eks --nodegroup-name webshop-nodes

# 6. kubectl mit dem Cluster verbinden (schreibt ~/.kube/config)
aws eks update-kubeconfig --region eu-central-1 --name webshop-eks
```

## Prüfen, ob es geht

```bash
aws eks describe-cluster --name webshop-eks --query cluster.status
# erwartet: "ACTIVE"

aws eks describe-nodegroup --cluster-name webshop-eks --nodegroup-name webshop-nodes \
  --query 'nodegroup.{Status:status,Skalierung:scalingConfig}'

kubectl get svc
# erwartet: Service "kubernetes" vom Typ ClusterIP

kubectl get nodes -o wide
# erwartet: 2 Nodes, STATUS Ready
```

## Typische Fehler

- `kubectl` meldet «Unauthorized» oder fehlende Rechte → du arbeitest mit einer anderen IAM-Identität als der, die den Cluster erstellt hat (z. B. Konsole als Rolle, CLI als Benutzer). Nur der Ersteller hat zuerst Zugriff → in der Konsole beim Cluster **Access**, Reiter **Access entries**, **Create access entry** für die andere Identität anlegen und eine Admin-Access-Policy mit Scope Cluster zuordnen. Mit `aws sts get-caller-identity` prüfen, wer du gerade bist.
- Node Group bleibt in `CREATING` und endet in `CREATE_FAILED`, Nodes treten nicht bei → öffentliche Subnetze ohne `MapPublicIpOnLaunch` oder ohne Route zum IGW → Subnetz-Einstellung prüfen. Achtung: Eine fehlgeschlagene Node Group lässt ihre Instanzen laufen (Kosten), bis du sie löschst.
- Cluster-Erstellung scheitert mit zu wenig Kapazität in einer AZ → andere Subnetze/AZ wählen, die Fehlermeldung nennt passende AZ.
- Node Group mit der Cluster-Rolle angelegt → geht nicht → eigene Node-Rolle mit Trust `ec2.amazonaws.com`.
- `kubectl get nodes` zeigt nichts, obwohl die Node Group `Active` ist → kubeconfig zeigt auf einen anderen Cluster → `update-kubeconfig` erneut ausführen.

## Aufräumen

Reihenfolge ist wichtig, der Cluster lässt sich mit Node Group nicht löschen.

1. Zuerst Kubernetes-Objekte entfernen, die AWS-Ressourcen erzeugt haben (z. B. Services mit Load Balancer).
2. `aws eks delete-nodegroup --cluster-name webshop-eks --nodegroup-name webshop-nodes`
3. `aws eks wait nodegroup-deleted --cluster-name webshop-eks --nodegroup-name webshop-nodes`
4. `aws eks delete-cluster --name webshop-eks`
5. `aws eks wait cluster-deleted --name webshop-eks`
6. Rollen: Policys lösen (`aws iam detach-role-policy ...`), dann `aws iam delete-role` für beide Rollen.

## Passende Policys

- [Trust Policy EC2](../../Policy/vertrauen/trust-ec2.md)
- [Verwaltete Policys](../../Policy/grundlagen/verwaltete-policys.md)
- [Service-linked Rollen](../../Policy/grundlagen/service-linked-rollen.md)
- [iam:PassRole](../../Policy/iam/iam-passrole.md)
