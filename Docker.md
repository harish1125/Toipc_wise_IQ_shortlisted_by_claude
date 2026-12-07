# Docker Interview Questions

429 unique questions (duplicates across source PDFs removed).

---

## 1. How do you debug a container that keeps crashing (CrashLoopBackOff-style behavior)?

```text
Check `docker logs <container>` for the exit error, run the image interactively with `docker run -it --entrypoint
  /bin/sh <image>` to inspect the filesystem, verify environment variables and mounted config, and check
  resource limits — OOM kills often look like crashes.

5. Kubernetes
```

<sub>Source: 100devopsinterview</sub>

## 2. How do you scan container images for vulnerabilities in a pipeline?

```text
Integrate a scanner (Trivy, Grype, or a registry-native scanner like ECR/ACR scanning) as a pipeline stage after
the image build, fail the build on critical/high CVEs above a defined threshold, and re-scan periodically since
new CVEs are discovered against existing images.
```

<sub>Source: 100devopsinterview</sub>

## 3. Explain multi-stage builds and why they matter.

```text
Multi-stage builds use multiple FROM statements in one Dockerfile — one stage compiles/builds the app with
full tooling, and a final stage copies only the compiled artifact into a minimal runtime image. This drastically
shrinks final image size and attack surface.
```

<sub>Source: 100devopsinterview</sub>

## 4. How do containers achieve isolation without a full hypervisor?

```text
Containers use Linux kernel features — namespaces (PID, network, mount, UTS, IPC) for isolation of what a
process can see, and cgroups to limit and account for resource usage (CPU, memory, I/O). They share the host
kernel, unlike VMs which virtualize hardware.
```

<sub>Source: 100devopsinterview</sub>

## 5. What happens when a container's main process exits?

```text
The container stops, since Docker containers are tied to the lifecycle of PID 1 inside them. If PID 1 exits
(crashes or completes), the whole container exits, even if there are other background processes still running
inside it.
```

<sub>Source: 100devopsinterview</sub>

## 6. What is the difference between an image and a container?

```text
An image is a read-only, immutable template containing application code, dependencies, and filesystem layers.
A container is a running (or stopped) instance of that image with its own writable layer, network, and process
space.
```

<sub>Source: 100devopsinterview</sub>

## 7. What are the types of Docker volumes?

```text
Docker provides three types of volumes:

     1. Host Volume – Maps a directory from the host machine to the
        container.

     2. Anonymous Volume – Docker manages the volume without a
        specific name.

     3. Named Volume – User-defined and persisted independently of
        containers.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 8. Docker stops & restarts — data lost. How to fix?

```text
Use Docker volumes or bind mounts to persist data.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 9. Where do you store Jenkinsfiles and Dockerfiles?

```text
Typically in each service repository:

/app
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 10. How to delete unused Docker containers and images?

```text
docker system prune -a
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 11. How do you free Docker disk space safely?

```text
docker system df
   docker system prune -a --volumes

114) Docker networking debugging

Q: Container cannot reach other container.

   docker network ls
   docker network inspect <network>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 12. What is the difference between Docker and containerd?

```text
Docker is a platform with CLI + build tools; containerd is the runtime used underneath.

Section E — Kubernetes (146–185)
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 13. Container keeps stopping. How to debug?

```text
docker ps -a
   docker logs <container>
   docker inspect <container>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 14. What are common Dockerfile best practices?

```text
Small base image, multi-stage builds, pin versions, avoid root user.
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 15. Dockerfile - Node App

```text
FROM node:18

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

<sub>Source: 2/DevOps Interview Scripts</sub>

## 16. Dockerfile is slow during build. How to optimize?

```text
PAGE 29

Dockerfile Build Optimization Checklist

1. Analyze the Dockerfile

    • ✅ Identify long-running steps (RUN, COPY, ADD)
    • ✅ Check for unnecessary commands or repeated steps
    • ✅ Locate large file copies that could be optimized
2. Use Efficient Base Images

    • ✅ Prefer slim or minimal images (e.g., python:3.12-slim, alpine)
    • ✅ Avoid installing unnecessary packages in the base image
3. Optimize Layer Caching

    • ✅ Reorder Dockerfile instructions:
             o Rarely changed layers first
             o Frequently changed layers later

    • ✅ Leverage Docker cache for faster rebuilds
4. Minimize File Copy

    • ✅ Use .dockerignore to exclude unnecessary files
    • ✅ Avoid copying large directories unless required for the build
