# Kubernetes Observability Checklist

> A comprehensive checklist for implementing and validating observability in production Kubernetes environments.

---

## 📊 Metrics Collection

### Prometheus Setup
- [ ] Prometheus is deployed with persistent storage for metrics retention
- [ ] Prometheus has sufficient CPU and memory resources
- [ ] Prometheus retention period is configured appropriately (default: 15 days)
- [ ] Prometheus is deployed with high availability (2+ replicas or Thanos/Cortex)
- [ ] Prometheus Operator is used for declarative configuration
- [ ] `ServiceMonitor` resources are created for all critical services
- [ ] `PodMonitor` resources are created for pods without services
- [ ] Prometheus scrape interval is tuned (default: 15s, reduce for high-cardinality targets)
- [ ] Recording rules are created for expensive queries
- [ ] Prometheus federation or remote write is configured for long-term storage

### Core Kubernetes Metrics
- [ ] `kube-state-metrics` is deployed and scraped by Prometheus
- [ ] Node Exporter DaemonSet is deployed on all nodes
- [ ] Metrics Server is deployed for HPA and `kubectl top`
- [ ] API server metrics are scraped: `/metrics` endpoint
- [ ] etcd metrics are scraped
- [ ] kubelet metrics are scraped: `/metrics` and `/metrics/cadvisor`
- [ ] CoreDNS metrics are scraped
- [ ] Ingress controller metrics are scraped

### Application Metrics
- [ ] Applications expose metrics in Prometheus format
- [ ] Custom metrics are labeled with meaningful dimensions
- [ ] High-cardinality labels (user IDs, request IDs) are avoided in metrics
- [ ] Business metrics (transaction rate, error rate) are instrumented
- [ ] SLI metrics are defined and instrumented

---

## 📊 Alerting

### Alertmanager Setup
- [ ] Alertmanager is deployed with HA (2+ replicas)
- [ ] Alertmanager is configured with appropriate receivers (PagerDuty, Slack, email)
- [ ] Alert routing is configured to send alerts to the right teams
- [ ] Alert grouping is configured to reduce notification noise
- [ ] Inhibition rules are configured to suppress dependent alerts
- [ ] Silences are used for planned maintenance windows

### Critical Alerts
- [ ] Node CPU utilization > 80% for 15 minutes
- [ ] Node memory utilization > 85% for 15 minutes
- [ ] Node disk utilization > 80%
- [ ] Pod CrashLoopBackOff detected
- [ ] Pod OOMKilled detected
- [ ] Deployment replica count below desired
- [ ] PVC usage > 80%
- [ ] etcd disk latency > 100ms
- [ ] API server error rate > 1%
- [ ] API server request latency p99 > 1s
- [ ] Certificate expiry within 30 days
- [ ] Node NotReady condition
- [ ] CoreDNS error rate elevated

### SLO Alerts
- [ ] Error budget burn rate alerts are configured (fast burn + slow burn)
- [ ] Availability SLO breach alert is configured
- [ ] Latency SLO breach alert is configured
- [ ] Multi-window, multi-burn-rate alerting is implemented

---

## 📊 Dashboards

### Grafana Setup
- [ ] Grafana is deployed with persistent storage for dashboards
- [ ] Grafana is connected to Prometheus as a data source
- [ ] Grafana is connected to Loki for log correlation
- [ ] SSO/LDAP authentication is configured
- [ ] Dashboard provisioning is automated via ConfigMaps or GitOps

### Required Dashboards
- [ ] Cluster overview: node count, pod count, resource utilization
- [ ] Node detail: CPU, memory, disk, network per node
- [ ] Namespace overview: resource usage per namespace
- [ ] Workload health: Deployment, StatefulSet, DaemonSet status
- [ ] Pod detail: CPU, memory, restart count, network
- [ ] Service/Ingress traffic: request rate, error rate, latency
- [ ] etcd health: leader changes, disk latency, DB size
- [ ] API server: request rate, error rate, latency by verb
- [ ] SLO dashboard: error budget, burn rate, availability
- [ ] Persistent volume usage

---

## 📊 Logging

### Log Collection
- [ ] Fluent Bit or Fluentd DaemonSet is deployed on all nodes
- [ ] Logs are collected from all container stdout/stderr
- [ ] Logs are parsed and structured (JSON preferred)
- [ ] Multi-line log handling is configured (Java stack traces, etc.)
- [ ] Log enrichment with pod metadata (namespace, pod name, labels)
- [ ] Log buffering is configured to handle backpressure
- [ ] Log shipping to centralized store (Loki, Elasticsearch, CloudWatch)

### Log Management
- [ ] Log retention policy is defined and enforced
- [ ] Log index lifecycle management is configured (Elasticsearch)
- [ ] Log volume is monitored and alerts are set for spikes
- [ ] Sensitive data (PII, credentials) is masked before shipping
- [ ] Log-based alerts are configured for critical error patterns
- [ ] Log search and query interface is available (Kibana, Grafana/Loki)

---

## 📊 Distributed Tracing

- [ ] OpenTelemetry Collector is deployed
- [ ] Applications are instrumented with OpenTelemetry SDK
- [ ] Trace sampling rate is configured appropriately
- [ ] Traces are exported to a tracing backend (Jaeger, Tempo, Zipkin)
- [ ] Trace-to-log correlation is implemented
- [ ] Trace-to-metric correlation (exemplars) is implemented
- [ ] Service dependency map is available from trace data

---

## 📊 Observability Validation

### Health Checks
- [ ] All critical services have readiness and liveness probes
- [ ] Startup probes are configured for slow-starting applications
- [ ] Probe failure thresholds are tuned to avoid false positives
- [ ] Synthetic monitoring (Blackbox Exporter) is configured for external endpoints

### Observability Coverage
- [ ] All production namespaces have metrics coverage
- [ ] All production services have dashboards
- [ ] All critical alerts have runbooks linked
- [ ] On-call rotation has access to all observability tools
- [ ] Observability tools themselves are monitored (meta-monitoring)
- [ ] Observability data is retained for post-incident analysis (minimum 30 days)
