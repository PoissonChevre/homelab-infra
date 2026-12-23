# Stockage NFS (TrueNAS)

Volumes persistants du cluster, stockés sur TrueNAS via csi-driver-nfs.

## Prérequis
- TrueNAS : partage NFSv4 `/mnt/tank/k8s`, Maproot `root`, Hosts = nœuds du cluster
- OPNsense : `k8s_nodes` vers `TrueNAS`, TCP 2049
- Nouveau nœud : l'ajouter dans l'alias `k8s_nodes` ET dans Hosts du partage

## Installation
```
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs -n kube-system --version 4.13.6
kubectl apply -f storageclass.yaml
```

## Test
```
kubectl apply -f test-pvc.yaml
kubectl get pvc test-nfs    # attendu : Bound
kubectl delete -f test-pvc.yaml
```

`Retain` : le PV et le dossier sur le NAS sont à supprimer à la main.
Bases de données : préférer un stockage local.