5. Combine Commands

    • ✅ Merge multiple RUN commands to reduce layers:

          RUN apt-get update && apt-get install -y \
                  package1 package2 && \
                  rm -rf /var/lib/apt/lists/*

    • ✅ Reduces build time and final image size

NAVEEN R

6. Use Multi-Stage Builds

    • ✅ Separate build environment from runtime environment
    • ✅ Copy only necessary artifacts to final image:

          FROM node:18 AS build
          WORKDIR /app
          COPY package*.json ./
          RUN npm install
          COPY . .
          RUN npm run build
          FROM nginx:alpine
          COPY --from=build /app/dist /usr/share/nginx/html

7. Cache Dependencies

    • ✅ Cache package manager dependencies (npm, pip, apt)
    • ✅ Use Docker BuildKit for improved caching:

             DOCKER_BUILDKIT=1 docker build .

8. Reduce Image Size

    • ✅ Remove temporary files and caches after installation
    • ✅ Use minimal base images in the final stage

9. Parallelize Dependency Installation

    • ✅ Use parallel options in package managers (npm, pip, Maven) to speed up installation

10. Monitor Build Time

    • ✅ Track duration of each Dockerfile step:

     docker build --progress=plain .

    • ✅ Identify slow steps for further optimization

✅ Tip:

    • Focus first on layer caching, multi-stage builds, and minimizing file copies

Use lightweight base images and clean up temporary files to reduce build time and image size

NAVEEN R                                                                                      PAGE 30
```

<sub>Source: 2/devops-interview-part-04</sub>

## 17. Docker container keeps restarting. How to debug?

```text
PAGE 9

Docker Container Crash Troubleshooting Checklist

1. Check Container Status

   docker ps -a

    • ✅ Look at the STATUS column:
             o Exited (code) → container crashed
             o Restarting → container is in a loop

    • ✅ Note exit code:

   docker inspect <container-id> --format='{{.State.ExitCode}}'

2. Inspect Container Logs

   docker logs <container-id>

    • ✅ Look for:
             o Application errors / exceptions
             o Misconfigurations
             o Missing files or dependencies

    • ✅ For rapidly restarting containers:

     docker logs --since 1m <container-id>

3. Run Container Interactively

   docker run -it --entrypoint /bin/sh <image-name>

    • ✅ Check:
             o Configuration files
             o Environment variables
             o File permissions
             o Network connectivity
             o Dependency availability

4. Check Docker Events

   docker events

    • ✅ Monitor real-time events for restarts or failures

5. Inspect Container Configuration

   docker inspect <container-id>

    • ✅ Check:
             o ENTRYPOINT / CMD

NAVEEN R

             o Environment variables
             o Volume mounts
             o Restart policy
    • ✅ Common issues:
             o Misconfigured ENTRYPOINT
             o Missing required env variables
             o Incorrect volume mounts

6. Check Resource Constraints

   docker stats

    • ✅ Ensure CPU/memory limits are sufficient
    • ✅ Check host resources

7. Test Image Health

    • Pull a fresh image:

   docker pull <image-name>
   docker run <image-name>

    • ✅ Verify if problem persists with a clean container

8. Temporarily Disable Restart Policy

    • To debug without restart loops:

   docker update --restart=no <container-id>
   docker start -ai <container-id>

    • ✅ Allows you to view logs and interact before the container exits

9. Check Host System Logs

   journalctl -u docker

    • ✅ Look for Docker daemon or host-level issues causing crashes

10. Document & Repeat

    • ✅ Record the root cause and fix for future reference
    • ✅ Maintain environment variable, volume, and network documentation

✅ Tip: Start with logs + exit code + interactive shell—most container crashes can be diagnosed quickly
using these steps.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 18. What is a sidecar container pattern?

```text
The sidecar pattern runs a helper container alongside the main application
 container in the same pod. Sidecar containers share the same network namespace and
 volumes. Common uses: Service Mesh Proxy (Envoy/Istio — intercepts traffic for
 observability and security), Log Collection (Fluentd sidecar collects and forwards logs
 to CloudWatch or Elasticsearch), AWS X-Ray Daemon (collects traces from application
 and forwards to X-Ray), Configuration Sync (pulls config from Parameter Store and
 writes to shared volume), SSL/TLS Termination (nginx sidecar handles HTTPS).
 Sidecars add functionality without modifying the main application.
```

<sub>Source: 300 aws questions; devops interview</sub>

## 19. Explain Docker networking modes.

```text
Docker networking modes: Bridge (default — container gets its own network
 namespace, connected via virtual bridge docker0, NAT for outbound), Host (container
 shares host network namespace — no port mapping needed, better performance, less
 isolation), None (no network — fully isolated container), Overlay (for multi-host Docker
 Swarm or Kubernetes clusters — containers on different hosts communicate via
 VXLAN), Macvlan (container gets its own MAC address, appears as physical device on
 network — for legacy apps needing direct network access). On EKS, AWS VPC CNI
 plugin assigns VPC IP addresses directly to pods.
```

<sub>Source: 300 aws questions</sub>

## 20. How do you use Docker Compose for multi-container

```text
applications?

Answer: To use Docker Compose for multi-container applications:

- Create a docker-compose.yml file: Define the services, networks, and
volumes required for the application.

- Specify service configurations: Define the configurations for each service,
including images, environment variables, ports, and dependencies.

        - Build and run: Use the docker-compose up command to build and start all
        the services defined in the docker-compose.yml file.

        - Manage services: Use commands like docker-compose ps, docker-compose
        logs, and docker-compose down to manage the running services.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 21. How do you deploy a multi-container application using Docker Compose?

```text
To deploy a multi-container application using Docker Compose:

    • Define services: Create a docker-compose.yml file to define the services
         (containers) that make up the application.

    • Specify dependencies: Define dependencies and configurations for each service
         (e.g., environment variables, volumes, networks).

    • Build and run: Use the docker-compose up command to build and start all the
         services defined in the docker-compose.yml file.

    • Manage services: Use commands like docker-compose ps, docker-compose logs,
         and docker-compose down to manage the running services.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario; docker/Docker Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 22. How do you manage secrets in a containerized

```text
environment?

Answer: Managing secrets in a containerized environment involves securely
storing and accessing sensitive information. Best practices include: -

Using secret management tools: Tools like HashiCorp Vault, AWS Secrets
Manager, and Kubernetes Secrets provide secure storage and access control.

- Encrypting secrets: Ensure secrets are encrypted both in transit and at rest.

- Limiting access: Use role-based access control (RBAC) to restrict access to
secrets.

- Auditing access: Monitor and audit access to secrets to detect any
unauthorized use.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 23. How do you use GitLab CI for Docker-based builds?

```text
To use GitLab CI for Docker-based builds:

- Create a .gitlab-ci.yml file: Define the stages and jobs for the CI pipeline,
including the use of Docker images.

- Configure Docker runners: Set up GitLab runners with Docker support to execute
the CI jobs.

- Build Docker images: Use Docker commands in the CI jobs to build, tag, and push
Docker images.

- Run tests: Use Docker containers to run tests on the built images.

- Deploy images: Push the Docker images to a container registry and deploy them
to the desired environment.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 24. What is the difference between a Docker container and a VM

```text
(Virtual Machine)?

Answer: The main differences between Docker containers and VMs are:

• Isolation: Containers share the host OS kernel, while VMs include a full OS.
• Resource Efficiency: Containers are lightweight and consume fewer resources, while

    VMs are more resource-intensive.
• Startup Time: Containers start up quickly, whereas VMs take longer to boot.
• Portability: Containers are more portable and consistent across environments

    compared to VMs.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 25. What is the difference between a Docker container and a VM (Virtual Machine)?

```text
The main differences between Docker containers and VMs are:

    • Isolation: Containers share the host OS kernel, while VMs include a full OS.
    • Resource Efficiency: Containers are lightweight and consume fewer resources, while

         VMs are more resource-intensive.
    • Startup Time: Containers start up quickly, whereas VMs take longer to boot.
    • Portability: Containers are more portable and consistent across environments

         compared to VMs.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 26. How do you implement rolling updates in Docker Swarm?

```text
To implement rolling updates in Docker Swarm: -

Update the service: Use the docker service update command to specify the
new version of the service. –

Monitor progress: Docker Swarm will incrementally update tasks (containers)
to the new version while ensuring that the desired number of tasks are
running and available. –

Rollback if necessary: If issues are detected, use the docker service
rollback command to revert to the previous version.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 27. What is container security, and why is it important?

```text
Container security involves implementing measures to protect
         containers from threats throughout their lifecycle, from development to
         deployment. It is important because containers can introduce new security
         risks, such as vulnerabilities in container images or misconfigurations.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 28. What is a container registry, and how is it used in DevOps?

```text
A container registry is a repository for storing and distributing
        container images. It allows teams to manage, version, and share container
        images across different environments. Examples include Docker Hub, AWS
        Elastic Container Registry (ECR), and Google Container Registry (GCR).
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 29. What is Docker, and how does it relate to DevOps?

```text
Docker is a platform that uses containerization technology to
         package applications and their dependencies into containers. It helps achieve
         consistency across multiple development, testing, and production
         environments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 30. What are containers in the context of DevOps?

```text
Containers are lightweight, portable, and self-sufficient environments
         that include the application and its dependencies, allowing it to run
         consistently across different computing environments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 31. A container runs fine locally but fails in production with 'permission denied' writing to a file.

```text
This is usually a UID mismatch: the container runs as a non-root user in production
(good security practice) but the app tries to write to a directory owned by root. Fix
ownership with a proper USER directive and chown in the Dockerfile, or mount a volume
with correct permissions, rather than running the container as root.
```

<sub>Source: 50 real time production</sub>

## 32. A container keeps restarting in production with exit code 137. What's happening and how do you fix it?

```text
Exit code 137 means the container was OOM-killed by the kernel. Check 'docker stats'
or kubectl describe pod for memory usage, raise the memory limit if the workload
genuinely needs it, or profile and fix a memory leak in the app. Also verify the JVM/Node
heap settings aren't exceeding the container's memory limit.
```

<sub>Source: 50 real time production</sub>

## 33. 50 Production-Level DevOps Scenario Q&A | Muhammad Tayyab | linkedin.com/in/mtayyabsattar You need zero-downtime deploys for a containerized service behind a load balancer. How do you configure it?

```text
Implement a readiness probe so the orchestrator only routes traffic once the container is
actually ready, configure a graceful shutdown (SIGTERM handling with a drain period)
so in-flight requests finish, and use a rolling update strategy with maxUnavailable=0 so
old pods aren't killed before new ones are healthy.
```

<sub>Source: 50 real time production</sub>

## 34. How would you debug a container that starts and immediately exits, with no useful logs?

```text
Override the entrypoint to run a shell ('docker run -it --entrypoint /bin/sh ') to inspect the
filesystem and config manually, check 'docker logs' with --details, and verify the
CMD/ENTRYPOINT isn't a foreground process being backgrounded incorrectly, which
causes the container to exit as soon as PID 1 finishes.
```

<sub>Source: 50 real time production</sub>

## 35. Your Docker image is 1.8GB and slow to pull during deploys. How do you shrink it?

```text
Switch to a multi-stage build so build tools/dependencies never reach the final image,
use a minimal base (alpine or distroless), combine RUN layers to reduce layer bloat,
and add a .dockerignore to stop copying node_modules/.git/build artifacts into the build
context.
```

<sub>Source: 50 real time production</sub>

## 36. Containerization and Orchestration

```text
Docker
• docker – Docker command-line interface (CLI) for managing containers o docker run <image> – Run a container from an image o docker ps – List running containers o docker ps -a – List all containers, including stopped ones o docker build -t <image_name> . – Build an image from a Dockerfile o docker exec -it <container_id> bash – Start an interactive bash shell inside a running container o docker stop <container_id> – Stop a container o docker rm <container_id> – Remove a container o docker logs <container_id> – View logs of a container o docker images – List available images o docker rmi <image_name> – Remove an image o docker network ls – List Docker networks o docker-compose – Manage multi-container Docker applications • docker-compose up – Start up a multi-container environment • docker-compose down – Stop and remove containers created by docker-compose • docker-compose logs – View logs from containers managed by docker-compose
Kubernetes (k8s)
• kubectl – Command-line tool for interacting with Kubernetes clusters o kubectl get pods – List pods in the current namespace o kubectl get nodes – List nodes in the cluster o kubectl get services – List services in the cluster
Page | 11

o kubectl apply -f <file>.yaml – Apply configuration from a file (e.g., a deployment or pod configuration)
o kubectl create -f <file>.yaml – Create a resource from a file
o kubectl delete -f <file>.yaml – Delete a resource defined in a file
o kubectl exec -it <pod_name> -- bash – Execute a command inside a pod (e.g., open a shell)
o kubectl logs <pod_name> – View the logs of a pod o kubectl describe pod <pod_name> – Get detailed
information about a pod o kubectl scale deployment <deployment_name> --
replicas=<number> – Scale a deployment to the desired number of replicas o kubectl rollout restart deployment <deployment_name> – Restart a deployment o kubectl port-forward pod <pod_name> <local_port>:<remote_port> – Forward a port from a pod to localhost
Helm
• helm – Kubernetes package manager for deploying applications o helm install <release_name> <chart_name> – Install a Helm chart o helm upgrade <release_name> <chart_name> – Upgrade a Helm release o helm list – List all Helm releases o helm delete <release_name> – Delete a Helm release o helm search <chart_name> – Search for a Helm chart
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet; linux/Linux command </sub>

## 37. Container to Container Communication

```text
When you have one or more containers within a pod that shares the same host networking. So
pods will get its own IP address, all container shares same ip address but it works on different
port. Communication between containers happens within the pod itself on different port. So all
containers will be able to communicate each other by default.
```

<sub>Source: Kubernetes/K8_from_scratch-1</sub>

## 38. If it's a private registry, ensure the secret for authentication is configured

```text
and linked to the pod.
       Example:
       kubectl create secret docker-registry <secret-name> --docker-
       username=<username> --docker-password=<password>

Error 72: Node Disk Pressure Causes Pod Evictions
Cause:
Disk usage exceeds the threshold on the node, triggering pod evictions.
Solution:

   1. Check the node status and conditions.
       Example:
       kubectl describe node <node-name>

   2. Free up disk space by removing unused images and containers.
       Example:
       docker system prune -f

   3. Add additional storage to the node if necessary.

Error 73: Pod Cannot Access Secret
Cause:
The secret referenced in the pod does not exist or is misconfigured.
Solution:

   1. Verify the secret exists.
       Example:
       kubectl get secrets

   2. Check the pod's description for the referenced secret.
       Example:
       kubectl describe pod <pod-name>

   3. Recreate the secret if it's missing.
       Example:
       kubectl create secret generic <secret-name> --from-
       literal=<key>=<value>

Error 74: PVC Pending Due to StorageClass Issues
Cause:
The requested storage class is unavailable or misconfigured.
Solution:

   1. Verify the PVC and storage class.
       Example:
       kubectl describe pvc <pvc-name>

   2. Check the available storage classes.
       Example:
       kubectl get storageclass

   3. Update the PVC to use a valid storage class.

Error 75: Cannot Scale Deployment Beyond Node Capacity Cause:
The nodes lack sufficient resources to schedule additional pods.

   Solution:
       1. Check the deployment's resource requests and limits.
       2. Verify node capacity.
           Example:
           kubectl describe nodes
       3. Scale the cluster or add new nodes.

Error 76: CoreDNS Pods CrashLooping
   Cause:

CoreDNS configuration errors or insufficient resources.
   Solution:
       1. Check the CoreDNS pod logs.
           Example:
           kubectl logs <coredns-pod-name> -n kube-system
       2. Update the CoreDNS ConfigMap to fix any configuration issues.
       3. Scale CoreDNS if needed.
           Example:
           kubectl scale deployment coredns -n kube-system --replicas=<number>

Error 77: HPA Not Responding to Custom Metrics Cause:
The custom metrics are not being provided or collected.

   Solution:
       1. Verify the metrics server is functioning correctly.
       2. Check if the custom metrics API is properly configured.

       3. Update the HPA to reference the correct custom metrics.

Error 78: Pod Scheduling Ignored Node Selector
   Cause:

The node selector specified in the pod is incorrect or mismatched.
   Solution:
       1. Check the pod's node selector configuration.
           Example:
           kubectl describe pod <pod-name>
       2. Ensure the nodes have the required labels.
           Example:
           kubectl get nodes --show-labels
       3. Update the pod's node selector to match the node labels.

Error 79: Ingress SSL/TLS Configuration Fails Cause:
The ingress is misconfigured for SSL/TLS.

   Solution:
       1. Verify the TLS secret exists.
           Example:
           kubectl get secret <tls-secret-name>
       2. Check the ingress rules for the tls section.
       3. Restart the ingress controller if necessary.

Error 80: Kube-proxy Failing Cause:
Kube-proxy is not functioning, affecting service routing.

   Solution:

   1. Check the kube-proxy pod logs.
       Example:
       kubectl logs <kube-proxy-pod-name> -n kube-system

   2. Restart the kube-proxy daemonset.
       Example:
       kubectl rollout restart daemonset kube-proxy -n kube-system

Error 81: Cluster Autoscaler Scaling Too Slowly
Cause:
The cluster autoscaler is configured with a low scaling rate.
Solution:

   1. Check the cluster autoscaler configuration.
   2. Adjust the scaling parameters to increase speed.
   3. Ensure the node pool has sufficient capacity to scale.

Error 82: Pod Logs Truncated
Cause:
Log rotation or limited buffer size in the container runtime.
Solution:

   1. Check the container runtime log settings.
   2. Update the runtime configuration to increase the log size.
   3. Use centralized logging solutions like Fluentd or ELK for log aggregation.

Error 83: Pods Stuck in Evicted State
Cause:
The pods were evicted but not cleaned up.
Solution:

   1. Delete the evicted pods.
       Example:
       kubectl delete pod <pod-name>

   2. Address the resource issue causing the evictions.

Error 84: Pod Cannot Access Cluster Internal DNS
Cause:
CoreDNS or kube-dns is misconfigured or unavailable.
Solution:

   1. Check the CoreDNS pod status.
   2. Restart the CoreDNS pods.

       Example:
       kubectl rollout restart deployment coredns -n kube-system

Error 85: PersistentVolume Stuck in Released State
Cause:
The PV is bound to a PVC that no longer exists.
Solution:

   1. Check the PV status.
       Example:
       kubectl describe pv <pv-name>

   2. Delete and recreate the PV if necessary.

Error 86: Job Failing to Complete
Cause:
The job's pod fails repeatedly or completes with errors.
Solution:

   1. Check the pod logs for errors.
   2. Update the job's retry policy if necessary.

Error 87: ConfigMap Too Large
   Cause:

ConfigMaps have a size limit of 1MB.
   Solution:
       1. Split the ConfigMap into smaller ConfigMaps.
       2. Use external storage solutions for larger configurations.

Error 88: Services Intermittently Unreachable
   Cause:

Networking or service configuration issues.
   Solution:
       1. Check the service endpoints.
           Example:
           kubectl get endpoints <service-name>
       2. Restart the service if needed.

Error 89: Error: Connection Refused When Accessing Service
   Cause:

The service is not routing traffic correctly.
   Solution:
       1. Verify the service and pod configurations.
       2. Test connectivity using a temporary pod.

Error 90: Cluster High CPU Usage
   Cause:

Control plane or node components are overutilized.
   Solution:

   1. Check resource usage.
       Example:
       kubectl top nodes

   2. Scale up the cluster or optimize workloads.

Error 91: Pod Stuck in Pending Due to Node Affinity
Cause:
The pod cannot find a node that matches the affinity or anti-affinity rules.
Solution:

   1. Check the pod's affinity rules.
       Example:
       kubectl describe pod <pod-name>

   2. Verify the labels on the nodes.
       Example:
       kubectl get nodes --show-labels

   3. Update the pod’s affinity configuration to match available nodes.

Error 92: Control Plane Components Not Starting
Cause:
Critical components like kube-apiserver or etcd are not starting due to
configuration issues or resource constraints.
Solution:

   1. Check the logs of the failing component.
       Example:
       journalctl -u kube-apiserver

   2. Verify the configuration files, such as kube-apiserver.yaml or etcd.yaml.
   3. Ensure sufficient resources (CPU, memory) are allocated to the control

       plane nodes.

Error 93: Pods Stuck in Terminating State

Cause:
Pods are stuck because Kubernetes cannot clean up resources or communicate
with the node.
Solution:

   1. Force delete the pods.
       Example:
       kubectl delete pod <pod-name> --grace-period=0 --force

   2. Check the resources (e.g., volumes, secrets) that the pod was using.

Error 94: Cluster Upgrade Fails
Cause:
A cluster upgrade fails due to component version mismatches or configuration
issues.
Solution:

   1. Check the upgrade logs for errors.
   2. Ensure all cluster components are compatible with the target Kubernetes

       version.
   3. Retry the upgrade using the correct kubeadm commands.

       Example:
       kubeadm upgrade apply <version>

Error 95: Network Policy Blocking Traffic
Cause:
A network policy is unintentionally blocking traffic.
Solution:

   1. Verify the applied network policies.
       Example:
       kubectl get networkpolicy -n <namespace>
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 39. Identify and clean up unused Docker images and containers on the node.

```text
Example:
    docker system prune -f

3. Increase disk space or attach additional storage to the node.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 40. What are PreStop hooks and PostStart hooks in a container lifecycle?

```text
o Answer:

         ▪ PreStop hook: Executed immediately before a container is
              terminated due to an API request or a management event (e.g.,
              graceful shutdown, resource contention). It's a blocking call,
              meaning the container will not be terminated until the hook
              completes. Useful for graceful shutdowns, flushing logs, or
              completing in-flight requests.

         ▪ PostStart hook: Executed immediately after a container is
              created. It's a non-blocking call. Useful for initial setup tasks that
              need to run after the container starts but before the main
              application logic takes over (e.g., registering with a service
              registry).
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 41. What are Init Containers and when are they useful?

```text
o Answer: Init Containers are special containers that run to completion
     before the main application containers in a Pod start. They are useful for:

         ▪ Setup/Pre-checks: Performing setup tasks like database
              migrations, waiting for a service to be ready, or cloning a Git
              repository.

         ▪ Configuration: Populating configuration files before the main
              application starts.

         ▪ Permissions: Setting correct file permissions for volumes.

         ▪ Ensuring prerequisites: Guaranteeing that external dependencies
              are met before the main application runs.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 42. What do you know about Sematext Docker Agent?

```text
Sematext Docker agent is more famous among the recent day developers. It is a log collection
  agent with metrics and events. Sematext Docker agent runs as a small container in each Docker
  host and gathers metrics, events and logs for all the containers and cluster nodes. If core
  services are deployed in Docker containers,it observes every container inclusive of a container
  for Kubernetes core services.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 43. Tell me about Google container Engine.

```text
Google container Engine is available open source and is a Kubernetes based Engine which
supports for clusters which can run within the public cloud services of Google. This engine
services as a platform for Docker containers and clusters.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 44. What are the main security concerns with Docker based containers?

```text
Docker based containers have following security concerns:
         I. Kernel Sharing : In a container-based system, multiple containers share same Kernel. If one container causes
               Kernel to go down, it will take down all the containers. In a virtual machine environment we do not have this
               issue.
        II. Container Leakage : If a malicious user gains access to one container, it can try to access the other
               containers on the same host. If a container has security vulnerabilities it can allow the user to access other
               containers on same host machine.

        III. Denial of Service : If one container occupies the resources of a Kernel then other containers will starve for
               resources. It can create a Denial of Service attack like situation.

       IV. Tampered Images : Sometimes a container image can be tampered. This can lead to further security
               concerns. An attacker can try to run a tampered image to exploit the vulnerabilities in host machines and
               other containers.

        V. Secret Sharing : Generally one container can access other services. To access a service it requires a Key or
               Secret. A malicious user can gain access to this secret. Since multiple containers share the secret, it may lead
               to further security concerns.
```

<sub>Source: adavance interview questions; quetions </sub>

## 45. What are the security benefits of using Container based system?

```text
Some of the main security benefits of using a Container based system are as follows:

         I. Segregation : In a Container based system we segregate the applications on different containers. Each
               application may be running on same host but in a separate container. Each application has access to ports, files
               and other resources that are provided to it by the container.

        II. Transient : In a Container based system, each application is considered as a transient system. It is better than
               a static system that has fixed environment which can be exposed overtime.

       III. Control: We use repeatable scripts to create the containers. This provides us tight control over the software
               application that we want to deploy and run. It also reduces the risk of unwanted changes in setup that can
               cause security loopholes.

       IV. Security Patch: In a Container based system; we can deploy security patches on multiple containers in a
               uniform way. Also it is easier to patch a Container with an application update.
```

<sub>Source: adavance interview questions; quetions </sub>

## 46. What are the most common instructions in Dockerfile?

```text
Some of the common instructions in Dockerfile are as follows:
         I. FROM : We use FROM to set the base image for subsequent instructions. In every valid Dockerfile, FROM is the first
              instruction.
        II. LABEL : We use LABEL to organize our images as per project, module, licensing etc. We can also use LABEL to help in
              automation.
                   In LABEL we specify a key value pair that can be later used for programmatically handling the Dockerfile.

       III. RUN : We use RUN command to execute any instructions in a new layer on top of the current image. With each RUN command
              we add something on top of the image and use it in subsequent steps in Dockerfile.

       IV. CMD : We use CMD command to provide default values of an executing container. In a Dockerfile, if we include multiple CMD
              commands, then only the last instruction is used.
```

<sub>Source: adavance interview questions; docker/docker q; quetions </sub>

## 47. What are the features of Docker Swarm?

```text
Some of the key features of Docker Swarm are as follows:
         I. Compatible : Docker Swarm is compatible with standard Docker API.
        II. High Scalability : Swarm can scale up to as much as 1000 nodes and 50000 containers. There is almost no
               performance degradation at this scale in Docker Swarm.

       III. Networking : Swarmcomes with support for Docker Networking.
       IV. High Availability : We can create a highly available system with Docker Swarm. It allows use to create

               multiple master nodes so that in case of a failure, another node can take over.
        V. Node Discovery : In Docker Swarm, we can add more nodes and the new nodes can be found with any

               discovery service like etcd or zookeeper etc.
```

<sub>Source: adavance interview questions; quetions </sub>

## 48. What is the difference between Docker commands: up, run and start?

```text
We have up and start commands in docker-compose. The run command is in docker.
             a. Up : We use this command to build, create, start or restart all the services in a docker-compose.yml file. It
                 also attaches to containers for a service.
                   This command can also start linked services.
             b. Run : We use this command for adhoc requests. It just starts the service that we specifically want to start.
                 We generally use it run specific tests or any administrative tasks.

             c. Start : This command is used to start the container that were previously created but are not currently
                 running. This command does not create new containers.
```

<sub>Source: adavance interview questions; quetions </sub>

## 49. What are the common use cases of Docker?

```text
Some of the common use cases of Docker are as follows:
         I. Setting up Development Environment : We can use Docker to set the development environment with the
               applications on which our code is dependent.
        II. Testing Automation Setup : Docker can also help in creating the Testing Automation setup. We can setup
               different services and apps with Docker to create the automation-testing environment.

       III. Production Deployment : Docker also helps in implementing the Production deployment for an application.
               We can use it to create the exact environment and process that will be used for doing the production
               deployment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 50. What are the main benefits of using Docker?

```text
Docker is a very powerful tool. Some of the main benefits of using Docker are as follows:
         I. Utilize Developer Skills : With Docker we maximize the use of Developer skills. With Docker there is less need of build or
              release engineers. Same Developer can create software and wrap it in one single file.
        II. Standard Application Image : Docker based system allows us to bundle the application software and Operating system files in a
              single Application Image that can be deployed independently.

       III. Uniform deployment : With Docker we can create one package of our software and deploy it on different platforms seamlessl y
              .
```

<sub>Source: adavance interview questions; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE; quetions </sub>

## 51. What are the three main steps of Docker Compose?

```text
Three main steps of Docker Compose are as follows:

                            I. Environment : We first define the environment of our application with a Dockerfile. It can be used to recreate
                                  the environment at a later point of time.

                           II. Services : Then we define the services that make our app in docker-compose.yml. By using this file we
                                  can define how these services can be run together in an environment.

                           III. Run : The last step is to run the Docker Container. We use docker-compose up to start and run the
                                  application.
```

<sub>Source: adavance interview questions; quetions </sub>

## 52. What are the main features of Docker Hub?

```text
Docker Hub provides following main features:

         I. Image Repositories : In Docker Hub we can push, pull, find and manage Docker Images. It is a big library
               that has images from community, official as well as private sources.

        II. Automated Builds : We can use Docker Hub to create new images by making changes to source
               code repository of the image.

       III. Webhooks : With Webhooks in Docker Hub we can trigger actions that can create and build new images by
               pushing a change to repository.

       IV. Github/Bitbucket integration : Docker Hub also provides integration with Github and Bitbucket systems.
```

<sub>Source: adavance interview questions; quetions </sub>

## 53. How will you customize Docker compose file for different environments?

```text
In Docker compose there are two files docker-compose.yml and docker-compose.override.yml. We specify our base configuration in docker-
compose.yml file. For any environment specific customization we use docker-compose.override.yml file.

We can specify a service in both the files. Docker compose will merge these files based on following rules:
For single value options, new value replaces the old value.
For multi-value options, compose will concatenate the both set of values.
We can also use extends field to extend a service configuration to multiple environments. With extends, child services can use the common
configuration defined by parent service.
```

<sub>Source: adavance interview questions; quetions </sub>

## 54. What are the main features of Docker-compose?

```text
Some of the main features of Docker-compose are as follows:
         I. Multiple environments on same Host : We can use it to create multiple environments on the same host
               server.
        II. Preserve Volume Data on Container Creation : Docker compose also preserves the volume data when
               we create a container.

       III. Recreate the changed Containers : We can also use compose to recreate the changed containers.
       IV. Variables in Compose file : Docker compose also supports variables in compose file. In this way we can

               create variations of our containers.
```

<sub>Source: adavance interview questions; quetions </sub>

## 55. What is a Docker container?

```text
A Docker Container is a lightweight system that can be run on a Linux operating system or a virtual machine. It is a package of
an application and related dependencies that can be run independently.
Since Docker Container is very lightweight, multiple containers can be run simultaneously on a single server or virtual machine.
With a Docker Container we can create an isolated system with restricted services and processes. A Container has private
view of the operating system. It has its own process ID space, file system, and network interface.
Multiple Docker Containers can share same Kernel.
```

<sub>Source: adavance interview questions; devops over all/DevOps Cheat Sheet ; quetions </sub>

## 56. How will you monitor Docker in production?

```text
Docker provides tools like docker stats and docker events to monitor Docker in production.
We can get reports on important statistics with these commands.
Docker stats : When we call docker stats with a container id, we get the CPU, memory usage etc of a container. It is similar to top command in
Linux.
Docker events : Docker events are a command to see the streamof activities that are going on in Docker daemon.
Some of the common Docker events are: attach, commit, die, detach, rename, destroy etc.
We can also use various options to limit or filter the events that we are interested in.
```

<sub>Source: adavance interview questions; quetions </sub>

## 57. What is Build cache in Docker?

```text
When we build an Image, Docker will process each line in Dockerfile. It will execute the commands on each line in the order that is mentioned in
the file.
But at each line, before running any command, Docker will check if there is already an existing image in its cache that can be reused rather than
creating a new image.
This method of using cache in Docker is called Build cache in Docker.
We can also specify the option –no-cache=true to let Docker know that we do not want to use cache for Images. With this option, Docker will
create all new images.
```

<sub>Source: adavance interview questions; quetions </sub>

## 58. What is a Docker Image?

```text
Docker Image is the blue print that is used to create a Docker Container. Whenever we want to run a container we have to
specify the image that we want to run.
There are many Docker images available online for standard software. We can use these images directly from the source.
The standard set of Docker Images is stored in Docker Hub Registry. We can download these from this location and use it in
our environment.
We can also create our own Docker Image with the software that we want to run as a container.
```

<sub>Source: adavance interview questions; quetions </sub>

## 59. How can Docker container share resources?

```text
We can run multiple Docker containers on same host. These containers can share Kernel resources. Each container runs on its own Operating
System and it has its own user-space and libraries.
So in a way Docker container does not share resources within its own namespace. But the resources that are not in isolated namespace are shared
between containers. These are the Kernel resources of host machine that have just one copy.
So in the back-end there is same set of resources that Docker Containers share.
```

<sub>Source: adavance interview questions; quetions </sub>

## 60. How is a Docker container different from a hypervisor?

```text
In a Hypervisor environment we first create a Virtual Machine and then install an Operating System on it. After that we deploy
the application. The virtual machine may also be installed on different hardware configurations.
In a Docker environment, we just deploy the application in Docker. There is no OS layer in this environment. We specify
libraries, and rest of the kernel is provided by Docker engine.
In a way, Docker container and hypervisor are complementary to each other.
```

<sub>Source: adavance interview questions; quetions </sub>

## 61. Why do we use Docker Machine?

```text
There are two main uses of Docker Machine:
         I. Old Desktop : If we have an old desktop and we want to run Docker then we use Docker Machine to run
               Docker. It is like installing a virtual machine on an old hardware system to run Docker engine.
        II. Remote Hosts : Docker Machine is also used to provision Docker hosts on remote systems. By using
               Docker Machine you can install Docker Engine on remote hosts and configure clients on them.
```

<sub>Source: adavance interview questions; quetions </sub>

## 62. How does Docker simplify Software Development process?

```text
Prior to Docker, Developers would develop software and pass it to QA for testing and then it is sent to Build & Release team for deployment.
In Docker workflow, Developer builds an Image after developing and testing the software. This Image is shipped to Registry. From Registry it is
available for deployment to any system. The development process is simpler since steps for QA and Deployment etc take place before the Image
is built. So Developer gets the feedback early.
```

<sub>Source: adavance interview questions; quetions </sub>

## 63. What is Pluggable Storage Driver architecture in Docker based containers?

```text
Docker storage driver is by default based on a Linux file system. But Docker storage driver also has provision to plug in any
other storage driver that can be used for our environment.
In Pluggable Storage Driver architecture, we can use multiple kinds of file systems in our Docker Container. In Docker info
command we can see the Storage Driver that is set on a Docker daemon.
We can even plug in shared storage systems with the Pluggable Storage Driver architecture.
```

<sub>Source: adavance interview questions; quetions </sub>

## 64. Why Docker compose does not wait for a container to be ready before moving on to start next service in dependency order?

```text
The problem with waiting for a container to be ready is that in a Distributed system, some services or hosts may become unavailable sometimes.
Similarly during startup also some services may also be down.
Therefore, we have to build resiliency in our application. So that even if some services are down we can continue our work or wait for the service
to become available again.
We can use wait-for-it or dockerize tools for building this kind of resiliency.
```

<sub>Source: adavance interview questions; docker/docker q; quetions </sub>

## 65. What is the difference between a Container and a Virtual Machine?

```text
We need to select an Operating System (OS) to get a specific Virtual Machine (VM). VM provides full OS to an application
for running in a virtualized environment.
A Container uses APIs of an Operating System (OS) to provide runtime environment to an application.
A Container is very lightweight in comparison with a VM.
VM provides higher level of security compared to a Container.
A Container just provides the APIs that are required by the application.
```

<sub>Source: adavance interview questions; quetions </sub>

## 66. What are the popular tasks that you can do with Docker Command line tool?

```text
Docker Command Line (DCL) tool is implemented in Go language. It can compile and run on most of the common operating systems. Some of
the tasks that we can do with Docker Command Line tool are as follows:

         I. We can download images from Registry with DCL.
        II. We can start, stop or terminate a container on a Docker server by DCL.
       III. We can retrieve Docker Logs via DCL.
       IV. We can build a Container Image with DCL.
```

<sub>Source: adavance interview questions; quetions </sub>

## 67. What type of applications- Stateless or Stateful are more suitable for Docker Container?

```text
It is preferable to create Stateless application for Docker Container. We can create a container out of our application and take out the configurable
state parameters from application. Now we can run same container in Production as well as QA environments with different parameters. This helps
in reusing the same Image in different scenarios. Also a stateless application is much easier to scale with Docker Containers than a stateful
application.
```

<sub>Source: adavance interview questions; quetions </sub>

## 68. What is the difference between Add and Copy command in a Dockerfile?

```text
Both Add and Copy commands of Dockerfile can copy new files from a source location to a destination in Container’s file path.
They behave almost same.
The main difference between these two is that Add command can also read the files from a URL.
As per Docker documentation, Copy command is preferable. Since Copy only supports copying local files to a Container, it is preferred over Add
command.
```

<sub>Source: adavance interview questions; quetions </sub>

## 69. Can we lose our data when a Docker Container exits?

```text
A Docker Container has its own file-system. In an application running on Docker Container we can write to this file-system.
                   When the container exits, data written to file-system still remains. When we restart the container, same data can be accessed
                   again.
                   Only when we delete the container, related data will be deleted.
```

<sub>Source: adavance interview questions; quetions </sub>

## 70. What is the role of open source development in the popularity of Docker?

```text
Since Linux was an open source operating system, it opened new opportunities for developers who want to contribute to open
source systems.
One of the very good outcomes of open source software is Docker. It has very powerful features.
Docker has wide acceptance due to its usability as well as its open source approach of integrating with different systems.
```

<sub>Source: adavance interview questions; quetions </sub>

## 71. What is ONBUILD command in Docker?

```text
We use ONBUILD command in Docker to run the instructions that have to execute after the completion of current Dockerfile build.
It is used to build a hierarchy of images that have to be build after the parent image is built.
A Docker build will execute first ONBUILD command and then it will execute any other command in Child Dockerfile.
```

<sub>Source: adavance interview questions; quetions </sub>

## 72. How will you remove an image from Docker?

```text
We can use docker rmi command to delete an image from our local system.
Exact command is:
% docker rmi <Image Id>
If we want to find IDs of all the Docker images in our local system, we can user docker images command.
% docker images
If we want to remove a docker container then we use docker rm command.
% docker rm <Container Id>
```

<sub>Source: adavance interview questions; quetions </sub>

## 73. Why do we use Docker on top of a virtual machine?

```text
Generally we use Docker on top of a virtual machine to ensure isolation of the application. On a virtual machine we can get the advantage of
security provided by hypervisor. We can implement different security levels on a virtual machine. And Docker can make use of this to run the
application at different security levels.
```

<sub>Source: adavance interview questions; quetions </sub>

## 74. What is the basic architecture behind Docker?

```text
Docker is built on client server model. Docker server is used to run the images. We use Docker client to communicate with Docker server.
Clients tell Docker server via commands what to do.
Additionally there is a Registry that stores Docker Images. Docker Server can directly contact Registry to download images.
```

<sub>Source: adavance interview questions; quetions </sub>

## 75. How can we control the startup order of services in Docker compose?

```text
In Docker compose we can use the depends_on option to control the startup order of services.
With compose, the services will start in the dependency order. Dependencies can be defined in the options like- depends_on, links, volumes_from,
network_mode etc.
But Docker does not wait for until a container is ready.
```

<sub>Source: adavance interview questions; quetions </sub>

## 76. What is Docker Entrypoint?

```text
We use Docker Entrypoint to set the starting point for a command in a Docker Image.
We can use the entrypoint as a command for running an Image in the container.
E.g. We can define following entrypoint in docker file and run it as following command:
ENTRYPOINT [“mycmd”]
% docker run mycmd
```

<sub>Source: adavance interview questions; quetions </sub>

## 77. What is the most popular use of Docker?

```text
The most popular use of Docker is in build pipeline. With the use of Docker it is much easier to automate the development to
deployment process in build pipeline.
We use Docker for the complete build flow from development work, test run and deployment to production environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 78. How can Docker run on different Linux distributions?

```text
Docker directly works with Linux kernel level libraries. In every Linux distribution, the Kernel is same. Docker containers share same kernel as the
host kernel.

Since all the distributions share the same Kernel, the container can run on any of these distributions.
```

<sub>Source: adavance interview questions; quetions </sub>

## 79. Can we write compose file in json file instead of yaml?

```text
Yes. Yaml format is a superset of json format. Therefore any json file is also a valid Yaml file.
If we use a json file then we have to specify in docker command that we are using a json file as follows:
% docker-compose -f docker-compose.json up
```

<sub>Source: adavance interview questions; docker/docker q; quetions </sub>

## 80. What is the purpose of EXPOSE command in Dockerfile?

```text
We use EXPOSE command to inform Docker that Container will listen on a specific network port during runtime.
But these ports on Container may not be accessible to the host. We can use –p to publish a range of ports from Container.
```

<sub>Source: adavance interview questions; quetions </sub>

## 81. Do you think Docker is Application-centric or Machine-centric?

```text
Docker is an Application-centric solution. It is optimized for deployment of an application. It does not replace a machine by
creating a virtual machine. Rather, it focuses on providing ease of use features to run an application.
```

<sub>Source: adavance interview questions; quetions </sub>

## 82. Can we run more than one process in a Docker container?

```text
Yes, a Docker Container can provide process management that can be used to run multiple processes. There are process
supervisors like runit, s6, daemontools etc that can be used to fork additional processes in a Docker container.
```

<sub>Source: adavance interview questions; quetions </sub>

## 83. Can we run multiple apps on one server with Docker?

```text
Yes, theoretically we can run multiples apps on one Docker server. But in practice, it is better to run different components on
separate containers.
With this we get cleaner environment and it can be used for multiple uses.
```

<sub>Source: adavance interview questions; quetions </sub>

## 84. What is Docker Swarm?

```text
Docker Swarm is used to create a cluster environment. It can turn a group of Docker engines into a Single virtual Docker
Engine. This creates a system with pooled resources. We can use Docker Swarm to scale our application.
```

<sub>Source: adavance interview questions; devops interview; docker/Docker_Interview_Questions_Combined; docker/docker q; quetions </sub>

## 85. How will you create a Container in Docker?

```text
To create a Container in Docker we have to create a Docker Image. We can also use an existing Image from Docker Hub
Registry.
We can run an Image to create the container.
```

<sub>Source: adavance interview questions; quetions </sub>

## 86. What are the Cloud platforms that support Docker?

```text
Some of the popular cloud platforms that support Docker are:
         I. Amazon AWS
        II. Google Cloud Platform

       III. Microsoft Azure
       IV. IBM Bluemix
```

<sub>Source: adavance interview questions; quetions </sub>

## 87. How can we check the status of a Container in Docker?

```text
We can use docker ps –a command to get the list of all the containers in Docker. This command also returns the status of these containers.
```

<sub>Source: adavance interview questions; quetions </sub>

## 88. How will you take backup of Docker container volumes in AWS S3?

```text
We can use a utility named Dockup provided by Docker Cloud to take backup of Docker container volumes in S3.
```

<sub>Source: adavance interview questions; quetions </sub>

## 89. How would you use Python in a Dockerized DevOps environment?

```text
Python often is the application logic running inside containers, and separately, the Docker SDK for Python lets me
manage containers programmatically -- pulling images and running containers directly from a script -- which I've used
to automate deployment or orchestration tasks beyond plain docker CLI commands.

Closing Note

This is the exhaustive edition — all 303 questions across every topic in the source question bank, from networking
and subnetting fundamentals through AWS, Azure, Git, CI/CD, Docker, Kubernetes internals, Terraform, Ansible,
monitoring, security, Jenkins, Linux, SonarQube, Trivy, Selenium, Nexus, GitLab, and Python for DevOps. Every
answer is written the way I'd actually say it out loud in an interview, so treat this as a full rehearsal script: adapt the
specifics to your own project experience before you walk in.

Compiled and elaborated by Arvind Verma.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 90. What is Docker, and how does it differ from a virtual machine?

```text
Docker packages an application with its dependencies into a container that shares the host OS kernel but isolates
processes, filesystems, and resources -- lightweight and fast to start. A VM emulates full hardware and runs a
complete separate OS on a hypervisor, giving stronger isolation but at much higher resource cost and slower startup.
I default to containers for microservices and reserve full VMs for cases needing stronger isolation or a fundamentally
different OS than the host.

          KEY POINTS TO MENTION
          • Performance: containers lightweight/fast, VMs heavier
          • Isolation: VMs stronger (hardware-level), containers process-level
          • Resource efficiency: containers use less CPU/memory
```

<sub>Source: all devops interview; devops over all/1785088563664; devops over all/Ace Your DevOps Interview; docker/Docker_Interview_Questions_Combined</sub>

## 91. How do you optimize Docker images for production?

```text
Smaller base images like alpine to cut size and reduce attack surface, multi-stage builds so build tools and
dependencies never make it into the final image, minimizing layers by combining commands where it makes sense, a
.dockerignore file to keep unnecessary files out of the build context, and ordering Dockerfile instructions to take
advantage of layer caching -- rarely-changing steps like dependency installation before frequently-changing ones like
copying source code.

          KEY POINTS TO MENTION
          • Small base images, multi-stage builds, minimal layers, .dockerignore, cache-aware instruction ordering
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 92. How do you create and manage Docker images and containers?

```text
I write a Dockerfile specifying the base image, copying application code, installing dependencies, and setting the
entry point, then build it with docker build -t my-app:1.0 . and push it to a registry with docker push. To manage
running containers I use docker run to start one, docker stop/start to control its lifecycle, docker rm to remove it, and
Docker Compose when I need to define and run multiple containers together.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 93. What are Docker volumes, and how do you persist data in containers?

```text
a Containers are ephemeral by design — when a container is removed, all data written inside it
m disappears. Volumes solve this problem by providing persistent storage that exists
er independently of containers.
d V Three ways to persist data:
vin 1. Named Volumes (Recommended) Docker manages the storage location on the host.
y Ar # Create a named volume
b docker volume create postgres-data
d # Mount it when running the container
re docker run -d \

  a --name postgres \
  p -v postgres-data:/var/lib/postgresql/data \
  Pre -e POSTGRES_PASSWORD=secret \

      postgres:14
# Inspect the volume
docker volume inspect postgres-data
# The data persists even if you remove and recreate the container
docker rm -f postgres
docker run -d \

      --name postgres-new \
      -v postgres-data:/var/lib/postgresql/data \ # Same volume, data intact!
      postgres:14

2. Bind Mounts Mount a specific directory from the host into the container. Useful in
development.

# Mount current directory into container (live code reload in development)
docker run -d \

      --name dev-server \
      -v $(pwd)/src:/app/src \ # Host path : Container path
      -p 3000:3000 \
      node:18-alpine \
      node /app/src/index.js

a Warning: Bind mounts create a tight coupling between host and container. They're great for

development, but avoid them in production — they break portability.

erm 3. tmpfs Mounts Data stored in host memory only — never written to disk. Disappears when
V container stops.
vind docker run --tmpfs /tmp my-app
by Ar Use case: Sensitive temporary data (like session tokens) that should never touch disk.
d Volume management commands:
are # List all volumes
ep docker volume ls
Pr # Remove a specific volume

docker volume rm postgres-data
# Remove all unused volumes (be careful!)
docker volume prune
# Back up a volume
docker run --rm \

      -v postgres-data:/source \
      -v $(pwd):/backup \
      alpine tar czf /backup/postgres-backup.tar.gz -C /source .
# Restore from backup
docker run --rm \

-v postgres-data:/target \
-v $(pwd):/backup \
alpine tar xzf /backup/postgres-backup.tar.gz -C /target

Q12. [Advanced] Explain Docker layer caching and how to optimize
Dockerfiles for faster CI/CD builds.

Answer:

Docker builds images in layers, where each instruction (FROM, COPY, RUN, etc.) creates a new layer.
Docker caches these layers — if nothing has changed in a layer, Docker reuses the cached version

a instead of rebuilding it. Understanding this is what makes the difference between a 30-second
m build and a 15-minute build.
Ver The golden rule: Order instructions from least-changed to most-changed.
ind Bad Dockerfile (cache is invalidated on every code change):
Arv FROM node:18-alpine
y WORKDIR /app
b # WRONG: Copying all files first means ANY file change
d # invalidates the npm install cache
re COPY . .
a RUN npm install
Prep CMD ["node", "index.js"]

Every time you change a single line of application code, Docker has to re-run npm install from
scratch.

Optimized Dockerfile:

          FROM node:18-alpine                                 Page 12P9aogfe271249 of 274
          WORKDIR /app
          # CORRECT: Copy only dependency files first
          COPY package.json package-lock.json ./
          # This layer is cached unless package.json changes

RUN npm ci
# Copy source code last — changes here don't invalidate npm cache
COPY src/ ./src/
CMD ["node", "src/index.js"]

Advanced: Multi-stage builds with cache mounts (BuildKit):

# syntax=docker/dockerfile:1.4
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./

a # --mount=type=cache caches the Go module cache between builds

# This is a BuildKit feature — incredibly fast for Go builds

rm RUN --mount=type=cache,target=/go/pkg/mod \
  e go mod download

V COPY . .
d RUN --mount=type=cache,target=/go/pkg/mod \

  in --mount=type=cache,target=/root/.cache/go-build \
  rv go build -o /app/binary .
A FROM alpine:3.18 AS runtime
by COPY --from=builder /app/binary /usr/local/bin/myapp

CMD ["myapp"]

red Enable BuildKit:
repa # Set environment variable
P export DOCKER_BUILDKIT=1

# Or use buildx (BuildKit is always enabled)
docker buildx build -t myapp:latest .

Additional optimization techniques:

          # Use .dockerignore to exclude unnecessary files         Page 13P0aogfe271340 of 274
          cat .dockerignore
          node_modules
          .git
          .gitignore

README.md
*.log
dist/
coverage/
.env
# Use specific digest pins for base images (ultimate reproducibility)
FROM node:18.17.0-alpine3.18@sha256:abc123...
# Combine RUN commands to reduce layers
# BAD (3 layers):
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

a # GOOD (1 layer):
m RUN apt-get update && \

  er apt-get install -y --no-install-recommends curl && \
  V rm -rf /var/lib/apt/lists/*
ind Measuring your improvements:
Arv # Time your builds
by time docker build -t myapp:test .

# Analyze image layers

d docker history myapp:test
re # Use dive tool to analyze layer content
a dive myapp:test
Prep Key Takeaways — Docker

• Containers share the host kernel; VMs include a full guest OS — containers are faster and
     lighter

• Multi-stage builds are the single most impactful optimization — use them always
• Order Dockerfile instructions from least-changed to most-changed for optimal cache

     usage
• Use named volumes for persistence, bind mounts only in development
• Never run containers as root; always create a non-root user

Common Pitfalls — Docker

     • Using latest tag — unpredictable, breaks reproducibility
     • Copying files before installing dependencies (kills caching)
     • Running as root user inside containers
     • Not using .dockerignore — bloated images from node_modules etc.
     • Storing secrets as ENV variables in Dockerfiles — they appear in docker history

CHAPTER 3: GIT, GITHUB & GITLAB

Introduction to Git in DevOps

Git is the foundation of every DevOps practice. You cannot do CI/CD, Infrastructure as Code, or
GitOps without understanding Git deeply. GitHub and GitLab extend Git with collaboration
features, CI/CD platforms, package registries, and security scanning — making them complete
DevOps platforms, not just code hosts.

a Q13. [Beginner] Explain the Git branching strategy you use in production
rm environments.
Ve Answer:
ind A branching strategy is a set of rules about how your team creates, names, and merges branches.
rv Without a clear strategy, teams end up with hundreds of mysterious branches, unclear release
by A processes, and constant merge conflicts.

The most commonly used strategies:

red 1. Gitflow (Traditional, popular for versioned releases)
epa main (production code — tagged releases only)
 Pr |

develop (integration branch — all features merge here)

|--- feature/user-login (developer A's work)

|--- feature/payment-gateway (developer B's work)

|--- release/v2.1            (release preparation)

|--- hotfix/critical-bug (emergency production fix)

# Creating a feature branch

git checkout develop

git checkout -b feature/user-authentication

# Working on the feature...

git add .

git commit -m "feat: add JWT token validation"
git commit -m "test: add unit tests for auth middleware"
# Merge back to develop via Pull Request
git checkout develop
git merge --no-ff feature/user-authentication
git branch -d feature/user-authentication
# Create release branch when ready
git checkout -b release/v2.1 develop
# Bug fixes only in release branch
git commit -m "fix: correct token expiry calculation"
# Merge to main and tag
git checkout main

a git merge --no-ff release/v2.1
m git tag -a v2.1.0 -m "Release version 2.1.0"
er # Also merge back to develop
V git checkout develop
d git merge --no-ff release/v2.1
rvin 2. Trunk-Based Development (Modern, used by Google, Facebook)
by A Everyone works directly on main (trunk). Feature branches are short-lived — hours to a couple of

days, not weeks.

red # Short-lived feature branch
a git checkout -b feature/add-caching
ep # Work for a few hours
Pr git push origin feature/add-caching

# Create PR immediately
# Merge same day

Use feature flags to merge incomplete features safely:

          # Feature flag controls whether new feature is enabled      Page 13P4aogfe271344 of 274
          if feature_flags.is_enabled('new_checkout_flow', user_id):

                return new_checkout_flow(cart)
          else:

                return legacy_checkout_flow(cart)

3. GitHub Flow (Simple, good for continuous deployment)

main → feature branch → Pull Request → code review → merge to main → auto-
deploy

Which to recommend in an interview: "For teams deploying continuously (multiple times per
day), I prefer Trunk-Based Development with feature flags. It reduces merge conflicts, enforces small
commits, and keeps the team moving fast. For products with versioned releases — like mobile apps
or APIs with SLA commitments — Gitflow provides better control over what goes into each release."

a Q14. [Intermediate] What is a Pull Request / Merge Request, and how do

you structure an effective code review process?

erm Answer:
d V A Pull Request (GitHub) or Merge Request (GitLab) is a formal request to merge changes from
in one branch into another. It's not just a technical operation — it's a communication tool, a quality
rv gate, and a knowledge-sharing mechanism.
by A Anatomy of a good PR:
ed ## Summary
ar Adds Redis-based caching for user profile API responses.
p Reduces average response time from 450ms to 12ms for repeat requests.
re ## Changes Made
P - Added Redis client initialization in `src/cache/redis.go`

- Wrapped user profile endpoint with cache middleware

- Added cache invalidation on profile updates

- Cache TTL: 5 minutes (configurable via env var CACHE_TTL_SECONDS)

## Testing

- Unit tests: `go test ./...` (all passing)

- Load test: ran k6 against staging, P99 latency dropped 96%

- Manual test: verified cache invalidation when profile updated

## Screenshots / Evidence

[Screenshot of Grafana showing latency improvement]

## Potential Concerns

- Cache stampede possible under high load — added lock mechanism
- Memory usage on Redis will increase ~50MB for 10k active users
## Related Issues
Closes #347 — User profile API performance SLA breach

Code review checklist (for the reviewer):

• Does the code do what the PR says it does?

• Are there appropriate tests (unit, integration)?

• Are there any security concerns (SQL injection, exposed secrets, auth bypass)?

• Is the performance acceptable for expected load?
a • Is the code readable — would a new team member understand it in 6 months?
                                                               Verm
     • Does it follow the team's coding standards?
GitLab-specific: Enforcing review policies in .gitlab-ci.yml:
ind # Require approvals before merge
v rules:
 r - if: '$CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main"'

  A when: manual
  by allow_failure: false
d # Protected branch settings in GitLab:
e # Settings → Repository → Protected Branches
ar # main: Require 2 approvals, no direct pushes
Prep GitHub branch protection rules:

Settings → Branches → Branch protection rules
✓ Require pull request reviews before merging (minimum 2)
✓ Require status checks to pass before merging (CI pipeline)
✓ Require branches to be up to date before merging
✓ Restrict who can push to matching branches

Q15. [Intermediate] How does GitLab CI/CD work, and how is it different

        from Jenkins?                                                Page 13P6aogfe271346 of 274

Answer:

GitLab CI/CD is a built-in CI/CD platform tightly integrated with GitLab's repository, issue tracker,
and security features. Unlike Jenkins, which requires installation, plugin management, and
separate configuration, GitLab CI/CD is configured entirely through a .gitlab-ci.yml file in your
repository.

Basic .gitlab-ci.yml for a Python application:

# Define the stages in order

stages:

- validate         
...
```

<sub>Source: 100devopsinterview; devops interview</sub>

## 94. What is Docker Hub?

```text
A public container registry where Docker images are stored, versioned, and shared. Think of it as
                                                                            a
GitHub but for Docker images.
Verm Q58. What is the difference between CMD and ENTRYPOINT in a Dockerfile?
ENTRYPOINT defines the executable that always runs; it cannot be overridden (only

ind appended). CMD provides default arguments that can be overridden at docker run.
v Together: ENTRYPOINT ["python"] + CMD ["app.py"].
by Ar Q59. What is Docker Compose?
A tool for defining and running multi-container applications. A docker-compose.yml file defines

ed services, networks, and volumes, and docker-compose up starts everything together.
par Q60. How do you remove all stopped containers and unused images?
Pre docker system prune -a # Removes everything unused

docker container prune # Only stopped containers

docker image prune -a          # Only unused images
```

<sub>Source: adavance interview questions; devops interview; quetions </sub>

## 95. What is Azure Container Registry (ACR)?

```text
Microsoft's managed Docker registry, tightly integrated with AKS and Azure Pipelines. Supports

a geo-replication, content trust, and built-in vulnerability scanning via Microsoft Defender.
rm Q414. What is AKS (Azure Kubernetes Service)?
Ve Microsoft's managed Kubernetes service. Azure manages the control plane for free; you pay for
d worker nodes. Integrates with AAD, ACR, Azure Monitor, and Azure Policy.
rvin Q415. What is Azure Monitor?
by A Azure's full-stack monitoring platform — metrics, logs (Log Analytics), application performance

(Application Insights), and alerts. The Azure equivalent of CloudWatch + X-Ray.

red Q416. What is Application Insights?
epa An APM (Application Performance Monitoring) service built into Azure Monitor. Auto-
Pr instruments .NET, Java, Node.js apps for request tracking, dependency calls, exceptions, and

custom metrics.
```

<sub>Source: devops interview</sub>

## 96. What is a Docker volume vs a bind mount?

```text
Verm

A volume is managed by Docker (stored in /var/lib/docker/volumes/), portable, and the

d recommended way for persistent data. A bind mount links a specific host path to a container
in path — tighter coupling to the host.
by Arv Q78. What is docker-compose.override.yml?
An automatically merged override file for docker-compose.yml. Used to customize

d configurations for local development without modifying the base compose file. Useful for adding
re debug ports or changing environment variables locally.
Prepa Q79. How do you build an image without using cache?

docker build --no-cache -t myapp:latest .
```

<sub>Source: devops interview</sub>

## 97. What is Docker's garbage collection?

```text
Docker doesn't automatically delete unused images, containers, or volumes. You run docker

ind system prune manually or schedule it as a cron job. Kubernetes
v uses imageGCHighThresholdPercent for automatic cleanup.
by Ar Q91. What is docker manifest?
d Used to create and push multi-architecture images (amd64, arm64). A manifest list points to
e different images for different platforms under a single tag.
Prepar Q92. How do you run a Docker container with a read-only filesystem?
docker run --read-only --tmpfs /tmp myapp

Makes the root filesystem read-only; /tmp is writable via tmpfs.
```

<sub>Source: devops interview</sub>

## 98. What is Docker BuildKit?

```text
ind An improved build engine with better performance, layer caching (--mount=type=cache), parallel
rv builds, and secret mounting (--mount=type=secret). Enable with DOCKER_BUILDKIT=1.
by A Q72. How do you tag and push a Docker image to ECR?
ed aws ecr get-login-password --region ap-south-1 | \
 r docker login --username AWS --password-stdin 123456789.dkr.ecr.ap-south-
pa 1.amazonaws.com
e docker tag myapp:latest 123456789.dkr.ecr.ap-south-
Pr 1.amazonaws.com/myapp:latest

docker push 123456789.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest
```

<sub>Source: devops interview; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 99. How do you view Docker container logs?

```text
r docker logs -f my-container
A docker logs --tail 100 my-container # Last 100 lines
                                          # Follow (stream)

by docker logs --since 10m my-container
ed Q66. How do you limit CPU and memory for a Docker container?
epar docker run --memory="512m" --cpus="0.5" myapp
Pr # Limit to 512MB RAM and 0.5 CPU cores
```

<sub>Source: devops interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 100. Your Docker image build takes 20 minutes. How do you reduce it?

```text
1. Add .dockerignore. 2) Reorder layers — copy package.json before source code. 3) Use

    multi-stage builds. 4) Enable BuildKit cache mounts. 5) Use layer caching in CI (--cache-

    from). 6) Use a smaller base image (alpine). Target: under 5 minutes.

Verm kubectl describe pod <name>                                           a
```

<sub>Source: devops interview</sub>

## 101. How do you implement log rotation for Docker containers?

```text
docker run --log-opt max-size=10m --log-opt max-file=3 myapp  Page 21Poafg2e7241 of 274
          # Or in docker-compose.yml:

# logging:

# driver: json-file

# options:

#  max-size: "10m"

#  max-file: "3"

SECTION 4: GIT / GITHUB / GITLAB (50
                    Questions)
```

<sub>Source: devops interview</sub>

## 102. What is containerd?

```text
A lightweight container runtime that manages the complete container lifecycle (pulling images,
creating containers, managing storage). Docker Engine uses containerd internally. Kubernetes
defaults to containerd directly via CRI (Container Runtime Interface).
```

<sub>Source: devops interview</sub>

## 103. What is a database connection string best practice in containerized environments?

```text
Store in Secrets Manager or Vault, inject at runtime via environment variable or volume mount.

Never hardcode in application code or Docker image. Use connection pooling to handle multiple

container instances.

                                  a
```

<sub>Source: devops interview</sub>

## 104. How do you update a running container's image without downtime?

```text
You don't update containers in-place. The correct approach is: pull new image, start new
container, redirect traffic, stop old container. Orchestrators (Docker Swarm, Kubernetes) handle
this automatically via rolling updates.
```

<sub>Source: devops interview</sub>

## 105. What is the difference between overlay2 and other Docker storage drivers?

```text
ind overlay2 is the recommended storage driver for modern Linux kernels. It uses OverlayFS for
rv efficient copy-on-write layering. Other drivers include devicemapper (older)
by A and btrfs/zfs (filesystem-specific).
```

<sub>Source: devops interview</sub>

## 106. What is Harbor?

```text
An open-source self-hosted container registry with built-in vulnerability scanning (via Trivy),
RBAC, content trust, replication, and audit logging. The enterprise alternative to Docker Hub.
```

<sub>Source: devops interview</sub>

## 107. What is a container runtime security policy?

```text
Rules enforced at container startup — prevents privileged containers, host network/pid
namespace sharing, root user, writable root filesystem. Enforced by OPA Gatekeeper, Kyverno, or
PSA.
```

<sub>Source: devops interview</sub>

## 108. What is Docker's --init flag?

```text
Adds a minimal init process (tini) as PID 1 inside the container. This properly handles zombie
processes and signal forwarding, which the application process often doesn't do correctly.
```

<sub>Source: devops interview</sub>

## 109. What is a Docker context?

```text
A named set of endpoint and TLS configuration for a Docker host. Allows switching between
different Docker environments (local, remote, production) using docker context use
production.
```

<sub>Source: devops interview</sub>

## 110. What is Docker networking bridge mode?

```text
The default network mode. Creates a virtual bridge on the host. Containers on the same bridge
can communicate; they're isolated from other networks. Each container gets its own IP.
```

<sub>Source: devops interview</sub>

## 111. What is the HEALTHCHECK instruction in Dockerfile?

```text
Defines a command Docker runs periodically to check if the container is healthy.

HEALTHCHECK --interval=30s --timeout=5s CMD wget -q -O-
http://localhost:8080/health || exit 1
```

<sub>Source: devops interview</sub>

## 112. How do you check Docker image layers?

```text
docker history myimage:latest

docker inspect myimage:latest                            a

# Better: use the 'dive' tool for detailed layer analysis

Verm dive myimage:latest
```

<sub>Source: devops interview</sub>

## 113. What is container image scanning?

```text
Analyzing a Docker image for known security vulnerabilities in OS packages and application

dependencies. Tools: Trivy, Snyk, Clair, AWS ECR built-in scanning.      a
```

<sub>Source: devops interview; devops over all/1785088617045</sub>

## 114. How do you scan for secrets accidentally baked into Docker images?

```text
a

Use docker history --no-trunc myimage to inspect build commands. Use tools

Verm like trufflesecurity/trufflehog or Trivy's secret scanning mode against images.
```

<sub>Source: devops interview</sub>

## 115. What is docker stats?

```text
Displays live CPU, memory, network I/O, and block I/O statistics for running containers.

docker stats my-container
docker stats --no-stream # One-time snapshot
```

<sub>Source: devops interview</sub>

## 116. What is docker exec used for?

```text
Runs a command inside a running container without starting a new one.

docker exec -it my-container /bin/bash
docker exec my-container ls /var/log
```

<sub>Source: devops interview</sub>

## 117. What is the difference between docker stop and docker kill?

```text
docker stop sends SIGTERM, waits 10 seconds for graceful shutdown, then sends
SIGKILL. docker kill sends SIGKILL immediately with no grace period.
```

<sub>Source: devops interview</sub>

## 118. How do you copy files between host and container?

```text
docker cp myfile.txt my-container:/app/myfile.txt # Host to container

docker cp my-container:/app/log.txt ./log.txt  # Container to host
```

<sub>Source: devops interview; docker/Docker_Interview_Questions_Combined</sub>

## 119. How do you run a Docker container as a specific UID?

```text
red docker run --user 1001:1001 myapp
pa # Or in Dockerfile:
e RUN useradd -u 1001 appuser
```

<sub>Source: devops interview</sub>

## 120. How can you reduce Docker image size?

```text
1) Use a minimal base image (alpine ~5MB vs ubuntu ~70MB, or distroless). 2) Use multi-stage
builds — compile in a builder stage, copy only the binary to the final image. 3) Combine RUN commands to
reduce layers: 'RUN apt-get update && apt-get install -y pkg && rm -rf /var/lib/apt/lists/*'. 4) Use .dockerignore
to exclude node_modules, .git, test files. 5) Remove dev dependencies before the final COPY. 6) Use 'docker
image inspect' and 'dive' tool to analyse layer sizes.
```

<sub>Source: 100devopsinterview; devops interview1; devops over all/Ace Your DevOps Interview; docker/Docker_Interview_Questions_Combined</sub>

## 121. What is Docker Compose used for?

```text
Docker Compose is a tool for defining and running multi-container applications using a YAML file
(docker-compose.yml). It lets you define services, networks, and volumes in one file and start everything with
'docker-compose up'. Ideal for local development — for example, spinning up a web app + PostgreSQL +
Redis together. Not recommended for production (use Kubernetes or ECS instead). Key commands:
'docker-compose up -d', 'docker-compose down', 'docker-compose logs'.
```

<sub>Source: devops interview1; devops over all/Ace Your DevOps Interview; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 122. How do Dockerfile layers work?

```text
Each instruction in a Dockerfile (FROM, RUN, COPY, etc.) creates a new immutable layer. Layers
are cached — if a layer hasn't changed, Docker reuses the cache, making builds faster. Layers are stacked to
form the final image. Best practice: put frequently changing instructions (COPY source code) at the bottom and
stable instructions (RUN apt-get install) at the top to maximise cache hits. Use multi-stage builds to discard
build-time layers from the final image.
```

<sub>Source: devops interview1</sub>

## 123. What is containerization, and why is it important?

```text
Containerization packages an application with all its dependencies (code, runtime, libraries, config)
into a single portable unit called a container. Containers run consistently across any environment — dev,
staging, production — eliminating the 'it works on my machine' problem. They are lightweight (share the host
OS kernel, unlike VMs), start in seconds, and enable microservices architectures where each service runs
independently.
```

<sub>Source: devops interview1</sub>

## 124. How do you secure a containerized environment?

```text
o Use minimal base images.

o Implement RBAC in Kubernetes.
o Scan images for vulnerabilities.
```

<sub>Source: devops over all/1785088617045</sub>

## 125. Explain Docker storage drivers.

```text
Overlay2 (Linux): Default, efficient copy-on-write.

aufs, devicemapper: Older alternatives.
Allows container layers to share base image layers.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 126. How do you troubleshoot a Docker container that keeps crashing?

```text
Check logs: docker logs <container_id>.
Inspect container: docker inspect.
Check resource limits and entrypoint errors.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 127. What is the difference between ENTRYPOINT and CMD in Dockerfile?

```text
ENTRYPOINT: Always executed as the main process.
CMD: Provides default arguments to ENTRYPOINT.
Example:
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 128. How do you secure containers?

```text
Use image scanning, run as non-root, enable AppArmor/SELinux.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 129. How do you persist data in Docker?

```text
Use Volumes (docker volume create) or Bind mounts.
Example:
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 130. Docker Compose Integration

```text
● Using docker-compose in Python: python import os

import subprocess # Start services defined in docker-compose.yml subprocess.run(['docker-compose', 'up', '-d']) # Stop services subprocess.run(['docker-compose', 'down'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 131. Container Health Checks

```text
● Check the health of a running Docker container: python import docker client = docker.from_env()

container = client.containers.get('container_id') print(container.attrs['State']['Health']['Status'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 132. PHP (Laravel)

```text
dockerfile
FROM php:8.0-fpm
# Install dependencies
RUN apt-get update && apt-get install -y libzip-dev && docker-php-ext-install zip

WORKDIR /var/www/html
# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer
# Install PHP dependencies
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts

# Copy application files
COPY . .
EXPOSE 9000
# Run as a non-root user
RUN useradd -ms /bin/ appuser
USER appuser
CMD ["php-fpm"]

Best Practices:
   ● Use Composer for PHP dependency management.
   ● Avoid dev dependencies in production (--no-dev).
   ● Run PHP-FPM as a non-root user.
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 133. Creating a Docker Image with Python

```text
● Using docker library to build an image:

    python

    import docker

    client = docker.from_env()

    # Dockerfile content
    dockerfile_content = """
    FROM python:3.9-slim
    WORKDIR /app
    COPY . /app
    RUN pip install -r requirements.txt
    CMD ["python", "app.py"]
    """

    # Create a Docker image
    image, build_logs =
    client.images.build(fileobj=dockerfile_content.encode('utf-8'),
    tag='my-python-app')

    for line in build_logs:
       print(line)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 134. Monitoring Docker Containers with docker-py

```text
● Fetch and print the status of running containers:
    python
    import docker
    client = docker.from_env()
    containers = client.containers.list()
    for container in containers:
       print(f'Container Name: {container.name}, Status: {container.status}')
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 135. Using docker-compose with Python

```text
● Programmatically run Docker Compose commands:
    python
    import subprocess

    subprocess.run(['docker-compose', 'up', '-d'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 136. A container works locally but fails in Kubernetes.

```text
53.Container memory usage continuously increases.
54.Docker host disk usage suddenly hits 100%.
55.Application logs disappeared after restart.
56.Docker daemon crashes on production host.
57.Containers cannot resolve DNS names.
58.Docker image pull is extremely slow.
```

<sub>Source: docker/Docker</sub>

## 137. Docker build takes 30 minutes. How do you optimize?

```text
60.Production container CPU spikes randomly.

SECTION 2: KUBERNETES
```

<sub>Source: docker/Docker</sub>

## 138. Explain variables.

```text
State Management

171.  Local vs Remote state.
```

<sub>Source: docker/Docker</sub>

## 139. How do you handle rollbacks?

```text
Terraform Production Scenarios
```

<sub>Source: docker/Docker</sub>

## 140. How would you harden Docker in production?

```text
Real Production Scenarios
```

<sub>Source: docker/Docker</sub>

## 141. How would you recover corrupted state?

```text
Dependency Management
```

<sub>Source: docker/Docker</sub>

## 142. What happens internally when you run:

```text
docker run nginx
```

<sub>Source: docker/Docker</sub>

## 143. Working with Containers

```text
Run a container:
docker run -d --name my-nginx -p 8080:80 nginx
Runs an NGINX container in detached mode on port 8080. with name mynginx. List running containers:
docker ps
Shows all active containers.

Docker Cheat Sheet

Balavignesh-manoharan
List all containers (including stopped ones): docker ps -a
Stop a running container: docker stop <container-id>
Restart a container: docker restart <container-id>
Remove a container: docker rm <container-id>
View container logs: docker logs <container-id>
Execute a command in a running container: docker exec -it <container-id> /bin/sh
Opens an interactive shell inside the container.
```

<sub>Source: docker/Docker Cheat Sheet</sub>

## 144. Networking in Docker

```text
To list available networks: docker network ls
To create a new network: docker network create my-network
Connect a running container to a network: docker network connect my-network my-nginx
Disconnect a container from a network: docker network disconnect my-network my-nginx
Bind a container to a specific network during run: docker run -d --network=my-network --name my-app my-image
Starts a container and attaches it to "my-network" immediately. Inspect a network:

Docker Cheat Sheet

Balavignesh-manoharan
docker network inspect my-network Remove a network:
docker network rm my-network
```

<sub>Source: devops over all/Ace Your DevOps Interview; docker/Docker Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 145. Docker in Production Use Cases

```text
Deploy a Highly Available Dockerized App with Load Balancing: docker run -d --name my-app -p 8080:80 --restart=always my-app
Ensures the container restarts automatically if it crashes. Monitor Running Containers in Production:
docker stats Displays real-time resource usage of running containers.

Docker Cheat Sheet

Balavignesh-manoharan
This can be used as a quick reference in development, troubleshooting and for production environment. Thanks for reading !
•••••• If you found this post useful, give it a like ♻️ Repost •••••••••••• Follow @Bala Vignesh for more such posts
```

<sub>Source: docker/Docker Cheat Sheet</sub>

## 146. Advanced Docker Usage

```text
Run a Container with Environment Variables:

Docker Cheat Sheet

Balavignesh-manoharan

docker run -e APP_ENV=production my-app Limit CPU and Memory Usage of a Container:
docker run --cpus=2 -m 512m nginx Limits the container to 2 CPUs and 512MB RAM. Export a Running Container to a Tar File:
docker export <container-id> > my-container.tar Import a Tar File as an Image:
docker import my-container.tar my-new-image Clean Up Unused Docker Objects:
docker system prune -a Removes all stopped containers, networks, and dangling images.
```

<sub>Source: docker/Docker Cheat Sheet</sub>

## 147. Docker Volumes (Persistent Storage)

```text
Create a new Volume: docker volume create my-volume
List all Volumes: docker volume ls
Inspect a Volume: docker volume inspect my-volume
Remove a Volume: docker volume rm my-volume
Mount a Volume to a container: docker run -d -v my-volume:/data my-app
Mounts "my-volume" to the "/data" directory inside the container.
```

<sub>Source: docker/Docker Cheat Sheet</sub>

## 148. Working with Images

```text
List all images: docker images
Pull an image from Docker Hub: docker pull ubuntu

Docker Cheat Sheet

Balavignesh-manoharan
Build an image from a Dockerfile: docker build -t my-app .
Builds a Docker image named my-app from the current directory. Remove an image:
docker rmi <image-id>
```

<sub>Source: docker/Docker Cheat Sheet</sub>

## 149. Docker Registry (Pushing and Pulling Images)

```text
Login to Docker Hub: docker login
Tag an Image for Pushing: docker tag my-app:latest myrepo/my-app:v1
Push an Image to Docker Hub: docker push myrepo/my-app:v1
Pull an Image from Docker Hub: docker pull myrepo/my-app:v1
```

<sub>Source: docker/Docker Cheat Sheet</sub>

## 150. Basic Docker Commands

```text
To check Docker version:
docker --version
Example: Docker version 24.0.5 To check system information:
docker info
Displays environment details.
```

<sub>Source: cloud_computing/comands; docker/Docker Cheat Sheet</sub>

## 151. Resource Utilization: Containers share the host operating system

```text
kernel, making them lighter and faster than VMs. VMs have a full-
fledged OS and hypervisor, making them more resource-intensive.

2. Portability: Containers are designed to be portable and can run on
any system with a compatible host operating system. VMs are less
portable as they need a compatible hypervisor to run.

3. Security: VMs provide a higher level of security as each VM has its
own operating system and can be isolated from the host and other
VMs. Containers provide less isolation, as they share the host
operating system.

4. Management: Managing containers is typically easier than
managing VMs, as containers are designed to be lightweight and fast-
moving.

Why are containers light weight ?

Containers are lightweight because they use a technology called
containerization, which allows them to share the host operating
system's kernel and libraries, while still providing isolation for the
application and its dependencies. This results in a smaller footprint
compared to traditional virtual machines, as the containers do not
need to include a full operating system. Additionally, Docker
containers are designed to be minimal, only including what is
necessary for the application to run, further reducing their size.

Let's try to understand this with an example:

Below is the screenshot of official ubuntu base image which you can
use for your container. It's just ~ 22 MB, isn't it very small ? on a
contrary if you look at official ubuntu VM image it will be close to ~ 2.3
GB. So the container base image is almost 100 times less than VM
image.

Files and Folders in containers base images :

/bin: contains binary executable files, such as the ls, cp, and ps
commands.

/sbin: contains system binary executable files, such as the init and
shutdown commands.

/etc: contains configuration files for various system services.

/lib: contains library files that are used by the binary executables.

/usr: contains user-related files and utilities, such as applications,
libraries, and documentation.

/var: contains variable data, such as log files, spool files, and
temporary files.

/root: is the home directory of the root user.

Files and Folders that containers use from host operating
system

The host's file system: Docker containers can access the host file
system using bind mounts, which allow the container to read and
write files in the host file system.

Networking stack: The host's networking stack is used to provide
network connectivity to the container. Docker containers can be
connected to the host's network directly or through a virtual network.

System calls: The host's kernel handles system calls from the

container, which is how the container accesses the host's resources,
such as CPU, memory, and I/O.

Namespaces: Docker containers use Linux namespaces to create
isolated environments for the container's processes. Namespaces
provide isolation for resources such as the file system, process ID, and
network.

Control groups (cgroups): Docker containers use cgroups to limit and
control the amount of resources, such as CPU, memory, and I/O, that a
container can access.

What is Containerization?

Containerization is the process of packaging software code +
dependencies into a single container.
What it builds?
A Container Image.
This image can be used to instantiate (run) multiple containers.
Why it is used?
To standardize environments across development, testing,
production.
Scale applications easily (microservices architecture).
Reduce system conflicts.

Why Virtual Machines Over Physical Servers?

              Physical Server Virtual Machine

Provisioning  Manual, slow  Fast, scriptable

Resource Utilization Wasted if underused Better utilization

Scaling       Hard          Easy

Isolation     Only via full hardware Full OS level

VMs allowed companies to:
Run multiple "servers" on one physical machine.
Save costs, space, power.
Isolate different apps/teams.

Why Containers Over Virtual Machines?

           Virtual Machine Container

Size       GBs        MBs

Boot time  Minutes    Seconds

Isolation  Full OS    Process-level

Resource Usage Heavy  Light

Containers are preferred because:
Much faster to start.
Less RAM, CPU usage.
Better for Microservices, Scaling, DevOps pipelines.

What is Docker ?

Docker is a containerization platform that provides easy way to
containerize your applications, which means, using Docker you can
build container images, run the images to create containers and also
push these containers to container regestries such as DockerHub,
Quay.io and so on.

In simple words, you can understand as containerization is a concept
or technology and Docker Implements Containerization.

Docker Architecture

Docker LifeCycle

We can use the above Image as reference to understand the lifecycle
of Docker.
There are three important things,
docker build -> builds docker images from Dockerfile
docker run -> runs container from docker images
docker push -> push the container image to public/private regestries
to share the docker images.

Docker Components :

Docker daemon

The Docker daemon (dockerd) listens for Docker API requests and
manages Docker objects such as images, containers, networks, and
volumes. A daemon can also communicate with other daemons to
manage Docker services.

Docker client

The Docker client (docker) is the primary way that many Docker users
interact with Docker. When you use commands such as docker run,
the client sends these commands to dockerd, which carries them out.
The docker command uses the Docker API. The Docker client can
communicate with more than one daemon.

Docker Desktop

Docker Desktop is an easy-to-install application for your Mac,
Windows or Linux environment that enables you to build and share
containerized applications and microservices. Docker Desktop
includes the Docker daemon (dockerd), the Docker client (docker),
Docker Compose, Docker Content Trust, Kubernetes, and Credential
Helper. For more information, see Docker Desktop.

Docker registries

A Docker registry stores Docker images. Docker Hub is a public
registry that anyone can use, and Docker is configured to look for
images on Docker Hub by default. You can even run your own private
registry.

When you use the docker pull or docker run commands, the required
images are pulled from your configured registry. When you use the
docker push command, your image is pushed to your configured
registry. Docker objects

When you use Docker, you are creating and using images, containers,
networks, volumes, plugins, and other objects. This section is a brief

overview of some of those objects.

Dockerfile

Dockerfile is a file where you provide the steps to build your Docker
Image.

Images

An image is a read-only template with instructions for creating a
Docker container. Often, an image is based on another image, with
some additional customization. For example, you may build an image
which is based on the ubuntu image, but installs the Apache web
server and your application, as well as the configuration details
needed to make your application run.

Install Docker :

sudo apt update

sudo apt install docker.io -y

Start Docker and Grant Access

docker run hello-world

docker: Got permission denied while trying to connect to the Docker
daemon socket at unix:///var/run/docker.sock: Post
"http://%2Fvar%2Frun%2Fdocker.sock/v1.24/containers/create": dial
unix /var/run/docker.sock: connect: permission denied.

See 'docker run --help'.

This can mean two things,

Docker deamon is not running.
Your user does not have access to run docker commands.

Start Docker daemon

You use the below command to verify if the docker daemon is actually
started and Active
sudo systemctl status docker

If you notice that the docker daemon is not running, you can start the
daemon using the below command
sudo systemctl start docker

Grant Access to your user to run docker commands
To grant access to your user to run the docker command, you should
add the user to the Docker Linux group. Docker group is create by
default when docker is installed.
sudo usermod -aG docker ubuntu

In the above command ubuntu is the name of the user, you can
change the username appropriately.
NOTE: : You need to logout and login back for the changes to be
reflected.
Docker is Installed, up and running
Use the same command again, to verify that docker is up and running.
docker run hello-world

                      Docker Commands :

Basic Management & Information:

docker version: Displays the Docker client and server version
information.
docker info: Provides detailed system-level information about the
Docker environment.
docker ps: Lists running containers.
docker ps -a: Lists all containers, including stopped ones.
docker images: Lists all Docker images on your system.
docker search <image_name>: Searches the Docker Hub registry for a
specific image.

Container Operations:

docker run <image_name>: Creates and starts a new container from
an image.
docker run -d <image_name>: Runs a container in detached mode
(background).
docker start <container_id>: Starts a stopped container.
docker stop <container_id>: Stops a running container.
docker kill <container_id>: Forcefully stops a container.
docker rm <container_id>: Removes a stopped container.
docker exec -it <container_id> <command>: Executes a command
within a running container.
docker logs <container_id>: Fetches and displays logs from a
container.
docker inspect <container_id>: Displays detailed information about a
container.

Image Management:

docker pull <image_name>: Downloads an image from a registry.
docker build -t <image_name> . : Builds a Docker image from a
Dockerfile.

docker tag <image_id> <repository>:<tag>: Tags an image to be
pushed to a registry.
docker push <repository>:<tag>: Pushes an image to a registry.
docker rmi <image_id>: Removes an image.

Volume Management:

docker volume create <volume_name>: Creates a Docker volume.
docker volume ls: Lists all Docker volumes.
docker volume rm <volume_name>: Removes a volume.
docker volume inspect <volume_name>: Displays information about a
volume.

Network Management:

docker network create <network_name>: Creates a new network.
docker network ls: Lists all networks.
docker network rm <network_name>: Removes a network.
docker network connect <network_name> <container_id>: Connects
a container to a network.
docker network disconnect <network_name> <container_id>:
Disconnects a container from a network.

Other Important Commands:
docker system prune: Removes unused Docker resources.
docker system df: Displays disk usage statistics for Docker.
docker stats <container_id>: Shows real-time resource consumption
for a container.
docker cp <source> <destination>: Copies files or directories between
the host machine and a container.
docker commit <container_id> <image_name>: Creates a new image
from the changes in a container.
docker login: Logs into a Docker registry.
docker logout: Logs out of a Docker registry.
docker save -o <output_file.tar> <image_id>: Saves an image to a file.
docker load -i <input_file.tar>: Loads an image from a file.

                   DOCKER NETWORKING

What is Docker Networking?
When you run Docker containers, they often need to talk to each
other or to the outside world (Internet) or even to your host machine.

Docker networking provides a way for containers to:

- Communicate internally (container-to-container)
- Communicate with external systems
- Maintain isolation and security
- Think of Docker networks like virtual switches or routers connecting
containers to each other and/or to the host system.

When is Docker Networking Used?
When multiple containers need to talk (e.g. a web app with a
database)
When container needs Internet access (e.g. apt-get, API calls)
When exposing services from container to host/clients via ports

1. Bridge Network (Default)

What is it?
A private internal network created by Docker on the host machine.
Containers can talk to each other within thi
...
```

<sub>Source: docker/Docker Complete Notes for Interview; docker/Docker_Interview_Questions_Combined</sub>

## 152. Overlay Networking

```text
This mode enables communication between containers across
multiple Docker host machines, allowing containers to be connected
to a single network even when they are running on different hosts.
```

<sub>Source: docker/Docker Complete Notes for Interview; docker/Docker_Interview_Questions_Combined</sub>

## 153. No (default) 2. Always 3. On-failure 4. Unless-stopped

```text
Always policy:- If container manual is off and always
policy is set to on then container will only start when "docker daemon restart"
Command-->
docker container run –d –-restart always httpd
Unless-stopped:- If a container is down due to an
error and has an Unless-stopped policy, it will only restart when you "restart docker daemon"
Command -->

docker container run –d –-restart unless-stopped httpd
On-failure:- When a container shuts down due to an
error and has a no-failure policy, the container will restart itself. Command --> Docker container run –d –-restart on-failure httpd
Max Retry in on-failure Policy (English)
When you use the on-failure restart policy in Docker, you can set a maximum retry count.
• This tells Docker how many times it should try to restart a failed container before giving up.
• If the container keeps failing and reaches the retry limit, Docker will stop trying.
docker run -d --restart=on-failure:5 myapp
Always Policy

Unless-stopped policy On –failure police

Port Mapping
→ Every Docker container has its own network namespace (like a mini-computer).
→ By default, services inside a container are not accessible from outside the host machine.
→ Port Mapping is the process of exposing a container’s internal port to the host machine’s port so that external users can access it.
It uses the -p or --publish option:-
docker container run –d –p <host port>:<container port> httpd

Networking
Docker networking is how containers communicate with each other, with the host machine, and with the outside world (internet).
When Docker is installed, it creates some default networks. Containers can be attached to these networks depending on how you want them to communicate.
Default Docker Networks
1. bridge (default) a. If you run a container without specifying a network, it connects to the bridge network. b. Containers on the same bridge network can communicate using IP addresses. c. You can also create your own user-defined bridge for name-based communication.
2. host a. Removes the isolation between the container and the host network. b. Container uses the host’s network directly. c. Example: If container exposes port 80, it will be directly available on host port 80.

3. none
a. Completely isolates the container from all networks. b. No internet, no container-to-container
communication.
How Containers Communicate
• Container ↔ Container (same bridge network) → via container name or IP.
• Container ↔ Host → via port mapping (-p hostPort:containerPort).
• Container ↔ Internet → via NAT (Network Address Translation) on the host.
Command --> docker network ls
Create a network--> docker network create – -driver bridge network name

Docker network create – -driver bridge – -subnet 198.68.0.0/16 mynetwork
Craete a container in our custom network
docker container inspect container name

Volume
→ By default, anything you save inside a container is temporary.
→ If the container is deleted, all data inside it is lost.
→ Volumes are Docker’s way to store data permanently (persistent storage).
A Docker Volume is a storage location outside the container’s filesystem but managed by Docker. This way, data remains safe even if the container is removed or recreated.
Why Use Volumes?
1. Data Persistence → Data won’t be lost if the container is deleted.

2. Sharing Data → Multiple containers can share the same volume.
3. Performance → Better than bind mounts for production workloads.
Types of volume:1 Bind volume 2 Local Mount/ Volume mount
Bind Mount:-
→ A Bind Mount directly connects a host machine’s directory/file to a container’s directory.
→ This means whatever changes you make inside the container will reflect on the host, and vice versa.
→ It’s different from a Volume because: → Volumes are managed by Docker (stored in
/var/lib/docker/volumes/...) → Bind mounts are managed by you (stored anywhere on your
host).
Command :docker container run –d –p 80:80 –v /directory_name:/usr/local/apache2/htdocs

Local mount Create a Volume Command:docker volume create my-vol

Docker Image
→ A Docker Image is a blueprint (template) used to create Docker containers.
→ It contains: → Application code → Dependencies (libraries, packages) → Configuration files → Environment settings → You can think of an image like a snapshot or read-only
template. → When you run an image → it becomes a container.
Docker pull nginx

Types of Image Creation
1 Commit Method
2 Dockerfile Method
Commit mehtod:-
→ The docker commit command is used to create a new image from an existing container.
→ This is helpful when you: → Run a container → Make changes inside it (install packages, edit files,
configure apps) → Then save those changes as a new Docker Image.
Push the Image on your DockerHub
Command :-

docker login –u username(dockerHub username)
Create a Image for Docker Commit Method Commands :-
Vim index.html --> this is my commit method
• Docker container run –d – name web httpd
• Docker container cp index.html web:/usr/local/apache2/htdocs
• Docker container commit –a “grras” web team:latest(team=image name)

Create a new container from custom image and hit the IP on browser and show the contant
Push the Image on DockerHub Command :docker image tag team:latest username/team docker image push username/team:latest

Dockerfile
→ A Dockerfile is a text file that contains a set of instructions to build a Docker Image.
→ Instead of making changes in a container and committing (using docker commit), we write instructions

in a Dockerfile → so the image can be built automatically and repeatedly. → It ensures consistency (same image every time you build).
Common Instructions in Dockerfile:
• FROM → Base image (e.g., ubuntu, alpine, nginx)
• RUN → Run commands (install packages) • COPY → Copy files from host to image • WORKDIR → Set working directory • CMD → Default command to run when
container starts • EXPOSE → Inform which port container
will use
mkdir docker

cd docker Vim index.html
Docker image build . tag web Docker container run –d web:test
```

<sub>Source: docker/Docker Interview Questions & Answer ; docker/Docker Interview Questions & Answer -2</sub>

## 154. You're designing a system where you need to share a large dataset between multiple Docker containers running on different hosts. What strategies could you use?

```text
What are
the trade-offs?

Expected Answer:

    1. Network File System (NFS):
              ○ Pros: Simple to set up, widely supported.
              ○ Cons: Potential performance bottleneck, security concerns if not configured
                   properly, requires network access between hosts. Single point of failure (the NFS
                   server).
              ○ Implementation: Set up an NFS server and mount the shared directory on each
                   host. Then, use bind mounts to mount the NFS directory into the containers.

    2.
    3. Object Storage (Amazon S3, Google Cloud Storage, Azure Blob Storage):

              ○ Pros: Highly scalable, durable, and cost-effective. Object storage is designed for
                   large-scale data storage.

              ○ Cons: Requires network access, data must be uploaded and downloaded,
                   potential latency. Requires application code to interact with the object storage
                   API.

              ○ Implementation: Store the dataset in object storage. Each container can then
                   download the data as needed.

    4.
    5. Distributed File System (GlusterFS, Ceph):

              ○ Pros: Highly scalable, fault-tolerant, and distributed. Designed for large-scale
                   data storage and sharing.

              ○ Cons: More complex to set up and manage, requires significant resources. Can
                   have higher latency than NFS.

              ○ Implementation: Set up a distributed file system cluster and mount the shared
                   directory on each host. Then, use bind mounts to mount the distributed file
                   system directory into the containers.

    6.
    7. Shared Volume with Kubernetes: (If using Kubernetes)

              ○ Pros: Kubernetes-managed, integrates well with container orchestration. Can
                   leverage cloud provider-specific storage solutions.

              ○ Cons: Tied to Kubernetes infrastructure. May require specific storage drivers.
              ○ Implementation: Use a Kubernetes PersistentVolumeClaim to request storage

                   and have the containers mount the same volume.
    8.
    9. rsync/scp:

              ○ Pros: Simple, suitable for smaller datasets and less frequent synchronization.
              ○ Cons: Not suitable for large datasets or frequent updates. Requires setting up

                   SSH keys for automated transfer.
              ○ Implementation: Use a script to regularly synchronize data from a central

                   location to the worker nodes.
    10.

Trade-offs to Consider:

    ● Performance: NFS and shared volumes are generally faster for local access, but object
         storage can be faster for distributed access. Distributed file systems offer a balance
         between performance and scalability.

    ● Scalability: Object storage and distributed file systems are more scalable than NFS.
    ● Durability: Object storage is highly durable. Distributed file systems can provide good

         durability with replication.
    ● Complexity: NFS is the simplest to set up, while distributed file systems are the most

         complex.
    ● Cost: Object storage is generally the most cost-effective for large datasets.

The best strategy depends on the specific requirements of the system, including the size of the
dataset, the frequency of updates, the performance requirements, and the available
infrastructure. Remember to consider security implications when choosing a solution.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 155. You suspect a Docker container is leaking memory. What steps would you take to diagnose the problem and find the root cause?

```text
Expected Answer:

    1. Monitor Memory Usage: Use docker stats <container_id> to observe the container's
         memory usage over time. Look for a steadily increasing memory footprint that doesn't
         decrease.

    2. cAdvisor: Use cAdvisor, a resource container and machine analyzer, to get more
         detailed metrics on the container's memory usage.

    3. Heap Dump: If the application is running in a language with garbage collection (e.g.,
         Java, Node.js), take a heap dump of the application. Analyze the heap dump to identify
         memory leaks.

    4. Profiling Tools: Use profiling tools (e.g., perf, jprofiler) to identify memory allocation
         patterns in the application code.

    5. Application Code Review: Review the application code for potential memory leaks,
         such as unclosed connections, large data structures that are not being released, or
         inefficient caching mechanisms.

    6. Memory Leak Detection Tools: Use memory leak detection tools specific to the
         application's language (e.g., Valgrind for C/C++, Memcheck for Java).

    7. strace: Use strace to trace system calls made by the container. This can help identify
         excessive memory allocation or other system-level issues.

    8. Restart the Container: While it doesn't fix the root cause, restarting the container will
         often temporarily alleviate the symptoms, giving you more time to investigate.

    9. Isolate the Problem: Try to isolate the problem by running a smaller, simpler version of
         the application in a container to see if the memory leak still occurs. This can help narrow
         down the scope of the problem.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 156. Design a Docker-based architecture for a highly scalable and resilient web application. Consider factors like load balancing, service discovery, and data persistence.

```text
Expected Answer:

    1. Containerized Application: Package the web application and its dependencies into
         Docker containers.

    2. Microservices Architecture: Decompose the application into smaller, independent
         microservices. Each microservice should be responsible for a specific function.

    3. Kubernetes Orchestration: Deploy and manage the containers using Kubernetes.
         Kubernetes provides features like service discovery, load balancing, auto-scaling, and
         self-healing.

    4. Load Balancing: Use a Kubernetes Service of type LoadBalancer or an Ingress
         controller to distribute traffic across multiple instances of the web application.

    5. Service Discovery: Use Kubernetes DNS or a service mesh (e.g., Istio, Linkerd) for
         service discovery.

    6. Data Persistence: Use persistent volumes (PVs) and persistent volume claims (PVCs)
         to provide persistent storage for the application's data.

    7. Database Clustering: Use a database cluster (e.g., PostgreSQL, MySQL, MongoDB)
         for high availability and scalability.

    8. Caching: Implement caching mechanisms (e.g., Redis, Memcached) to reduce the load
         on the database.

    9. Monitoring and Logging: Implement comprehensive monitoring and logging to track
         the application's performance and identify potential issues.

    10.Auto-Scaling: Configure horizontal pod autoscaling (HPA) to automatically scale the
         number of pods based on CPU or memory utilization.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 157. How can you use Docker to create a development environment that mirrors the production environment as closely as possible?

```text
Expected Answer:

    1. Dockerfile Alignment: Ensure that the Dockerfile used for the development
         environment is as close as possible to the Dockerfile used for the production
         environment.

    2. Docker Compose for Multi-Container Apps: Use Docker Compose to define the entire
         development environment, including all dependencies (e.g., database, message queue).

    3. Environment Variables: Use environment variables to configure the application in both
         development and production. Use different environment variable values for each
         environment.

    4. Volumes for Code Sharing: Use volumes to mount the application's source code into
         the container, allowing developers to make changes to the code and see the changes
         reflected in the running application without rebuilding the image.

    5. Network Simulation: Simulate the production network environment as closely as
         possible. Use Docker networks to isolate containers and configure network policies to
         restrict access.

    6. Resource Limits: Set resource limits (CPU, memory) for the containers in the
         development environment to match the resource limits in the production environment.

    7. Consistent Base Images: Use the same base images for both development and
         production.

    8. Immutable Infrastructure: Encourage the use of immutable infrastructure practices,
         where the entire environment is rebuilt for each deployment.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 158. You need to build a Docker image with sensitive data (API keys, passwords). How do you handle this situation securely?

```text
Expected Answer:

    1. Never Hardcode Secrets: Never include sensitive data directly in the Dockerfile.
    2. Docker Secrets (Preferred): Use Docker Secrets if running in Swarm mode. These are

         encrypted at rest and in transit.

    3. Environment Variables with caution: Pass secrets as environment variables at
         runtime. Use a mechanism to inject the environment variables securely (e.g., Kubernetes
         Secrets). Be aware that environment variables are visible in docker inspect, so use
         caution.

    4. Vault Integration: Use a secrets management solution like HashiCorp Vault. The
         container can authenticate to Vault and retrieve secrets at runtime. This is a highly
         secure approach.

    5. Avoid Storing Secrets on Disk: Don't write secrets to files on disk inside the container.
    6. Regular Rotation: Regularly rotate secrets to minimize the risk of compromise.
    7. Build-time Secrets (with ARG and ENV): While generally discouraged for sensitive

         secrets, if you must use a secret during build time (e.g., downloading dependencies from
         a private repository), use an ARG to pass the secret and then unset it with an ENV after
         it's used. This still isn't ideal because the ARG value will be in the image history, but it's
         better than nothing.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 159. How do you define and manage multi-container applications using Docker

```text
Compose? Provide an example docker-compose.yml file.

Expected Answer: Docker Compose is a tool for defining and running multi-container Docker
applications. You define the services in a docker-compose.yml file.

    version: "3.9"
services:

 web:
   image: nginx:latest
   ports:
     - "80:80"
   volumes:
     - ./html:/usr/share/nginx/html
   depends_on:
     - app

 app:
   image: my-python-app:latest # Replace with your app's image
   environment:
     - DATABASE_URL=postgres://user:password@db:5432/mydb
   depends_on:
     - db

 db:
   image: postgres:13
   environment:
     - POSTGRES_USER=user
     - POSTGRES_PASSWORD=password
     - POSTGRES_DB=mydb
   volumes:
     - db_data:/var/lib/postgresql/data

volumes:
 db_data:

IGNORE_WHEN_COPYING_START
content_copy download
Use code with caution.Yaml
IGNORE_WHEN_COPYING_END

Commands:

    ● docker-compose up: Builds and starts the services defined in the docker-compose.yml
         file.

    ● docker-compose down: Stops and removes the containers, networks, and volumes
         created by docker-compose up.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 160. You're running a Docker container in production, and it's experiencing performance issues. How would you approach debugging and optimizing its performance?

```text
Expected Answer:

    1. Resource Monitoring: Use docker stats to monitor CPU, memory, network, and I/O
         usage of the container. Use tools like Prometheus and Grafana for persistent monitoring.

    2. Profiling: Use profiling tools (e.g., perf, jprofiler) to identify performance bottlenecks in
         the application code running inside the container.

    3. Network Analysis: Use tcpdump or wireshark to analyze network traffic to and from the
         container.

    4. Logging Analysis: Analyze container logs to identify errors, warnings, or slow queries.
    5. Resource Limits: Ensure the container has sufficient resources allocated (CPU,

         memory). Adjust resource limits if necessary.
    6. Application Optimization: Optimize the application code itself to improve performance

         (e.g., improve database queries, optimize algorithms).
    7. Caching: Implement caching mechanisms to reduce the load on backend services.
    8. Load Testing: Perform load testing to identify performance bottlenecks under realistic

         load conditions.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 161. You have a Docker image that is too large. How would you troubleshoot and optimize it?

```text
Expected Answer:

    1. Analyze Image Layers: Use docker history <image_id> to identify the largest layers.
    2. Multi-Stage Builds: Use multi-stage builds to reduce the final image size.
    3. Use Smaller Base Images: Choose smaller base images (e.g., Alpine Linux instead of

         Ubuntu) if possible.
    4. Remove Unnecessary Files: Delete unnecessary files and dependencies from the

         image.
    5. Optimize Package Management: Use package managers efficiently (e.g., combine

         multiple apt-get install commands into a single command, clean up package caches).
    6. Use .dockerignore: Ensure the .dockerignore file is properly configured to exclude

         unnecessary files.
    7. Squash Images: Although generally not recommended for production due to potential

         layer caching issues, docker image squash can flatten layers into a single layer (use with
         caution).

Advanced (21-30)
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 162. Explain Docker volumes and the different types. When would you use each type?

```text
Expected Answer: Docker volumes are the preferred mechanism for persisting data generated
by and used by Docker containers. Types include:

    ● Named Volumes: Created and managed by Docker. Stored in a location managed by
         Docker (usually /var/lib/docker/volumes). Use when you need persistent storage that is
         managed by Docker. Example: Database data.

    ● Bind Mounts: Mount a file or directory from the host machine into the container. Use
         when you need to share files between the host and container or when you need to
         access host files from the container. Example: Mounting a configuration file from the host
         into the container.

    ● tmpfs Mounts: Stored in the host's memory. Data is not persisted when the container
         stops. Use for sensitive data or temporary files that don't need to be persisted. Example:
         storing temporary session data.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 163. Explain the CMD and ENTRYPOINT instructions in a Dockerfile. What is the difference?

```text
Expected Answer: Both specify the command to run when the container starts.

    ● CMD: Provides defaults for an executing container. It can be overridden when running
         the container. If the image is executed, CMD will be the last instruction executed.

    ● ENTRYPOINT: Configures a container that will run as an executable. It is less likely to be
         overridden, especially when used in conjunction with CMD.

Example:

    ENTRYPOINT ["/usr/bin/java", "-jar", "app.jar"]
CMD ["--spring.profiles.active=dev"]

IGNORE_WHEN_COPYING_START
content_copy download
Use code with caution.Dockerfile
IGNORE_WHEN_COPYING_END

When running the container, you can override the CMD using docker run <image_name>
--spring.profiles.active=prod. ENTRYPOINT is harder to override but possible by using
--entrypoint.

Intermediate (11-20)
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 164. What are multi-stage builds in Docker, and why are they useful?

```text
Give an example.

Expected Answer: Multi-stage builds allow you to use multiple FROM statements in a
Dockerfile. Each FROM instruction starts a new stage. You can selectively copy artifacts from
one stage to another, resulting in smaller, leaner images.

    # Stage 1: Build the application
FROM maven:3.8.1-openjdk-17 AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean install -DskipTests

# Stage 2: Create the final image
FROM openjdk:17-jre-slim
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]

IGNORE_WHEN_COPYING_START
content_copy download
Use code with caution.Dockerfile
IGNORE_WHEN_COPYING_END

Benefits: Reduces image size by excluding build tools and intermediate artifacts from the final
image.
```

<sub>Source: 300 aws questions; devops interview; devops over all/Ace Your DevOps Interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 165. What are some common Docker security concerns, and how can you mitigate them?

```text
Expected Answer:

    ● Image Vulnerabilities: Use trusted base images, regularly scan images for
         vulnerabilities (using tools like docker scan, Clair, or Trivy), and keep images updated.

    ● Container Isolation: Use namespaces and cgroups to isolate containers. Avoid running
         containers as root. Use user namespaces.

    ● Secrets Management: Avoid storing secrets (passwords, API keys) in Dockerfiles or
         images. Use Docker Secrets, environment variables, or dedicated secrets management
         solutions (e.g., HashiCorp Vault).

    ● Network Security: Restrict network access to containers using Docker networks and
         firewalls.

    ● Resource Limits: Limit container resources (CPU, memory) to prevent denial-of-service
         attacks.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 166. How do you handle logging in Docker containers? What are some best practices?

```text
Expected Answer: Docker captures the standard output and standard error of containers. You
can view these logs using docker logs. Best practices include:

    ● Logging Driver Configuration: Configure logging drivers (e.g., json-file, syslog, fluentd)
         to send logs to a central logging system.

    ● Avoid Logging to Files Inside the Container: Writing to files inside the container
         makes log management difficult. Use standard output/error instead.

    ● Structured Logging: Use a structured logging format (e.g., JSON) to make log data
         easier to parse and analyze.

    ● Log Rotation: Implement log rotation to prevent logs from consuming excessive disk
         space.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 167. What are some common Docker commands you've used?

```text
Expected Answer: Examples include:

    ● docker run: Runs a container from an image. (e.g., docker run -d -p 80:80 nginx)
    ● docker build: Builds an image from a Dockerfile. (e.g., docker build -t my-nginx .)
    ● docker ps: Lists running containers.
    ● docker images: Lists available images.
    ● docker stop: Stops a running container. (e.g., docker stop <container_id>)
    ● docker rm: Removes a stopped container. (e.g., docker rm <container_id>)
    ● docker rmi: Removes an image. (e.g., docker rmi <image_id>)
    ● docker pull: Downloads an image from a registry. (e.g., docker pull ubuntu)
    ● docker push: Uploads an image to a registry. (requires login).
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 168. What is a health check in Docker, and how do you configure one?

```text
Expected Answer: A health check is a command that Docker runs periodically inside a
container to determine if the container is healthy and ready to serve traffic. It is defined using the
HEALTHCHECK instruction in a Dockerfile.

    HEALTHCHECK --interval=5m --timeout=3s \
 CMD curl -f http://localhost/ || exit 1

IGNORE_WHEN_COPYING_START
content_copy download
Use code with caution.Dockerfile
IGNORE_WHEN_COPYING_END

This example uses curl to check if the web server is responding. If the check fails, the container
is marked as unhealthy. Orchestration tools like Kubernetes use health checks to automatically
restart unhealthy containers.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 169. How do you create a custom Docker network, and why would you want to do so?

```text
Expected Answer: Use the docker network create command. Example: docker network create
my-network.

Reasons for creating custom networks:

    ● Isolation: Containers on different networks are isolated from each other.
    ● Service Discovery: Docker provides built-in DNS resolution on user-defined networks.

         Containers can communicate using their service names (container names).
    ● Linking Containers: Although deprecated and largely replaced by user-defined

         networks, it provided a way for containers to communicate. User-defined networks are
         generally better for service discovery and isolation.
```

<sub>Source: devops interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 170. Describe the basic Docker architecture.

```text
Expected Answer: The core components are:

    ● Docker Client: The interface for interacting with the Docker Daemon (command line,
         API).

    ● Docker Daemon (dockerd): The background process that manages Docker images,
         containers, networks, and volumes. It listens for Docker API requests.

    ● Docker Registry (Docker Hub, private registries): A storage location for Docker
         images. Docker Hub is the default public registry.

    ● Docker Images: Templates used to create containers.
    ● Docker Containers: Running instances of images.
```

<sub>Source: devops over all/Ace Your DevOps Interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 171. How do you pass environment variables to a Docker container?

```text
Expected Answer:

    ● -e flag with docker run: Example: docker run -e MY_VARIABLE=value nginx.
    ● --env-file flag with docker run: Specifies a file containing environment variables.
    ● environment section in docker-compose.yml: Define environment variables for each

         service.
    ● ARG and ENV inside the Dockerfile. ARG variables are only available during build time

         while ENV variables are available during runtime.
```

<sub>Source: devops interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 172. What is a Dockerfile?

```text
Provide a simple example.

Expected Answer: A Dockerfile is a text document that contains all the commands a user could
call on the command line to assemble an image. It's the recipe for building a Docker image.

    FROM ubuntu:latest # Base image
RUN apt-get update && apt-get install -y nginx # Install nginx
COPY index.html /var/www/html # Copy web content
EXPOSE 80 # Expose port 80
CMD ["nginx", "-g", "daemon off;"] # Start nginx
```

<sub>Source: 300 devops ; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 173. What is Docker, and what problem does it solve?

```text
Expected Answer: Docker is a platform for developing, shipping, and running applications
inside containers. It solves the problem of inconsistent environments across different stages
(development, testing, production). By packaging an application with all its dependencies into a
container, Docker ensures that the application runs the same way, regardless of where it's
deployed. This eliminates "it works on my machine" issues.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 174. Explain the difference between a Docker image and a Docker container.

```text
Expected Answer: A Docker image is a read-only template containing instructions for creating
a Docker container. Think of it as a blueprint. A Docker container is a running instance of a
Docker image. You can have multiple containers running from the same image. Example: You
have a nginx image. You can run multiple nginx containers from that single image, each serving
potentially different configurations or virtual hosts.
```

<sub>Source: adavance interview questions; devops interview; devops interview1; devops over all/Ace Your DevOps Interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE; quetions </sub>

## 175. What is the purpose of the .dockerignore file?

```text
Expected Answer: The .dockerignore file specifies files and directories that should be excluded
from the Docker build context. This reduces the size of the build context, speeding up the build
process and preventing sensitive files from being included in the image. Example: ignoring .git/,
node_modules/
```

<sub>Source: devops interview; docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 176. How do you expose a port from a Docker container to the host machine?

```text
Expected Answer: Use the -p flag with docker run. It maps a port on the host machine to a port
inside the container. Example: docker run -p 8080:80 nginx. This maps port 8080 on the host to
port 80 inside the container, allowing access to the nginx web server from the host machine's
browser.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 177. How can you limit the resources (CPU, memory) that a Docker container can use?

```text
Expected Answer: Use the --cpus and --memory flags with docker run.

Example: docker run --cpus="0.5" --memory="512m" nginx. This limits the container to 0.5
CPUs and 512MB of memory. You can also define resource limits in Docker Compose files
using the deploy section for each service.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 178. How do you run a Docker container in detached mode? What is the advantage?

```text
Expected Answer: Use the -d flag with docker run. Example: docker run -d nginx. Detached
mode runs the container in the background, freeing up your terminal. This is crucial for
production deployments, allowing the container to run independently.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 179. Explain the Docker lifecycle.

```text
The Docker lifecycle consists of:

    1. Create: Define a container from an image.
    2. Start: Launch the container.
    3. Run: Combines create and start into one step.
    4. Pause/Unpause: Temporarily halt/resume a container.
    5. Stop/Kill: Gracefully or forcefully stop a container.
    6. Remove: Delete a container.
Example:
docker create nginx
docker start <container_id>
docker stop <container_id>
docker rm <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 180. What are the key components of Docker architecture?

```text
Docker architecture consists of:
    1. Docker Engine: Core of Docker, consisting of:
              o Docker Daemon: Executes commands and manages Docker objects.
              o Docker CLI: Interface for user interaction.
    2. Docker Images: Templates for creating containers.
    3. Docker Containers: Isolated environments for running applications.
    4. Docker Registries: Store and distribute Docker images (e.g., Docker Hub).
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 181. How can you optimize the size of a Docker image?

```text
• Use a smaller base image: E.g., alpine instead of ubuntu.
    • Remove unnecessary files: Clean up after installing dependencies.
    • Leverage multi-stage builds: Use separate stages for building and running.

Example of multi-stage build:
Dockerfile

# Build Stage
FROM node:14 AS builder
WORKDIR /app
COPY . .
RUN npm install

# Production Stage
FROM node:14-slim
COPY --from=builder /app /app
WORKDIR /app
CMD ["npm", "start"]
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 182. Explain Docker Swarm and its components.

```text
Docker Swarm is Docker's native clustering and orchestration tool. It manages a cluster of
Docker nodes as a single virtual system.
Components:

    1. Manager Node: Orchestrates tasks and services.
    2. Worker Node: Executes tasks assigned by the manager.
    3. Services: High-level abstractions for running containers.
Commands:
# Initialize Swarm
docker swarm init
# Add nodes
docker swarm join --token <token>
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 183. How do you secure a Docker container?

```text
To secure a Docker container:
    • Use minimal base images: Reduce the attack surface by using smaller images.
    • Avoid running as root: Use the USER directive in the Dockerfile to set a non-root user.
    • Scan images: Use tools like Clair or Trivy to scan images for vulnerabilities.
    • Limit container privileges: Use --cap-drop and --cap-add to drop unnecessary capabilities.

Example:
```

<sub>Source: devops over all/Ace Your DevOps Interview; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 184. How would you debug a failing Docker container?

```text
Steps to debug a failing container:
    • View logs: Use docker logs <container_id> to check for errors.
    • Enter the container: Use docker exec -it <container_id> bash to access the container and
         diagnose issues.
    • Check container status: Use docker inspect <container_id> to view the container’s status and
         details.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 185. What is the difference between a public and private Docker registry?

```text
• Public Registry: Open to everyone, e.g., Docker Hub.
    • Private Registry: Restricted access, often hosted on-premise or in a private cloud.

Example:
# Run a private registry
docker run -d -p 5000:5000 --name registry registry:2
# Tag and push an image
docker tag myapp:1.0 localhost:5000/myapp
docker push localhost:5000/myapp
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 186. What happens when a Docker container crashes?

```text
When a container crashes:
    • Docker tries to restart the container based on the restart policy (--restart=always, --
         restart=on-failure).
    • Logs can be accessed using docker logs <container_id>.

Example:
bash

docker run --restart=on-failure:5 myimage
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 187. What is the difference between COPY and ADD in Dockerfile?

```text
• COPY: Copies files from the host to the container.
    • ADD: Similar to COPY, but also supports remote URL downloads and automatic extraction of

         tar archives.
Example:
COPY index.html /usr/share/nginx/html/
ADD https://example.com/config.tar.gz /app/
```

<sub>Source: devops interview; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 188. Explain how you can limit container resources in Docker.

```text
Docker allows you to limit resources like CPU and memory using the following flags:

    • --memory: Limit memory usage.
    • --cpu-shares: Limit CPU shares.
    • --cpus: Limit CPU usage.
Example:
bash

docker run -d --memory="512m" --cpus="1.0" myimage
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 189. Explain the purpose of the docker-compose command.

```text
docker-compose is used to define and manage multi-container Docker applications using a
YAML file.
Example docker-compose.yml:
version: '3'
services:

 web:
  image: nginx
  ports:
    - "8080:80"
 app:
  build:
    context: .
Run with:
docker-compose up
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 190. Explain the role of the Docker Engine.

```text
Docker Engine is a client-server application with:

    1. Server (Daemon): Manages Docker objects like containers and images.
    2. REST API: Enables communication between client and server.
    3. Client: CLI for user interaction with Docker Daemon.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 191. How do you manage a large number of containers in production?

```text
Use orchestration tools like Docker Swarm or Kubernetes to manage and scale large numbers of
containers. These tools provide features like auto-scaling, load balancing, and health checks.
Example (Kubernetes):
bash

kubectl apply -f deployment.yaml
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 192. How do you migrate a legacy application to Docker?

```text
Steps:
    1. Create a Dockerfile for the legacy application.
    2. Build a Docker image.
    3. Run the application in a container.
    4. Test the application for compatibility.
    5. Optionally, use Docker Compose for multi-container setups.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 193. What is a Docker Registry?

```text
A Docker Registry stores and distributes Docker images. Examples include Docker Hub
(public) and private registries.
Key Commands:
# Login to Docker Hub
docker login
# Pull an image
docker pull nginx
# Push an image
docker push myrepo/myapp:1.0
```

<sub>Source: devops interview; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 194. What is a rootless container in Docker?

```text
A rootless container runs without root privileges, enhancing security by preventing container
breakouts. Docker supports rootless mode starting from version 20.10.
Command to enable rootless mode:
bash

dockerd-rootless-setuptool.sh install
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 195. What is Docker Content Trust (DCT)?

```text
Docker Content Trust (DCT) is a security feature that uses digital signatures to verify the authenticity
of images. When DCT is enabled, Docker only pulls and pushes signed images.
Command to enable DCT:
bash

export DOCKER_CONTENT_TRUST=1
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 196. How does Docker differ from virtual machines?

```text
Feature Docker (Containers) Virtual Machines

Architecture Shares host OS kernel Includes guest OS

Startup Time Seconds     Minutes

Performance Near-native  Overhead due to hypervisor

Size  Lightweight (MBs) Heavyweight (GBs)
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 197. What are best practices for writing a Dockerfile?

```text
• Minimize layers: Combine commands to reduce the number of layers.
• Use official images: Base your images on official, trusted images.
• Clean up after installing dependencies: Remove temporary files to keep the image small.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 198. Explain how you can update a running container.

```text
To update a running container:

    • Stop the old container: docker stop <container_id>.
    • Remove the old container: docker rm <container_id>.
    • Recreate the container with the updated image: docker run <new_image>.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 199. How do you back up and restore Docker volumes?

```text
- Use tar to back up:

docker run --rm -v myvolume:/data -v $(pwd):/backup
busybox tar cvf /backup/data.tar /data

 Restore with:

docker run --rm -v myvolume:/data -v $(pwd):/backup
busybox tar xvf /backup/data.tar -C /data
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 200. How do you handle persistent storage in Docker?

```text
Persistent storage is handled using Docker volumes, which are outside the container’s filesystem.
Volumes persist even when containers are stopped or removed.
Example:
bash

docker run -v /host/path:/container/path myimage
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 201. What tools can be used to monitor Docker containers in production?

```text
Popular monitoring tools include:

    • Prometheus: For metrics collection.
    • Grafana: For visualization.
    • cAdvisor: For container monitoring.
    • Docker stats: Provides basic container metrics.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 202. What is the difference between Bridge, Host, and Overlay networks?

```text
○ Bridge: Default network mode, used for
    container-to-container communication.

○ Host: Container shares the host network
    directly.

○ Overlay: Used for multi-host communication in
    Docker Swarm.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 203. Explain the docker run command with an example.

```text
The docker run command creates and starts a container.
Example:

docker run -d -p 8080:80 nginx
    • -d: Run in detached mode.
    • -p: Map host port 8080 to container port 80.
    • nginx: Image to use.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 204. How can you monitor Docker containers?

```text
Docker provides several tools for monitoring:

    • docker stats: Shows real-time resource usage.
docker stats

    • Use third-party tools like Prometheus, Grafana, or Datadog for advanced monitoring.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 205. How does Docker integrate with Kubernetes?

```text
Docker is used as the container runtime in Kubernetes. Kubernetes schedules and manages the
containers, while Docker builds and runs the containers.
Flow Diagram:
text

Kubernetes → Docker → Containers
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 206. How do you handle logging for multiple Docker containers?

```text
Docker provides centralized logging using tools like ELK stack (Elasticsearch, Logstash, and Kibana),
Fluentd, or Prometheus. These tools aggregate and analyze logs from multiple containers.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 207. How do you analyze the performance of a Docker container?

```text
You can use the docker stats command to monitor the performance of containers. Additionally, use
external tools like cAdvisor or Prometheus for more detailed metrics.
bash

docker stats
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 208. What is the use of the docker exec command?

```text
The docker exec command runs a new process inside an existing container.
Example:
docker exec -it <container_id> /bin/bash
This opens an interactive shell in the container.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 209. How do you inspect a running container?

```text
Use the docker inspect command to view container details:
docker inspect <container_id>
This outputs information like network settings, volumes, and environment variables.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 210. How do you implement authentication in Docker Hub?

```text
Docker Hub uses username/password authentication, but you can also use two-factor
authentication (2FA) for added security. To authenticate via the CLI:
bash

docker login
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 211. How do you build a Docker image?

```text
Use the docker build command:
docker build -t myapp:1.0 .
Here:

    • -t specifies the image tag.
    • . specifies the directory containing the Dockerfile.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 212. What do you do if a container keeps restarting?

```text
○ Check logs: docker logs <container_id>
○ Inspect: docker inspect <container_id>
○ Verify restart policy: docker ps --filter

    "status=restarting"
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 213. How do you implement Canary deployments using Docker?

```text
- Gradually shift traffic to a new version using
weighted load balancing with tools like Nginx,
Traefik, or Kubernetes Ingress.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 214. How do you tag a Docker image?

```text
Tagging helps version Docker images.
docker tag <image_id> username/repo:tag
Example:
docker tag myapp:1.0 myrepo/myapp:latest
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 215. What are Docker volumes, and how are they managed?

```text
Docker volumes are used to persist data outside the container filesystem. Volumes can be managed
using docker volume commands.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 216. How do you migrate containers between two Docker hosts?

```text
- Save and load the container:

docker save -o myimage.tar myimage

scp myimage.tar newhost:/path/

docker load -i myimage.tar
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 217. How do you move Docker volumes between servers?

```text
○ Backup and restore using docker run --rm -v
    myvolume:/data -v $(pwd):/backup busybox tar
    cvf /backup/data.tar /data
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 218. How do you optimize Docker for running thousands of containers on a single host?

```text
- Tune system limits (ulimits), optimize
networking (iptables and overlay networks), and use
cgroups for resource management.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 219. How do you push an image to a private registry?

```text
○ Tag the image: docker tag myimage
        localhost:5000/myimage

○ Push the image: docker push
    localhost:5000/myimage
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 220. How do you reduce downtime when upgrading Dockerized applications?

```text
- Use rolling updates, blue-green deployment, Canary
releases, and traffic routing strategies to ensure a
smooth transition.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 221. What is the docker logs command used for?

```text
To view logs of a running container:
docker logs <container_id>
Add -f to follow live logs:
docker logs -f <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 222. What happens when you run docker run nginx?

```text
○ Docker pulls the nginx image from the registry
    (if not available locally), creates a
    container, and runs it.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 223. What is a Docker overlay network?

```text
An overlay network is used for communication between containers on different Docker hosts (e.g., in
a Swarm cluster).
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 224. What strategies can you use to migrate containers between cloud providers?

```text
- Use multi-cloud container registries (Docker Hub,
AWS ECR, GCP Artifact Registry) and Kubernetes
federation.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 225. How do you configure Docker to use a proxy when

```text
pulling images?

  - Set HTTP_PROXY and HTTPS_PROXY in
/etc/systemd/system/docker.service.d/http-proxy.con
f.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 226. What is the command to stop a running container?

```text
To stop a running container gracefully:
docker stop <container_id>
To force stop:
docker kill <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 227. What happens if a container runs out of disk space?

```text
○ The container may stop working, logs might
    fail, and operations requiring disk writes will
    break.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 228. How do you start, stop, and remove a container?

```text
○ Start: docker start <container_id>
○ Stop: docker stop <container_id>
○ Remove: docker rm <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 229. How do you configure logging for a Docker container?

```text
○ docker run --log-driver=-file nginx
○ Use external log drivers like syslog, fluentd,

    awslogs, etc.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 230. How do you implement blue-green deployment with Docker?

```text
- Run two versions of the application in separate
environments and switch traffic using a load
balancer.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 231. What are the main components of Docker?

```text
○ Docker Engine, Docker Daemon, Docker CLI,
    Docker Images, Docker Containers, Docker
    Registry.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 232. What is the difference between Bind Mounts and Volumes?

```text
○ Bind Mounts: Maps a host path directly.
○ Volumes: Managed by Docker and stored

    separately.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 233. How do you set environment variables in a Docker container?

```text
○ Using -e flag: docker run -e ENV_VAR=value
    nginx

○ Using an .env file in docker-compose.yml
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 234. How do you list all running containers in Docker?

```text
Use the docker ps command:
docker ps
To list all containers, including stopped ones:
docker ps -a
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 235. How do you avoid caching issues when copying files in Docker?

```text
- Place frequently changed files at the bottom of
the Dockerfile and use --no-cache during build.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 236. How do you manually schedule a container on a specific Swarm node?

```text
- Use constraints:

 yaml

deploy:

   placement:

       constraints: [node.hostname == worker1]
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 237. How do you force a container to use a specific network interface?

```text
- Assign it to a user-defined network:
 docker network create --subnet=192.168.1.0/24
mynetwork
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 238. How do you failover a Dockerized application running on multiple hosts?

```text
- Use floating IPs, DNS failover, or service discovery
mechanisms like Consul or Kubernetes.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 239. What happens if you delete a volume while a container is using it?

```text
○ The volume will not be deleted until all
    containers using it are stopped and removed.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 240. What are bridge networks in Docker?

```text
A bridge network allows containers on the same Docker host to communicate with each other.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 241. How do you share a volume between multiple containers?

```text
○ docker run -v myvolume:/data container1
      docker run -v myvolume:/data container2
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 242. How do you assign a static IP to a container?

```text
○ Use a custom network with docker network create
    --subnet=192.168.1.0/24 mynetwork
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 243. How do you handle secrets securely in a Docker Swarm cluster?

```text
- Use docker secret create my_secret secret_file
and mount secrets into Swarm services.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 244. How can you remove all stopped containers in Docker?

```text
Use the following command:
docker container prune
This removes all stopped containers.
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 245. How do you debug a failed container?

```text
○ Check logs (docker logs), inspect (docker
    inspect), and run in interactive mode.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 246. How do you avoid the “Docker cache busting” issue?

```text
- Arrange Dockerfile layers efficiently, avoid
frequent ADD/COPY commands at the top.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 247. How do you restrict external access to a

```text
container?

  - Use an internal network (docker network create
--internal mynetwork).
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 248. How do you update a service in Docker Swarm without downtime?

```text
- Use rolling updates:
  docker service update --image newimage:latest
<service_name>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 249. How do you enable SELinux/AppArmor for containers?

```text
- Use --security-opt apparmor=profile_name or
--security-opt label:type:container_t
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 250. What is a multi-stage build?

```text
○ It allows using intermediate containers to keep
    the final image lightweight.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 251. How do you configure a Swarm service to use a secret?

```text
- docker secret create my_secret secret_file and
mount it in docker service create
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 252. How do you enable IPv6 in Docker networking?

```text
- Modify daemon.:

{

   "ipv6": true,

   "fixed-cidr-v6": "2001:db8:1::/64"

}
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 253. How do you change the log level in Docker?

```text
Modify daemon.:

{
   "log-level": "debug"

}
           ○ Then restart Docker.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 254. How do you ensure high availability of Docker containers?

```text
- Use Docker Swarm or Kubernetes for cluster
management and automated failover.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 255. How do you troubleshoot a container that is not responding?

```text
○ Check logs, inspect networking, exec into the
    container for debugging.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 256. How do you check the exit code of a stopped

```text
container?

  - docker inspect <container_id>
--format='{{.State.ExitCode}}'
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 257. How do you run multiple containers on the same port?

```text
○ Use different host ports: -p 8080:80 for one,
    -p 9090:80 for another.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 258. How do you export and import a container?

```text
- docker export <container_id> -o container.tar
docker import container.tar
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 259. How do you deploy Docker containers in AWS Fargate?

```text
- Define an ECS Task Definition and run it without
managing infrastructure.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 260. How do you change the logging driver for a running container?

```text
- Restart with --log-driver=-file or other
supported drivers like fluentd.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 261. How do you run a Windows container on a Linux

```text
machine?

 - Use Windows Subsystem for Linux 2 (WSL2) with Docker
Desktop.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 262. How do you use Docker Multi-Stage Builds for CI/CD?

```text
- Use separate build and final stages in
Dockerfile to reduce image size.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 263. How do you use Docker in GitHub Actions?

```text
○ Use the docker/build-push-action for building
    and pushing images.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 264. How do you store container logs in a centralized system?

```text
- Use log aggregation tools like ELK stack,
Fluentd, or AWS CloudWatch.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 265. How do you specify environment variables in Docker Compose?

```text
○ Using an .env file or environment section in
    docker-compose.yml.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 266. How do you integrate Docker with Jenkins?

```text
○ Use the Jenkins Docker plugin or run Jenkins
    inside a container.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 267. How do you set resource limits for a container in

```text
Kubernetes?

  - Define limits and requests in the Pod
specification.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 268. How do you create and mount a Docker volume?

```text
○ docker volume create myvolume
○ docker run -v myvolume:/data nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 269. How do you handle large Docker image builds in CI/CD?

```text
○ Use caching, multi-stage builds, and avoid
    unnecessary layers.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 270. How do you pass build-time arguments in Docker?

```text
- Use ARG in Dockerfile and pass values with

--build-arg key=value.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 271. What happens if a Docker image layer is corrupted?

```text
- The image fails to run. Fix by removing and
re-pulling the image.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 272. How do you rename a running Docker container?

```text
- Stop the container and rename it:
docker rename old_name new_name
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 273. How do you optimize Docker containers for IoT

```text
devices?

  - Use alpine base images and multi-architecture
builds.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 274. How do you rotate logs to prevent excessive disk usage?

```text
○ docker run --log-opt max-size=10m --log-opt
    max-file=5 nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 275. How do you update a running service in Swarm?

```text
○ docker service update --image newimage:latest
    <service_name>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 276. How do you delete an image from a Docker registry?

```text
○ Use DELETE API request (varies by registry
    implementation).
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 277. How do you deploy a Docker container in Kubernetes?

```text
- Use a Deployment YAML file and kubectl apply -f
deployment.yaml
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 278. How do you add a worker node to a Swarm?

```text
○ docker swarm join --token <worker_token>
    <manager_ip>:2377
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 279. How do you store Docker images in AWS ECR?

```text
- Authenticate using aws ecr get-login-password
and push images.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 280. How do you monitor container health in production?

```text
- Use health checks (HEALTHCHECK) and external
monitoring tools.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 281. How do you pause and resume a container?

```text
- docker pause <container_id> and docker unpause

<container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 282. What happens if you stop the Docker Daemon?

```text
- Running containers continue, but no new ones can

be started.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 283. How do you minimize the number of layers in a Docker image?

```text
- Combine multiple RUN commands into a single
layer using && \.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 284. How do you handle log rotation in Docker?

```text
- docker run --log-opt max-size=10m --log-opt

max-file=5 nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 285. How do you prevent sensitive data from being stored in Docker images?

```text
- Use secrets instead of environment variables for
credentials.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 286. How do you automatically rebuild a Docker image when code changes?

```text
- Use a CI/CD pipeline with a webhook to trigger
docker build.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 287. What do you do if Docker Build is stuck at a specific step?

```text
- Run with --no-cache and check Dockerfile for
inefficiencies.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 288. What happens when you remove a running container?

```text
- You must force remove it using docker rm -f

<container_id>.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 289. How do you store Docker images in a private Kubernetes cluster?

```text
- Push images to a private registry and use
imagePullSecrets.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 290. How do you persist data across container restarts?

```text
○ Use Docker volumes: docker run -v
    myvolume:/data nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 291. How do you push an image to Docker Hub?

```text
After tagging an image:
bash

docker push myrepo/myimage:v1
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 292. How do you start and stop services in Docker Compose?

```text
○ docker-compose up -d (start)
○ docker-compose down (stop)
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 293. How do you enforce security policies in Docker?

```text
○ Use Docker Content Trust (DCT) and security
    scanning.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 294. How do you run a private Docker registry?

```text
○ docker run -d -p 5000:5000 --name registry
    registry:2
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 295. How do you create a multi-host network in Docker Swarm?

```text
- docker network create --driver overlay
my-overlay-network
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 296. How do you connect a container to a specific network?

```text
○ docker network connect <network_name>
    <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 297. What is a rootless Docker installation?

```text
○ Running Docker without root privileges for
    security.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 298. How do you prevent container breakout attacks?

```text
○ Enable AppArmor, Seccomp, and avoid running as
    root.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 299. How do you restrict system calls in a container?

```text
- Use Seccomp profiles: --security-opt

seccomp=unconfined
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 300. How do you list all running and stopped containers?

```text
○ docker ps (running), docker ps -a (all
    containers).
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 301. How do you scale a Kubernetes Deployment with Docker containers?

```text
○ kubectl scale deployment my-deployment
    --replicas=5
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 302. How do you deploy a high-availability Dockerized application?

```text
○ Use Kubernetes or Docker Swarm with load
    balancing.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 303. How do you debug a container that keeps exiting?

```text
○ Check logs, run with --rm for temporary
    debugging.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 304. How do you recover a lost Docker Swarm leader node?

```text
- Promote another manager: docker node promote
<node_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 305. How do you block privileged mode in Docker?

```text
- Enforce policies to prevent --privileged flag

usage.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 306. How do you inspect the IP address of a running container?

```text
○ docker inspect <container_id> | grep
    "IPAddress"
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 307. How do you connect two containers in different networks?

```text
- docker network connect <network_name>
<container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 308. How do you run a Docker container on Google Cloud Run?

```text
- gcloud run deploy --image
gcr.io/my-project/myimage
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 309. How do you implement zero-downtime deployment with Docker?

```text
- Use rolling updates in Docker Swarm or
Kubernetes.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 310. How do you drain a Swarm worker node?

```text
- docker node update --availability drain

<node_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 311. How do you delete an image from a private registry?

```text
- Use the DELETE API method or remove the
manifest.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 312. What do you do if Docker is not starting on a Linux machine?

```text
- Check logs: sudo journalctl -u docker --no-pager
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 313. How do you enforce least privilege for containers?

```text
○ Run with --user flag or set USER in Dockerfile.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 314. How do you use Azure Container Instances with Docker?

```text
- Use az container create with an image from ACR.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 315. How do you debug a failed docker build command?

```text
- Run with --progress=plain to get detailed logs.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 316. How do you restrict a service to a specific network in Docker Swarm?

```text
- docker service create --network mynetwork nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 317. How do you expose a Docker container running in Kubernetes?

```text
- Use a Service of type LoadBalancer or NodePort.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 318. How do you set up Docker in an air-gapped environment?

```text
○ Pre-download images, use an internal registry.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 319. How do you mount a host directory inside a container?

```text
○ docker run -v /host/path:/container/path nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 320. How do you limit memory and CPU for a container?

```text
○ docker run --memory="512m" --cpus="1.5" nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 321. How do you prevent unauthorized containers from running?

```text
- Use docker daemon. to restrict image sources.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 322. How do you automate Docker image updates?

```text
- Use Watchtower or Kubernetes rolling updates.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 323. How do you force a Docker container to use a specific image version?

```text
- Use a specific tag: docker run myimage:v1.2.3
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 324. How do you deploy a service in Docker Swarm?

```text
○ docker service create --name myservice nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 325. How do you prevent privileged mode in containers?

```text
○ Avoid using --privileged, use --cap-drop=ALL
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 326. How do you check which network a container is using?

```text
- docker inspect <container_id> | grep Network
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 327. How do you automate Docker container cleanup in CI/CD?

```text
- Use docker system prune -f in cleanup steps.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 328. How do you commit changes to an existing container?

```text
○ docker commit <container_id> new_image_name
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 329. How do you prevent unauthorized image downloads?

```text
○ Use private registries with authentication.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 330. 1How do you set up a custom DNS resolver for Docker containers?

```text
- Use --dns=8.8.8.8 when running a container.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 331. How do you build a Docker image without using the Docker daemon?

```text
- Use buildah or kaniko for rootless builds.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 332. How do you prevent a container from running as root?

```text
○ Define a non-root user in the Dockerfile.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 333. How do you deal with DNS resolution failures in a container?

```text
- Use --dns=8.8.8.8 or custom DNS settings.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 334. How do you create a replicated service in Swarm?

```text
○ docker service create --replicas 3 nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 335. What do you do if a Docker build is stuck at a certain step?

```text
○ Use --progress=plain to debug the issue.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 336. How do you allow two containers to communicate without exposing ports?

```text
- Connect them to the same Docker network.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 337. How do you enable GPU acceleration for Docker containers?

```text
- Use --gpus all flag with NVIDIA runtime.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 338. How do you run multiple processes inside a single container?

```text
- Use a process manager like supervisord.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 339. How do you list all images in a registry?

```text
○ curl http://localhost:5000/v2/_catalog
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 340. How do you rollback a service update in Swarm?

```text
○ docker service rollback <service_name>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 341. How do you list all images in a private registry?

```text
- curl http://myregistry.com/v2/_catalog
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 342. How do you make a volume read-only?

```text
○ docker run -v myvolume:/data:ro nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 343. How do you run a GUI application inside a Docker container?

```text
- Use xhost + and mount the X11 socket.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 344. How do you filter logs for a specific Docker container?

```text
- docker logs --tail 100 <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 345. How do you access a running container's shell?

```text
○ docker exec -it <container_id> /bin/
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 346. How do you monitor Docker container metrics?

```text
○ docker stats for live resource usage
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 347. How do you restart all running containers after a system reboot?

```text
- Set --restart=always for containers.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 348. What is the docker scan command used for?

```text
○ To scan images for vulnerabilities.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 349. How do you ensure a container is running as a non-root user?

```text
- Add USER nonroot in the Dockerfile.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 350. How do you pull an image from a private registry?

```text
○ docker pull localhost:5000/myimage
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 351. How do you prioritize container CPU usage?

```text
○ docker run --cpu-shares=1024 nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 352. How do you restart a container automatically on failure?

```text
○ docker run --restart=always nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 353. How do you run a container with limited privileges?

```text
○ docker run --user 1000:1000 nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 354. How do you check which files are taking up space inside a container?

```text
○ Use du -sh * inside the container
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 355. How do you persist Swarm service logs?

```text
- Use docker service logs --follow
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 356. How do you scale a Swarm service dynamically?

```text
- docker service scale myservice=5
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 357. How do you scale services using Docker Compose?

```text
○ docker-compose up --scale app=3
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 358. How do you get real-time logs from a running container?

```text
○ docker logs -f <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 359. How do you configure auto-scaling for Docker containers in AWS?

```text
- Use ECS Service Auto Scaling.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 360. How do you monitor Docker logs in real-time?

```text
- docker logs -f <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 361. How do you update a running service in Docker Compose?

```text
○ docker-compose up -d --build
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 362. How do you create a Windows container in Docker?

```text
- Use --platform windows flag.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 363. How do you attach a terminal to a detached running container?

```text
- docker attach <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 364. How do you expose a container port to the host?

```text
○ docker run -p 8080:80 nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 365. How do you inspect the history of a Docker image?

```text
○ docker history <image_name>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 366. How do you authenticate with a private Docker registry?

```text
- docker login myregistry.com
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 367. How do you check the logs of a running container?

```text
○ docker logs <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 368. How do you inspect the open ports of a running container?

```text
○ docker port <container_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 369. How do you build an image from a Dockerfile?

```text
○ docker build -t myimage .
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 370. How do you forcefully remove an image?

```text
○ docker rmi -f <image_id>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 371. How do you scan a Docker image for vulnerabilities?

```text
○ docker scan <image_name>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 372. How do you auto-remove a container after it exits?

```text
○ docker run --rm nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 373. How do you prevent containers from accessing the host filesystem?

```text
- Use --read-only mode.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 374. How do you automatically restart a crashed container?

```text
- Use --restart=always
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 375. How do you run a container in the background?

```text
○ docker run -d nginx
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 376. How do you remove unused volumes?

```text
○ docker volume prune
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 377. How do you clean up unused Docker resources?

```text
○ docker system prune
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 378. How do you block external network access for a container?

```text
○ Use --network=none
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 379. How do you list all Docker networks?

```text
○ docker network ls
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 380. How do you initialize a Docker Swarm cluster?

```text
○ docker swarm init
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 381. How do you check all available volumes?

```text
○ docker volume ls
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 382. How do you check the status of a Docker Swarm node?

```text
○ docker node ls
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 383. How to scale the app?

```text
By changing the replicas value in docker compose.yml and re run the command docker
stack deploy.

þÿ Q 1 9 ) H o w t o c r e a t e a v m s i n D o c k e r ?

þÿ A n s w e r : b y u s i n g t h i s c o m m a n d d o c k e r - m a c h i n e c r e a t e d r i v e r v i r t u a l b o
```

<sub>Source: docker/docker q</sub>

## 384. Explain about configure networking in Docker?

```text
bridge: The default network driver
host: For stand alone containers , remove network isolation between the container and the
docker host
Overlay: Overlay networks connect multiple docker daemons
macvlan: for assigning MAC address for container
none: disable all neworking
```

<sub>Source: docker/docker q</sub>

## 385. How you implement CI/CD using Docker?

```text
Run jenkins on docker
Run integration tests jenkins using docker-compose

þÿ Q 2 3 ) E x p l a i n a b o u t C L I s i n D o c k e r ?

Answer: Engine CLI, Compose CLI, Machine CLI, DTR(Docker Trusted Registry)CLI ,UCP
(Universal Control Pane) CLI.
```

<sub>Source: docker/docker q</sub>

## 386. Which Of the following options is correct with respect to cresting docker containers

```text
I can build my own image and use it for creating a Docker Container( V)
I can pull an image from docker Hub and then run docker images(v)

I can directly create a docker container without docker image(x)
```

<sub>Source: docker/docker q</sub>

## 387. Why we need to go for Docker?

```text
Docker is light weight and more efficient in terms of resources because it uses the host
þÿ u n d e r l y i n g k e r n a l r a t h e r t h a n c r e a t i n g i t s o w n h y p e r v i s o r .
```

<sub>Source: docker/docker q</sub>

## 388. What is Docker object labels?

```text
These are the mechanism for applying metadata to docker objects including, images,

containers, Local daemons, volumes, network, swam nodes,swarm services.
```

<sub>Source: docker/docker q</sub>

## 389. How to include code with copy/add or volumes?

```text
In docker file we have to use COPY or ADD directive. this is useful to relocate code. we
                should use a volume if we want to make changes.
```

<sub>Source: docker/docker q</sub>

## 390. Explain about docker workflow?

```text
It starts with docker file and need to build it to create image of the container then
redistribute it using registry and run the containers.
```

<sub>Source: docker/docker q</sub>

## 391. How to run multiple containers using single service?

```text
By using docker compose. Each container runs seperately but they can interact with
each other. All docker compose files uses yaml language.
```

<sub>Source: docker/docker q</sub>

## 392. what are the advantages of Docker?

```text
1. Return on investment and cost saving

     1. Standardization and productivity
     2. CI/CD and efficiency
     3. Simple and Secure
```

<sub>Source: docker/docker q</sub>

## 393. How to develop new apps on Docker?

```text
1.build an image file to docker file
2.use multistage builds
3.manage application data using and bind mounts
4.scale app as a swarm
```

<sub>Source: docker/docker q</sub>

## 394. How to start containers automatically?

```text
þÿ A n s w e r : W e n e e d t o u s e r e s t a r t p o l i c y & e x a m p l e & d o c k e r r u n a l w a y s .
```

<sub>Source: docker/docker q</sub>

## 395. How do we share Docker containers with different nodes?

```text
By using docker swarm . Docker swarm consists of two type of nodes. one is manager
node and other is worker node.
```

<sub>Source: docker/docker q</sub>

## 396. How you execute multiple Docker commands?

```text
þÿ A n s w e r : d o c k e r r u n i m a g e / b i n / b a s h - c c d / p a t h / ; p y t h o n a . p y
```

<sub>Source: docker/docker q</sub>

## 397. What is the command to create a docker swarm?

```text
þÿ A n s w e r : d o c k e r s w a r m i n i t a d v e r t i s e - a d d r < m a n a g e r I P >
```

<sub>Source: docker/docker q</sub>

## 398. Explain about Docker security?

```text
4 aspects
     Kernal namespaces
     control groups
     docker daemon attack surface
```

<sub>Source: docker/docker q</sub>

## 399. write a Docker file to create and copy a directory and build it using python modules

```text
FROM pyhton:2.7-slim
WORKDIR /app
COPY . /app
þÿ d o c k e r b u i l d t a g
```

<sub>Source: docker/docker q</sub>

## 400. How to cleanup Docker image?

```text
docker container stop name
docker container rm name
docker image rm name
```

<sub>Source: docker/docker q</sub>

## 401. How does the communication happen between Docker client and

```text
Docker Daemon

Answer: Combination of Rest API, Socket.IO and TCP
```

<sub>Source: docker/docker q</sub>

## 402. What is the docker inspect do?

```text
It will give the more information about container in json format.
```

<sub>Source: docker/docker q</sub>

## 403. How to control Docker with systemd?

```text
systemctl start/stop docker
service docker start/stop
```

<sub>Source: docker/docker q</sub>

## 404. What are the various states of the Docker container?

```text
Four States: Running, Paused, Restarting and Exited.
```

<sub>Source: docker/docker q</sub>

## 405. which version of Docker you are using?

```text
we can find using docker version command 19.03
```

<sub>Source: docker/docker q</sub>

## 406. How to clean up Docker objects?

```text
docker image prune and docker container prune
```

<sub>Source: docker/docker q</sub>

## 407. How you manage Docker images?

```text
Using Docker Hub and Docker Registry
```

<sub>Source: docker/docker q</sub>

## 408. How to publish the image?

```text
docker push username/repository:tag
```

<sub>Source: docker/docker q</sub>

## 409. How to install logging driver plugin?

```text
docker plugin install <org/imgname>
```

<sub>Source: docker/docker q</sub>

## 410. How to monitor the docker in production environments?

```text
Docker stats and Docker Events
```

<sub>Source: docker/docker q</sub>

## 411. How to build environment-agnotic systems with Docker?

```text
There are three main features
```

<sub>Source: docker/docker q</sub>

## 412. How to get Docker performance?

```text
docker stats or docker top
```

<sub>Source: docker/docker q</sub>

## 413. Where the docker volumes are stored?

```text
/var/lib/docker/volumes
```

<sub>Source: docker/docker q</sub>

## 414. How to push the new image to Docker registry?

```text
docker push myorg/myimg
```

<sub>Source: docker/docker q</sub>

## 415. How you create jenkins image using Docker?

```text
Docker pull jenkins
```

<sub>Source: docker/docker q</sub>

## 416. What is the Docker container life cycle?

```text
Build, Pull and Run
```

<sub>Source: docker/docker q</sub>

## 417. How to install Docker?

```text
yum install docker
```

<sub>Source: docker/docker q</sub>

## 418. How to start Docker daemon?

```text
dockerd [options]
```

<sub>Source: docker/docker q</sub>

## 419. Where does the docker daemon store the Docker images?

```text
Docker Registry
```

<sub>Source: docker/docker q</sub>

## 420. How would you run Selenium tests in Jenkins using Docker containers?

```text
• Use the Docker Pipeline Plugin to spin up Selenium Grid containers.
    • Pipeline Snippet:
stage('Selenium Tests') {
steps {
  script {

   docker.image('selenium/standalone-chrome').withRun('-p 4444:4444') { c ->
    docker.image('maven:3.8.4').inside("--link ${c.id}:selenium") {
      sh 'mvn test -Dselenium.host=selenium'
    }
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 421. Docker Container Not Starting

```text
Situation: Container exits immediately.
Solution (commands):

   docker ps -a
   docker logs <container>
   docker inspect <container> | grep -i error
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 422. Docker Image Consuming Space

```text
Situation: /var/lib/docker is growing.
Solution (commands):

   docker system df
   docker image prune -a
   docker builder prune
```

<sub>Source: linux/Linux Scenario Based Questions CheatSheet; linux/Linux scenarios Practice Guide for DevOps </sub>

## 423. docker: No space left on device

```text
DESCRIPTION     Docker operations fail because the Docker storage backend has run out of disk
ROOT CAUSE      space.
CAUSE
SOLUTION        Docker stores images, containers, and volumes in /var/lib/docker; this partition can
                fill up with unused resources.

                Accumulated unused images, stopped containers, or large volumes.

                    • Check: docker system df
                    • Prune all unused: docker system prune -a --volumes

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                            2026 Edition

                               • Remove images: docker image prune -a
                               • Remove containers: docker container prune
                               • Expand /var/lib/docker partition or move to larger disk
```

<sub>Source: linux_troubleshoot</sub>

## 424. docker network: endpoint with name already exists

```text
DESCRIPTION  Docker network creation or container connection fails because the endpoint name
ROOT CAUSE   is already registered.
CAUSE
             Docker's network model requires unique endpoint names within a network
             namespace.

             Leftover endpoint from previous container that was not properly removed.

DevOps Shack — Internal Documentation                                                        Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

SOLUTION     • Disconnect stale endpoint: docker network disconnect -f <network>

                  <container>

             • List endpoints: docker network inspect <network>
             • Prune networks: docker network prune
             • Recreate network if needed
```

<sub>Source: linux_troubleshoot</sub>

## 425. Container exits with code 137

```text
DESCRIPTION  A Docker container exits immediately with code 137, indicating it was killed by
ROOT CAUSE   SIGKILL.
CAUSE
SOLUTION     Exit code 137 = 128 + 9 (SIGKILL); the container's main process received
             SIGKILL from the OOM killer or Docker.

             Container exceeded its memory limit, OOM kill, or docker stop timing out.

                 • Check: docker inspect <container> | grep OOMKilled
                 • Increase memory limit: docker run -m 2g
                 • Check logs before exit: docker logs <container>
                 • Profile memory usage and fix leaks

DevOps Shack — Internal Documentation                                                          Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 426. docker: Cannot connect to the Docker daemon

```text
DESCRIPTION     The Docker client cannot communicate with the Docker daemon socket.
ROOT CAUSE
                The Docker client connects to /var/run/docker.sock; if the daemon is stopped or
CAUSE           the socket has wrong permissions, connection fails.
SOLUTION
                Docker daemon not running, user not in docker group, or socket permission issue.

                    • Check daemon: systemctl status docker
                    • Start daemon: systemctl start docker
                    • Add user to docker group: usermod -aG docker $USER
                    • Log out/in for group change to take effect
                    • Verify socket: ls -la /var/run/docker.sock
```

<sub>Source: linux_troubleshoot</sub>

## 427. docker build: COPY failed

```text
DESCRIPTION  A Dockerfile COPY instruction fails during build.
ROOT CAUSE
CAUSE        The build context does not contain the specified source path, or the destination
SOLUTION     path cannot be written.

             .dockerignore excluding needed files, wrong source path, or insufficient disk in
             build layer.

                 • Check .dockerignore is not excluding needed files
                 • Verify source path relative to Dockerfile location
                 • Use --no-cache to debug: docker build --no-cache
                 • Check available disk space on build host
```

<sub>Source: linux_troubleshoot</sub>

## 428. docker pull: unauthorized authentication required

```text
DESCRIPTION  A docker pull fails with an authorization error from the registry.
ROOT CAUSE
             The registry returned HTTP 401, indicating the client is not authenticated or
CAUSE        credentials are invalid.
SOLUTION
             Not logged in to registry, expired credentials, or wrong registry URL.

                 • Login: docker login <registry>
                 • Check credentials: cat ~/.docker/config.json
                 • For ECR: aws ecr get-login-password | docker login
                 • Verify image name includes correct registry hostname
```

<sub>Source: linux_troubleshoot</sub>

## 429. Docker

```text
Container lifecycle, from local build to production debugging

docker ps -a                        BASIC
docker logs -f <container>
docker build -t app:v1 .           List all containers, running or stopped
docker run -d -p 8080:80 app:v1    Stream logs from a running container
                                   Build an image from a Dockerfile
                                   Run a container in detached mode with port mapping

docker exec -it <container> sh     INTERMEDIATE
docker inspect <container>
docker system prune -af --volumes       Open a shell inside a running container
docker stats                            Get full JSON metadata (mounts, env, network, state)
                                        Reclaim disk space on build servers/CI runners
                                        Live CPU / memory / network usage per container

                                   EXPERT

docker buildx build --platform     Multi-architecture production image builds
linux/amd64,linux/arm64 --push .

docker history app:v1 --no-trunc   Audit image layers for bloat or leaked secrets

docker save app:v1 | gzip > app.tar.gz Export an image for air-gapped / offline transfer

docker events --filter event=die   Real-time stream of container crash events for alerting

Muhammad Tayyab · DevOps                                                                      Page 4

REAL-TIME DEVOPS COMMANDS                               PRODUCTION REFERENCE
```

<sub>Source: 300 aws questions; adavance interview questions; devops over all/1785088617045; devops over all/Ace Your DevOps Interview; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE; quetions ; real time devops commands</sub>

