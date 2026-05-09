# Service Mesh Interview Questions

## Core Concepts

1. What is a service mesh, and what problems does it solve that cannot be addressed by Kubernetes Services and NetworkPolicy alone?
2. How does the sidecar proxy pattern work in Istio, and what is the role of the Envoy proxy in the data plane?
3. What is the difference between the control plane and data plane in a service mesh architecture?
4. How does Istio's `istiod` component consolidate the functions of Pilot, Citadel, and Galley from earlier Istio versions?
5. What is mutual TLS (mTLS) in a service mesh, and how does it differ from one-way TLS in terms of identity verification?
6. How does Istio implement traffic management using `VirtualService` and `DestinationRule` resources?
7. What is the difference between Istio and Linkerd in terms of architecture, resource overhead, and operational complexity?
8. How does Envoy proxy implement circuit breaking, and what are the key configuration parameters?
9. What is a `ServiceEntry` in Istio, and how does it allow the mesh to manage traffic to external services?
10. How does Istio's `PeerAuthentication` policy enforce mTLS between services in a namespace?
11. What is the difference between `STRICT` and `PERMISSIVE` mTLS modes in Istio, and when would you use each during a migration?
12. How does Linkerd's data plane differ from Istio's in terms of proxy implementation and resource consumption?
13. What is an `AuthorizationPolicy` in Istio, and how does it implement L7 access control between services?
14. How does a service mesh implement observability, and what telemetry data does it collect without application code changes?
15. What is the `Gateway` resource in Istio, and how does it differ from a Kubernetes Ingress resource?

## Intermediate Concepts

1. How do you implement a canary deployment using Istio traffic splitting between two versions of a service?
2. What is the difference between Istio's `VirtualService` retry policy and a circuit breaker, and when would you use each?
3. How do you implement fault injection in Istio for chaos engineering and resilience testing?
4. What is the Istio `Sidecar` resource, and how does it optimize Envoy proxy configuration by limiting the services each proxy needs to know about?
5. How do you configure Istio to handle egress traffic, and what are the security implications of allowing unrestricted egress?
6. What is the difference between Istio's `DestinationRule` `trafficPolicy` and `VirtualService` routing rules?
7. How does Linkerd's automatic mTLS work without requiring certificate management by operators?
8. What is the Istio `EnvoyFilter` resource, and when would you use it versus a standard Istio traffic management resource?
9. How do you implement rate limiting in Istio using Envoy's local rate limiting or an external rate limit service?
10. What is the operational impact of adding a service mesh to an existing Kubernetes cluster, and how do you plan a phased rollout?

## Advanced Concepts

1. How would you design a multi-cluster service mesh using Istio's multi-primary or primary-remote deployment models?
2. What are the performance overhead implications of a service mesh at scale, and how do you measure and optimize proxy resource consumption?
3. How does Istio handle certificate rotation for mTLS, and what is the role of the SPIFFE/SPIRE identity framework?
4. What are the challenges of running a service mesh in a cluster with strict Pod Security Standards, and how do you address them?
5. How do you implement a zero-downtime migration from no service mesh to Istio in a production cluster with 100+ services?

## Scenario-Based Questions

1. After installing Istio, several services start experiencing increased latency. How do you determine whether the latency is caused by the sidecar proxy or the application, and how do you tune the proxy configuration?
2. A service is receiving traffic from an unexpected source despite an `AuthorizationPolicy` that should block it. How do you debug Istio policy enforcement?
3. You need to implement traffic mirroring to test a new version of a service with production traffic without affecting users. How do you configure this in Istio?
4. After enabling strict mTLS in a namespace, some services stop communicating. How do you identify which services are not mesh-enrolled and resolve the connectivity issue?
5. Your service mesh control plane is consuming excessive CPU and memory as the cluster grows. How do you diagnose the scalability issue and optimize the mesh configuration?

## Troubleshooting Questions

1. A pod is not getting an Istio sidecar injected despite the namespace having the injection label. What are the possible causes?
2. Two services cannot communicate after mTLS is enabled. `istioctl proxy-status` shows both proxies are synced. How do you diagnose the mTLS handshake failure?
3. Istio's `VirtualService` routing rules are not taking effect, and traffic is not being split as configured. What would you check?
4. After an Istio upgrade, several `EnvoyFilter` resources are no longer working. What is the likely cause?
5. A service is experiencing high error rates that only appear in Istio metrics but not in application logs. What does this indicate?

## Security Questions

1. How do you implement a zero-trust network model using Istio's `AuthorizationPolicy` to enforce service-to-service authentication and authorization?
2. What are the security risks of running Istio in `PERMISSIVE` mTLS mode in production, and how do you safely migrate to `STRICT` mode?
3. How do you audit service mesh traffic to detect unauthorized service-to-service communication patterns?

## Monitoring & Observability Questions

1. What are the key Istio metrics (RED metrics) you would monitor for each service, and how do you create Grafana dashboards from Istio telemetry?
2. How do you use Kiali with Istio to visualize service topology and identify traffic anomalies in a production cluster?

## Automation & GitOps Questions

1. How do you manage Istio traffic management policies (VirtualServices, DestinationRules) as code in a GitOps workflow?
2. How would you automate the progressive rollout of mTLS enforcement across a large cluster using Istio's `PeerAuthentication` policies?

## Real-Time Production Issues

1. The Istio control plane (`istiod`) is crashing repeatedly, causing all sidecar proxies to lose configuration updates. How do you manage the incident and restore mesh functionality?
2. A service mesh upgrade has broken mTLS between two critical services, causing a production outage. How do you perform an emergency rollback of the mesh configuration?
3. After a network partition event, Istio's service registry becomes inconsistent across clusters in a multi-cluster mesh. How do you detect and resolve the inconsistency?
