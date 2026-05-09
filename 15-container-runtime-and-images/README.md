# Container Runtime & Images Interview Questions

## Core Concepts

1. What is the Container Runtime Interface (CRI), and how does it decouple Kubernetes from specific container runtime implementations?
2. What are the differences between Docker, containerd, and CRI-O as container runtimes for Kubernetes?
3. How does containerd manage container lifecycle, and what is the role of `containerd-shim` in the process hierarchy?
4. What happened to Docker support in Kubernetes (dockershim removal), and what is the migration path for clusters using Docker as the runtime?
5. How does a container image layer system work, and what are the implications of layer ordering for image size and build cache efficiency?
6. What is a multi-stage Docker build, and how does it reduce the final image size for production deployments?
7. What is the difference between `CMD` and `ENTRYPOINT` in a Dockerfile, and how do they interact when both are specified?
8. How does image tagging strategy affect deployment reliability, and why is using `latest` tag problematic in production?
9. What is an OCI (Open Container Initiative) image, and how does the OCI specification ensure portability across runtimes?
10. How do you configure containerd to use a private container registry with authentication in a Kubernetes cluster?
11. What is the difference between `docker pull` and the image pull behavior in Kubernetes, including the `imagePullPolicy` options?
12. How does the container image garbage collection work in Kubernetes, and what parameters control when images are evicted from nodes?
13. What is a distroless container image, and what are the security and operational trade-offs of using distroless images?
14. How do you implement image signing using Cosign, and how does Kubernetes verify signed images before running them?
15. What is the difference between a container registry and an artifact registry, and how do you manage image lifecycle policies?

## Intermediate Concepts

1. How do you optimize a container image for a Java application to minimize startup time and image size?
2. What is BuildKit, and how does it improve Docker build performance with parallel layer building and advanced caching?
3. How do you implement a multi-architecture image build pipeline that produces images for both `amd64` and `arm64` platforms?
4. What is the `crictl` tool, and how do you use it to inspect and manage containers directly on a Kubernetes node?
5. How do you configure containerd's `config.toml` to use a registry mirror for improved pull performance and reliability?
6. What is the difference between image vulnerability scanning at build time versus runtime, and what tools support each approach?
7. How do you implement a base image update strategy to ensure all application images are rebuilt when a base image receives a security patch?
8. What is the `COPY --chown` instruction in a Dockerfile, and why is it important for running containers as non-root users?
9. How does the `scratch` base image work, and what types of applications can be built using it?
10. What is the difference between `RUN`, `COPY`, and `ADD` instructions in terms of layer creation and security implications?

## Advanced Concepts

1. How does the Kubernetes node image garbage collection interact with the container runtime, and how do you tune GC thresholds for nodes with limited disk space?
2. What is the gVisor (runsc) container runtime, and how does it provide stronger isolation than standard runc containers?
3. How does Kata Containers provide VM-level isolation while maintaining compatibility with the Kubernetes CRI interface?
4. What are the performance implications of using different container runtimes (runc vs. gVisor vs. Kata) for different workload types?
5. How do you implement a container image promotion workflow where images are scanned, signed, and promoted through registries as they progress through environments?

## Scenario-Based Questions

1. A production node is running out of disk space due to accumulated container images. How do you identify which images are consuming the most space and implement a cleanup strategy?
2. After migrating from Docker to containerd as the container runtime, several pods fail to start with image pull errors. How do you diagnose and resolve the registry authentication issue?
3. A security scan reveals that 80% of your container images use a base image with a critical CVE. How do you implement an automated remediation pipeline to rebuild all affected images?
4. A container image that works locally fails to run in Kubernetes with a permission denied error. How do you diagnose whether the issue is related to the user, filesystem permissions, or security context?
5. Your container registry is experiencing high latency, causing pod startup times to increase significantly. How do you implement a registry mirror or caching strategy to improve performance?

## Troubleshooting Questions

1. A pod fails with `ErrImagePull` or `ImagePullBackOff`. What is your systematic approach to diagnosing the image pull failure?
2. A container starts successfully but immediately exits with code 0. What does this indicate, and how do you configure the container to keep running?
3. After a node restart, containerd fails to start, preventing all pods on the node from running. How do you diagnose and recover the container runtime?
4. A multi-stage build is producing a larger image than expected. How do you analyze the image layers to identify what is contributing to the size?
5. `crictl ps` shows containers running on a node, but `kubectl get pods` does not show them. What could cause this discrepancy?

## Security Questions

1. How do you implement a policy that prevents pods from running images from untrusted registries using admission controllers?
2. What are the security risks of running containers with `--privileged` flag, and how do you enforce restrictions at the cluster level?
3. How do you implement continuous image vulnerability scanning for running containers and automatically alert or terminate containers with critical CVEs?

## Monitoring & Observability Questions

1. How do you monitor container image pull latency and failure rates across nodes to detect registry performance issues?
2. What metrics would you track to monitor container runtime health and detect issues before they impact pod scheduling?

## Automation & GitOps Questions

1. How do you automate the process of updating image tags in Kubernetes manifests when a new image is pushed to a registry?
2. How would you implement an automated image promotion pipeline that moves images from a development registry to a production registry after passing security gates?

## Real-Time Production Issues

1. A critical vulnerability is discovered in a base image used by 50 production containers. You need to rebuild and redeploy all affected services within a 4-hour SLA. How do you execute this at scale?
2. The container registry is completely unavailable, and nodes are attempting to pull images for new pod deployments. How do you manage the situation and implement a fallback strategy?
3. After a Kubernetes upgrade, the container runtime version is incompatible with the new kubelet version, causing all pods on affected nodes to fail. What is your recovery procedure?
