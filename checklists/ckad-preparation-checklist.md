# CKAD (Certified Kubernetes Application Developer) Exam Preparation Checklist

> A comprehensive preparation checklist for the Certified Kubernetes Application Developer (CKAD) exam.

---

## 📋 Exam Overview

| Detail | Information |
|--------|-------------|
| **Exam Duration** | 2 hours |
| **Format** | Performance-based (hands-on tasks) |
| **Passing Score** | 66% |
| **Environment** | Remote proctored, browser-based terminal |
| **Allowed Resources** | kubernetes.io/docs, kubernetes.io/blog, helm.sh/docs |
| **Validity** | 3 years |

---

## 📋 Exam Domain Weights

| Domain | Weight |
|--------|--------|
| Application Design and Build | 20% |
| Application Deployment | 20% |
| Application Observability and Maintenance | 15% |
| Application Environment, Configuration and Security | 25% |
| Services and Networking | 20% |

---

## ✅ Domain 1: Application Design and Build (20%)

### Container Images
- [ ] Write a Dockerfile for a simple application
- [ ] Build and tag container images
- [ ] Use multi-stage builds to reduce image size
- [ ] Understand `CMD` vs `ENTRYPOINT` in Dockerfiles
- [ ] Push images to a container registry

### Multi-Container Pod Patterns
- [ ] Implement the **sidecar** pattern (log shipper, proxy)
- [ ] Implement the **ambassador** pattern (proxy to external service)
- [ ] Implement the **adapter** pattern (normalize output)
- [ ] Configure shared volumes between containers in a pod
- [ ] Configure shared process namespace between containers

### Init Containers
- [ ] Create pods with init containers
- [ ] Use init containers to wait for dependencies
- [ ] Use init containers for one-time setup tasks
- [ ] Understand init container execution order and failure behavior

### Jobs & CronJobs
- [ ] Create Jobs with specific `completions` and `parallelism`
- [ ] Create CronJobs with valid cron expressions
- [ ] Configure `concurrencyPolicy`: Allow, Forbid, Replace
- [ ] Configure `activeDeadlineSeconds` for Jobs
- [ ] Configure `ttlSecondsAfterFinished` for automatic cleanup

---

## ✅ Domain 2: Application Deployment (20%)

### Deployments
- [ ] Create Deployments with specific replica counts
- [ ] Perform rolling updates with `kubectl set image`
- [ ] Configure `maxSurge` and `maxUnavailable` for rolling updates
- [ ] Roll back Deployments using `kubectl rollout undo`
- [ ] Use `kubectl rollout status` to monitor updates
- [ ] Use `kubectl rollout history` to view revision history

### Deployment Strategies
- [ ] Implement blue-green deployment using label switching
- [ ] Implement canary deployment using multiple Deployments with different replica counts
- [ ] Understand when to use `Recreate` vs `RollingUpdate` strategy

### Helm
- [ ] Install a Helm chart from a repository
- [ ] Override values using `--set` and `--values`
- [ ] Upgrade and rollback Helm releases
- [ ] List and inspect Helm releases
- [ ] Uninstall Helm releases

### Kustomize
- [ ] Create a Kustomize base and overlay structure
- [ ] Apply Kustomize configurations: `kubectl apply -k`
- [ ] Use `namePrefix` and `nameSuffix` in Kustomize
- [ ] Use Kustomize patches to modify base resources

---

## ✅ Domain 3: Application Observability and Maintenance (15%)

### Probes
- [ ] Configure `livenessProbe` (HTTP, TCP, exec)
- [ ] Configure `readinessProbe` (HTTP, TCP, exec)
- [ ] Configure `startupProbe` for slow-starting applications
- [ ] Tune probe `initialDelaySeconds`, `periodSeconds`, `failureThreshold`
- [ ] Understand the impact of misconfigured probes on availability

### Logging & Debugging
- [ ] Use `kubectl logs` to view container logs
- [ ] Use `kubectl logs --previous` for crashed containers
- [ ] Use `kubectl exec` to run commands in containers
- [ ] Use `kubectl debug` with ephemeral containers
- [ ] Use `kubectl describe` to view pod events and conditions

### Monitoring
- [ ] Use `kubectl top pods` and `kubectl top nodes`
- [ ] Understand resource utilization metrics
- [ ] Interpret pod conditions and status fields

---

## ✅ Domain 4: Application Environment, Configuration and Security (25%)

### ConfigMaps
- [ ] Create ConfigMaps from literals, files, and directories
- [ ] Mount ConfigMaps as volumes
- [ ] Inject ConfigMap data as environment variables
- [ ] Use `envFrom` to inject all ConfigMap keys as env vars
- [ ] Update ConfigMaps and understand propagation behavior

### Secrets
- [ ] Create Secrets from literals and files
- [ ] Mount Secrets as volumes
- [ ] Inject Secret data as environment variables
- [ ] Understand Secret encoding (base64) vs encryption
- [ ] Use `imagePullSecrets` for private registry authentication

