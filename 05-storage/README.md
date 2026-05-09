# Storage Interview Questions

## Core Concepts

1. What is the difference between a Kubernetes Volume and a PersistentVolume, and why does the distinction matter for stateful applications?
2. How does the PersistentVolume lifecycle work, including the phases: Available, Bound, Released, and Failed?
3. What is a PersistentVolumeClaim, and how does Kubernetes match a PVC to an available PV using access modes and storage class?
4. What are the three PersistentVolume access modes (`ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany`), and which storage backends support each?
5. What is a StorageClass, and how does it enable dynamic provisioning of PersistentVolumes?
6. How does the `reclaimPolicy` field on a StorageClass or PV affect what happens to the underlying storage when a PVC is deleted?
7. What is a CSI (Container Storage Interface) driver, and how does it replace the legacy in-tree volume plugins?
8. How do you configure a default StorageClass in a cluster, and what happens when a PVC is created without specifying a StorageClass?
9. What is the difference between `emptyDir`, `hostPath`, and `configMap` volume types, and what are the use cases and risks of each?
10. How does Kubernetes handle volume mounting for pods scheduled on different nodes, and what is the `WaitForFirstConsumer` binding mode?
11. What is a VolumeSnapshot, and how does it enable point-in-time recovery for stateful applications?
12. How does the `subPath` field in a volume mount work, and when would you use it in a production deployment?
13. What is the difference between block storage and file storage in the context of Kubernetes PersistentVolumes?
14. How do StatefulSets use `volumeClaimTemplates` to provision unique PVCs for each replica?
15. What is the `ReadWriteOncePod` access mode introduced in Kubernetes 1.22, and how does it differ from `ReadWriteOnce`?

## Intermediate Concepts

1. How do you resize a PersistentVolumeClaim online without downtime, and what are the prerequisites for volume expansion?
2. What is the CSI driver topology feature, and how does it ensure volumes are provisioned in the same availability zone as the pod?
3. How do you implement storage tiering in Kubernetes using multiple StorageClasses with different performance characteristics?
4. What is the `volumeBindingMode: WaitForFirstConsumer` setting, and why is it critical for multi-zone clusters?
5. How do you back up and restore PersistentVolumes using Velero, and what are the limitations of volume snapshot-based backups?
6. What is the difference between a CSI node plugin and a CSI controller plugin, and what responsibilities does each have?
7. How do you configure a StorageClass to use a specific provisioner with custom parameters for an NFS or Ceph backend?
8. What is the impact of `fsGroup` in a pod's security context on volume ownership and permissions?
9. How do you handle storage for a distributed database (e.g., Cassandra) on Kubernetes where each node requires exclusive access to its data?
10. What is the `dataSource` field in a PVC spec, and how does it enable cloning volumes or restoring from snapshots?

## Advanced Concepts

1. How would you design a multi-tenant storage architecture in Kubernetes where different teams have isolated storage quotas and performance guarantees?
2. What are the challenges of running stateful workloads like PostgreSQL on Kubernetes at scale, and how do you address them operationally?
3. How does the Kubernetes volume health monitoring feature work, and how do CSI drivers report volume degradation to the cluster?
4. What is the Container Object Storage Interface (COSI), and how does it extend Kubernetes to manage object storage buckets?
5. How do you implement cross-cluster volume replication for disaster recovery in a multi-cluster Kubernetes environment?

## Scenario-Based Questions

1. A StatefulSet pod is stuck in `Pending` because its PVC cannot be bound. The StorageClass uses dynamic provisioning. Walk through your diagnostic process to identify the root cause.
2. A developer accidentally deleted a PVC that was bound to a PV with `reclaimPolicy: Delete`. The underlying data has been lost. How do you implement safeguards to prevent this in the future?
3. Your application requires shared read-write storage across 5 pods running on different nodes. The current StorageClass only supports `ReadWriteOnce`. How do you redesign the storage architecture?
4. A PVC resize request has been pending for 20 minutes. The PVC shows `FileSystemResizePending` condition. What are the possible causes, and how do you complete the resize?
5. After a node failure, a pod with a PVC is rescheduled to a new node but fails to start because the volume cannot be attached. What is the likely cause, and how do you resolve it?

## Troubleshooting Questions

1. A pod is stuck in `ContainerCreating` state with the error `Unable to attach or mount volumes`. What are the most common causes, and how do you diagnose them?
2. A PV is in `Released` state but cannot be rebound to a new PVC. What is the cause, and how do you make the PV available again?
3. An application is experiencing slow I/O performance on a PersistentVolume. How do you diagnose whether the issue is at the storage backend, CSI driver, or application level?
4. A VolumeSnapshot creation is failing with a timeout error. What components are involved, and how do you trace the failure?
5. After a cluster upgrade, existing PVCs using an in-tree volume plugin are no longer functioning. What is the migration path to CSI?

## Security Questions

1. How do you prevent pods from mounting arbitrary host paths using admission controllers or Pod Security Standards?
2. What are the security risks of using `hostPath` volumes in production, and how do you enforce restrictions cluster-wide?
3. How do you encrypt data at rest for PersistentVolumes, and what is the difference between storage-level and application-level encryption?

## Monitoring & Observability Questions

1. What metrics would you monitor for PersistentVolume usage and capacity to proactively prevent storage exhaustion?
2. How do you set up alerts for PVC binding failures and volume attachment errors in a production cluster?

## Automation & GitOps Questions

1. How do you manage StorageClass configurations and PV provisioner settings as code in a GitOps workflow?
2. How would you automate volume snapshot scheduling and retention policies using Kubernetes CronJobs or external tools?

## Real-Time Production Issues

1. Your production database pod is experiencing I/O errors, and the underlying PV shows degraded status. The CSI driver is reporting volume health issues. What is your immediate response and recovery plan?
2. A storage backend outage has caused 50 pods across multiple namespaces to be stuck in `ContainerCreating`. How do you triage the impact and communicate the incident while working on recovery?
3. After a cloud provider maintenance event, several PVs are in a `Failed` state and cannot be reattached. How do you recover the data and restore service with minimal data loss?
