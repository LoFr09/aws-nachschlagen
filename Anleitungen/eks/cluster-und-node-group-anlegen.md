[Startseite](../../README.md) · [EKS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EKS-Cluster und Managed Node Group anlegen, kubectl verbinden (Vertiefung, Grundzüge)

**Dienst:** EKS · **Stichwörter:** eks, kubernetes, k8s, cluster, node group, managed node group, kubectl, update-kubeconfig, cluster role, node role, AmazonEKSClusterPolicy, AmazonEKSWorkerNodePolicy, access entry, worker nodes

## Ziel
Kubernetes verteilt Container auf viele Server. EKS ist Kubernetes bei AWS. Du baust das Gehirn (Cluster) und zwei Server (Nodes).

Früh starten: Beides dauert einige Minuten.

## Voraussetzungen
[VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) mit zwei öffentlichen Subnetzen in zwei AZ, automatische öffentliche IP **an**.

## Schritte in der Konsole
1. IAM → **Roles** → Rolle für den Dienst **EKS** mit `AmazonEKSClusterPolicy` → `webshop-eks-cluster-role`.
2. Zweite Rolle für **EC2** mit `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryPullOnly`, `AmazonEKS_CNI_Policy` → `webshop-eks-node-role`.
3. EKS → **Add cluster** → **Create** → **Custom configuration**, **Use EKS Auto Mode** aus.
4. `webshop-eks`, erste Rolle, neueste Version, Cluster-Admin-Zugriff an lassen.
5. VPC und beide Subnetze wählen, Add-ons so lassen → **Create**. Warten auf **Active**.
6. Cluster → **Compute** → **Add node group** → `webshop-nodes`, zweite Rolle.
7. Amazon Linux 2023, On-Demand, `t3.medium`. Desired `2`, Minimum `2`, Maximum `3`.
8. Beide Subnetze → **Create**. Warten auf **Active**.
9. Verbinden geht nur im Terminal. CloudShell öffnen:
```bash
aws eks update-kubeconfig --region eu-central-1 --name webshop-eks
```

## Prüfen
```bash
kubectl get nodes
```
Erwartet: zwei Nodes mit `Ready`.

## Typische Fehler
- «Unauthorized» → du bist nicht der Ersteller. Cluster → **Access** → **Create access entry** mit Admin-Policy.
- Node Group `CREATE_FAILED` → öffentliche IP oder Route zum Internet Gateway fehlt. Node Group löschen, ihre Server kosten weiter.
- Zu wenig Kapazität → andere AZ wählen.

## Aufräumen
1. Kubernetes-Services mit Load Balancer löschen.
2. Node Group löschen, warten, dann Cluster.
3. Beide Rollen löschen.

Cluster und Nodes kosten pro Stunde.

## Mehr dazu
[Container ausrollen](deployment-und-service.md) · [Policy: PassRole](../../Policy/iam/iam-passrole.md) · [AWS-Doku](https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html)
