# Networking Interview Questions

## Core Concepts

1. Explain the Kubernetes networking model and the four fundamental requirements it imposes on any compliant CNI implementation.
2. What is the difference between pod networking and service networking in Kubernetes, and how does each use a separate CIDR range?
3. How does a CNI plugin assign IP addresses to pods, and what happens to the IP address when a pod is deleted and recreated?
4. What is the difference between `ClusterIP`, `NodePort`, `LoadBalancer`, and `ExternalName` service types, and when would you use each?
5. How does `kube-proxy` implement `ClusterIP` service routing using iptables rules, and what are the performance implications at scale?
6. What is a headless service in Kubernetes, and how does DNS resolution differ for headless services compared to regular ClusterIP services?
7. How does Kubernetes DNS work, and what is the fully qualified domain name (FQDN) format for a service in a specific namespace?
8. What is CoreDNS, and how does it replace `kube-dns` in modern Kubernetes clusters?
9. How does an Ingress resource differ from a Service, and what is the role of an Ingress controller?
10. What is a Kubernetes NetworkPolicy, and how does it implement pod-level network segmentation?
11. How does the `ExternalTrafficPolicy` field on a Service affect traffic routing and source IP preservation?
12. What is the difference between `sessionAffinity: ClientIP` and the default round-robin load balancing in Kubernetes services?
13. How does MetalLB provide LoadBalancer service support in bare-metal Kubernetes clusters, and what are its two operating modes?
14. What is the purpose of the `endpointslices` API, and how does it improve scalability over the older `endpoints` API?
15. How does Kubernetes handle service discovery, and what are the two primary mechanisms available to pods?

## Intermediate Concepts

1. How do you configure a NetworkPolicy to implement a default-deny posture and then selectively allow traffic between specific pods?
2. What is the difference between Calico, Flannel, Cilium, and Weave as CNI plugins in terms of network policy support and performance?
3. How does Cilium use eBPF to replace iptables-based service routing, and what are the operational benefits?
4. How do you configure an Ingress resource with TLS termination, and where are the TLS certificates stored?
5. What is the difference between path-based and host-based routing in an Ingress resource?
6. How does the `nginx` Ingress controller handle WebSocket connections, and what annotations are required?
7. What is a `Service` with `type: ExternalName`, and how does it enable service abstraction for external dependencies?
8. How do you expose a Kubernetes service to external traffic without a cloud load balancer in an on-premises environment?
9. What is the role of `kube-dns` stub domains, and how do you configure CoreDNS to forward specific domains to external resolvers?
10. How does Kubernetes handle DNS negative caching, and what impact does it have on application startup time?

## Advanced Concepts

1. How does Cilium's network policy model extend beyond standard Kubernetes NetworkPolicy to support L7 (HTTP/gRPC) traffic filtering?
2. What are the scalability limitations of iptables-based `kube-proxy`, and at what cluster size do you typically need to consider alternatives like IPVS or eBPF?
3. How do you implement multi-cluster service discovery using Submariner or Cilium Cluster Mesh?
4. What is the impact of MTU misconfiguration in a Kubernetes CNI setup, and how do you diagnose and fix packet fragmentation issues?
5. How does dual-stack IPv4/IPv6 networking work in Kubernetes, and what are the configuration requirements?

## Scenario-Based Questions

1. Your application pods cannot communicate with an external database. NetworkPolicy is enabled in the cluster. Walk through your diagnostic process to identify whether the issue is DNS, NetworkPolicy, or routing.
2. A new Ingress rule is not routing traffic correctly, and the application returns a 404 error. How do you systematically debug the Ingress controller, service, and pod configuration?
3. After enabling a default-deny NetworkPolicy in a namespace, several application components stop communicating. How do you audit existing traffic patterns and create the correct allow policies without disrupting production?
4. Your cluster is experiencing intermittent DNS resolution failures. CoreDNS pods are running, but some pods cannot resolve service names. What would you investigate?
5. A LoadBalancer service is stuck in `<pending>` state for an external IP. What are the possible causes in both cloud and bare-metal environments?

## Troubleshooting Questions

1. Pods in namespace A cannot reach pods in namespace B even though no NetworkPolicy is configured. What are the possible causes?
2. A service is returning connection refused errors even though the backing pods are running and healthy. How do you verify the service endpoint configuration?
3. CoreDNS is returning `SERVFAIL` for external domain lookups. What are the most common causes, and how do you diagnose them?
4. After a CNI plugin upgrade, some pods lose network connectivity. What is your recovery procedure?
5. `kubectl exec` into a pod and running `curl` to a service name fails, but using the ClusterIP directly works. What does this indicate?

## Security Questions

1. How do you implement a zero-trust network model in Kubernetes using NetworkPolicy, and what are the limitations of the standard NetworkPolicy API?
2. How do you prevent pods from accessing the Kubernetes metadata API endpoint (169.254.169.254) in cloud environments using NetworkPolicy?
3. How do you secure Ingress traffic with mutual TLS (mTLS) at the Ingress controller level?

## Monitoring & Observability Questions

1. What metrics would you monitor on CoreDNS to detect DNS performance issues before they impact application availability?
2. How do you use `kubectl` and network tools to trace the path of a packet from a pod to an external service for latency diagnosis?

## Automation & GitOps Questions

1. How do you manage NetworkPolicy resources as code in a GitOps workflow, and how do you validate policies before applying them to production?
2. How would you automate the provisioning of Ingress rules and TLS certificates using cert-manager and an Ingress controller?

## Real-Time Production Issues

1. During peak traffic, your application is experiencing intermittent connection timeouts. Investigation shows `kube-proxy` iptables rules have grown to over 50,000 entries. What is your remediation strategy?
2. A critical service is unreachable after a node failure. The service has 3 replicas, but all endpoints are on the failed node. How do you prevent this single-point-of-failure scenario going forward?
3. Your Ingress controller is dropping connections under high load. The controller pods show high CPU but no OOM events. What configuration changes would you investigate to improve throughput?