### Resource Management
- [ ] Configure `resources.requests` and `resources.limits`
- [ ] Understand CPU throttling vs memory OOM behavior
- [ ] Understand QoS classes: Guaranteed, Burstable, BestEffort
- [ ] Configure ResourceQuotas for namespaces
- [ ] Configure LimitRanges for default resource constraints

### Security Contexts
- [ ] Configure `runAsUser` and `runAsGroup`
- [ ] Configure `runAsNonRoot: true`
- [ ] Configure `allowPrivilegeEscalation: false`
- [ ] Configure `readOnlyRootFilesystem: true`
- [ ] Configure `capabilities.drop` and `capabilities.add`
- [ ] Configure `fsGroup` for volume ownership

### ServiceAccounts
- [ ] Create ServiceAccounts for applications
- [ ] Bind ServiceAccounts to Roles using RoleBindings
- [ ] Configure `automountServiceAccountToken: false`
- [ ] Use projected volumes for ServiceAccount tokens

### Downward API
- [ ] Expose pod name, namespace, and labels as environment variables
- [ ] Expose resource requests and limits via Downward API
- [ ] Mount pod metadata as files using Downward API volumes

---

## ✅ Domain 5: Services and Networking (20%)

### Services
- [ ] Create ClusterIP, NodePort, and LoadBalancer services
- [ ] Understand service selectors and label matching
- [ ] Configure headless services for StatefulSets
- [ ] Use `kubectl expose` to quickly create services

### Ingress
- [ ] Create Ingress resources with path-based routing
- [ ] Create Ingress resources with host-based routing
- [ ] Configure TLS for Ingress resources
- [ ] Understand `pathType`: Exact, Prefix, ImplementationSpecific

### NetworkPolicy
- [ ] Create NetworkPolicies to restrict pod communication
- [ ] Implement ingress rules with `podSelector` and `namespaceSelector`
- [ ] Implement egress rules for outbound traffic control
- [ ] Combine ingress and egress rules in a single policy

---

## ✅ Essential kubectl Commands for CKAD

```bash
# Generate YAML templates quickly
kubectl run nginx --image=nginx --dry-run=client -o yaml
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml
kubectl create service clusterip nginx --tcp=80:80 --dry-run=client -o yaml
kubectl create configmap myconfig --from-literal=key=value --dry-run=client -o yaml
kubectl create secret generic mysecret --from-literal=password=secret --dry-run=client -o yaml
kubectl create job myjob --image=busybox --dry-run=client -o yaml -- /bin/sh -c "echo hello"
kubectl create cronjob mycron --image=busybox --schedule="*/5 * * * *" --dry-run=client -o yaml

# Expose resources
kubectl expose deployment nginx --port=80 --target-port=8080
kubectl expose pod nginx --port=80 --name=nginx-service

# Scale and update
kubectl scale deployment nginx --replicas=3
kubectl set image deployment/nginx nginx=nginx:1.21
kubectl set resources deployment nginx --limits=cpu=200m,memory=256Mi

# Rollout management
kubectl rollout status deployment/nginx
kubectl rollout undo deployment/nginx
kubectl rollout history deployment/nginx --revision=2

# Labels and selectors
kubectl label pod nginx env=production
kubectl get pods -l env=production
kubectl get pods --selector="app=nginx,env=prod"

# Namespace management
kubectl config set-context --current --namespace=myapp
kubectl get pods -n kube-system
```

---

## ✅ YAML Patterns to Memorize

### Multi-container pod with shared volume
```yaml
spec:
  volumes:
  - name: shared-data
    emptyDir: {}
  containers:
  - name: main
    image: nginx
    volumeMounts:
    - name: shared-data
      mountPath: /data
  - name: sidecar
    image: busybox
    volumeMounts:
    - name: shared-data
      mountPath: /data
```

### Init container pattern
```yaml
spec:
  initContainers:
  - name: init-db
    image: busybox
    command: ['sh', '-c', 'until nslookup db; do sleep 2; done']
  containers:
  - name: app
    image: myapp
```

### Liveness and readiness probes
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 10
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## ✅ Exam Tips

- [ ] Set up aliases: `alias k=kubectl`, `export do="--dry-run=client -o yaml"`
- [ ] Enable autocomplete: `source <(kubectl completion bash)`
- [ ] Use `kubectl explain <resource>.<field>` to look up field names
- [ ] Use `--dry-run=client -o yaml` to generate YAML and then edit
- [ ] Read each question carefully — note the namespace and context
- [ ] Switch namespace at the start of each question: `kubectl config set-context --current --namespace=<ns>`
- [ ] Practice creating resources imperatively before converting to YAML
- [ ] Know how to quickly create all resource types from the command line
- [ ] Practice with `killer.sh` CKAD simulator
- [ ] Focus on speed — CKAD has many tasks in 2 hours
- [ ] Know Helm install, upgrade, rollback commands by heart
- [ ] Practice NetworkPolicy creation — it is commonly tested
