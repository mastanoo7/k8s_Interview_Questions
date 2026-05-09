# Kubernetes Incident Response Checklist

> A structured incident response guide for Kubernetes platform incidents, from detection to postmortem.

---

## 🚨 Phase 1: Detection & Triage (0–5 minutes)

### Initial Assessment
- [ ] Acknowledge the alert and assign an incident commander
- [ ] Determine incident severity (P1/P2/P3/P4) based on user impact
- [ ] Open an incident channel (Slack, Teams, or bridge call)
- [ ] Notify stakeholders based on severity level
- [ ] Start an incident timeline document

### Quick Health Check
```bash
# Check overall cluster health
kubectl get nodes
kubectl get pods -A --field-selector=status.phase!=Running

# Check recent events
kubectl get events --sort-by='.lastTimestamp' -A | tail -50

# Check component status
kubectl get componentstatuses

# Check control plane pods
kubectl get pods -n kube-system
```

- [ ] Verify API server is responsive
- [ ] Check node status (any NotReady nodes?)
- [ ] Check for widespread pod failures
- [ ] Check etcd health
- [ ] Review Grafana dashboards for anomalies
- [ ] Check Alertmanager for related firing alerts

---

## 🚨 Phase 2: Containment (5–15 minutes)

### Scope Assessment
- [ ] Identify affected namespaces and services
- [ ] Determine blast radius (how many users/services are impacted)
- [ ] Check if the issue is spreading or stable
- [ ] Identify the approximate start time of the incident

### Immediate Containment Actions
- [ ] If a bad deployment is the cause: `kubectl rollout undo deployment/<name>`
- [ ] If a node is causing issues: `kubectl cordon <node-name>`
- [ ] If a pod is causing cluster-wide issues: `kubectl delete pod <pod-name>`
- [ ] If a misconfigured resource is the cause: revert via GitOps or `kubectl apply`
- [ ] If a security incident: isolate affected pods with NetworkPolicy
- [ ] Enable maintenance mode or circuit breakers if available

### Traffic Management
- [ ] Redirect traffic away from affected services if possible
- [ ] Scale up healthy replicas to absorb load
- [ ] Activate failover to secondary cluster if available
- [ ] Update status page with incident information

---

## 🚨 Phase 3: Investigation (15–60 minutes)

### Diagnostic Commands
```bash
# Pod-level investigation
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
kubectl logs <pod-name> -n <namespace> --timestamps=true

# Node-level investigation
kubectl describe node <node-name>
ssh <node-ip>
journalctl -u kubelet -n 200
journalctl -u containerd -n 100

# Resource investigation
kubectl top pods -A --sort-by=cpu
kubectl top nodes

# Event investigation
kubectl get events -n <namespace> --sort-by='.lastTimestamp'

# Network investigation
kubectl exec -it <pod> -- curl <service>:<port>
kubectl exec -it <pod> -- nslookup <service>

# etcd investigation
etcdctl endpoint health --cluster
etcdctl endpoint status --cluster
```

### Investigation Areas
- [ ] Check recent deployments or configuration changes
- [ ] Review Kubernetes audit logs for suspicious activity
- [ ] Check resource utilization trends (CPU, memory, disk, network)
- [ ] Verify external dependencies (databases, APIs, cloud services)
- [ ] Check for certificate expiry issues
- [ ] Review CNI plugin logs for network issues
- [ ] Check storage backend health
- [ ] Review admission webhook logs

---

## 🚨 Phase 4: Resolution (Variable)

### Resolution Steps
- [ ] Identify root cause with high confidence before making changes
- [ ] Document each change made during resolution
- [ ] Test fix in a non-production environment if time permits
- [ ] Apply fix with rollback plan ready
- [ ] Verify fix resolves the issue without introducing new problems
- [ ] Monitor for 15–30 minutes after fix to confirm stability

### Common Resolution Actions
- [ ] Roll back a deployment: `kubectl rollout undo deployment/<name>`
- [ ] Restart a deployment: `kubectl rollout restart deployment/<name>`
- [ ] Delete and recreate a stuck pod: `kubectl delete pod <pod-name>`
- [ ] Uncordon a node: `kubectl uncordon <node-name>`
- [ ] Restore etcd from backup (last resort)
- [ ] Scale up resources (nodes, pod replicas)
- [ ] Fix RBAC or NetworkPolicy misconfiguration
- [ ] Renew expired certificates

---

## 🚨 Phase 5: Recovery Verification (Post-Fix)

- [ ] All pods are in Running state
- [ ] All nodes are in Ready state
- [ ] Service endpoints are populated and healthy
- [ ] Application health checks are passing
- [ ] Error rates have returned to baseline
- [ ] Latency has returned to baseline
- [ ] No new alerts are firing
- [ ] Affected users can access the service
- [ ] Monitoring dashboards show normal metrics

---

## 🚨 Phase 6: Communication

### During Incident
- [ ] Update incident channel every 15–30 minutes with status
- [ ] Update status page with current impact and ETA
- [ ] Notify affected teams of workarounds if available
- [ ] Escalate to vendor support if needed (cloud provider, software vendor)

### After Resolution
- [ ] Send all-clear notification to stakeholders
- [ ] Update status page with resolution
- [ ] Schedule postmortem within 48–72 hours
- [ ] Preserve evidence (logs, metrics, screenshots) before they expire

---

## 🚨 Phase 7: Postmortem

### Postmortem Template
- [ ] **Incident Summary**: What happened, when, and what was the impact?
- [ ] **Timeline**: Chronological sequence of events from detection to resolution
- [ ] **Root Cause**: What was the underlying cause?
- [ ] **Contributing Factors**: What conditions allowed this to happen?
- [ ] **Detection**: How was the incident detected? Was detection timely?
- [ ] **Response**: What went well? What could have been faster?
- [ ] **Action Items**: Specific, assignable tasks to prevent recurrence
- [ ] **Lessons Learned**: What did the team learn from this incident?

### Action Item Categories
- [ ] Monitoring improvements (add missing alerts, fix noisy alerts)
- [ ] Runbook updates (document new resolution procedures)
- [ ] Infrastructure improvements (add redundancy, fix single points of failure)
- [ ] Process improvements (change review processes, approval gates)
- [ ] Training needs (knowledge gaps identified during incident)

---

## 🚨 Severity Definitions

| Severity | Definition | Response Time | Escalation |
|----------|------------|---------------|------------|
| P1 | Complete service outage, all users affected | Immediate | VP/Director |
| P2 | Partial outage, >25% users affected | 15 minutes | Manager |
| P3 | Degraded performance, <25% users affected | 1 hour | Team Lead |
| P4 | Minor issue, no user impact | Next business day | Team |
