# 07 — Kubernetes: Storage — PV, PVC, StorageClass

## Storage Architecture

```
Developer creates → PersistentVolumeClaim (PVC)
                                   ↓
                    K8s binds to → PersistentVolume (PV)
                                   ↓
                         Backed by → Storage (disk, NFS, cloud)
```

---

## Volume Types (ephemeral)

```yaml
volumes:
  - name: temp
    emptyDir: {}              # Empty on pod start, deleted when pod dies

  - name: config
    configMap:
      name: my-config         # From ConfigMap

  - name: secret
    secret:
      secretName: my-secret   # From Secret

  - name: host-data
    hostPath:
      path: /data             # Host directory (use carefully!)
      type: DirectoryOrCreate
```

---

## PersistentVolume (PV)

Admin-provisioned storage resource (or dynamically provisioned):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce      # One node, read-write
  persistentVolumeReclaimPolicy: Retain    # Retain | Recycle | Delete
  storageClassName: manual
  hostPath:
    path: /mnt/data       # Local path (dev only)
```

### Access Modes
| Mode | Description | Abbreviation |
|------|-------------|-------------|
| ReadWriteOnce | One node, read-write | RWO |
| ReadOnlyMany | Many nodes, read-only | ROX |
| ReadWriteMany | Many nodes, read-write | RWX |
| ReadWriteOncePod | One pod, read-write | RWOP |

---

## PersistentVolumeClaim (PVC)

Developer's request for storage:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: fast-ssd   # Must match PV or StorageClass
```

### Using PVC in a Pod/Deployment

```yaml
spec:
  containers:
    - name: db
      image: postgres:15
      volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: my-pvc
```

---

## StorageClass (Dynamic Provisioning)

Instead of pre-creating PVs, StorageClass provisions storage dynamically when PVC is created:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs      # Cloud provisioner
parameters:
  type: gp3
  iops: "3000"
  encrypted: "true"
reclaimPolicy: Delete     # Delete PV when PVC is deleted
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### Common StorageClass provisioners

| Cloud | Provisioner |
|-------|------------|
| AWS | `ebs.csi.aws.com` |
| GCP | `pd.csi.storage.gke.io` |
| Azure | `disk.csi.azure.com` |
| Local | `rancher.io/local-path` |

```bash
# List available StorageClasses
kubectl get storageclass
kubectl get sc

# Set default StorageClass
kubectl patch storageclass standard \
  -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

---

## PVC with Dynamic StorageClass

```yaml
# Just request storage — provisioner creates the disk automatically
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-ssd    # Uses StorageClass for dynamic provisioning
  resources:
    requests:
      storage: 20Gi
```

---

## Storage Commands

```bash
kubectl get pv
kubectl get pvc
kubectl get sc

kubectl describe pv my-pv
kubectl describe pvc my-pvc

# Watch PVC binding
kubectl get pvc -w

# PVC status
# Pending  → waiting to be bound to PV
# Bound    → bound to a PV
# Lost     → PV was deleted
```

---

## Reclaim Policies

| Policy | What Happens When PVC is Deleted |
|--------|----------------------------------|
| `Retain` | PV kept, data preserved. Manual cleanup required |
| `Delete` | PV and underlying storage deleted |
| `Recycle` | Deprecated — basic scrub (rm -rf) |

---

## Volume Snapshots (Production)

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: postgres-snapshot
spec:
  volumeSnapshotClassName: csi-aws-vsc
  source:
    persistentVolumeClaimName: postgres-data
```

---

## Next Steps
→ `08_CONFIG_SECRETS.md` — ConfigMaps and Secrets
