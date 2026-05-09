# CKAD (Certified Kubernetes Application Developer) Preparation Interview Questions

## Core Concepts

1. How do you design a multi-container pod using the ambassador pattern, and what problem does this pattern solve?
2. What is the difference between a liveness probe and a readiness probe, and how do misconfigured probes affect application availability?
3. How do you configure a pod to use environment variables from both a ConfigMap and a Secret simultaneously?
4. What is the process for creating a Deployment with a specific image version and then updating it to a new version using a rolling update?
5. How do you implement a Job that processes items from a queue with a specific level of parallelism?
6. What is the difference between a CronJob's `concurrencyPolicy: Allow`, `Forbid`, and `Replace` settings?
7. How do you configure resource requests and limits for a container, and what is the impact on scheduling and QoS class?
8. What is the process for creating a Service that exposes a Deployment and verifying that it routes traffic correctly?
9. How do you use the Downward API to expose pod metadata (name, namespace, labels) to a container as environment variables?
10. What is the difference between `emptyDir` and `persistentVolumeClaim` volume types for application data storage?
11. How do you implement a pod with an init container that waits for a database service to be available before starting the main container?
12. What is the process for creating a Horizontal Pod Autoscaler that scales based on CPU utilization?
13. How do you configure a pod's `terminationGracePeriodSeconds` and implement a `preStop` hook for graceful shutdown?
14. What is the difference between `kubectl create` and `kubectl apply` for managing application resources?
15. How do you use `kubectl port-forward` to test an application running in a pod without exposing it via a Service?

## Intermediate Concepts

1. How do you implement a blue-green deployment for an application using two Deployments and a single Service with label switching?
2. What is the process for creating a multi-container pod with a sidecar that ships logs to a centralized logging system?
3. How do you configure a pod to use a projected volume that combines a ServiceAccount token, ConfigMap, and Secret?
4. What is the process for implementing a canary deployment using two Deployments with different replica counts?
5. How do you use `kubectl debug` with an ephemeral container to troubleshoot a running pod without restarting it?
6. What is the process for creating a NetworkPolicy that allows a frontend pod to communicate with a backend pod but not directly with the database?
7. How do you implement a StatefulSet for a simple key-value store that requires stable network identities and persistent storage?
8. What is the process for using Helm to deploy an application with environment-specific values?
9. How do you configure a pod to run with a specific security context that prevents privilege escalation?
10. What is the process for implementing a readiness gate that delays pod readiness until an external condition is met?

## Advanced Concepts

1. How do you design a Kubernetes application architecture that handles graceful degradation when dependent services are unavailable?
2. What is the process for implementing a custom health check endpoint in an application and configuring Kubernetes probes to use it?
3. How do you implement a sidecar-based service mesh integration for an application without modifying the application code?
4. What is the process for implementing a pod disruption budget for an application to ensure availability during cluster maintenance?
5. How do you design a Kubernetes application that handles configuration changes without requiring pod restarts?

## Scenario-Based Questions

1. Your application is experiencing intermittent failures that correlate with high traffic. The liveness probe is killing pods before they can recover. How do you redesign the probe configuration?
2. A multi-container pod has a sidecar that is consuming more resources than the main application. How do you configure resource limits to prevent the sidecar from starving the main container?
3. You need to deploy an application that requires a specific initialization sequence: database migration, cache warming, then application start. How do you implement this using Kubernetes primitives?
4. An application needs to read its own pod labels to implement custom routing logic. How do you expose the pod labels to the application container?
5. You need to implement a zero-downtime deployment for an application that has a long startup time (2 minutes). How do you configure the Deployment and probes to achieve this?

## Troubleshooting Questions

1. An application is failing health checks immediately after deployment, causing the pod to be repeatedly restarted. How do you diagnose whether the issue is in the application or the probe configuration?
2. A CronJob is not creating jobs at the scheduled time. How do you diagnose whether the issue is with the schedule expression, the cluster time, or the CronJob configuration?
3. An application is unable to connect to a Service by name. DNS resolution is working for external domains. How do you diagnose the service discovery issue?
4. A pod is consuming more memory than expected and being OOMKilled. The application team says the memory usage is normal. How do you investigate the discrepancy?
5. After a Deployment update, the application is returning errors for some requests but not others. How do you diagnose whether the issue is related to the rolling update or the new application version?

## Security Questions

1. How do you configure an application pod to run with the minimum required permissions using RBAC and security contexts?
2. What is the process for implementing secret rotation for an application without causing downtime?
3. How do you prevent an application from accessing the Kubernetes API server when it does not need to?

## Monitoring & Observability Questions

1. How do you implement structured logging in a Kubernetes application to enable effective log querying and alerting?
2. What is the process for exposing custom application metrics in Prometheus format and configuring a ServiceMonitor to scrape them?

## Automation & GitOps Questions

1. How do you implement a Helm chart for an application that supports multiple deployment strategies (rolling, canary, blue-green) configurable via values?
2. How would you implement a GitOps workflow for an application where developers push code and the pipeline automatically builds, tests, and deploys to Kubernetes?

## Real-Time Production Issues

1. Your application's Deployment has been stuck in a rolling update for 30 minutes. Half the pods are running the new version and half the old version. How do you diagnose and resolve this?
2. An application is experiencing high latency that started after a ConfigMap update. The pods were not restarted. How do you verify that the new configuration is being used and roll back if necessary?
3. A critical application is being evicted from nodes due to resource pressure. The application team says they cannot reduce resource usage. How do you protect the application from eviction while maintaining cluster stability?
