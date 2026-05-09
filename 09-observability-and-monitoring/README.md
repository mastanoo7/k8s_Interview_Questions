# Observability & Monitoring Interview Questions

## Core Concepts

1. What is the Kubernetes Metrics Server, and what are its limitations compared to a full monitoring solution like Prometheus?
2. How does Prometheus scrape metrics from Kubernetes components, and what is the role of service discovery in a dynamic cluster environment?
3. What is the difference between a Prometheus `ServiceMonitor` and a `PodMonitor` in the Prometheus Operator model?
4. How does Grafana connect to Prometheus as a data source, and what are the key components of a production Grafana deployment on Kubernetes?
5. What is `kube-state-metrics`, and how does it differ from the Metrics Server in terms of the data it exposes?
6. What is the Node Exporter, and what categories of host-level metrics does it expose for Kubernetes worker nodes?
7. How does the Alertmanager work in the Prometheus ecosystem, and what is the difference between routing, grouping, and inhibition?
8. What is the Kubernetes logging architecture, and what are the two primary logging patterns (sidecar and node-level agent)?
9. How does Fluentd differ from Fluent Bit in terms of resource consumption and use cases in a Kubernetes logging pipeline?
10. What is Loki, and how does its label-based indexing model differ from Elasticsearch's full-text indexing approach?
11. How does the ELK stack (Elasticsearch, Logstash, Kibana) integrate with Kubernetes for centralized log management?
12. What is OpenTelemetry, and how does it provide a unified standard for metrics, logs, and traces in cloud-native environments?
13. What is distributed tracing, and how does it help diagnose latency issues in microservices running on Kubernetes?
14. What is the difference between `push` and `pull` based metrics collection models, and which does Prometheus use?
15. How do you configure Prometheus recording rules, and why are they important for query performance at scale?

## Intermediate Concepts

1. How do you implement multi-tenancy in a Prometheus deployment to isolate metrics between different teams or namespaces?
2. What is Thanos or Cortex, and how do they extend Prometheus for long-term storage and global query federation?
3. How do you configure Prometheus alerting rules with appropriate `for` duration to reduce alert noise from transient issues?
4. What is the `PrometheusRule` CRD, and how does it integrate with the Prometheus Operator for declarative alert management?
5. How do you implement log-based alerting in a Kubernetes environment using Loki and Grafana?
6. What is the difference between structured and unstructured logging, and why does structured logging improve observability in Kubernetes?
7. How do you configure Fluent Bit to parse multi-line application logs (e.g., Java stack traces) correctly?
8. What is the OpenTelemetry Collector, and how does it act as a vendor-neutral telemetry pipeline in a Kubernetes cluster?
9. How do you implement SLO-based alerting using Prometheus and tools like Sloth or pyrra?
10. What is exemplar data in Prometheus, and how does it bridge metrics and distributed traces?

## Advanced Concepts

1. How would you design a scalable observability platform for a 500-node Kubernetes cluster with 1000+ microservices, covering metrics, logs, and traces?
2. What are the cardinality challenges in Prometheus, and how do high-cardinality labels impact memory usage and query performance?
3. How does eBPF-based observability (e.g., Pixie, Hubble) differ from traditional agent-based monitoring, and what are its advantages?
4. How do you implement continuous profiling in Kubernetes using tools like Parca or Pyroscope to identify CPU and memory hotspots?
5. What is the difference between black-box monitoring and white-box monitoring, and how do you implement both in a Kubernetes environment?

## Scenario-Based Questions

1. Your production cluster is experiencing intermittent latency spikes, but no individual service shows high error rates. How do you use distributed tracing to identify the root cause?
2. Prometheus is running out of memory in your cluster. You have 500 targets and high-cardinality metrics from user-generated labels. What is your remediation strategy?
3. A critical alert fires at 3 AM, but investigation shows the issue resolved itself within 2 minutes. How do you tune the alerting configuration to reduce false positives while maintaining detection sensitivity?
4. Log volume has grown 10x in the past month, causing Elasticsearch to run out of disk space. How do you implement log retention policies and reduce ingestion costs?
5. You need to implement end-to-end observability for a new microservices application being deployed to Kubernetes. Walk through your observability strategy from instrumentation to dashboards.

## Troubleshooting Questions

1. Prometheus is not scraping metrics from a newly deployed application. The ServiceMonitor is configured correctly. What are the possible causes?
2. Grafana dashboards are showing gaps in metrics data. Prometheus appears healthy. What would you investigate?
3. Alertmanager is not sending notifications even though alerts are firing in Prometheus. How do you diagnose the routing configuration?
4. Fluent Bit is dropping log records under high load. What configuration changes would you make to handle log bursts without data loss?
5. A distributed trace shows a 2-second gap between two services, but both services report normal latency. What could explain this gap?

## Security Questions

1. How do you secure Prometheus endpoints to prevent unauthorized access to sensitive metrics data in a production cluster?
2. What are the security risks of exposing Grafana without authentication, and how do you implement SSO integration for Grafana in a Kubernetes environment?
3. How do you ensure that log data containing PII is masked or filtered before being shipped to a centralized logging system?

## Monitoring & Observability Questions

1. What are the four golden signals of monitoring, and how do you implement dashboards for each in a Kubernetes environment?
2. How do you implement a USE (Utilization, Saturation, Errors) method dashboard for Kubernetes node and pod resources?
3. What Kubernetes-specific metrics would you include in an executive-level SLA dashboard?

## Automation & GitOps Questions

1. How do you manage Prometheus alerting rules and Grafana dashboards as code in a GitOps workflow?
2. How would you automate the deployment of a complete observability stack (Prometheus, Grafana, Loki, Tempo) using a Helm umbrella chart?

## Real-Time Production Issues

1. Your monitoring system itself is down during a production incident. How do you diagnose the Kubernetes cluster without Prometheus and Grafana?
2. A sudden spike in log volume from a misbehaving application is causing the logging pipeline to fall behind, resulting in delayed alerts. What is your immediate response?
3. After a cluster upgrade, several Prometheus targets show `UP=0` status. The pods are running and healthy. What is the likely cause, and how do you restore monitoring coverage?
