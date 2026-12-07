# Kubernetes Interview Questions

686 unique questions (duplicates across source PDFs removed).

---

## 1. What is the difference between Azure AKS and self-managed Kubernetes?

```text
AKS is a managed Kubernetes service where Azure handles the control plane (masters, etcd, upgrades) at no
extra charge for the control plane itself — you only manage worker nodes and workloads. Self-managed
Kubernetes means you provision and maintain every component, including the control plane, yourself.
```

<sub>Source: 100devopsinterview</sub>

## 2. How does ArgoCD detect and handle configuration drift?

```text
ArgoCD continuously compares the live cluster state against the desired state defined in Git. If they diverge
(someone made a manual kubectl change), it marks the application 'OutOfSync' and — depending on sync
policy — either alerts you or automatically re-syncs to bring the cluster back to match Git.
```

<sub>Source: 100devopsinterview</sub>

## 3. Explain how you'd perform a zero-downtime rolling update in Kubernetes.

```text
Set an appropriate `maxUnavailable` and `maxSurge` in the Deployment's RollingUpdate strategy, ensure
readiness probes are properly configured so traffic isn't sent to unready pods, and use `preStop` hooks with
graceful termination periods so in-flight requests complete before a pod is killed.
```

<sub>Source: 100devopsinterview</sub>

## 4. What is an Ingress and how is it different from a Service?

```text
A Service (type LoadBalancer/NodePort) exposes a single application's network access, typically at L4. An
Ingress is an L7 routing rule set (host/path-based routing, TLS termination) managed by an Ingress Controller
(nginx, ALB), letting multiple services share a single external entry point.
```

<sub>Source: 100devopsinterview</sub>

## 5. How does a Kubernetes Service route traffic to pods?

```text
A Service selects pods via label selectors and gets a stable virtual IP (ClusterIP). kube-proxy programs iptables
or IPVS rules on each node so traffic to the Service IP gets load-balanced to healthy pod endpoints, which are
continuously tracked via the Endpoints/EndpointSlice objects.
```

<sub>Source: 100devopsinterview</sub>

## 6. What is a PodDisruptionBudget and why use one?

```text
A PDB limits how many pods of an application can be voluntarily disrupted at once (during node drains, cluster
  upgrades, or autoscaling events), ensuring a minimum number stay available to prevent an outage during
  maintenance operations.

6. Terraform & Infrastructure as Code
```

<sub>Source: 100devopsinterview</sub>

## 7. What is the difference between automated sync and manual sync in ArgoCD?

```text
Manual sync requires a person or external trigger to approve applying Git changes to the cluster, giving a
review gate. Automated sync applies changes as soon as they're detected in Git with no human step, which is
faster but riskier without strong pre-merge review and testing.
```

<sub>Source: 100devopsinterview</sub>

## 8. How would you set up centralized logging for a Kubernetes cluster?

```text
Deploy a log-shipping agent as a DaemonSet (Fluentd, Fluent Bit, or Promtail) on every node to collect
  container/pod logs, forward to a centralized store (Elasticsearch, Loki, or a cloud-native service), and
  visualize/query via Kibana or Grafana.

10. Security & DevSecOps
```

<sub>Source: 100devopsinterview</sub>

## 9. How would you troubleshoot high memory usage causing pod OOMKills?

```text
Check `kubectl describe pod` for OOMKilled status and exit code 137, review resource requests/limits versus
actual usage via metrics-server or Prometheus, check for memory leaks in application logs, and consider raising
limits or optimizing the app's memory footprint.
```

<sub>Source: 100devopsinterview</sub>

## 10. What is the difference between a DaemonSet and a Deployment?

```text
A DaemonSet ensures exactly one pod runs on every (or selected) node — used for node-level agents like log
collectors or monitoring exporters. A Deployment manages a desired number of replicas scheduled wherever
the scheduler decides, independent of node count.
```

<sub>Source: 100devopsinterview</sub>

## 11. How do you secure access to an EKS cluster?

```text
Combine IAM authentication (aws-auth ConfigMap mapping IAM roles to Kubernetes RBAC), private API
server endpoints or restricted CIDR access, Kubernetes RBAC for fine-grained permissions, and network
policies to control pod-to-pod traffic.
```

<sub>Source: 100devopsinterview</sub>

## 12. Application deployed in EKS but not accessible externally — how will you debug?

```text
Steps:
     1. Check Service type (LoadBalancer / NodePort).
     2. Check Ingress configuration.
     3. Check Security Groups inbound rules.
     4. Check NACLs / VPC routing.
     5. Check DNS mapping.
     6. Check if pods are running and service endpoints exist.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 13. What is Kubernetes taint and tolerance?

```text
• Taint is applied on a node to restrict pod scheduling.
     • Toleration is applied on pods to allow them to run on tainted
        nodes.

Used to isolate workloads, e.g., run only specific apps on specific nodes.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 14. When you deploy Jenkins with Helm, what is the folder structure?

```text
A Helm chart typically includes:

Chart.yaml
values.yaml
templates/

       deployment.yaml
       service.yaml
       ingress.yaml
       configmap.yaml
       pvc.yaml
charts/
README.md
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 15. Can pod-to-pod communication happen by default?

```text
Yes.
In Kubernetes, all pods can communicate with each other by default within
the cluster because the cluster network is flat and non-restrictive
unless Network Policies restrict it.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 16. How does communication happen in an EKS cluster?

```text
Through:

     • Kubernetes network (CNI plugin)
     • Service (ClusterIP / NodePort / LoadBalancer)
     • CoreDNS
     • VPC routing
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 17. How do you store secrets in Kubernetes?

```text
Using:
     • Kubernetes Secrets (Base64 encoded)
     • AWS Secrets Manager + CSI driver
     • HashiCorp Vault
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 18. How can you restrict pod-to-pod communication?

```text
Using Kubernetes NetworkPolicies:

     • Deny all traffic
     • Allow only specific namespace/app/labels
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 19. How are you deploying Jenkins: EC2 or EKS?

```text
Depends on the organization, but commonly using EKS with Helm for
scalability.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 20. Pod restarts repeatedly. How to debug?

```text
kubectl logs <pod>
   kubectl logs <pod> --previous
   kubectl describe pod <pod>

148) Service not reachable

Q: Service exists but app not reachable.

   kubectl get svc
   kubectl describe svc <svc>
   kubectl get endpoints <svc>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 21. Pod stuck in Pending . What do you check?

```text
Scheduling issues: insufficient CPU/memory, taints, node selector.

   kubectl describe pod <pod>
   kubectl get nodes
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 22. Kubernetes Deployment + Service

```text
apiVersion: apps/v1
kind: Deployment
metadata:

   name: demo-app
spec:

   replicas: 2
   selector:

       matchLabels:
          app: demo

   template:
       metadata:
          labels:
              app: demo
       spec:
          containers:
          - name: demo-container
              image: nginx

              ports:
              - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
   name: demo-service
spec:
   type: NodePort
   selector:
       app: demo
   ports:
       - port: 80
          targetPort: 80
```

<sub>Source: 2/DevOps Interview Scripts</sub>

## 23. How do you ensure zero-downtime deployment in Kubernetes?

```text
Zero-Downtime Deployment Checklist for Kubernetes

1. Use Deployment Objects

    • ✅ Ensure application is deployed via Deployment instead of directly managing pods
    • ✅ Confirm replicas count is sufficient to handle traffic

2. Configure Rolling Update Strategy

          strategy:
              type: RollingUpdate
              rollingUpdate:
                  maxUnavailable: 0
                  maxSurge: 1

    • ✅ maxUnavailable: 0 → ensures no pod is removed before a new one is ready
    • ✅ maxSurge: 1 → new pod created before old pod is terminated

3. Configure Readiness Probes

          readinessProbe:
              httpGet:
                  path: /health
                  port: 8080
              initialDelaySeconds: 5
              periodSeconds: 10

    • ✅ Ensures traffic is only routed to ready pods
    • ✅ Prevents serving requests to pods still starting

4. Configure Liveness Probes

          livenessProbe:
              httpGet:
                  path: /health
                  port: 8080
              initialDelaySeconds: 15
              periodSeconds: 20

    • ✅ Automatically restart unhealthy pods
    • ✅ Avoids downtime due to crashed pods

5. Use Kubernetes Services

    • ✅ Deploy pods behind a Service
    • ✅ Ensures load balancing across all ready pods
    • ✅ Maintains stable endpoint for clients

NAVEEN R                                                                                 PAGE 18

6. Ensure Sufficient Replicas / Autoscaling

    • ✅ Use Horizontal Pod Autoscaler if needed:

          kubectl autoscale deployment my-app --cpu-percent=50 --min=3 --max=10

    • ✅ Handles traffic spikes during deployment

7. Monitor Rollout

             kubectl rollout status deployment/<deployment-name>
             kubectl get pods -l app=<app-label>
             kubectl logs <pod-name>

    • ✅ Watch for pod readiness and errors
    • ✅ Ensure all pods are healthy

8. Configure Graceful Shutdown

    • ✅ Set terminationGracePeriodSeconds to allow connections to finish
    • ✅ Avoid killing pods abruptly during rolling updates

9. Use Canary or Blue-Green Deployment (Optional for Critical Apps)

    • ✅ Canary → deploy to subset first, monitor, then increase traffic
    • ✅ Blue-Green → deploy new version alongside old, switch traffic when healthy

10. Plan for Rollback

     kubectl rollout undo deployment/<deployment-name>

    • ✅ Keep previous version available for instant rollback
    • ✅ Minimize impact of unexpected issues

11. Automate Deployment via CI/CD

    • ✅ Use ArgoCD, FluxCD, or Jenkins pipelines
    • ✅ Integrate automated health checks and rollback triggers

12. Document & Communicate

    • ✅ Record deployment details, version, and health check results
    • ✅ Notify team/stakeholders about deployment completion

✅ Tip:
    • Proper readiness probes + rolling updates + service load balancing are critical for zero-downtime
         deployments.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 24. Application is deployed but not accessible. What do you check?

```text
PAGE 14

Application Not Accessible Troubleshooting Checklist

1. Check Pod Status

   kubectl get pods -n <namespace>

    • ✅ Ensure pods are Running
    • ✅ Look for CrashLoopBackOff, Error, or Pending
2. Inspect Pod Logs

   kubectl logs <pod-name> -n <namespace>

    • ✅ Look for:
             o Application startup errors
             o Missing dependencies
             o Configuration issues

3. Verify Deployment / ReplicaSet

   kubectl get deployment -n <namespace>
   kubectl describe deployment <deployment-name> -n <namespace>

    • ✅ Check replica count matches expected pods
    • ✅ Ensure deployment has rolled out successfully
4. Check Services

   kubectl get svc -n <namespace>

    • ✅ Confirm Service type (ClusterIP, NodePort, LoadBalancer)
    • ✅ Verify port mapping and target port are correct
5. Check Ingress / Load Balancer

   kubectl get ingress -n <namespace>
   kubectl describe ingress <ingress-name> -n <namespace>

    • ✅ Verify hostnames, backend service, TLS configuration
    • ✅ Ensure Ingress controller is running
6. Test Network Connectivity

    • ✅ From inside cluster:

     kubectl exec -it <pod-name> -- curl http://<service-name>:<port>

    • ✅ From outside cluster:

NAVEEN R

             o NodePort: curl http://<node-ip>:<node-port>
             o LoadBalancer / Ingress: curl http://<external-ip>
7. Verify ConfigMaps / Secrets

    • ✅ Ensure the application has access to all configurations and secrets
    • ✅ Check for missing or incorrect environment variables
8. Inspect Firewall / Security Groups

    • ✅ Verify cloud firewall/security group rules allow access to required ports
9. Check Resource Usage

   kubectl describe pod <pod-name> -n <namespace>
   kubectl top pod <pod-name> -n <namespace>

    • ✅ Ensure CPU/memory limits are sufficient
    • ✅ Verify pods aren’t being OOMKilled
10. Check DNS / Endpoint Resolution

    • ✅ Test DNS resolution inside pod:

     kubectl exec -it <pod-name> -- nslookup <service-name>

    • ✅ Ensure network policies allow traffic
11. Verify Application Health Probes

    • ✅ Check readiness/liveness probes
    • ✅ Ensure the application listens on the correct port
12. Document & Communicate

    • ✅ Record root cause, actions taken, and resolution
    • ✅ Notify team or stakeholders if production impact exists

✅ Tip: Start troubleshooting from pod logs and status, then move outward to service connectivity,
ingress, and external access.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 25. Your Kubernetes pod can’t reach an external service. What now?

```text
Here’s a structured approach to troubleshoot a Kubernetes pod that can’t reach an external service:

1. Confirm the Issue

    • ✅ Exec into the pod:

     kubectl exec -it <pod-name> -n <namespace> -- /bin/sh

    • ✅ Test connectivity to the external service:

     ping <external-service>
     curl -v <external-service>

    • ✅ Determine if the issue is DNS, routing, or firewall related
2. Check Pod DNS Resolution

   nslookup <external-service>

    • ✅ Confirm pod can resolve the hostname
    • ✅ If DNS fails, check CoreDNS pods:

   kubectl get pods -n kube-system -l k8s-app=kube-dns
   kubectl logs <coredns-pod> -n kube-system

3. Check Network Policies
    • ✅ Verify NetworkPolicy restrictions in the namespace:

     kubectl get networkpolicy -n <namespace>

    • ✅ Ensure outbound traffic to external IPs/ports is allowed
4. Check Pod Routing

    • ✅ Verify default route in the pod:

NAVEEN R  PAGE 34

     ip route

    • ✅ Check if pod can reach cluster gateway or NAT
    • ✅ Test connectivity from another pod in the same namespace
5. Check Cluster Egress
    • ✅ If using a cloud provider, confirm NAT Gateway / Internet Gateway for private nodes
    • ✅ Ensure firewalls or security groups allow egress to external service
6. Verify Service Availability
    • ✅ Test external service availability from outside the cluster
    • ✅ Confirm the service endpoint, port, and protocol are correct
7. Review Pod Logs

   kubectl logs <pod-name> -n <namespace>

    • ✅ Look for errors related to connection refused, timeout, or DNS resolution
8. Test Alternative Tools

    • ✅ Use temporary debug pods (e.g., nicolaka/netshoot) for advanced networking troubleshooting:

     kubectl run -it --rm debug --image=nicolaka/netshoot -- /bin/bash

    • ✅ Run traceroute, curl, or dig from inside the pod
9. Document & Communicate

    • ✅ Record findings, root cause, and resolution steps
    • ✅ Notify team or network administrators if cluster egress needs adjustment

✅ Tip:
    • Start with DNS resolution and network policies, as most pod-to-external connectivity issues stem
         from these areas.

Use debug tools like netshoot, tcpdump, or traceroute for deeper network troubleshooting.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 26. How would you roll back a Kubernetes deployment?

```text
Kubernetes Deployment Rollback Checklist

1. Check Deployment History

   kubectl rollout history deployment/<deployment-name>

    • ✅ List all revisions of the deployment
    • ✅ Note the revision you want to roll back to
2. Roll Back Deployment
    • Roll back to previous revision:

     kubectl rollout undo deployment/<deployment-name>

    • Roll back to a specific revision:

     kubectl rollout undo deployment/<deployment-name> --to-revision=<revision-number>

    • ✅ Kubernetes will update pods to match the selected revision
3. Monitor Rollout Status

     kubectl rollout status deployment/<deployment-name>

    • ✅ Wait for successfully rolled out message

NAVEEN R                                                                           PAGE 12

    • ✅ Ensure pods are running and ready

4. Verify Deployment

    • ✅ Check deployment details:

     kubectl get deployment <deployment-name> -o wide
     kubectl describe deployment <deployment-name>

    • ✅ Confirm pods are running expected image/configuration:

     kubectl get pods -l app=<app-label>

5. Pause / Resume Deployment (Optional)

    • Pause rollout for manual adjustments:

     kubectl rollout pause deployment/<deployment-name>

    • Resume rollout after changes:

     kubectl rollout resume deployment/<deployment-name>

6. Check for Issues

    • ✅ Inspect individual pods if rollback fails:

     kubectl describe pod <pod-name>
     kubectl logs <pod-name>

    • ✅ Look for crash loops, readiness probe failures, or config issues

7. Document & Communicate

    • ✅ Record:
             o Rollback reason
             o Revision number
             o Any encountered issues

    • ✅ Notify team or stakeholders about the rollback

8. Prevent Future Failures

    • ✅ Use versioned deployment manifests
    • ✅ Keep readiness/liveness probes correctly configured
    • ✅ Implement automated CI/CD checks before deployment

✅ Tip:

    • Always verify pod readiness before marking a rollback as complete. Maintain a history of
         deployment manifests for auditing and troubleshooting.

NAVEEN R                                                                                        PAGE 13
```

<sub>Source: 2/devops-interview-part-04</sub>

## 27. Application performance is degraded. Where do you start?

```text
PAGE 27

Application Performance Degradation Troubleshooting Checklist

1. Confirm the Symptoms

    • ✅ Identify affected endpoints, services, or users
    • ✅ Collect metrics: response times, error rates, throughput
    • ✅ Determine whether degradation is system-wide or isolated

2. Check Application Logs

   kubectl logs <pod-name> -n <namespace>
   docker logs <container-name>

    • ✅ Look for errors, exceptions, or warnings
    • ✅ Identify slow queries, retries, or timeout issues

3. Monitor Resource Utilization

    • ✅ CPU, memory, disk I/O, and network usage:

     top
     kubectl top pod -n <namespace>
     docker stats

    • ✅ Identify resource bottlenecks

NAVEEN R

    • ✅ Check for OOMKilled pods, throttling, or high load              PAGE 28

4. Check Dependencies

    • ✅ Database:
             o Slow queries, locks, or connection pool exhaustion

    • ✅ External APIs or services:
             o Latency spikes or failures

    • ✅ Cache layers (Redis, Memcached)
             o Hit/miss ratio, latency

5. Check Networking

    • ✅ Latency between services
    • ✅ Network policies and DNS resolution
    • ✅ Load balancer health and traffic distribution

6. Review Recent Changes

    • ✅ Deployments, configuration, or infrastructure changes
    • ✅ Compare performance before/after changes
    • ✅ Consider rolling back recent changes if degradation coincides

7. Profiling & Tracing

    • ✅ Use APM tools or profilers:
             o Jaeger, Zipkin, Prometheus + Grafana, NewRelic, Datadog

    • ✅ Identify slow functions, queries, or I/O bottlenecks

8. Check Scaling and Load

    • ✅ Ensure sufficient application replicas/resources
    • ✅ Verify Horizontal Pod Autoscaler or cluster scaling
    • ✅ Analyze traffic spikes or unusual load patterns

9. Collect Metrics & Alerts

    • ✅ CPU, memory, disk, and network usage over time
    • ✅ Application-specific metrics: request latency, error rate
    • ✅ Identify patterns of degradation or peak times
```

<sub>Source: 2/devops-interview-part-04</sub>

## 28. You accidentally deleted a Kubernetes namespace. Recovery plan?

```text
Kubernetes Namespace Deletion Recovery Checklist

1. Confirm Namespace Deletion

   kubectl get namespaces

    • ✅ Verify that the namespace is missing or stuck terminating
    • ✅ Identify all affected resources
2. Check for Finalizers / Stuck Terminating

   kubectl get namespace <namespace> -o json

    • ✅ Look for finalizers that may block deletion
    • ✅ If stuck, remove finalizers carefully:

   kubectl patch namespace <namespace> -p '{"metadata":{"finalizers":[]}}' --type=merge

3. Restore from Backups

    • ✅ Check for etcd snapshots or cluster backups
    • ✅ Use backup tools like Velero:

     velero restore create --from-backup <backup-name>

    • ✅ Restore manifests, resources, and persistent volumes
4. Recreate Namespace and Resources

    • ✅ Recreate namespace:

     kubectl create namespace <namespace>

    • ✅ Reapply manifests, Helm releases, or Kustomize overlays
5. Restore Persistent Volumes / Data

    • ✅ Reattach or restore PersistentVolumes (PV) and PersistentVolumeClaims (PVC)
    • ✅ Restore database or application-specific backups
6. Validate Resources

   kubectl get all -n <namespace>

    • ✅ Ensure deployments, pods, services, configmaps, and secrets are restored
    • ✅ Confirm pods reach Running and services are accessible

NAVEEN R  PAGE 31

7. Update CI/CD & ArgoCD Pipelines

    • ✅ Ensure pipelines point to the restored namespace
    • ✅ Resync ArgoCD or redeploy Helm releases

8. Communicate & Document

    • ✅ Notify the team about the incident
    • ✅ Record root cause, recovery steps, and preventive measures

9. Prevent Future Accidents

    • ✅ Enable RBAC restrictions on namespace deletion
    • ✅ Use admission controllers to prevent accidental deletions
    • ✅ Maintain regular backups of namespaces and resources

✅ Tip:

    • Always maintain namespace-level backups and versioned manifests for quick recovery.

Using Velero or cloud-native backup solutions automates disaster recovery and reduces manual
intervention
```

<sub>Source: 2/devops-interview-part-04</sub>

## 29. ArgoCD sync fails. What’s your debugging approach?

```text
PAGE 24

ArgoCD Sync Failure Troubleshooting Checklist

1. Check Application Status

   argocd app get <app-name>

    • ✅ Look at:

                o Sync Status: OutOfSync
                o Health Status: Progressing / Degraded / Unknown

             o Error messages in MESSAGE section

2. Inspect Sync Operation

   argocd app history <app-name>
   argocd app logs <app-name>

    • ✅ Review recent sync attempts
    • ✅ Identify conflicts, missing resources, or permission errors

3. Check Kubernetes Resources

   kubectl get all -n <app-namespace>
   kubectl describe <resource-type> <resource-name> -n <app-namespace>
   kubectl logs <pod-name> -n <app-namespace>

    • ✅ Ensure all resources exist and are healthy
    • ✅ Look for pods in CrashLoopBackOff or Pending

4. Inspect ArgoCD Controller Logs

   kubectl logs -n argocd deploy/argocd-application-controller

    • ✅ Look for:
             o Resource conflicts
             o Permission denied errors
             o Validation errors

5. Validate Manifests

    • ✅ Run a dry-run to check syntax and API compatibility:

     kubectl apply --dry-run=client -f <manifest>

    • ✅ Confirm manifests match Kubernetes cluster API versions

6. Check Git Repository Access

    • ✅ Ensure ArgoCD can access the repository:
             o Correct SSH key, token, or HTTPS credentials

NAVEEN R

             o Branch/tag exists and matches ArgoCD configuration
7. Check RBAC and Permissions

    • ✅ Ensure ArgoCD service account has privileges to create/update resources in the target namespace
8. Review Application Parameters

    • ✅ Verify Helm chart values or Kustomize overlays
    • ✅ Confirm referenced secrets/configMaps exist
9. Retry or Resync

   argocd app sync <app-name>

    • ✅ Attempt manual sync after resolving errors
    • ✅ Monitor rollout and check for healthy resources
```

<sub>Source: 2/devops-interview-part-04</sub>

## 30. Inspect Logs

```text
kubectl logs <pod-name>

    • ✅ For crashed pods:

kubectl logs <pod-name> --previous

    • Look for:
             o Exceptions / stack traces
             o Misconfigurations / missing files

NAVEEN R                                                                PAGE 1

                  o Failed connections / dependencies                PAGE 2
```

<sub>Source: 2/devops-interview-part-04</sub>

## 31. Integrate Secrets with Kubernetes

```text
• ✅ Use Kubernetes Secrets to store sensitive data:

      kubectl create secret generic my-secret --from-literal=KEY=value -n <namespace>

• ✅ Mount secrets as environment variables or volumes
• ✅ Consider SealedSecrets (Bitnami) or External Secrets Operator to integrate cloud secrets
```

<sub>Source: 2/devops-interview-part-04</sub>

## 32. Verify Deployment or ReplicaSet

```text
kubectl get deployment <deployment-name>
kubectl describe deployment <deployment-name>

   • ✅ Check:
            o Correct image version
            o Environment variables
            o Volume mounts
            o Resource limits (CPU/memory)
```

<sub>Source: 2/devops-interview-part-04</sub>

## 33. Check Pod Status

```text
kubectl get pods

         • ✅ Note the STATUS:
                  o CrashLoopBackOff → Pod is repeatedly failing.
                  o Error → Pod exited with a non-zero code.
                  o Pending → Might be scheduling issue.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 34. Check Cluster-Level Issues

```text
• Nodes:

 kubectl describe node <node-name>
 kubectl top node

     • Resources: CPU, memory, disk
     • Network policies or firewall issues
     • Persistent Volumes, Secrets, ConfigMaps
```

<sub>Source: 2/devops-interview-part-04</sub>

## 35. You deployed a new application version in Kubernetes and it’s crashing. How do you debug?

```text
Here’s a ready-to-use, step-by-step Kubernetes pod debugging checklist you can follow every time a pod
crashes. You can even keep this as a reference or printout.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 36. What is GitOps with ArgoCD on EKS?

```text
ArgoCD is a GitOps continuous delivery tool for Kubernetes — it syncs the cluster
 state with Git repositories. Workflow: developers push Kubernetes manifests (or
 Helm/Kustomize) to Git ArgoCD detects the change compares desired state (Git) to
 actual state (EKS) automatically applies differences. ArgoCD provides: multi-cluster
 management, application health monitoring, sync status, rollback (git revert ArgoCD
 resync), RBAC for team access, and webhook triggers for immediate sync on push. On
 EKS: deploy ArgoCD with Helm, configure IAM roles for EKS access, set up OIDC
 authentication with AWS SSO. ArgoCD + EKS + ECR = modern GitOps pipeline for
 Kubernetes.
```

<sub>Source: 300 aws questions</sub>

## 37. What is a Kubernetes Service and what types exist?

```text
Akhilesh Chaudhari  Page 15  TechShiksha

 Ans: A Service provides a stable network endpoint to a set of pods selected by labels.
 Types: ClusterIP (internal cluster access only — default), NodePort (exposes on each
 node's IP at a static port, 30000-32767), LoadBalancer (provisions a cloud load balancer
 — on EKS, creates an ALB or NLB via AWS Load Balancer Controller), ExternalName
 (maps to external DNS). Services use label selectors to route traffic to matching pods.
 Endpoints are updated automatically as pods are added/removed. Services provide
 stable DNS names in the cluster (e.g., my-service.namespace.svc.cluster.local).
```

<sub>Source: 300 aws questions</sub>

## 38. What is EKS and how do you set it up?

```text
EKS (Elastic Kubernetes Service) is AWS's managed Kubernetes control plane —
 AWS manages the API server, etcd, and control plane HA across 3 AZs. You manage
 worker nodes via Managed Node Groups (EC2 ASG managed by AWS), Self-Managed
 Node Groups, or Fargate profiles (serverless). Setup: create cluster with eksctl or
 Terraform, configure kubectl with aws eks update-kubeconfig, create node groups,
 install add-ons (CoreDNS, kube-proxy, VPC CNI, AWS Load Balancer Controller).
 Integrate with IAM via IRSA (IAM Roles for Service Accounts) for pod-level AWS
 permissions.
```

<sub>Source: 300 aws questions</sub>

## 39. What is IRSA in EKS?

```text
IRSA (IAM Roles for Service Accounts) allows Kubernetes pods to assume AWS IAM
 roles without storing credentials. How it works: EKS supports OIDC (OpenID Connect)
 — you create an IAM Role with a trust policy that allows the EKS OIDC provider to
 assume it, scoped to a specific Kubernetes service account. Annotate the service
 account with the IAM role ARN. Pods using that service account automatically receive
 temporary AWS credentials via the AWS SDK. This follows least-privilege — each pod
 gets only the permissions it needs, not the full node IAM role.
```

<sub>Source: 300 aws questions</sub>

## 40. What is Kubernetes and its core architecture?

```text
Kubernetes (K8s) is an open-source container orchestration platform.
 Architecture: Control Plane (API Server — REST interface; etcd — distributed key-value
 store for cluster state; Scheduler — assigns pods to nodes; Controller Manager — runs
 controllers for deployments, services, etc.) and Worker Nodes (kubelet — node agent;
 kube-proxy — networking; container runtime — containerd/Docker). Key objects: Pod
 (smallest unit, 1+ containers), Deployment (manages replica sets), Service (stable
 network endpoint), ConfigMap, Secret, PersistentVolume.
```

<sub>Source: 300 aws questions</sub>

## 41. Explain Kubernetes Deployments and Rolling Updates.

```text
A Deployment manages a ReplicaSet, ensuring the desired number of pod replicas
 run at all times. Rolling Update strategy gradually replaces old pods with new ones —
 controlled by maxSurge (extra pods during update) and maxUnavailable (pods that can
 be down). Example: with maxSurge:1 and maxUnavailable:0, Kubernetes adds 1 new pod,
 waits for it to be ready, then removes 1 old pod, repeating until complete. This ensures
 zero downtime. kubectl rollout undo reverts to the previous revision. kubectl rollout
 status monitors update progress.
```

<sub>Source: 300 aws questions</sub>

## 42. What is a Service Mesh, and why is it important in a microservices architecture?

```text
A Service Mesh is a dedicated infrastructure layer that provides
         secure, reliable, and observable communication between microservices. It is
         important because it:

    • Handles Service-to-Service Communication: Manages the communication
         between microservices, ensuring secure and efficient interactions.

    • Improves Observability: Provides insights into the behavior of microservices
         through metrics, logging, and tracing.

    • Enhances Security: Implements security policies such as mutual TLS for encrypting
         communication between services.

    • Simplifies Traffic Management: Allows for advanced traffic routing, load balancing,
         and failover capabilities.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 43. How do you use OpenShift for container orchestration?

```text
OpenShift is a Kubernetes-based container orchestration platform
that provides additional features and tools for enterprise use. To use
OpenShift:

- Set up OpenShift: Install and configure an OpenShift cluster. - Deploy
applications: Use OpenShift's web console, CLI, or APIs to deploy
containerized applications. - Manage resources: Use OpenShift's resource
management features (e.g., projects, quotas) to control resource allocation.
- Monitor and scale: Use built-in monitoring and scaling features to manage
application performance and availability. - Integrate CI/CD: Leverage
OpenShift's built-in CI/CD capabilities to automate the build, test, and
deployment process.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 44. How do you use Helm for managing Kubernetes

```text
applications?

Answer: Helm is a package manager for Kubernetes that simplifies the
deployment and management of applications. To use Helm:

- Install Helm: Set up Helm on your local machine and configure access to
the Kubernetes cluster.

- Add Helm repositories: Add repositories that contain Helm charts using
the helm repo add command.

- Install applications: Use the helm install command to deploy applications
defined in Helm charts.

- Upgrade applications: Use the helm upgrade command to update deployed
applications with new chart versions.

- Manage releases: Use Helm commands like `

helm list, helm rollback, and helm delete` to manage application releases.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 45. How do you perform rolling updates in Kubernetes?

```text
To perform rolling updates in Kubernetes:

    • Update deployment: Modify the deployment configuration to specify the new
         version of the application.

    • Apply changes: Use the kubectl apply command to apply the updated
         configuration.

    • Monitor rollout: Kubernetes will incrementally replace old Pods with new ones while
         ensuring that the desired number of Pods are running and available. You can monitor
         the rollout status using the kubectl rollout status command.

    • Rollback if necessary: If the update fails, you can rollback to the previous version
         using the kubectl rollout undo command.
```

<sub>Source: 300 devops ; Kubernetes/Kubernetes Ques Answer; devops over all/300+ Devops scenario</sub>

## 46. What are the benefits of using Kubernetes for container orchestration?

```text
Kubernetes offers several benefits for container orchestration,
         including:

    • Automated Deployment and Scaling: Automatically deploys and scales applications
         based on defined policies.

    • Self-Healing: Detects and replaces failed containers, reschedules terminated
         containers, and kills containers that don't respond to user-defined health checks.

    • Service Discovery and Load Balancing: Provides built-in service discovery and load
         balancing to distribute traffic across containers.

    • Resource Management: Efficiently manages resources and optimizes the use of
         hardware resources.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 47. How do you use Istio for traffic management in a

```text
Kubernetes cluster?

Answer: To use Istio for traffic management:

- Install Istio: Set up Istio in the Kubernetes cluster.

- Configure sidecar proxies: Inject Istio sidecar proxies into application pods.
- Define traffic policies: Use Istio's virtual services, destination rules, and
gateways to define traffic routing, load balancing, and fault tolerance policies.
- Monitor traffic: Use Istio's telemetry features to monitor traffic and collect
metrics, logs, and traces.

- Manage traffic: Dynamically manage traffic with features like A/B testing,
canary releases, and traffic shifting.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 48. How do you implement rolling updates in Kubernetes?

```text
To implement rolling updates in Kubernetes:

- Update deployment: Modify the deployment configuration to specify the new
version of the application.

- Apply changes: Use the kubectl apply command to apply the updated
configuration.

- Monitor rollout: Kubernetes will incrementally replace old pods with new ones
while ensuring that the desired number of pods are running and available. You can
monitor the rollout status using the kubectl rollout status command.

- Rollback if necessary: If the update fails, you can rollback to the previous version
using the kubectl rollout undo command.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 49. How do you implement service discovery in Kubernetes?

```text
Kubernetes provides built-in service discovery through the following
        mechanisms:

        - DNS-based discovery: Kubernetes creates DNS records for services,
        allowing pods to discover services by their DNS names.

        - Environment variables: Kubernetes injects environment variables into pods
        with the service's details.

        - Service objects: Define services in Kubernetes to create a stable IP address
        and DNS name for accessing a group of pods.
```

<sub>Source: 300 devops ; Kubernetes/Kubernetes Concepts ; devops over all/300+ Devops scenario</sub>

## 50. Describe a scenario where you would use Helm in a Kubernetes environment.

```text
Helm is a package manager for Kubernetes that simplifies the
         deployment and management of applications. A scenario where Helm would
         be useful is when deploying a complex application with multiple microservices
         and dependencies. Helm charts can define, install, and upgrade even the most
         complex Kubernetes applications, making it easier to manage the lifecycle of
         applications in Kubernetes.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 51. What is the difference between declarative and imperative

```text
syntax in Kubernetes?

Answer: Declarative syntax in Kubernetes allows you to define the desired
state of the cluster using YAML or JSON files, and Kubernetes automatically

makes the necessary changes to achieve that state. Imperative syntax involves
running individual commands to make changes to the cluster. Declarative
syntax is preferred for managing infrastructure as code, while imperative
syntax is useful for ad-hoc tasks.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 52. What is the purpose of a PersistentVolume (PV) in

```text
Kubernetes, and how is it used?

Answer: A PersistentVolume (PV) in Kubernetes is a piece of storage in the
cluster that has been provisioned by an administrator or dynamically
provisioned using StorageClasses. It provides persistent storage for pods,
allowing data to persist beyond the lifecycle of individual pods. PVs are used
in conjunction with PersistentVolumeClaims (PVCs) to request and consume
storage resources.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 53. What is the difference between a Pod and a ReplicaSet in

```text
Kubernetes?

Answer: A Pod is the smallest and simplest unit in the Kubernetes object
model that represents a single instance of a running process. A ReplicaSet, on
the other hand, is a higher-level object that ensures a specified number of
replicas (pods) are running at any given time. ReplicaSets provide self-healing
capabilities by automatically replacing failed pods to maintain the desired
number of replicas.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 54. What is the difference between stateful and stateless

```text
applications in Kubernetes?

Answer: Stateless applications do not maintain any state between requests
and can be easily scaled by adding or removing instances. Stateful
applications, on the other hand, maintain state across requests and require
stable network identities and persistent storage. Kubernetes provides
StatefulSets for managing stateful applications and ensuring their consistency
and reliability.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 55. What is a PersistentVolume (PV) in Kubernetes, and how is it

```text
used?

Answer: A PersistentVolume (PV) in Kubernetes is a piece of storage in the
cluster that has been provisioned by an administrator or dynamically
provisioned using StorageClasses. It provides persistent storage for pods,
allowing data to persist beyond the lifecycle of individual pods. PVs are used
in conjunction with PersistentVolumeClaims (PVCs) to request and consume
storage resources.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 56. What are Kubernetes Pods, and how do they differ from containers?

```text
A Kubernetes Pod is the smallest and simplest unit in the Kubernetes
         object model that you can create or deploy. A Pod represents a single instance
         of a running process in your cluster and can contain one or more containers.
         Unlike standalone containers, Pods provide shared storage, networking, and a
         specification for how to run the containers.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 57. What is Helm, and how does it simplify Kubernetes deployments?

```text
Helm is a package manager for Kubernetes that simplifies the deployment
         and management of applications. Helm uses charts to define, install, and upgrade
         Kubernetes applications. Charts are packages of pre-configured Kubernetes
         resources, making it easier to deploy complex applications with a single command
         and manage their lifecycle.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 58. What is the role of a sidecar container in a Kubernetes Pod?

```text
A sidecar container is a secondary container that runs alongside the
main container in a Kubernetes Pod. It is used to enhance or extend the
functionality of the main container, such as logging, monitoring, or proxying
requests. Sidecar containers share the same network and storage as the main
container, allowing them to interact closely.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 59. What is a Helm chart, and how is it used in Kubernetes?

```text
A Helm chart is a package format for Helm, a Kubernetes package
manager. It contains all the resource definitions necessary to deploy an
application or service in a Kubernetes cluster. Helm charts simplify the process
of deploying and managing complex applications by providing pre-configured
templates for Kubernetes resources.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 60. What is the purpose of a PersistentVolumeClaim (PVC) in

```text
Kubernetes?

161.  Answer: A PersistentVolumeClaim (PVC) in Kubernetes is a request for

storage by a user. It allows users to dynamically provision storage resources

without having to manage the underlying PersistentVolume (PV). PVCs

abstract the storage details and provide a way for pods to consume persistent

storage.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 61. What is the purpose of a readiness probe in Kubernetes?

```text
A readiness probe in Kubernetes determines if a pod is ready to
accept traffic. If the readiness probe fails, the pod is removed from the service
endpoints, ensuring that only healthy pods receive traffic. Readiness probes

help prevent traffic from being sent to pods that are not fully initialized or
experiencing issues.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 62. What is the purpose of a ReplicaSet in Kubernetes?

```text
A ReplicaSet in Kubernetes ensures that a specified number of
replicas (pods) are running at any given time. It provides self-healing
capabilities by automatically replacing failed pods to maintain the desired
number of replicas. ReplicaSets are typically used as part of Deployments to
manage stat

eless applications.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 63. What is a service mesh, and how does Istio implement it?

```text
A service mesh is an infrastructure layer that manages
communication between microservices. Istio

implements a service mesh by providing features such as traffic management,
security, observability, and policy enforcement. It uses sidecar proxies to intercept
and manage all network traffic between microservices.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 64. What is the role of a service account in Kubernetes?

```text
A service account in Kubernetes provides an identity for processes
running in a pod to interact with the Kubernetes API. Service accounts are
used to grant specific permissions to pods, allowing them to perform actions
such as accessing secrets, managing resources, and communicating with other
services.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 65. What is the purpose of a liveness probe in Kubernetes?

```text
A liveness probe in Kubernetes determines if a pod is healthy and
running. If the liveness probe fails, Kubernetes will restart the pod to try and
recover it. Liveness probes help ensure that unhealthy pods are automatically
detected and remediated, improving the overall reliability of the application.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 66. How does Kubernetes handle container scaling?

```text
Kubernetes uses a component called the Horizontal Pod Autoscaler
         (HPA) to automatically scale the number of pod replicas based on CPU

         utilization or other select metrics. This helps maintain application performance
         under varying loads.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 67. Explain the role of Kubernetes in DevOps.

```text
Kubernetes is an open-source container orchestration platform that
         automates the deployment, scaling, and management of containerized
         applications. It helps manage complex containerized environments efficiently.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 68. A pod is stuck in CrashLoopBackOff in production. Walk through your debugging steps.

```text
Run 'kubectl describe pod' to see events and 'kubectl logs --previous' to see the crash
reason from the last attempt. Common causes: failing liveness probe, missing
ConfigMap/Secret, bad env var, or the app crashing on startup due to a dependency
(DB/queue) being unreachable. Fix the root cause, don't just increase the probe's failure
threshold.
```

<sub>Source: 50 real time production</sub>

## 69. 50 Production-Level DevOps Scenario Q&A | Muhammad Tayyab | linkedin.com/in/mtayyabsattar How do you safely roll out a breaking change to a Kubernetes Deployment used by multiple teams?

```text
Use a rolling update with proper readiness/liveness probes, deploy to a staging
namespace first, and if possible use Argo Rollouts or Flagger for canary analysis with
automated metrics-based rollback. Communicate the change and keep the previous
ReplicaSet available for a fast 'kubectl rollout undo' if needed.
```

<sub>Source: 50 real time production</sub>

## 70. Pods are being OOMKilled even though the app 'looks fine.' What's your approach?

```text
Check actual memory usage over time with 'kubectl top pod' and Grafana/Prometheus,
compare against the configured resource limits, and either right-size limits based on real
usage or fix a leak. Also check if a request spike or batch job is causing a temporary
usage burst that the limit doesn't accommodate.
```

<sub>Source: 50 real time production</sub>

## 71. How do you handle secrets (DB passwords, API keys) in a Kubernetes production cluster securely?

```text
Avoid plain Kubernetes Secrets alone since they're only base64-encoded; integrate an
external secret manager (AWS Secrets Manager, Vault) via the External Secrets
Operator or CSI driver, enable encryption at rest for etcd, and restrict access with RBAC
so only the workloads that need a secret can read it.
```

<sub>Source: 50 real time production</sub>

## 72. Your cluster's nodes are at 90% CPU and new pods won't schedule. How do you resolve it?

```text
Check if the cluster autoscaler is enabled and has room to add nodes; if not, scale the
node group manually. Also review whether resource requests are set realistically
(over-requesting wastes capacity) and whether pod disruption budgets or taints are
blocking scheduling onto otherwise available nodes.
```

<sub>Source: 50 real time production</sub>

## 73. A service is unreachable inside the cluster even though the pods are Running and Ready.

```text
Check that the Service's selector labels actually match the pod labels, verify the
targetPort matches the container's listening port, and confirm there's no NetworkPolicy
blocking traffic. 'kubectl get endpoints ' quickly shows whether the Service has found
any matching pods at all.
```

<sub>Source: 50 real time production</sub>

## 74. How do you perform zero-downtime deployments on AKS?

```text
1. Rolling Update Strategy:

         ◦ De ned in the deployment YAML.
         ◦ Kubernetes gradually replaces old pods with new ones.

  2. strategy:
  3. type: RollingUpdate
  4. rollingUpdate:
  5. maxSurge: 1
  6. maxUnavailable: 0

  7.
  8. Health Probes:

         ◦ Con gure readinessProbe and livenessProbe to prevent traf c to

                  unhealthy pods.

  9. Avoid Breaking Changes:

         ◦ Maintain backward compatibility during rollout.

Use kubectl rollout status to monitor progress and rollback if needed.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 75. What are the steps to deploy a containerized application on Azure Kubernetes Service (AKS)?

```text
1. Build Image: Use Docker to build your app image.
  2. Push to Registry: Push to Azure Container Registry (ACR).
  3. Create AKS Cluster (if not already done).

if if

  4. Create Kubernetes Manifests:
         ◦ Deployment YAML
         ◦ Service YAML (LoadBalancer/ClusterIP)

  5. Deploy using kubectl:
         ◦ Authenticate with az aks get-credentials
         ◦ Run kubectl apply -f deployment.yaml

  6. Monitor: Use kubectl get pods and Azure Monitor for health.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 76. EngiDock's Kubernetes pod is failing to start. Walk through your troubleshooting steps systematically.

```text
I follow a systematic "Outside-In" approach — start from the broad cluster view and drill
down to the specific issue. Like diagnosing a car that won't start: check fuel first (simple),
then battery, then engine.

Pod Troubleshooting Flowchart — EngiDock:

kubectl get pods -n production
     → Pod STATUS: CrashLoopBackOff / Pending / Error / OOMKilled?

┌─────────────────────────────────────────────────────┐

│ STATUS: Pending                                  │

│ → kubectl describe pod → look at Events section  │

│ → "Insufficient CPU/Memory" → node resource issue │

│ → "No nodes available" → node selector / taint issue│

│ → "Image pull backoff" → wrong image tag or ACR auth│

└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐

│ STATUS: CrashLoopBackOff                         │

│ → kubectl logs <pod> -n production               │

│ → kubectl logs <pod> --previous (for last crash) │

│ → Read error: missing env var? DB connection? Port? │

└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐

│ STATUS: Running but not responding               │

│ → kubectl exec -it <pod> -- /bin/sh (shell access) │

│ → curl localhost:5000/health (test internally)   │

│ → Check readiness probe configuration            │

└─────────────────────────────────────────────────────┘

•••••• Memory Tip — Doctor's Diagnosis: kubectl get pods = taking temperature (quick vital check).

kubectl describe = listening with stethoscope (detailed symptoms). kubectl logs = blood test
results (specific error details). kubectl exec = surgery (going inside to investigate directly).

⚡ Section 11: Rapid Fire — Quick Answer Questions

•••••• Note: These are common quick-answer interview questions. Practice giving crisp, 2-3 sentence

answers for these. Interviewers ask these to test breadth of knowledge.

Question                 Quick Answer

What is the difference   Both are YAML-based CI/CD tools. Azure DevOps Pipelines integrates deeply
between Azure DevOps     with Azure services (Key Vault, Environments, approvals). GitHub Actions is
Pipelines and GitHub     event-driven and marketplace-rich, better for open source. For Azure-heavy
Actions?                 workloads, Azure Pipelines has native integrations; GitHub Actions is great for
                         GitHub-first teams.

What is the difference   System node pools run critical Kubernetes components (kube-system). User
between AKS node pool    node pools run application workloads. You can have multiple user node pools
types?                   with different VM SKUs — e.g., GPU pools for ML workloads, spot pools for
                         batch jobs.

Explain Kubernetes       Namespaces are virtual clusters within a physical cluster. EngiDock uses:
Namespaces. How does     production (live app), staging (pre-prod), monitoring (Prometheus,
EngiDock use them?       Grafana), kube-system (system pods). Resource quotas per namespace
                         prevent one team from consuming all cluster resources.

What is Azure Container  ACR is Azure's private Docker registry. AKS integrates with ACR via managed
Registry (ACR) and how   identity — no password needed. Run az aks update --attach-acr
does AKS pull images     engidockacr --name engidock-aks to grant AKS the AcrPull role. Pods
from it?                 then pull images without any image pull secret.

What is the difference   Liveness probe = "Is the app alive?" — if it fails, Kubernetes restarts the
between Liveness and     container. Readiness probe = "Is the app ready to serve traffic?" — if it fails,
Readiness probes?        Kubernetes removes the pod from the Service's endpoint list (no traffic)
                         without restarting. Use readiness for startup delays; liveness for
                         hung/deadlocked processes.

What is Azure Policy     Azure Policy enforces organizational rules at the subscription/resource group
and how does it help     level. Examples: "All resources must have required tags," "Only certain regions
EngiDock?                allowed," "App Services must use HTTPS only." Non-compliant resources are
                         flagged or blocked. EngiDock uses it to enforce tagging standards and security
                         baselines automatically.

What is the difference   kubectl create = creates a new resource, fails if it already exists (imperative).
between kubectl apply    kubectl apply = creates or updates a resource based on the YAML file
and kubectl create?      (declarative). Always use apply in CI/CD pipelines for idempotency.

What is a Service        A Service Principal is a non-human identity in Azure AD used by applications,
Principal in Azure?      pipelines, and scripts to access Azure resources. Think of it as a "robot user
                         account." It has a client ID, client secret (or certificate), and is granted specific
                         RBAC roles (like Contributor on a resource group). Jenkins and Azure DevOps
                         use Service Principals to authenticate to Azure.

️ Section 12: Architecture Design Questions

   ARCHITECTURE Q

Design the complete CI/CD and infrastructure architecture for EngiDock — from code
commit to production. The app has a Flask backend, React frontend, uses PostgreSQL,
Redis, and needs monitoring.

         ANSWER — Complete Architecture

     This is a common senior-level question. Draw (or describe) the full picture from developer
     laptop to production. Here is the complete architecture:

ENGIDOCK COMPLETE AZURE DEVOPS ARCHITECTURE
══════════════════════════════════════════════════════════════

DEVELOPER WORKSTATION

│ git push feature/course-search

▼

GITHUB REPO (github.com/engidock/platform)

│ PR triggers webhook

▼

AZURE DEVOPS PIPELINE (azure-pipelines.yml)

│

├─ STAGE 1: CI

│  ├─ Python unit tests (pytest)

│  ├─ React build (npm run build)

│  ├─ SonarQube code quality scan

│  └─ Docker build + push to ACR

│

├─ STAGE 2: Deploy to Staging

│  ├─ Deploy to AKS namespace: staging

│  ├─ Run smoke tests

│  └─ Automated performance test (k6)

│

└─ STAGE 3: Deploy to Production [Manual Approval Gate]

   ├─ Deploy to AKS namespace: production

   ├─ Canary → 10% traffic first

   └─ 100% rollout after 30 min if healthy

AZURE KUBERNETES SERVICE (AKS)
   ├─ Flask API pods (3–10 replicas, HPA)
   ├─ React frontend served via NGINX pods
   ├─ Redis cache pod (StatefulSet)
   └─ Ingress (NGINX) → routes /api to Flask, / to React

       SUPPORTING AZURE SERVICES
          ├─ Azure Database for PostgreSQL (Flexible Server)
          ├─ Azure Cache for Redis
          ├─ Azure Container Registry (ACR)
          ├─ Azure Key Vault (secrets)
          └─ Azure Application Insights (monitoring)

       MONITORING STACK
          ├─ App Insights → request traces, exceptions, performance
          ├─ Azure Monitor → infrastructure metrics, alerts
          ├─ Grafana dashboards (connected to Azure Monitor)
          └─ Slack/Teams alerts for P1 incidents

       INFRASTRUCTURE AS CODE
          └─ Bicep templates (stored in /infra folder in Git)
                  └─ Deployed via Pipeline on infra/* branch changes

  •••••• Memory Tip — City Infrastructure: Think of EngiDock's architecture as a city. GitHub = city

   planning office (source of truth). Azure DevOps Pipeline = construction crew. AKS = the city buildings
   (pods). Ingress = city roads and traffic signals. App Insights = the city CCTV system. Key Vault = the city
   vault. Everything connects systematically.

•••••• Interview Success — Final Tips for 3–6 Years

Experience

   ✓ Always Relate to Real Scenarios: Interviewers love it when you say "In my current project,

     we implemented X because Y." Reference EngiDock concepts — real-world context beats
     theoretical answers every time.

   ✓ Use STAR Format for Behavioral Questions: Situation → Task → Action → Result. "Our

     deployment took 45 min (S), I needed to reduce it (T), I parallelized build stages and added
     caching (A), and cut it to 12 min (R)."

   ✓ Admit What You Don't Know, Show How You'd Learn: "I haven't used Azure Durable

     Functions in production, but I understand the orchestrator pattern and would start with the
     official docs and build a PoC" beats a vague wrong answer.

   ✓ Draw Diagrams When Possible: Ask for a whiteboard. Architecture diagrams demonstrate

senior-level thinking. Use the diagram format from this guide — boxes, arrows, annotations.

✓ Cost Awareness Signals Seniority: Mention cost optimization wherever natural — "I used

Spot VMs for Jenkins agents to save 70% cost," "I set up auto-scale with minimum 2 replicas to
avoid over-provisioning." This impresses senior interviewers.

✓ Security is Always Relevant: Bring up security in every technical answer — "I never store

secrets in environment files, I always use Key Vault," "I enforce branch protection policies," "I use
managed identities over service principal passwords where possible."

✓ Know Your Numbers: Interviewers at senior level ask for specifics. Know your cluster size

(how many nodes? what SKU?), your pipeline duration, your p99 response time. Vague answers
like "a few seconds" weaken your credibility.

✓ Prepare Your War Stories: Have 3 "production incident" stories ready — what broke, how

you diagnosed it, what you fixed, and what you changed to prevent recurrence. These stories are
gold in interviews.

•••••• Quick Reference Cheat Sheet

Concept             One-Line Memory       Key Command / Syntax
                    Hook
Azure DevOps                              trigger: branches: include: [main]
Pipeline Trigger    Factory whistle that
Deployment Slots    starts production     az webapp deployment slot swap

AKS HPA             TV channel switch —   kubectl autoscale deployment X --cpu-
                    instant, reversible   percent=70
Cluster Autoscaler
                    Hire more workers     az aks nodepool update --enable-cluster-
                    when queue fills up   autoscaler

                    Build more office
                    floors when teams
                    overflow

Concept              One-Line Memory         Key Command / Syntax
                     Hook

Bicep                ARM JSON's readable     az deployment group create --template-file
                     younger sibling         main.bicep

Ingress              Airport receptionist    kubectl apply -f ingress.yaml
                     routing flights

Rolling Update       Replace car tires one-  kubectl rollout status deployment/X
                     by-one while driving

Rollback             Reverse into the pit    kubectl rollout undo deployment/X
                     stop

ConfigMap            Office whiteboard —     kubectl create configmap X --from-
                     visible to all          literal=KEY=VAL

Secret               Office safe —           kubectl create secret generic X --from-
                     restricted, not         literal=KEY=VAL
                     encrypted

Pod Anti-Affinity    Rival teams cannot      podAntiAffinity: requiredDuringScheduling...
                     share classroom

App Insights KQL     Radiologist's detailed  requests | where duration > 3000 |
                     scan results            summarize...

Jenkins              Hotel key card —        withCredentials([string(credentialsId: 'X',
withCredentials      borrow, use, return     variable: 'Y')])

Azure Key Vault CSI  Bank safe deposit —     kind: SecretProviderClass, provider: azure
                     retrieve when needed

Blue-Green Deploy    Traffic light switch    kubectl patch service X -p '{"spec":
                     between two roads       {"selector":...}}'

•••••• You Are Ready — Go Ace That Interview!

This guide covered 10 core domains across Azure DevOps, AKS, Jenkins, GitHub, Pyth
...
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 77. During a new course launch, EngiDock's AKS cluster saw 10x traffic. The existing nodes ran out of CPU. How does Cluster Autoscaler and HPA work together to handle this?

```text
There are two levels of auto-scaling in AKS — think of it as a two-level hiring process:

  HPA (Horizontal Pod Autoscaler) — scales the number of Pod replicas based on
  CPU/memory metrics. It's the team lead saying "we need more workers on the floor." Works
  within existing nodes.

  Cluster Autoscaler — scales the number of VMs (nodes) in the cluster. It's the facility
  manager saying "we need a bigger office floor." Kicks in when HPA needs more pods but no
  node has capacity.

   EngiDock Traffic Spike — Two-Level Autoscaling:

   NORMAL:

       Node1: [Pod1] [Pod2]
       Node2: [Pod3]

   HPA TRIGGERS (CPU > 70%):
       HPA scales pods from 3 → 8
       Node1: [Pod1][Pod2][Pod4][Pod5]
       Node2: [Pod3][Pod6]
       Node2: FULL — Pod7, Pod8 pending...

   CLUSTER AUTOSCALER TRIGGERS:
       "Pending pods detected, no space!"
       → Provision Node3 from VMSS
       Node3: [Pod7][Pod8] ← new node

   TRAFFIC DROPS:
       HPA scales pods back to 3
       Cluster Autoscaler terminates Node3 (cost saving)

   # HPA for EngiDock API
   apiVersion: autoscaling/v2
   kind: HorizontalPodAutoscaler
   metadata:

      name: engidock-hpa
   spec:

      scaleTargetRef:
          apiVersion: apps/v1
          kind: Deployment
          name: engidock-api

      minReplicas: 3
      maxReplicas: 20
      metrics:

          - type: Resource
             resource:
                name: cpu
                target:
                    type: Utilization
                    averageUtilization: 70

•••••• Memory Tip — Hotel Staff: HPA = "Call in more room service staff." Cluster Autoscaler = "Build a

 new floor in the hotel." Both work together: staff scales first, building expands if staff run out of space.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 78. EngiDock's architecture is being migrated to microservices on AKS. Explain how you would deploy the Flask API as a Kubernetes Deployment with 3 replicas and expose it via a Service.

```text
In Kubernetes, a Deployment is the blueprint that says "I want 3 copies of this container
  always running." Kubernetes is the manager that ensures this — if one copy crashes, it starts
  a new one automatically. A Service is the stable address that load balances traffic across all 3
  copies.

   # engidock-deployment.yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:

       name: engidock-api
       namespace: production
   spec:
       replicas: 3
       selector:

          matchLabels:
             app: engidock-api

       template:
          metadata:
             labels:
                 app: engidock-api
          spec:
             containers:
                 - name: flask-api
                    image: engidock.azurecr.io/engidock-app:v2.1
                    ports:
                       - containerPort: 5000
                    resources:
                       requests:
                           cpu: "250m"
                           memory: "256Mi"
                       limits:
                           cpu: "500m"
                           memory: "512Mi"
                    envFrom:

                       - secretRef:
                              name: engidock-secrets

   ---
   apiVersion: v1
   kind: Service
   metadata:

      name: engidock-api-svc
   spec:

      selector:
          app: engidock-api

      ports:
          - protocol: TCP
             port: 80
             targetPort: 5000

      type: ClusterIP

•••••• Memory Tip — Restaurant Franchise: Deployment = "Open 3 branches of EngiDock restaurant,

 always." Service = the central phone number that routes your call to whichever branch is available.
 replicas: 3 = 3 branches.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 79. EngiDock's Redis cache pod keeps OOMKilling (Out of Memory). How do you diagnose and fix this in Kubernetes?

```text
OOMKill means the container exceeded its memory limit and Kubernetes terminated it. The
     fix is either increasing the limit or finding and fixing the memory leak. Here is the diagnostic
     approach:

      # Step 1: Check pod events and status
      kubectl describe pod redis-pod-xyz -n production
      # Look for: "OOMKilled" in Last State, "Reason: OOMKilled"
      # Step 2: Check current memory usage
      kubectl top pod -n production --containers
      # Shows real-time CPU and memory usage per container
      # Step 3: Check memory limit in deployment
      kubectl get deployment redis-cache -n production -o yaml | grep -A 5 resources
      # Step 4: Fix — increase memory limit in deployment
      kubectl patch deployment redis-cache -n production \

          --type=json \

     -p='[{"op": "replace", "path":
  "/spec/template/spec/containers/0/resources/limits/memory", "value": "512Mi"}]'

  # Or edit directly:
  kubectl edit deployment redis-cache -n production

  # Step 5: Use Vertical Pod Autoscaler (VPA) to auto-recommend resources
  # VPA analyzes historical usage and suggests optimal request/limit values

•••••• Memory Tip — Overcrowded Bus: Kubernetes limits = bus capacity. OOMKill = bus driver throws

off extra passengers when capacity exceeded. Fix: either get a bigger bus (increase limit) or send fewer
passengers (fix the memory leak). kubectl top = counting passengers in real-time.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 80. How do you perform a blue-green deployment for the EngiDock API on Kubernetes without using a dedicated Helm chart or GitOps tool?

```text
Blue-Green deployment means running two identical environments simultaneously — one
  live (Blue = v1), one with new version (Green = v2). Switch traffic by updating the Service
  selector from Blue to Green. Rollback is just switching back the selector.

   Blue-Green Deployment for EngiDock API:
       BEFORE DEPLOYMENT:
       Service (selector: version=blue) → Blue Pods (v1) ← receives traffic
       Green Pods (v2) → deployed but receiving NO traffic
       AFTER TESTING GREEN:
       kubectl patch service engidock-api-svc \
          -p '{"spec":{"selector":{"version":"green"}}}'
       Service (selector: version=green) → Green Pods (v2) ← receives traffic
       Blue Pods (v1) → still running, no traffic (instant rollback available)
       ROLLBACK IF NEEDED:
       kubectl patch service engidock-api-svc \
          -p '{"spec":{"selector":{"version":"blue"}}}'
       ← Traffic switches back to v1 in milliseconds
       CLEANUP (after green is stable):
       kubectl delete deployment engidock-api-blue

•••••• Memory Tip — Traffic Light Switch: Blue Deployment = old road. Green Deployment = new road,

 already built. Service selector = the traffic light. You build the new road (green) without closing the old
 one (blue). Switch the traffic light — instant traffic switch. Keep the old road ready for U-turn.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 81. EngiDock needs to ensure the courses service is never scheduled on the same node as the payments service (for security isolation). How do you achieve this in Kubernetes?

```text
Use Pod Anti-Affinity rules. Anti-affinity tells the Kubernetes scheduler "never put this pod
     on the same node as pods with label X." It's like a corporate policy that says finance and
     engineering teams cannot share the same office floor.

# courses-deployment.yaml — Anti-affinity with payments service
spec:

   template:
      spec:
          affinity:
             podAntiAffinity:
                requiredDuringSchedulingIgnoredDuringExecution:
                   - labelSelector:
                          matchExpressions:
                             - key: app
                                 operator: In
                                 values:
                                    - payments-service
                       topologyKey: kubernetes.io/hostname

# "required" = HARD rule — scheduler will not place courses pod

#  on any node that already runs payments-service pod

# "preferred" = SOFT rule — try to avoid, but allow if no other option

   •••••• Memory Tip — Rival Gangs in School: Pod Anti-Affinity = "Courses gang and Payments gang

    cannot be in the same classroom (node)." requiredDuring = enforced detention rule.
    preferredDuring = polite request that can be overruled.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 82. If the issue persists, check network configurations like CNI plugins.

```text
4. Remove any stale

       sandboxes. Example:
       docker ps -a | grep <sandbox-id> and remove it.

Error 44: Helm Release Stuck in PENDING_INSTALL
Cause:
The Helm release is stuck due to errors during the installation process.
Solution:

   1. Check the Helm release
       status. Example:
       helm status <release-name>

   2. Check the logs of the failing pods.
   3. Roll back the

       release. Example:
       helm rollback <release-name>
   4. Fix the issue in the chart values or templates and try
       reinstalling. Example:
       helm upgrade --install <release-name> <chart-name>

Error 45: Ingress Returning 502 Bad Gateway
Cause:
The ingress is unable to route traffic to the backend service.
Solution:

   1. Check the ingress logs for
       errors. Example:
       kubectl logs <ingress-controller-pod> -n kube-system

   2. Verify the backend service and pod are running and
       accessible. Example:
       kubectl get svc and kubectl get pods

   3. Ensure the backend service's target port matches the pod's
       exposed port.

   4. Test the service manually to ensure it responds.

Error 46: Error: context deadline exceeded
Cause:
This error occurs when a Kubernetes API request times out.
Solution:

   1. Check the API server logs for timeouts.
   2. Increase the timeout for the kubectl

       command. Example:
       kubectl get pods --timeout=60s
   3. Reduce the load on the API server by optimizing requests or scaling
       the master nodes.
   4. Check network connectivity to the API server.

Error 47: Volume Mount Permissions Denied
Cause:
The container lacks permission to access the mounted volume.
Solution:

   1. Verify the volume's permissions on the node.
   2. Update the deployment to specify a security

       context. Example:

       kubectl edit deployment <deployment-name> Add:
securityContext:
 runAsUser: <uid>

     fsGroup: <gid>
       3. Ensure the volume has the correct ownership and permissions.

Error 48: Pods Exceeding Resource Quota
   Cause:

The namespace has a resource quota, and the requested resources exceed it.
   Solution:
       1. Check the resource quota for the
           namespace. Example:
           kubectl get resourcequota -n <namespace>
       2. Adjust the resource requests and limits in the pod's configuration.
       3. Increase the resource quota if
           necessary. Example:
           kubectl edit resourcequota <quota-name> -n <namespace>

Error 49: Cluster Certificate Expired Cause:
The cluster certificates have expired, causing authentication failures.

   Solution:
       1. Verify the expiration date of the
           certificates. Example:
           kubeadm certs check-expiration
       2. Renew the
           certificates. Example:
           kubeadm certs renew all
       3. Restart the control plane components to apply the updated certificates.
       4. Update the kubeconfig file if necessary.

Error 50: HPA Not Responding to Metrics
   Cause:

The Horizontal Pod Autoscaler (HPA) is not scaling due to missing or invalid
   metrics.
   Solution:
       1. Check the HPA description for
           details. Example:
           kubectl describe hpa <hpa-name>
       2. Verify that the metrics server is running and
           accessible. Example:
           kubectl get pods -n kube-system | grep metrics-server
       3. Ensure that the deployment has resource requests defined for CPU
           and memory.
       4. Restart the metrics server if it is not working
           properly. Example:
           kubectl rollout restart deployment metrics-server -n kube-system

Error 51: Pod IP Conflict
   Cause:

Two pods are assigned the same IP due to CNI plugin misconfiguration.
   Solution:
       1. Check the CNI plugin logs.
           Example:
           kubectl logs <cni-plugin-pod-name> -n kube-system
       2. Restart the CNI plugin pods to resolve transient
           issues. Example:
           kubectl rollout restart daemonset <cni-plugin-name> -n kube-system
       3. Verify the pod CIDR configuration and ensure it doesn’t overlap.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 83. Describe the policies to check the rules.

```text
Example:
       kubectl describe networkpolicy <policy-name> -n <namespace>

   3. Update the policy to allow the required traffic.

Error 96: Pods Stuck in Unknown State
Cause:
Node communication with the API server is lost.
Solution:

   1. Verify the node
       status. Example:
       kubectl get nodes

   2. Restart the kubelet service on the affected
       node. Example:
       systemctl restart kubelet

Error 97: PersistentVolume Not Resizing
Cause:
The requested PVC resize is not being applied to the PV.
Solution:

   1. Verify the PVC's
       status. Example:
       kubectl describe pvc <pvc-name>

   2. Ensure the storage class allows volume expansion.
   3. Resize the PV manually if supported by the backend.

Error 98: Ingress Redirect Loop
Cause:
Misconfigured ingress rules cause a loop in traffic redirection.
Solution:

   1. Check the ingress rules for misconfigurations.
       Example:
       kubectl describe ingress <ingress-name>

   2. Ensure that backend services are correctly configured and do not
       redirect traffic unnecessarily.

Error 99: Pod Security Context
Misconfiguration Cause:
The pod fails to start due to invalid security context settings.
Solution:

   1. Check the security context configuration in the pod
       spec. Example:
       kubectl describe pod <pod-name>

   2. Update the security context to valid
       values. Example:

securityContext:
 runAsUser: 1000
 runAsGroup: 1000
 fsGroup: 2000

Error 100: Pods Overloaded Due to Missing
HPA Cause:
Pods experience high load because no Horizontal Pod Autoscaler (HPA) is
configured.
Solution:

   1. Configure an HPA for the
       deployment. Example:
       kubectl autoscale deployment <deployment-name> --cpu-percent=80 --
       min=1 --max=10

   2. Ensure the metrics server is running and resource requests/limits
       are defined for the pods.

                           Conclusion

Kubernetes is a powerful but intricate system, and its flexibility comes with
its own set of challenges. This guide has aimed to equip you with the
knowledge and tools necessary to address 100 of the most common
Kubernetes errors.
Each error has been dissected to uncover its root cause and followed by
practical, step-by-step solutions to resolve the problem efficiently.
By understanding these common pitfalls and learning how to fix them, you can
significantly enhance your troubleshooting skills and confidence in managing
Kubernetes environments. Beyond resolving immediate issues, the insights
provided in this guide encourage the adoption of best practices, such as
monitoring resource usage, automating repetitive tasks, and implementing
proper security measures, which are crucial for long-term success in
Kubernetes operations.
As Kubernetes continues to evolve, so too will the challenges and
opportunities it presents. Staying informed, leveraging community support,
and continuously updating your knowledge base are key to staying ahead in
this dynamic
ecosystem. This guide is a stepping stone, but it’s your curiosity,
experimentation, and willingness to learn that will make you a Kubernetes
expert.
Thank you for taking this journey into Kubernetes problem-solving. May this
guide empower you to build, manage, and scale your applications with greater
confidence and reliability. Remember, every challenge is an opportunity to
grow, and every error resolved brings you one step closer to mastering
Kubernetes.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 84. If the storage backend is unavailable, resolve the issue or recreate the volume.

```text
Error 61: Error: Forbidden when Running kubectl Commands
   Cause:

The user does not have sufficient permissions for the action.
   Solution:
       1. Check the current user’s
           permissions. Example:
           kubectl auth can-i <action> <resource>
       2. Update the Role or ClusterRole to grant the required
           permissions. Example:
           kubectl create clusterrolebinding <binding-name> --clusterrole=<role> --
           user=<user>

Error 62: Node Cannot Join Cluster Cause:
The node is unable to join the cluster due to token expiration or network issues.

   Solution:
       1. Generate a new join
           token. Example:
           kubeadm token create --print-join-command
       2. Ensure the node can reach the control plane node over the
           required ports.

Error 63: API Server High Latency
   Cause:

The API server is under heavy load or resource constraints.
   Solution:

   1. Check API server logs for high latency events.
   2. Increase the resources allocated to the API server.
   3. Reduce the number of requests to the API server by optimizing scripts

       or automation.

Error 64: DaemonSet Pods Not Running on Specific Node
Cause:
The node has taints or insufficient resources.
Solution:

   1. Check the node description for
       taints. Example:
       kubectl describe node <node-name>

   2. Update the DaemonSet tolerations to match the node’s taints.

Error 65: Service Not Forwarding Traffic
Cause:
The service configuration does not correctly route traffic to pods.
Solution:

   1. Verify the service
       configuration. Example:
       kubectl describe svc <service-name>

   2. Check the endpoints to ensure pods are
       registered. Example:
       kubectl get endpoints <service-name>

Error 66: Error: Unauthorized when Accessing API Server
Cause:
The token or credentials used are invalid or expired.
Solution:

   1. Verify the credentials in the kubeconfig file.
   2. Generate a new token if needed and update the configuration.

Error 67: Pod Logs Not Available
Cause:
The pod logs are not accessible due to a runtime or logging issue.
Solution:

   1. Check the runtime logs (e.g., Docker or containerd).
   2. Ensure logging is enabled and the log files are not deleted.

Error 68: Cannot Delete Stuck Pod
Cause:
The pod is stuck in a terminating state due to dependencies.
Solution:

   1. Force delete the
       pod. Example:
       kubectl delete pod <pod-name> --grace-period=0 --force

   2. Check the dependent resources and clean them up if necessary.

Error 69: Pods Restarting Frequently
Cause:
The application or environment is causing frequent pod restarts.
Solution:

   1. Check the pod logs to identify the issue.
   2. Verify resource requests and limits to ensure there is no OOM kill.

Error 70: Cluster Nodes Unreachable

Cause:
Nodes cannot communicate due to network issues.

Solution:

   1. Check node
       status. Example:
       kubectl get nodes

   2. Verify the network configuration and resolve connectivity issues.

Error 71: Pods Stuck in ImagePullBackOff

Cause:
The image pull fails due to incorrect credentials, a missing image, or
connectivity issues.

Solution:

   1. Check the pod's events for
       details. Example:
       kubectl describe pod <pod-name>

   2. Verify the image exists in the container registry.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 85. If using a NodePort or LoadBalancer service, ensure that the

```text
firewall allows traffic on the specified port.
   5. Test the service using a temporary

       pod. Example:
       kubectl run test-pod --image=busybox --rm -it -- /bin/sh
       Use curl to test the service from inside the cluster.

Error 8: Ingress Not Working
Cause:
Ingress is not routing traffic to the backend services.
Solution:

   1. Verify the ingress
       configuration. Example:
       kubectl describe ingress <ingress-name>

   2. Check the ingress controller logs for errors.
   3. Ensure the DNS is pointing to the ingress IP.
   4. Verify that the backend services are correctly configured and accessible.
   5. Restart the ingress controller if necessary.

Error 9: ConfigMap Not Found
Cause:
The ConfigMap referenced in a pod or deployment does not exist.
Solution:

   1. Verify the ConfigMap name in the
       deployment. Example:
       kubectl describe pod <pod-name>

   2. Check the existing
       ConfigMaps. Example:
       kubectl get configmaps

   3. Create the missing
       ConfigMap. Example:
       kubectl create configmap <configmap-name> --from-
       literal=<key>=<value>

   4. Restart the affected deployment to apply the
       changes. Example:
       kubectl rollout restart deployment <deployment-name>

Error 10: Secrets Not Accessible

Cause:
The secret is not accessible to the pod.

Solution:

   1. Verify the secret is created and
       accessible. Example:
       kubectl get secrets

   2. Check if the secret is mounted in the
       pod. Example:
       kubectl describe pod <pod-name>

   3. Update the deployment to mount the
       secret. Example:
       Edit the deployment:
       kubectl edit deployment <deployment-name>
       Add the secret under envFrom or
       volumeMounts.

Error 11: Pod Cannot Access PersistentVolume

Cause:
The PersistentVolume (PV) or PersistentVolumeClaim (PVC) is not properly
bound.

Solution:

   1. Verify the PVC
       status. Example:

kubectl get pvc
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 86. If the namespace still doesn't delete, edit the namespace and remove the finalizers.

```text
Example:
       kubectl edit namespace <namespace-name>

Error 29: Pods Stuck in Init State
Cause:
The init container in the pod is unable to complete.
Solution:

   1. Check the status of the init
       container. Example:
       kubectl describe pod <pod-name>

   2. Verify the init container's command and ensure it is
       completing successfully.

   3. Test the init container command manually.
   4. Adjust the init container's configuration if necessary and redeploy

       the pod.

Error 30: Ingress Shows 404
Cause:
The ingress is not properly routing traffic to the backend service.
Solution:

   1. Check the ingress configuration for routing
       rules. Example:
       kubectl describe ingress <ingress-name>

   2. Verify that the backend service and pods are running and accessible.
   3. Ensure the DNS is correctly pointing to the ingress IP.
   4. Restart the ingress controller if

       required. Example:
       kubectl rollout restart deployment <ingress-controller-name>

Error 31: Invalid Memory/CPU Requests

Cause:
The resource requests or limits specified in the deployment are invalid or
exceed node capacity.

Solution:

   1. Check the pod description to find the invalid resource
       specification. Example:
       kubectl describe pod <pod-name>

   2. Verify the current node
       capacity. Example:
       kubectl describe node <node-name>

   3. Update the deployment to set valid resource requests and
       limits. Example:
       Edit the deployment:
       kubectl edit deployment <deployment-name>
       Ensure resources.requests and resources.limits are set appropriately.

Error 32: Service NodePort Not Accessible

Cause:
A NodePort service is not reachable from outside the cluster.

Solution:

   1. Verify the service
       configuration. Example:
       kubectl get svc <service-name>

   2. Check the firewall rules on the nodes to ensure the NodePort is open.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 87. If using HPA, ensure the metrics server is functioning correctly.

```text
Error 36: Cluster Autoscaler Not Adding Nodes
   Cause:

The cluster autoscaler is not adding nodes despite high resource demand.
   Solution:
       1. Verify the cluster autoscaler
           configuration. Example:
           kubectl get configmap -n kube-system cluster-autoscaler-config
       2. Ensure the autoscaler has the required permissions to scale the cluster.
       3. Check the instance group or node pool limits and increase them
           if necessary.
       4. Review the autoscaler logs for errors.

Error 37: API Server Timeout Cause:
The API server is unable to respond within the expected time, often due to high

   load or networking issues.

Solution:
   1. Check the API server's logs for
       details. Example:
       kubectl logs <apiserver-pod-name> -n kube-system
   2. Verify the API server's resource usage.
   3. Scale the master nodes or increase API server resource limits if the
       load is high.
   4. Optimize API calls to reduce unnecessary load.

Error 38: Pod Cannot Access ConfigMap
Cause:
The ConfigMap referenced in the pod is missing or incorrectly configured.
Solution:

   1. Verify the ConfigMap
       exists. Example:
       kubectl get configmap

   2. Check the pod description to confirm the ConfigMap is
       correctly referenced.
       Example:
       kubectl describe pod <pod-name>
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 88. If resource constraints are an issue, free up resources or scale the cluster.

```text
Error 23: RBAC Permission Denied Error

   Cause:
The user or service account does not have the required RBAC permissions.

   Solution:

       1. Check the current user's
           permissions. Example:
           kubectl auth can-i <action> <resource>

       2. Add or update the RoleBinding or ClusterRoleBinding to grant
           the required permissions.
           Example:
           Create a binding:
           kubectl create rolebinding <name> --role=<role-name> --user=<user-
           name>

       3. Verify the updated permissions.

Error 24: Pod IP Not Reachable

   Cause:
Network issues in the Kubernetes cluster are preventing pod communication.

   Solution:

       1. Verify the pod's IP address
           using: Example:
           kubectl get pods -o wide

       2. Check the network plugin (e.g., Calico, Flannel) to ensure it is
           running. Example:
           kubectl get pods -n kube-system | grep <network-plugin>

       3. Restart the network plugin pods if necessary.

       4. Ensure that the nodes can communicate with each other on the
           required ports.

Error 25: Kubelet Service Not Running
   Cause:

The kubelet service is not running on a node.
   Solution:
       1. Check the status of the kubelet
           service. Example:
           systemctl status kubelet
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 89. If the PVC is in a Pending state, describe it to see the reason.

```text
Example:
       kubectl describe pvc <pvc-name>

   3. Ensure the storage class and volume configuration match the
       PVC request.
       Example:
       Update the storage class or create a matching PV using:
       kubectl apply -f <pv-definition.yaml>

   4. Check the pod's volume configuration and ensure the PVC is
       referenced correctly.

Error 12: Pod Fails Readiness Probe
Cause:
The application is not passing the readiness probe checks.

Solution:

   1. Check the pod events for readiness probe
       failures. Example:
       kubectl describe pod <pod-name>

   2. Review the readiness probe configuration in the
       deployment. Example:
       Edit the deployment:
       kubectl edit deployment <deployment-name>
       Verify the readinessProbe section for correct settings.

   3. Test the readiness endpoint manually to confirm it responds as expected.

   4. Adjust the probe parameters, such as initialDelaySeconds
       and periodSeconds, to match the application's startup time.

Error 13: Node Disk Pressure
Cause:
The node's disk usage exceeds the defined threshold, causing pod evictions.

Solution:

   1. Check the node status.
       Example:
       kubectl get nodes
       kubectl describe node <node-name>
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 90. If using a cloud provider, scale the cluster to add more nodes.

```text
Error 14: Unauthorized Error When Accessing Kubernetes API
Cause:
The client does not have the required permissions to access the Kubernetes
API.
Solution:

   1. Verify the current user's
       permissions. Example:
       kubectl auth can-i <action> <resource>

   2. Update the role or role binding associated with the user or
       service account.
       Example:
       Create or edit a role binding:
       kubectl create rolebinding <binding-name> --clusterrole=<role>
       -- user=<user-name>

   3. Ensure the correct kubeconfig file is being used.

Error 15: HPA (Horizontal Pod Autoscaler) Not Scaling
Cause:
The HPA is not scaling pods as expected.
Solution:

   1. Check the HPA details.
       Example:
       kubectl describe hpa <hpa-name>

   2. Verify the CPU or memory metrics are
       available. Example:
       kubectl top pod

   3. Ensure that resource requests and limits are set in the
       deployment. Example:
       Edit the deployment:
       kubectl edit deployment <deployment-name>
       Add resource requests and limits under
       resources.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 91. If using a local cluster, use a NodePort service instead of a LoadBalancer.

```text
Error 42: Pod Terminated With Exit Code 137
Cause:
The pod was terminated due to an out-of-memory (OOM) error.
Solution:

   1. Check the pod logs to confirm the OOM
       error. Example:
       kubectl logs <pod-name>

   2. Update the deployment to increase the memory requests and
       limits. Example:
       kubectl edit deployment <deployment-name>
       Add or update resources.limits.memory and resources.requests.memory.

   3. Monitor resource usage
       using: Example:
       kubectl top pod

Error 43: Failed to Start Pod Sandbox
Cause:
The container runtime is unable to start the pod sandbox.
Solution:

   1. Check the kubelet logs for sandbox errors.
       Example:
       journalctl -u kubelet

   2. Restart the container runtime on the
       node. Example:
       systemctl restart docker (or containerd depending on the runtime)
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 92. If the issue persists, delete and recreate the pod.

```text
Error 28: Namespace Deletion Stuck
Cause:
The namespace is stuck in a terminating state due to resources that are not
deleted.
Solution:

   1. Check the resources remaining in the
       namespace. Example:
       kubectl get all -n <namespace-name>

   2. Force delete the remaining
       resources. Example:
       kubectl delete <resource-type> <resource-name> -n <namespace-name>
       --grace-period=0 --force
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 93. If the node is unreachable, remove it from the

```text
cluster. Example:
       kubectl delete node <node-name>

Error 20: DaemonSet Not Deploying Pods on All Nodes
Cause:
The DaemonSet is not deploying pods on all nodes due to affinity rules or
insufficient resources.
Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions</sub>

## 94. If there are no matching nodes for affinity/anti-affinity rules, update or remove the rules.

```text
Error 4: Node Not Ready

Cause:
A node is in a NotReady state due to issues like disk pressure, memory
pressure, or network problems.

Solution:

   1. Check the status of the
       nodes. Example:
       kubectl get nodes
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 95. If necessary, reconfigure the CNI plugin with a new CIDR range.

```text
Error 52: Service Account Not Found Cause:
The service account referenced by a pod does not exist.

   Solution:
       1. Verify the service account
           exists. Example:
           kubectl get serviceaccount
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 96. If the storage backend is no longer available, recreate the PV and

```text
PVC with a new backend.

Error 18: ClusterRoleBinding Missing Permissions
Cause:
The ClusterRoleBinding does not have the necessary permissions for the
intended action.

Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 97. Pod to Service Communication

```text
Service is kubernetes resource type that expose our application to outside the cluster. Through
which pod can send the traffic to services.

4 External to Service Communication:
In order to access our application from outside the cluster, external traffic should be allowed to
reach the server within the cluster... This can be achieved using these different types.
a. ClusterIP
b. NodePort
c. LoadBalancer
d. Extername

Each types has its own function and purpose.
Cluster IP - It is the default kubernetes service used for internal communication within the

cluster.
NodePort - It will open a ports on each nodes and traffic will be forwarded to the service
through random port. And I can access the service (Pod) with the node IP + Defined port.
LoadBalancer - It is a type that forwards all external traffic to a service through this type. And I
can access the service (Pod) with the node name only.
External Name - it is a type used to access a service internally that is hosted outside cluster
through DNS CName or A record...

    • LoadBalancer service is not in kubernetes by default, to use it we must create ingress
         network.

Ingress Policy

Ingress exposes HTTP and HTTPS routes from outside the cluster to services within the cluster.
Traffic routing is controlled by rules defined on the Ingress resource.

internet

   |

[ Ingress ]

|     |

[ Services ]

An Ingress may be configured to give Services externally-reachable URLs, load balance traffic,
terminate SSL / TLS, and offer name based virtual hosting.

    • An Ingress controller is responsible for fulfilling the Ingress, usually with a load
         balancer, though it may also configure your edge router or additional frontends to help
         handle the traffic.

    • An Ingress does not expose arbitrary ports or protocols. Exposing services other than
         HTTP and HTTPS to the internet typically uses a service of type Service.Type=NodePort
         or Service.Type=LoadBalancer.

Prerequisites

    • You must have an ingress controller to satisfy an Ingress. Only creating an Ingress
         resource has no effect.

    • You may need to deploy an Ingress controller such as ingress-nginx.

The Ingress Resource

A minimal Ingress resource example:

apiVersion: extensions/v1beta1
kind: Ingress
metadata:

   name: test-ingress
   namespace: critical-space
   annotations:

      nginx.ingress.kubernetes.io/rewrite-target: /
spec:

   rules:
   - http:

         paths:
         - path: /website

             backend:
                serviceName: website-service
                servicePort: 80

Then I make deployment with type LoadBalancer

apiVersion: v1
kind: Service
metadata:

   name: mywebsite
spec:

   ports:
      -
         name: http
         port: 80
         protocol: TCP
         targetPort: 80
         type: LoadBalancer

   selector:

      name: mywebsite

Ingress and egress
The bulk of securing network traffic typically revolves around defining egress and ingress rules.
From the point of view of a Kubernetes pod, ingress is incoming traffic to the pod, and egress is
outgoing traffic from the pod. In Kubernetes network policy, you create ingress and egress
“allow” rules independently (egress, ingress, or both).

Kubernetes NodePort vs LoadBalancer vs Ingress? When should I use
what?

They are all different ways to get external traffic into your cluster
ClusterIP
A ClusterIP service is the default Kubernetes service. It gives you a service inside your cluster that
other apps inside your cluster can access. There is no external access.
The YAML for a ClusterIP service looks like this:
apiVersion: v1
kind: Service
metadata:

   name: my-internal-service
spec:

   selector:
       app: my-app

   type: ClusterIP
   ports:
   - name: http

       port: 80
       targetPort: 80
       protocol: TCP
If you can’t access a ClusterIP service from the internet, Turns out you can access it using the
Kubernetes proxy!

Start the Kubernetes Proxy:
kubectl proxy --port=8080
Now, you can navigate through the Kubernetes API to access this service using this scheme:
http://localhost:8080/api/v1/proxy/namespaces/<NAMESPACE>/services/<SERVICE-
NAME>:<PORT-NAME>/
So to access the service we defined above, you could use the following address:
http://localhost:8080/api/v1/proxy/namespaces/default/services/my-internal-service:http/
When would you use this?
There are a few scenarios where you would use the Kubernetes proxy to access your services.

    • Debugging your services, or connecting to them directly from your laptop for some
         reason

    • Allowing internal traffic, displaying internal dashboards, etc.
Because this method requires you to run kubectl as an authenticated user, you should NOT use
this to expose your service to the internet or use it for production services.

NodePort
A NodePort service is the most primitive way to get external traffic directly to your service.
NodePort, as the name implies, opens a specific port on all the Nodes (the VMs), and any traffic
that is sent to this port is forwarded to the service.

The YAML for a NodePort service looks like this:

apiVersion: v1
kind: Service
metadata:

   name: my-nodeport-service
spec:

   selector:
       app: my-app

   type: NodePort
   ports:
   - name: http

       port: 80
       targetPort: 80
       nodePort: 30036
       protocol: TCP

NodePort service has two differences from a normal “ClusterIP” service.

First, the type is “NodePort.” There is also an additional port called the NodePort that specifies
which port to open on the nodes. If you don’t specify this port, it will pick a random port. Most
of the time you should let Kubernetes choose the port; there are many caveats to what ports are
available for you to use.

When would you use this?

There are many downsides to this method:

    • You can only have one service per port
    • You can only use ports 30000–32767
    • If your Node/VM IP address change, you need to deal with that

For these reasons, I don’t recommend using this method in production to directly expose your
service. If you are running a service that doesn’t have to be always available, or you are very cost
sensitive, this method will work for you. A good example of such an application is a demo app
or something temporary.

LoadBalancer
A LoadBalancer service is the standard way to expose a service to the internet. This will spin up a
Network Load Balancer that will give you a single IP address that will forward all traffic to your
service.

When would you use this?
If you want to directly expose a service, this is the default method. All traffic on the port you
specify will be forwarded to the service. There is no filtering, no routing, etc. This means you can
send almost any kind of traffic to it, like HTTP, TCP, UDP, Websockets, gRPC, or whatever.
The big downside is that each service you expose with a LoadBalancer will get its own IP
address, and you have to pay for a LoadBalancer per exposed service, which can get expensive!

Ingress
Unlike all the above examples, Ingress is actually NOT a type of service. Instead, it sits in front of
multiple services and act as a “smart router” or entry point into your cluster.
You can do a lot of different things with an Ingress, and there are many types of Ingress
controllers that have different capabilities.

The YAML for an Ingress object with a L7 HTTP Load Balancer might look like this:

apiVersion: extensions/v1beta1
kind: Ingress
metadata:

   name: my-ingress
spec:

   backend:
       serviceName: other
       servicePort: 8080

   rules:
   - host: foo.mydomain.com

       http:
          paths:
          - backend:
                  serviceName: foo
                  servicePort: 8080

   - host: mydomain.com
       http:
          paths:
          - path: /bar/*
              backend:
                  serviceName: bar
                  servicePort: 8080

When would you use this?

Ingress is probably the most powerful way to expose your services, but can also be the most
complicated. There are many types of Ingress controllers, from the Google Cloud Load Balancer,
Nginx, Contour, Istio, and more. There are also plugins for Ingress controllers, like the cert-
manager, that can automatically provision SSL certificates for your services.

Ingress is the most useful if you want to expose multiple services under the same IP address,
and these services all use the same L7 protocol (typically HTTP). You only pay for one load
balancer if you are using the native GCP integration, and because Ingress is “smart” you can get
a lot of features out of the box (like SSL, Auth, Routing, etc).

Kubernetes Storage

    • Persistent volume claim (PVC)•
         A Persistent Volume Claim (PVC) is a claim request for some storage space by users.

    • Persistent volume (PV)•
         A Persistent Volume (PV) is a piece of storage in the cluster that has been provisioned by
         an administrator or dynamically provisioned using Storage Classes.
         In simple words, Persistent Volume is a solution to store data of our containers
         permanently even after the pods got deleted.

How it is different from other kubernetes volume types?
Let’s say you have multiple pod running on different nodes and you used hostpath volume type.
Your data written by pod 1 running on worker node 1 will be resides only on worker node 1 and
that cannot be access by pod 2 running on worker node 2. Similarly pod 1 cannot access data
written by pod 2 on worker node 2. Right? Since hostpath is a type that writes data only on your
local node directory. It’s not kind of a shared volume.

Other example is, let’s say you have one pod running on worker node1 and your pod written
some data now on local worker node1.

But Due to some reasons your pod is rescheduled to run on worker node 2, how about your
data written on worker node1? Your pod will be running on worker node 2 now, but your data
won’t be available here on worker node 2 since your data written by pod1 exists only on worker
node1.

So we must have shared volume that should be accessible across all worker nodes only when
pods need it. In this case, persistent volume and persistent volume claim can be used at the
kubernetes cluster level.

But there is a traditional method to have shared volume across worker nodes at operating
system level by mounting some volume through nfs, fc, iscsi on all worker nodes that can share
the same volume. This example is discussed in the previous article.

Before I explain you how to create persistent volume and persistent volume claim, Let me
explain you what is actually happening in persistent volume and how it works?
In a legacy infrastructure environment, when you need additional storage space to your server,
you will reach out to the storage administrator for the space. So there would be a storage
administrator who allocates some storage space from storage device to your server as you
requested. Similarly, in kubernetes. Persistent volume is a resource type through which you can

get your storage space allocated to your kubernetes cluster. Let's say you got some 10G
persistent volume allocated to your kubernetes cluster. Obviously that should be through any
one of the kubernetes volume types. Might be through ISCSI, FC, NFS, or any other cloud
providers. From which you can claim some space you want for your pod using persistent volume
claim. Let's say you want 5 GB for your pod. You can use persistent volume claim to request 5
GB space from your persistent volume. Now you persistent volume will allocates the space you
requested using persistent volume when it is find suitable, now you can use that volume claim in
your deployment.

Let’s see how to create Persistent Volume.
    • Create a yaml file for persistent volume to get the storage space for our kubernetes
         cluster.•
    • Create a yaml file to claim the space using peristent volume claim as per our
         requirement.•
    • Define th
...
```

<sub>Source: Kubernetes/K8_from_scratch-1</sub>

## 98. Pod to Pod communication

```text
As said earlier, each pods will get its own ip address. There are sub types within Pod to Pod
communication, that is.
Intra-node Pod Network - Communication of pods running on a single node.
Inter-node Pod Network - Communication of pods running in different nodes.
On the first case, each pod running on single worker node will have the communication by
default, because all ip address of pods will be different and assigned from your local network.
Since it shares the same host.
On the second case, when you have pod running on multiple worker nodes, communication
between these pods happens through network plugin that will create some route tables. It
forwards the traffic from any pod to any destination pods.
```

<sub>Source: Kubernetes/K8_from_scratch-1</sub>

## 99. What is a Kubernetes Secret? How is it different from a ConfigMap?

```text
✅ANSWER

A Secret stores sensitive data such as passwords, OAuth tokens, SSH keys, and TLS certificates. It is similar
to a ConfigMap but is intended for confidential data.

ConfigMap vs Secret:
    ▸ ConfigMap: plain text, non-sensitive config (feature flags, log levels)
    ▸ Secret: base64-encoded (NOT encrypted), sensitive data (passwords, tokens, certs)

Important: Secrets are base64-ENCODED, NOT ENCRYPTED by default:
    ▸ Anyone with access to kubectl can decode a Secret trivially

                     © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                              Sandhya · Page 29

         ▸ Enable etcd encryption at rest for true Secret encryption
         ▸ Use external secret management: HashiCorp Vault, AWS Secrets Manager, External Secrets

              Operator

Secret types:
    ▸ Opaque — generic user-defined data (most common)
    ▸ kubernetes.io/tls — TLS certificates and keys
    ▸ kubernetes.io/dockerconfigjson — Docker registry credentials
    ▸ kubernetes.io/service-account-token — ServiceAccount tokens

Best practices for Secrets:
    ▸ Enable etcd encryption at rest
    ▸ Use RBAC to restrict who can read Secrets
    ▸ Use External Secrets Operator to sync from AWS/GCP/Vault
    ▸ Never commit Secrets to git — use sealed-secrets or external secret management

•••••• kubectl / YAML

# Create secret:
kubectl create secret generic db-creds \

   --from-literal=password=mysupersecret \
   --from-literal=username=admin

# Base64 is NOT encryption — decode easily:
echo 'bXlzdXBlcnNlY3JldA==' | base64 -d

# Use secret as env var:

# env:

# - name: DB_PASSWORD

# valueFrom:

#       secretKeyRef:

#       name: db-creds

#       key: password

# TLS secret:
kubectl create secret tls myapp-tls \

   --cert=tls.crt --key=tls.key

# Docker registry secret:
kubectl create secret docker-registry regcred \

   --docker-server=my-registry.com \
   --docker-username=admin \
   --docker-password=mypassword

•••••• KEY POINTS                                     •••••• INTERVIEW TIP

    ▸ Secrets are base64-encoded — NOT            The 'base64 is not encryption' point is critical for
         encrypted by default                     security awareness. Say: 'Out of the box, K8s
                                                  Secrets are just base64 — anyone with kubectl can
    ▸ Enable etcd encryption at rest for real     decode them. In production, I use External Secrets
         Secret security                          Operator to pull secrets from AWS Secrets
                                                  Manager at runtime. The actual secret value never
    ▸ External Secrets Operator: sync from        touches git or the K8s manifest — only a reference
         Vault/AWS SM to K8s Secrets              to the secret store does.'

    ▸ RBAC to restrict kubectl get secret access

                       © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                             Sandhya · Page 30
```

<sub>Source: 300 aws questions; Azure/Azure_Devops_Interview_Guide; Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; Kubernetes/kubenetts q; Kubernetes/kubernetsinterview</sub>

## 100. How do you troubleshoot a pod that is Running but the application is not

```text
responding?

✅ANSWER

             © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                   Sandhya · Page 51

Container shows Running but app returns errors or is unreachable. Systematic investigation at multiple
layers:

Phase 1 — Verify the problem:
    ▸ kubectl exec -it <pod> -- curl localhost:8080/health → test from INSIDE the pod
    ▸ If works inside but not from outside → Service/network issue
    ▸ If fails inside → application issue

Phase 2 — Check resource usage:
    ▸ kubectl top pod <pod> → CPU/memory usage
    ▸ Memory at limit = OOM pressure. CPU throttled = slow responses.

Phase 3 — Read the logs:
    ▸ kubectl logs <pod> --tail=100 → recent logs
    ▸ kubectl logs <pod> -f → follow live
    ▸ Look for: exceptions, connection errors, out of memory, deadlock messages

Phase 4 — Check readiness probe:
    ▸ kubectl describe pod → Events showing readiness probe failures
    ▸ If readiness failing, pod removed from Service endpoints → no traffic routing

Phase 5 — Check Service endpoints:
    ▸ kubectl get endpoints <service-name> → are pod IPs listed?
    ▸ Empty endpoints = no ready pods matching selector

Phase 6 — Check network connectivity:
    ▸ kubectl exec -it <pod> -- env | grep DB_HOST → correct connection config?
    ▸ kubectl exec -it <pod> -- curl http://db-service:5432 → can reach dependencies?

•••••• kubectl / YAML
# Test from inside pod:
kubectl exec -it <pod> -- curl localhost:8080/health

# Check Service endpoints:
kubectl get endpoints myapp-service
# NO endpoints = no ready pods

# Check resource usage:
kubectl top pod <pod>

# Follow logs:
kubectl logs <pod> -f

# Check Service selector matches pod labels:
kubectl describe service myapp-service
kubectl get pods --show-labels

# Full network test:
kubectl exec -it <pod> -- wget -qO- http://db-service:5432

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 52

    •••••• KEY POINTS                                      •••••• INTERVIEW TIP

        ▸ Test from INSIDE pod first: exec + curl      The endpoints check is the most commonly missed
            localhost                                  step. Say: 'The fastest diagnosis for Service routing
                                                       issues is kubectl get endpoints <service-name>. If
        ▸ kubectl get endpoints — empty = no ready     it shows no addresses, no pods are passing
            pods in Service                            readiness checks. If addresses are there but traffic
                                                       fails, it's a network or application problem. This
        ▸ kubectl top pods — resource exhaustion       single command narrows down 80% of Service
            causes silent failures                     connectivity issues.'

        ▸ kubectl describe pod Events — readiness
            probe failures remove pod from LB
```

<sub>Source: Kubernetes/K8s_1</sub>

## 101. What are resource requests and limits in Kubernetes? Why do they matter?

```text
✅ANSWER
   Resource requests and limits are how you tell Kubernetes how much CPU and memory a container needs
   and is allowed to use.

   REQUESTS — what the container is GUARANTEED:
       ▸ Used by the Scheduler to find a node with sufficient available resources
       ▸ The node must have at least this much CPU/memory available for the pod to be scheduled
       ▸ The container is guaranteed this much — it will never have less

   LIMITS — the MAXIMUM the container can use:
       ▸ Container cannot exceed this amount
       ▸ CPU limit: container is throttled (slowed down) if it exceeds the CPU limit
       ▸ Memory limit: if container exceeds memory limit, it is OOMKilled (killed immediately)

   What happens without limits:
       ▸ A runaway container can consume all node resources, evicting other pods (noisy neighbor problem)
       ▸ Node becomes unstable — kubelet starts evicting pods to reclaim memory

   QoS Classes (determined by requests/limits):
       ▸ Guaranteed — requests == limits. Highest priority. Never evicted first.

                                             © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                          Sandhya · Page 17

         ▸ Burstable — requests < limits. Medium priority.
         ▸ BestEffort — no requests or limits. Lowest priority. First to be evicted.

•••••• kubectl / YAML

# Pod resource spec:

# resources:

# requests:

#  memory: '128Mi'

#  cpu: '250m'          # 250 millicores = 0.25 CPU

# limits:

#  memory: '512Mi'

#  cpu: '1000m' # 1000 millicores = 1 CPU

# View resource usage:
kubectl top pods
kubectl top nodes

# Check for OOMKilled containers:
kubectl describe pod <pod-name>
# Look for: 'OOMKilled' in Last State section

# 250m = 0.25 CPU core. 1000m = 1 full core.

•••••• KEY POINTS                                       •••••• INTERVIEW TIP

    ▸ Requests = scheduling guarantee. Limits =     OOMKill is a very common production issue. Say:
         hard maximum.                              'I've debugged OOMKill situations by running
                                                    kubectl describe pod — the Last State shows
    ▸ CPU over limit = throttled. Memory over       OOMKilled with exit code 137. The fix is either
         limit = OOMKilled.                         increasing the memory limit or finding the
                                                    memory leak in the application. I always monitor
    ▸ No limits = BestEffort QoS — first evicted    memory usage with kubectl top pods to right-size
         under pressure                             limits.'

    ▸ Always set requests and limits in production
         workloads

                      © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                     Sandhya · Page 18

 03 Networking & Services

                Q14–Q19 · ClusterIP, NodePort, LoadBalancer, Ingress, DNS, NetworkPolicy
```

<sub>Source: 300 aws questions; Kubernetes/K8s_1; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 102. What are the most important kubectl commands every DevOps engineer Medium must know?

```text
✅ANSWER
   Essential kubectl command categories:

   CLUSTER OVERVIEW:
       ▸ kubectl get nodes -o wide — all nodes with IPs and roles
       ▸ kubectl cluster-info — API server and CoreDNS endpoints
       ▸ kubectl get all --all-namespaces — everything in all namespaces

   DEBUGGING (most used daily):
       ▸ kubectl describe pod <name> — full pod details, events, probe status
       ▸ kubectl logs <pod> --previous — logs from crashed container
       ▸ kubectl exec -it <pod> -- bash — shell into running container
       ▸ kubectl top pods / kubectl top nodes — resource usage
       ▸ kubectl get events --sort-by=.lastTimestamp — time-ordered cluster events

   DEPLOYMENTS:
       ▸ kubectl rollout status deployment/<name> — watch rollout progress
       ▸ kubectl rollout history deployment/<name> — see revision history
       ▸ kubectl rollout undo deployment/<name> — instant rollback
       ▸ kubectl scale deployment/<name> --replicas=5 — manual scaling

   COPYING & EDITING:
       ▸ kubectl cp <pod>:/path/file ./local — copy file from pod
       ▸ kubectl edit deployment/<name> — live edit (not recommended in prod)

   PORT FORWARDING (debugging without exposing services):
       ▸ kubectl port-forward pod/<name> 8080:80 — forward local port to pod
       ▸ kubectl port-forward svc/<name> 8080:80 — forward to service

  •••••• kubectl / YAML
  # Power aliases:
  alias k=kubectl

                                             © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                              Sandhya · Page 53

    alias kgp='kubectl get pods'
    alias kgs='kubectl get svc'
    alias kdp='kubectl describe pod'

# Port forward to debug without exposure:
kubectl port-forward pod/myapp-abc123 8080:3000
kubectl port-forward svc/myapp-service 8080:80

# Watch resources in real-time:
kubectl get pods -w

# Get pod YAML (clean output):
kubectl get pod <name> -o yaml

# Quick log tail for multiple pods:
kubectl logs -l app=myapp --tail=50

# Delete stuck pods:
kubectl delete pod <name> --force --grace-period=0

# Dry run (test without applying):
kubectl apply -f manifest.yaml --dry-run=client

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ kubectl describe and logs = first two            Show power-user knowledge: 'I use kubectl with
         commands for ANY issue                        aliases in production — k=kubectl, kgp=kubectl
                                                       get pods, kdp=kubectl describe pod. I also use
    ▸ --previous flag for CrashLoopBackOff logs        kubectl stern (multi-pod log tailing), kubectl neat
    ▸ port-forward for secure local access to any      (clean YAML output), and k9s (terminal UI). These
                                                       tools 10x my debugging speed compared to raw
         pod/service                                   kubectl.'
    ▸ kubectl get events --sort-by is underrated —

         shows cluster history
```

<sub>Source: Kubernetes/K8s_1</sub>

## 103. What is a VerticalPodAutoscaler (VPA)? How does it differ from HPA?

```text
© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                 Sandhya · Page 37

✅ANSWER

A Vertical Pod Autoscaler (VPA) automatically adjusts the CPU and memory requests and limits of pods
based on their actual usage. While HPA scales OUT (more pods), VPA scales UP (bigger pods).

VPA vs HPA:
    ▸ HPA: scales number of replicas horizontally (2 pods → 10 pods)
    ▸ VPA: adjusts resource requests/limits vertically (256Mi → 512Mi memory)

VPA modes:
    ▸ Off — only provides recommendations, does not apply changes
    ▸ Initial — sets resources only when pods are first created, does not change running pods
    ▸ Auto — automatically applies recommendations. Note: requires pod restart (current limitation)
    ▸ Recreate — evicts pods when resource change is needed, allows new pods with updated resources

VPA use cases:
    ▸ Right-sizing containers when you don't know the correct resource requests initially
    ▸ Stateful workloads that are hard to scale horizontally (databases, Kafka brokers)
    ▸ Workloads with variable resource needs throughout the day

Important limitation: VPA cannot currently update running pod resources in-place — it evicts and recreates
pods. HPA + VPA can conflict — use carefully.

•••••• kubectl / YAML

# VPA YAML:

# kind: VerticalPodAutoscaler

# spec:

# targetRef:

#  apiVersion: apps/v1

#  kind: Deployment

#  name: myapp

# updatePolicy:

#  updateMode: 'Off' # recommendation only

# Get VPA recommendations:

kubectl describe vpa myapp-vpa

# Look for:

# Recommendation:

# Container Recommendations:

# - Target:

#        cpu: 150m

#        memory: 400Mi

# Install VPA:
# kubectl apply -f https://github.com/kubernetes/autoscaler/tree/master/vertical-
pod-autoscaler

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ VPA = scale UP (bigger). HPA = scale OUT         Show nuanced understanding: 'I use VPA in
         (more pods).                                  recommendation mode first to understand actual
                                                       resource usage before setting limits. After a week
    ▸ VPA requires pod restart to apply resource       of data, VPA tells me the app consistently needs
         changes (current limitation)

                    © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                     Sandhya · Page 38

        ▸ VPA 'Off' mode = recommendations only —      400Mi memory but I allocated 256Mi. I update
            great for right-sizing analysis            the Deployment manually based on VPA
                                                       recommendations. I avoid VPA Auto mode in
        ▸ KEDA is often preferred over HPA for event-  production because the pod evictions are
            driven scaling                             disruptive.'
```

<sub>Source: Kubernetes/K8s_1</sub>

## 104. What is a Deployment in Kubernetes? How is it different from a ReplicaSet?

```text
✅ANSWER
   A Deployment is the standard way to run stateless applications in Kubernetes. It provides declarative
   updates, rolling upgrades, and rollback capabilities.

   REPLICASET:
       ▸ Ensures a specified number of identical pod replicas are running at all times
       ▸ If a pod dies, ReplicaSet creates a replacement
       ▸ Does NOT provide update strategy or rollback — it only maintains pod count
       ▸ Identified by a label selector — owns all pods matching its selector

   DEPLOYMENT (manages ReplicaSets):
       ▸ Manages ReplicaSets — creates a new ReplicaSet for each version change
       ▸ Provides rolling update strategy — gradually replaces old pods with new
       ▸ Provides rollback — keep history of previous ReplicaSets for instant rollback
       ▸ Provides pause and resume — pause rollout, fix issues, resume

   Relationship: Deployment → ReplicaSet → Pods
   When you update a Deployment image, it creates a NEW ReplicaSet (v2) and scales it up while scaling
   down the OLD ReplicaSet (v1). Both exist temporarily during the rollout. After completion, old ReplicaSet
   stays (for rollback) but with 0 replicas.

   Best practice: ALWAYS use Deployments for stateless apps. Never create ReplicaSets or Pods directly.

  •••••• kubectl / YAML
  # Create a deployment:
  kubectl create deployment myapp --image=myapp:v1 --replicas=3

  # Update image (triggers rolling update):
  kubectl set image deployment/myapp myapp=myapp:v2

                                             © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                 Sandhya · Page 11

# Check rollout status:
kubectl rollout status deployment/myapp

# View rollout history:
kubectl rollout history deployment/myapp

# Rollback to previous version:
kubectl rollout undo deployment/myapp

# Rollback to specific revision:
kubectl rollout undo deployment/myapp --to-revision=2

# See ReplicaSets created by deployment:
kubectl get replicasets -l app=myapp

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ Deployment manages ReplicaSets.                  Show the relationship chain: 'Deployment →
         ReplicaSet manages Pods.                      creates ReplicaSet → creates Pods. During a rolling
                                                       update, you temporarily have two ReplicaSets —
    ▸ Deployment = ReplicaSet + update strategy        old one scaling down, new one scaling up. That's
         + rollback history                            how zero-downtime deployment works.' Then
                                                       mention rollback: 'kubectl rollout undo
    ▸ Never create ReplicaSets directly — use          deployment/myapp instantly switches back to the
         Deployments                                   previous ReplicaSet.'

    ▸ Old ReplicaSets kept for rollback (controlled
         by revisionHistoryLimit)
```

<sub>Source: 300 devops ; Kubernetes/K8s_1; Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; devops over all/300+ Devops scenario</sub>

## 105. What are Taints and Tolerations? How do they control pod scheduling?

```text
✅ANSWER

Taints and Tolerations work together to ensure pods are NOT scheduled on inappropriate nodes. They are
the opposite of Node Affinity (which attracts pods to nodes).

TAINTS — applied to NODES:
    ▸ A taint marks a node as having a special property that most pods should avoid
    ▸ Format: key=value:effect
    ▸ Three effects:
         – NoSchedule — pods without matching toleration will NOT be scheduled on this node
         – PreferNoSchedule — K8s tries to avoid scheduling, but may if no other option
         – NoExecute — existing pods without toleration are EVICTED; new pods not scheduled

TOLERATIONS — applied to PODS:
    ▸ A toleration says the pod CAN be scheduled on a tainted node
    ▸ Toleration must match the taint key, value, and effect
    ▸ Toleration does NOT guarantee scheduling — it just allows it

Real-world use cases:
    ▸ Control plane nodes — tainted NoSchedule so user workloads don't run on master
    ▸ GPU nodes — tainted so only ML workloads (with GPU tolerations) run there
    ▸ Dedicated nodes — tainted for specific teams or environments
    ▸ Node failure — NoExecute taint automatically added to failed nodes to evict pods

•••••• kubectl / YAML
# Taint a node (only GPU workloads allowed):
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule

# Remove a taint:
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule-

# View node taints:
kubectl describe node gpu-node-1 | grep Taints

# Toleration in pod spec:
# tolerations:
# - key: 'gpu'
# operator: 'Equal'
# value: 'true'
# effect: 'NoSchedule'

# Control plane taint (added by kubeadm):
# node-role.kubernetes.io/control-plane:NoSchedule

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 25

    •••••• KEY POINTS                                      •••••• INTERVIEW TIP

        ▸ Taint on node = repel pods. Toleration on    Combine with affinity: 'Taints/tolerations say what
            pod = allow on tainted node.               pods CAN run on a node. Node Affinity says what
                                                       pods WANT to run on a node. I use both together:
        ▸ NoSchedule = won't schedule. NoExecute =     taint GPU nodes so only ML pods can run there
            evicts existing pods.                      (toleration), then use Node Affinity to ensure ML
                                                       pods PREFER to run on GPU nodes (attraction).'
        ▸ Control plane has taint:NoSchedule by
            default

        ▸ Toleration allows scheduling — doesn't
            guarantee it (use Node Affinity for that)

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                 Sandhya · Page 26

 04 Storage in Kubernetes

                Q20–Q24 · PersistentVolumes, PVCs, StorageClass, ConfigMaps, Secrets
```

<sub>Source: 100devopsinterview; Kubernetes/K8s_1; Kubernetes/Kubernetes_1; Kubernetes/ScenarioBased-K8s; Kubernetes/kubernets interview; Kubernetes/kubernets_interview; devops interview1; devops over all/Ace Your DevOps Interview</sub>

## 106. How does Kubernetes authentication and authorization work?

```text
✅ANSWER

Kubernetes uses a multi-stage security pipeline: Authentication → Authorization (RBAC) → Admission
Control. Every API request passes through all three.

STAGE 1 — AUTHENTICATION (Who are you?):
    ▸ Client certificates (X.509) — used by kubectl, kubeadm, system components
    ▸ Bearer tokens — ServiceAccount tokens, OIDC tokens
    ▸ OIDC (OpenID Connect) — integrate with SSO (Okta, Google, Azure AD, GitHub)
    ▸ Webhook token authentication — custom external auth service

STAGE 2 — AUTHORIZATION (What can you do?) — RBAC:
    ▸ Once authenticated, request is checked against RBAC policies
    ▸ If no RBAC policy allows the action → 403 Forbidden
    ▸ Modes: RBAC (standard), ABAC (deprecated), Node authorization

STAGE 3 — ADMISSION CONTROL (Should this be allowed?):
    ▸ Validates and mutates resources before persisting to etcd
    ▸ Built-in: ResourceQuota, LimitRanger, NamespaceLifecycle, PodSecurity
    ▸ Custom: ValidatingWebhook, MutatingWebhook (OPA Gatekeeper, Kyverno)

Flow: kubectl → API Server (TLS) → Authentication → RBAC → Admission → etcd

•••••• kubectl / YAML
# Check current user/context:
kubectl config current-context
kubectl config view

# Test permissions:
kubectl auth can-i create pods
kubectl auth can-i get secrets -n production --as=jane
kubectl auth can-i '*' '*' # check if cluster-admin

# View OIDC configuration:
kubectl get configmap -n kube-system oidc-config

# Check admission controllers:
kubectl describe pod kube-apiserver-master -n kube-system | grep admission

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ Three stages: Authentication → RBAC              Show enterprise knowledge: 'In production, I
         Authorization → Admission Control             integrate K8s with our corporate identity provider
                                                       via OIDC. Engineers authenticate with their SSO
    ▸ OIDC integrates with corporate SSO (Okta,        credentials — no managing separate K8s users.
         Azure AD)                                     RBAC maps SSO groups to ClusterRoles. OPA
                                                       Gatekeeper as a ValidatingWebhook enforces
    ▸ Admission webhooks enable custom policy
         enforcement (OPA, Kyverno)

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 46

        ▸ All API traffic encrypted with TLS — no      policies like no privileged containers and required
            plaintext access                           resource limits — policy-as-code.'

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                         Sandhya · Page 47

 07 Real-World & Troubleshooting

                Q35–Q40 · CrashLoopBackOff, Pending pods, OOMKill, debugging, kubectl tips
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 107. How do you perform a blue-green or canary deployment in Kubernetes?

```text
✅ANSWER

Kubernetes supports advanced deployment patterns beyond rolling updates. Blue-green and canary
deployments give you more control over traffic shifting.

BLUE-GREEN DEPLOYMENT:
    ▸ Run two complete environments: Blue (current) and Green (new version)
    ▸ Both are running simultaneously
    ▸ Switch traffic from Blue to Green instantly by updating Service selector
    ▸ Zero-downtime cutover. Instant rollback by switching selector back.
    ▸ Requires 2x resources (both environments running)

Implementation: Two Deployments (myapp-blue, myapp-green). Service selector switches between them.

CANARY DEPLOYMENT:

                      © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                               Sandhya · Page 36

         ▸ Release new version to a SMALL subset of users first (e.g., 10%)
         ▸ Monitor for errors, latency, business metrics
         ▸ If healthy, gradually increase traffic to new version
         ▸ If problems, rollback affects only the small canary percentage

Implementation options:
    ▸ Kubernetes-native: run 1 canary pod alongside 9 stable pods (1/10 = 10% traffic via Service)
    ▸ Ingress-based: NGINX Ingress canary annotations for precise traffic splitting
    ▸ Argo Rollouts: sophisticated progressive delivery with analysis
    ▸ Istio: precise traffic splitting using VirtualService weight rules

•••••• kubectl / YAML

# Blue-Green via Service selector:
# Service selector points to blue:
# selector:
# app: myapp
# version: blue # switch to 'green' for cutover

# NGINX Ingress Canary (10% to new version):

# apiVersion: networking.k8s.io/v1

# kind: Ingress

# metadata:

# annotations:

#  nginx.ingress.kubernetes.io/canary: 'true'

#  nginx.ingress.kubernetes.io/canary-weight: '10'

# Canary with Argo Rollouts:

# kind: Rollout

# spec:

# strategy:

#  canary:

#        steps:

#        - setWeight: 20 # 20% traffic to new version

#        - pause: {duration: 10m}

#        - setWeight: 80

#        - pause: {duration: 10m}

•••••• KEY POINTS                                         •••••• INTERVIEW TIP

    ▸ Blue-green: instant cutover via selector        Show tool knowledge: 'For canary deployments at
         change. 2x resource cost.                    scale, I use Argo Rollouts. It integrates with
                                                      Prometheus to automatically promote or rollback
    ▸ Canary: gradual traffic shift to new version.   based on error rate metrics — if error rate
         Safer for risky changes.                     exceeds 5% in the canary, it auto-rolls back
                                                      without human intervention. This is what GitOps-
    ▸ Ingress annotations enable % traffic split for  based progressive delivery looks like in practice.'
         canary

    ▸ Argo Rollouts and Istio for enterprise-grade
         progressive delivery
```

<sub>Source: Kubernetes/K8s_1</sub>

## 108. What is a PersistentVolume (PV), PersistentVolumeClaim (PVC), and Medium StorageClass?

```text
✅ANSWER
Kubernetes separates storage provisioning (PV) from storage consumption (PVC) for clean abstraction.

PERSISTENTVOLUME (PV) — the actual storage resource:
    ▸ Represents a piece of actual storage (AWS EBS, GCP disk, NFS, local disk)
    ▸ Created by cluster admin (static provisioning) or dynamically by StorageClass
    ▸ Has properties: capacity, accessModes, reclaim policy, storage class
    ▸ Cluster-scoped (not namespace-specific)

PERSISTENTVOLUMECLAIM (PVC) — request for storage:
    ▸ Created by application developers — requests specific amount and type of storage
    ▸ K8s finds (or creates) a matching PV and binds them
    ▸ Namespace-scoped
    ▸ Pod mounts the PVC, not the PV directly

STORAGECLASS — dynamic provisioning:
    ▸ Defines the type of storage and how to provision it automatically
    ▸ When PVC references a StorageClass, K8s automatically creates a PV on demand
    ▸ Examples: aws-ebs (gp2/gp3), gcp-pd (standard/ssd), azure-disk
    ▸ Eliminates manual PV creation — cloud storage is provisioned automatically

Access Modes:
    ▸ ReadWriteOnce (RWO) — one node can read/write (most cloud block storage)
    ▸ ReadOnlyMany (ROX) — many nodes can read
    ▸ ReadWriteMany (RWX) — many nodes can read/write (NFS, EFS)

•••••• kubectl / YAML

# StorageClass (AWS EBS):
# kind: StorageClass
# provisioner: ebs.csi.aws.com
# parameters:
# type: gp3

# PVC requesting 20Gi:

# kind: PersistentVolumeClaim

# spec:

# storageClassName: gp3

# accessModes: [ReadWriteOnce]

# resources:

#  requests:

              © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 27

#  storage: 20Gi                                       •••••• INTERVIEW TIP
                                                       Dynamic provisioning is the real-world approach.
# Pod using the PVC:                                   Say: 'In production, I never create PVs manually. I
                                                       define StorageClasses for different storage tiers
# volumes:                                             (fast SSD, standard HDD). When developers create
                                                       PVCs, K8s automatically provisions the right cloud
# - name: data                                         storage. It's storage-as-code — declarative and
                                                       automated.'
# persistentVolumeClaim:

#  claimName: my-pvc

# Check PVC binding:
kubectl get pvc
kubectl describe pvc my-pvc

•••••• KEY POINTS

    ▸ PV = actual storage. PVC = request.
         StorageClass = dynamic provisioner.

    ▸ StorageClass auto-creates PV when PVC is
         created (dynamic provisioning)

    ▸ RWO = one node. RWX = many nodes. Cloud
         block storage = RWO only.

    ▸ PVC binds to PV — pod mounts PVC not PV
         directly
```

<sub>Source: Kubernetes/K8s_1</sub>

## 109. What are Kubernetes resource quotas and LimitRanges? How do they Medium enforce governance?

```text
✅ANSWER

ResourceQuota and LimitRange are admission controllers that enforce resource governance at the
namespace level, preventing any single team or application from consuming all cluster resources.

RESOURCEQUOTA — limits total resources for a namespace:
    ▸ Sets maximum total CPU, memory, pods, services, PVCs across ALL objects in the namespace
    ▸ Prevents one team's namespace from consuming all cluster capacity
    ▸ If a new object would exceed the quota, API Server rejects it

LIMITRANGE — sets default and max/min per pod/container:
    ▸ Sets default requests/limits for containers that don't specify them
    ▸ Sets minimum and maximum allowed requests/limits per container
    ▸ Prevents running containers with no limits (noisy neighbor)
    ▸ Prevents requesting more resources than a node can provide

Why both are needed:
    ▸ ResourceQuota: prevents total namespace overconsumption
    ▸ LimitRange: ensures every container has appropriate resource boundaries
    ▸ Without LimitRange, containers without resource specs consume cluster capacity with no bounds

•••••• kubectl / YAML

# ResourceQuota:

# kind: ResourceQuota

# metadata:

# namespace: team-a

# spec:

# hard:

#  requests.cpu: '10'

#  requests.memory: 20Gi

#  limits.cpu: '20'

#  limits.memory: 40Gi

#  pods: '50'

#  services: '10'

# LimitRange (default + max per container):

# kind: LimitRange

# spec:

# limits:

# - type: Container

#  default:

                    © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                    Sandhya · Page 39

#  cpu: 500m

#  memory: 256Mi

#  max:

#  cpu: '2'

#  memory: 4Gi

kubectl describe resourcequota -n team-a

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ ResourceQuota = total namespace limits.          Frame this as multi-team governance: 'In our
         LimitRange = per-pod limits.                  multi-tenant cluster, each team gets a namespace
                                                       with a ResourceQuota — team-a gets 10 CPU,
    ▸ LimitRange sets defaults for containers with     20Gi memory max. A LimitRange ensures no single
         no resource specs                             container requests more than 2 CPU or 4Gi.
                                                       Without these, one team could starve all others.
    ▸ API Server rejects objects that would exceed     Quotas are infrastructure governance-as-code.'
         ResourceQuota

    ▸ Use both in multi-tenant clusters to prevent
         noisy neighbor issues

                © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                             Sandhya · Page 40

06  Security & RBAC

    Q30–Q34 · Namespaces, Roles, ClusterRoles, ServiceAccounts, SecurityContext, RBAC
```

<sub>Source: Kubernetes/K8s_1</sub>

## 110. What is the difference between a Liveness Probe, Readiness Probe, and

```text
Startup Probe?

✅ANSWER

Kubernetes uses probes to determine the health of containers. Getting probes right is critical for
production reliability.

LIVENESS PROBE — Is the container alive?
    ▸ Checks if the container is running correctly
    ▸ If liveness probe FAILS: K8s kills the container and restarts it (based on restartPolicy)
    ▸ Use for: detecting deadlocks, infinite loops, corrupted state the app can't recover from
    ▸ Example: HTTP GET /health returns 200, or TCP port is open

READINESS PROBE — Is the container ready to serve traffic?
    ▸ Checks if the container is ready to accept requests
    ▸ If readiness probe FAILS: pod is removed from Service endpoints (no traffic sent to it)
    ▸ Container is NOT killed — it just stops receiving traffic until it recovers
    ▸ Use for: app startup time, dependency checks, temporary overload
    ▸ Example: check DB connection is established before accepting requests

STARTUP PROBE — Has the container started yet?
    ▸ Introduced to handle slow-starting containers
    ▸ While startup probe is running, liveness and readiness probes are DISABLED
    ▸ If startup probe fails after failureThreshold: container is killed
    ▸ Use for: legacy apps that take long to initialize (Java apps, heavy ML models)

Key difference: Readiness failure = stop traffic (pod stays). Liveness failure = kill and restart (pod restarts).

•••••• kubectl / YAML

# Pod spec with all three probes:

# livenessProbe:

# httpGet:

#  path: /health

#  port: 8080

# initialDelaySeconds: 30

# periodSeconds: 10

                   © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide     Sandhya · Page 16

    # failureThreshold: 3

# readinessProbe:

# httpGet:

#  path: /ready

#  port: 8080

# initialDelaySeconds: 5

# periodSeconds: 5

# startupProbe:

# httpGet:

#  path: /health

#  port: 8080

# failureThreshold: 30    # 30 * 10s = 5 min max startup

# periodSeconds: 10

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ Liveness failure → container RESTART             The readiness vs liveness distinction is the classic
    ▸ Readiness failure → removed from Service         interview test. Say: 'I use readiness probes for the
                                                       warm-up period — my Java app takes 30 seconds
         endpoints, NOT restarted                      to start. Without a readiness probe, K8s sends
    ▸ Startup probe → disables liveness/readiness      traffic immediately and users get errors. With
                                                       readiness probe, traffic only arrives after /health
         until app starts                              returns 200. I use liveness for detecting stuck
    ▸ Always set initialDelaySeconds to avoid false    states that only a restart can fix.'

         failures during startup
```

<sub>Source: 100devopsinterview; Kubernetes/K8s_1</sub>

## 111. How do you share storage between multiple pods in Kubernetes?

```text
✅ANSWER

Sharing storage between multiple pods in Kubernetes depends on the access mode of the volume and the
storage backend used.

AccessMode determines sharing capability:
    ▸ ReadWriteOnce (RWO) — ONE node can mount read-write. Multiple pods on the SAME node can
         share it.
    ▸ ReadOnlyMany (ROX) — MANY nodes can mount read-only. All pods get the same data.
    ▸ ReadWriteMany (RWX) — MANY nodes can mount read-write. True multi-pod, multi-node sharing.

Storage backends that support RWX:
    ▸ AWS EFS (Elastic File System) — NFS-based, RWX support
    ▸ Azure Files — NFS/SMB, RWX support
    ▸ GCP Filestore — NFS, RWX support
    ▸ NFS server — on-premise or self-managed
    ▸ CephFS — distributed file system

AWS EBS, Azure Disk, GCP PD — ONLY support RWO. Cannot share between multiple nodes.

Pattern for read-only sharing:
    ▸ Use ReadOnlyMany — one pod writes to the volume (or pre-populate), many pods read from it
    ▸ Common for shared config files, static content, ML model files

•••••• kubectl / YAML

# PVC with ReadWriteMany (needs EFS/NFS backend):

# kind: PersistentVolumeClaim

# spec:

# accessModes:

# - ReadWriteMany

# storageClassName: efs-sc # EFS StorageClass

# resources:

#  requests:

#        storage: 50Gi

# Multiple pods sharing same PVC:
# Pod A: volumeMounts - name: shared, mountPath: /data
# Pod B: volumeMounts - name: shared, mountPath: /data

                   © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 32

    # Both reference same PVC by claimName             •••••• INTERVIEW TIP
                                                       Show cloud knowledge: 'For shared storage on
    # Check access modes of a PV:                      AWS EKS, I use AWS EFS with the EFS CSI driver. It
    kubectl get pv -o wide                             supports ReadWriteMany — multiple pods across
                                                       different nodes can read and write
    •••••• KEY POINTS                                      simultaneously. I use this for shared ML model
        ▸ RWX required for multi-pod, multi-node       storage where training pods write models and
            write sharing                              inference pods read them concurrently.'
        ▸ AWS EBS/Azure Disk = RWO only. EFS/Azure
            Files = RWX.
        ▸ RWO allows multiple pods on SAME node to
            share
        ▸ Use EFS/NFS for shared storage in
            Kubernetes (ML models, media files)

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                Sandhya · Page 33

 05 Scaling & Updates

                Q25–Q29 · HPA, VPA, Rolling Updates, Rollbacks, Resource Management
```

<sub>Source: Kubernetes/K8s_1</sub>

## 112. What is a ServiceAccount in Kubernetes? How do pods use them?

```text
✅ANSWER

A ServiceAccount is a non-human identity for processes running inside pods. It allows pods to authenticate
to the Kubernetes API Server and other services.

Why ServiceAccounts exist:
    ▸ Pods often need to interact with the K8s API (list other pods, read secrets, update ConfigMaps)
    ▸ Human user accounts are not appropriate for automated processes
    ▸ ServiceAccounts give pods a controlled, auditable identity

How it works:
    ▸ Every namespace has a 'default' ServiceAccount
    ▸ If you don't specify a ServiceAccount, pods use 'default'
    ▸ K8s automatically mounts a ServiceAccount token into every pod
    ▸ Token is mounted at: /var/run/secrets/kubernetes.io/serviceaccount/token
    ▸ Pod uses this token to authenticate to the K8s API

RBAC + ServiceAccount pattern:
    39. Create ServiceAccount: my-app-sa
    40. Create Role: permissions the app needs (read ConfigMaps, list pods)
    41. Create RoleBinding: bind Role to ServiceAccount
    42. Assign ServiceAccount to Deployment spec

Best practice: create dedicated ServiceAccounts for each application — not using 'default'.

•••••• kubectl / YAML

# Create ServiceAccount:
kubectl create serviceaccount my-app-sa -n production

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                     Sandhya · Page 42

# Assign to Deployment:

# spec:

# template:

#  spec:

#        serviceAccountName: my-app-sa

# Disable auto-mount if pod doesn't need API access:
# spec:
# automountServiceAccountToken: false

# Token inside pod:
kubectl exec -it <pod> -- cat /run/secrets/kubernetes.io/serviceaccount/token

# RBAC: bind role to ServiceAccount:
kubectl create rolebinding my-app-binding \

   --role=pod-reader \
   --serviceaccount=production:my-app-sa \
   --namespace=production

•••••• KEY POINTS                                            •••••• INTERVIEW TIP

    ▸ Every pod has a ServiceAccount (default if not     Security best practice: 'I always create
         specified)                                      application-specific ServiceAccounts with
                                                         minimum RBAC permissions. I never use the
    ▸ Token auto-mounted at                              default ServiceAccount — it has no
         /var/run/secrets/kubernetes.io/serviceaccount/  permissions by default but using it makes it
                                                         harder to audit access. I also set
    ▸ ServiceAccount + Role + RoleBinding = pod API      automountServiceAccountToken: false for
         access control                                  pods that don't need API access — reducing
                                                         the token attack surface.'
    ▸ Use automountServiceAccountToken: false if
         pod doesn't need API access
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/Kubernetes Ques Answer</sub>

## 113. What is a Kubernetes Ingress?

```text
How is it different from a LoadBalancer

Service?

✅ANSWER

An Ingress is a Kubernetes API object that manages external HTTP/HTTPS access to services, providing
routing rules, SSL termination, and virtual hosting — all in one resource.

LoadBalancer Service vs Ingress:
    ▸ LoadBalancer: one cloud LB per Service = expensive and unscalable (10 services = 10 LBs, 10 public
         IPs)
    ▸ Ingress: ONE LB/IP for ALL services. Routes by path or hostname. Far more cost-efficient.

Ingress capabilities:
    ▸ Path-based routing: /api → api-service, /web → web-service
    ▸ Host-based routing: api.myapp.com → api-service, web.myapp.com → web-service
    ▸ SSL/TLS termination: handles HTTPS, terminates at Ingress, sends HTTP to pods
    ▸ Authentication, rate limiting (depending on controller)

Ingress Controller (required — Ingress resource alone does nothing):
    ▸ NGINX Ingress Controller — most popular, open source
    ▸ Traefik — modern, auto-discovers K8s resources
    ▸ AWS ALB Ingress Controller — uses AWS Application Load Balancer natively
    ▸ Kong — API gateway features
    ▸ HAProxy Ingress

The Ingress Controller is the actual proxy (NGINX/Traefik etc.) that reads Ingress rules and routes traffic.

•••••• kubectl / YAML

# Ingress YAML with path and host routing:
# apiVersion: networking.k8s.io/v1
# kind: Ingress
# metadata:

          © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                            Sandhya · Page 20

# name: myapp-ingress

# annotations:

#  nginx.ingress.kubernetes.io/rewrite-target: /

# spec:

# ingressClassName: nginx

# tls:

# - hosts: ['api.myapp.com']

#  secretName: myapp-tls-secret

# rules:

# - host: api.myapp.com

#  http:

#        paths:

#        - path: /

#         pathType: Prefix

#         backend:

#         service:

#                name: api-service

#                port:

#                number: 80

kubectl get ingress
kubectl describe ingress myapp-ingress

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ Ingress = one LB for many services (cost-        The cost argument wins interviews: 'Without
         efficient)                                    Ingress, 20 microservices need 20 cloud load
                                                       balancers = $20+/month each = $400+/month just
    ▸ Ingress Controller does the actual routing       for LBs. With Ingress, ONE load balancer routes to
         (NGINX, Traefik, ALB)                         all 20 services based on path/hostname =
                                                       $20/month total. At scale, Ingress saves
    ▸ Ingress alone does nothing — must have a         thousands per month.'
         controller running

    ▸ TLS termination at Ingress level — pods
         receive plain HTTP
```

<sub>Source: 300 aws questions; Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 114. What is a NetworkPolicy in Kubernetes?

```text
How do you restrict pod-to-pod

communication?

✅ANSWER

By default, ALL pods in a Kubernetes cluster can communicate with ALL other pods — no restrictions. A
NetworkPolicy is a resource that allows you to control which pods can communicate with which other pods
and external endpoints.

How NetworkPolicy works:
    ▸ NetworkPolicy uses label selectors to target pods

                © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                 Sandhya · Page 22

         ▸ By default, pods are non-isolated — all traffic allowed
         ▸ Once a NetworkPolicy selects a pod, that pod becomes ISOLATED for the direction specified
         ▸ Only traffic explicitly allowed by the policy passes through

Policy directions:
    ▸ Ingress — controls incoming traffic to selected pods
    ▸ Egress — controls outgoing traffic from selected pods

Common patterns:
    ▸ Deny all ingress, allow only from specific pods (database protection)
    ▸ Allow only same-namespace communication
    ▸ Allow only specific ports (80, 443) from anywhere
    ▸ Block all egress except to specific IPs (prevent data exfiltration)

Important: NetworkPolicy requires a CNI plugin that supports it (Calico, Cilium, Weave). flannel does NOT
support NetworkPolicy.

•••••• kubectl / YAML

# Deny all ingress to a namespace:
# kind: NetworkPolicy
# spec:
# podSelector: {} # select all pods
# policyTypes: [Ingress]
# # No ingress rules = deny all ingress

# Allow only from API pods:

# kind: NetworkPolicy

# spec:

# podSelector:

#  matchLabels:

#        app: postgres

# policyTypes: [Ingress]

# ingress:

# - from:

#  - podSelector:

#        matchLabels:

#           app: api

#  ports:

#  - port: 5432

•••••• KEY POINTS                                         •••••• INTERVIEW TIP

    ▸ Default K8s: all pods can talk to all pods (no  Security-first framing: 'I implement zero-trust
         isolation)                                   networking in K8s — I start with a deny-all policy
                                                      in each namespace, then add specific allow rules.
    ▸ NetworkPolicy = firewall rules using label      Database pods only accept traffic from API pods
         selectors                                    on port 5432. Nothing else can reach the
                                                      database. This is Defense in Depth for
    ▸ Requires NetworkPolicy-capable CNI: Calico,     containerized workloads.'
         Cilium (not flannel)

    ▸ Selecting a pod with a policy isolates it —
         only allowed traffic passes

                      © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                  Sandhya · Page 23
```

<sub>Source: Kubernetes/K8s_1; devops interview</sub>

## 115. What is a Kubernetes Namespace? How does it provide multi-tenancy?

```text
✅ANSWER

A Namespace is a virtual partition within a single Kubernetes cluster that isolates groups of resources. They
are a way to divide cluster resources between multiple users, teams, or projects.

What Namespaces provide:
    ▸ Resource isolation — resources in different namespaces don't conflict by name

                    © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                               Sandhya · Page 44

         ▸ Access control — RBAC policies scoped per namespace
         ▸ Resource quotas — CPU/memory limits per namespace
         ▸ Network policies — traffic isolation between namespaces

Default namespaces in every cluster:
    ▸ default — where objects go if no namespace is specified
    ▸ kube-system — Kubernetes system components (API Server, CoreDNS, kube-proxy)
    ▸ kube-public — publicly readable, for cluster info
    ▸ kube-node-lease — node heartbeat objects

Multi-tenancy patterns:
    ▸ One namespace per environment: dev, staging, production
    ▸ One namespace per team: team-frontend, team-backend, team-data
    ▸ One namespace per application: myapp-frontend, myapp-api, myapp-database

Namespace limitations:
    ▸ Not strong isolation — workloads share the same kernel and hardware
    ▸ Cluster-level resources (nodes, PVs, ClusterRoles) are NOT namespaced

•••••• kubectl / YAML
# Create namespace:
kubectl create namespace production

# Work in a namespace:
kubectl get pods -n production
kubectl get all -n production

# Set default namespace for kubectl:
kubectl config set-context --current --namespace=production

# List all namespaces:
kubectl get namespaces

# Namespace in YAML:
# metadata:
# name: myapp
# namespace: production

# Resources NOT namespaced:
kubectl api-resources --namespaced=false

•••••• KEY POINTS                                  •••••• INTERVIEW TIP

    ▸ kube-system = K8s system components.     Show production structure: 'Our cluster has
         Never delete.                         namespaces per team and per environment:
                                               frontend-prod, frontend-staging, backend-prod,
    ▸ Cluster-scoped resources: Nodes, PVs,    backend-staging, data-prod. Each namespace has
         ClusterRoles (not namespaced)         ResourceQuota, LimitRange, and NetworkPolicy.
                                               RBAC gives each team admin access to their
    ▸ Namespaces provide soft isolation — not  namespaces but not others. This gives autonomy
         VM-level security                     with guardrails.'

    ▸ Cross-namespace DNS:
         service.namespace.svc.cluster.local

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                               Sandhya · Page 45
```

<sub>Source: 300 devops ; Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/kubenetts q; devops interview; devops over all/300+ Devops scenario</sub>

## 116. Explain the complete Kubernetes architecture — Control Plane and Worker

```text
Nodes.

✅ANSWER
Kubernetes has a master-worker architecture split into two planes:

CONTROL PLANE (Master Node) — manages the cluster:

    ▸ API Server (kube-apiserver) — the front door of Kubernetes. ALL communication goes through it.
         Validates and persists state to etcd. Exposes REST API.

    ▸ etcd — distributed key-value store. Stores ALL cluster state (pods, configs, secrets). Source of truth
         for K8s.

    ▸ Scheduler (kube-scheduler) — watches for new pods with no assigned node. Selects best node
         based on resource requirements, affinity rules, taints/tolerations.

        © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 3

▸ Controller Manager (kube-controller-manager) — runs controller loops: ReplicaSet controller
    (ensures desired pod count), Node controller (handles node failures), Job controller, Endpoints
    controller.

▸ Cloud Controller Manager — integrates K8s with cloud provider APIs (AWS, GCP, Azure) for load
    balancers, storage, nodes.

WORKER NODES — run application workloads:

    ▸ kubelet — agent running on every node. Receives pod specs from API Server. Ensures containers in
         pods are running and healthy.

    ▸ kube-proxy — network proxy on each node. Maintains network rules (iptables/ipvs) for Service
         routing. Handles load balancing across pod endpoints.

    ▸ Container Runtime — actually runs containers: containerd (default), CRI-O, or Docker (deprecated).

    ▸ Pods — smallest deployable unit. One or more containers sharing network namespace and storage
         volumes.

•••••• kubectl / YAML
# View cluster components
kubectl get componentstatuses
kubectl get nodes -o wide

# Control plane pods (in kubeadm clusters):
kubectl get pods -n kube-system

# API server info:
kubectl cluster-info

# Node details (see kubelet version, container runtime):
kubectl describe node <node-name>

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ API Server = only component that talks to        Draw this architecture mentally: Control Plane
         etcd                                          (API Server ↔ etcd + Scheduler + Controller
                                                       Manager) and Worker Nodes (kubelet + kube-
    ▸ etcd = cluster's database — back it up           proxy + container runtime + pods). Interviewers
         regularly!                                    love when you explain the flow: 'kubectl → API
                                                       Server → etcd (store state) → Scheduler (assign
    ▸ kubelet = node agent, not a container itself     node) → kubelet (run pod).'
    ▸ kube-proxy = handles Service IP routing via

         iptables/ipvs
```

<sub>Source: Kubernetes/K8s_1</sub>

## 117. What is a SecurityContext in Kubernetes?

```text
What security settings can you

   configure?

✅ANSWER

A SecurityContext defines privilege and access control settings for a Pod or Container. It applies Linux
security features at the pod/container level.

Settings available at POD level (apply to all containers):
    ▸ runAsUser — UID to run all containers as (e.g., 1000 = non-root)
    ▸ runAsGroup — GID for all containers
    ▸ runAsNonRoot — fail if container tries to run as root
    ▸ fsGroup — volume files owned by this GID
    ▸ sysctls — kernel parameter overrides

Settings at CONTAINER level:
    ▸ privileged — run as privileged (like root on host) — NEVER in production
    ▸ allowPrivilegeEscalation — prevent sudo-like escalation (set false)
    ▸ readOnlyRootFilesystem — prevent writes to container root FS

               © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                        Sandhya · Page 43

         ▸ capabilities — add or drop Linux capabilities
              – drop: ALL — remove all capabilities
              – add: NET_BIND_SERVICE — add only needed capability

Pod Security Standards (replaced PodSecurityPolicy):
    ▸ Privileged — no restrictions
    ▸ Baseline — prevents known privilege escalation
    ▸ Restricted — heavily restricted, follows security best practices

•••••• kubectl / YAML

# Secure pod SecurityContext:

# spec:

# securityContext:

#  runAsNonRoot: true

#  runAsUser: 1000

#  runAsGroup: 3000

#  fsGroup: 2000

# containers:

# - name: app

#  securityContext:

#        allowPrivilegeEscalation: false

#        readOnlyRootFilesystem: true

#        capabilities:

#        drop:

#        - ALL

#        add:

#        - NET_BIND_SERVICE

# Apply Pod Security Standards to namespace:
kubectl label namespace production pod-security.kubernetes.io/enforce=restricted

•••••• KEY POINTS                                        •••••• INTERVIEW TIP

    ▸ runAsNonRoot: true prevents root container     Show defense-in-depth: 'I enforce SecurityContext
         execution                                   on all production pods: runAsNonRoot,
                                                     readOnlyRootFilesystem, drop ALL capabilities and
    ▸ readOnlyRootFilesystem: true prevents          add back only NET_BIND_SERVICE if needed.
         filesystem tampering                        Combined with NetworkPolicy, this means even if
                                                     an attacker compromises the container, they have
    ▸ capabilities drop:ALL + add only needed =      no root, can't write to filesystem, and can't make
         least privilege                             privileged syscalls. Defense in depth.'

    ▸ Pod Security Standards: Privileged / Baseline
         / Restricted
```

<sub>Source: Kubernetes/K8s_1</sub>

## 118. What is a StatefulSet? How is it different from a Deployment?

```text
✅ANSWER

A StatefulSet is a Kubernetes workload object designed for stateful applications that require stable
network identities, stable persistent storage, and ordered deployment/scaling.

Aspect | Deployment | StatefulSet

Pod names | Random (myapp-xyz) | Ordered (myapp-0, myapp-1, myapp-2)

Pod identity | Interchangeable | Stable — myapp-0 is always myapp-0

Storage | Shared or none | Each pod gets its OWN PVC

Start order | Parallel | Sequential (0 → 1 → 2)

Delete order | Parallel | Reverse sequential (2 → 1 → 0)

DNS  | Service ClusterIP | Stable DNS per pod: myapp-0.myapp-svc

Why StatefulSets exist:
    ▸ Databases need stable storage — myapp-0's data must persist even if pod is rescheduled to
         different node
    ▸ Clustered databases (MySQL, Cassandra, Elasticsearch) need stable network identities for cluster
         formation
    ▸ Primary/replica patterns — myapp-0 is always the primary, myapp-1 is always a replica

     © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                          Sandhya · Page 12

     Use cases: PostgreSQL, MySQL, Cassandra, Kafka, Zookeeper, Elasticsearch, Redis Sentinel

StatefulSets require a Headless Service (clusterIP: None) to provide stable DNS for each pod.

•••••• kubectl / YAML

# StatefulSet YAML key sections:

# kind: StatefulSet

# spec:

# serviceName: myapp-svc # headless service name

# replicas: 3

# volumeClaimTemplates: # each pod gets own PVC

# - metadata:

#        name: data

#  spec:

#        accessModes: [ReadWriteOnce]

#        resources:

#        requests:

#         storage: 10Gi

# Headless service (required):

# kind: Service

# spec:

# clusterIP: None # headless!

# selector:

#  app: myapp

# Stable DNS: <pod-name>.<service-name>.<namespace>.svc.cluster.local
# postgres-0.postgres-svc.default.svc.cluster.local

•••••• KEY POINTS                                     •••••• INTERVIEW TIP

    ▸ StatefulSet pods have stable names: myapp-  Give the database example: 'For a 3-replica
         0, myapp-1, myapp-2                      PostgreSQL cluster, I use a StatefulSet. postgres-0
                                                  is always the primary — it gets a stable DNS name
    ▸ Each pod gets its OWN                       postgres-0.postgres-svc. postgres-1 and postgres-
         PersistentVolumeClaim (PVC)              2 are replicas that connect to postgres-0 for
                                                  replication. A Deployment couldn't do this — pods
    ▸ Requires a Headless Service (clusterIP:     are anonymous and interchangeable.'
         None) for stable DNS

    ▸ Use for: databases, message queues,
         distributed systems
```

<sub>Source: 100devopsinterview; 2/DevOps Interview Cheat Sheet; Kubernetes/K8s_1; Kubernetes/Kubernetes_1; Kubernetes/kubernets interview; Kubernetes/kubernets_interview; Kubernetes/kubernets_openshift_devops; Kubernetes/kubernetsinterview; Kubernetes/openshift ; devops interview; devops interview1; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 119. What is a Pod in Kubernetes? What makes it different from a container?

```text
✅ANSWER

A Pod is the smallest and most basic deployable unit in Kubernetes. It wraps one or more containers that
share the same network namespace, storage volumes, and lifecycle.

Key Pod characteristics:
    ▸ Shared network — all containers in a pod share the same IP address and port space. They
         communicate via localhost.
    ▸ Shared storage — containers in a pod can share volumes mounted into the pod
    ▸ Co-scheduled — all containers in a pod always run on the same node
    ▸ Ephemeral — pods are not self-healing. If a pod dies, it's gone. Deployments and ReplicaSets ensure
         replacement pods are created.

Pod vs Container:
    ▸ A container = a single running process with its own filesystem
    ▸ A pod = one or more containers with shared network/storage, treated as a single unit

Single-container pods (most common): One container per pod — simple and recommended for
microservices.

Multi-container pods (sidecar pattern): e.g., main app container + log shipping sidecar container. They
share localhost and volumes.

Why pods exist (not containers directly):
    ▸ Allows sidecar, ambassador, adapter container patterns
    ▸ Provides a consistent unit of scheduling, networking, and storage

•••••• kubectl / YAML

# Create a simple pod:
kubectl run nginx --image=nginx:alpine

# Pod YAML with two containers (sidecar pattern):

# apiVersion: v1

# kind: Pod

# spec:

# containers:

# - name: app

#   image: myapp:latest

# - name: log-shipper

#   image: fluentd:latest

#   volumeMounts:

#   - name: logs

#        mountPath: /logs

                   © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide            Sandhya · Page 10

    # Get pod logs (specific container in multi-container pod):
    kubectl logs <pod-name> -c <container-name>

# Shell into a pod:
kubectl exec -it <pod-name> -- bash

•••••• KEY POINTS                                     •••••• INTERVIEW TIP

    ▸ Pod = one or more containers sharing        Explain the sidecar pattern with a real example: 'In
         network + storage                        production, I run a fluentd sidecar container in the
                                                  same pod as the application. They share a volume
    ▸ Containers in same pod communicate via      — the app writes logs to a file, fluentd reads from
         localhost                                that same file and ships to Elasticsearch. No
                                                  networking between them — just a shared volume
    ▸ Pods are ephemeral — replaced not           via localhost.'
         restarted by K8s

    ▸ Smallest schedulable unit — not containers
         directly
```

<sub>Source: 300 devops ; Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes_1; Kubernetes/kubenetts q; Kubernetes/kubernets interview; Kubernetes/kubernets_interview; all devops interview; devops interview1; devops over all/1785088563664; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 120. What is the role of the Scheduler in Kubernetes? How does it decide which Medium node to place a pod on?

```text
✅ANSWER

The Kubernetes Scheduler (kube-scheduler) is responsible for watching for newly created pods that have
no assigned node, and selecting the best node for them to run on.

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                    Sandhya · Page 5

     Scheduling process — two phases:

Phase 1 — FILTERING (eliminates nodes that cannot run the pod):
    ▸ Node has enough CPU and memory (requests vs available)
    ▸ Node satisfies nodeSelector labels
    ▸ Node has required taints tolerated by the pod
    ▸ Node passes affinity/anti-affinity rules
    ▸ Node has required ports free
    ▸ Node has the volume the pod needs available

Phase 2 — SCORING (ranks remaining nodes to find the best one):
    ▸ Least resource usage (spreads load evenly)
    ▸ Node affinity preference weights
    ▸ Pod affinity/anti-affinity soft rules
    ▸ Image already pulled on node (faster startup)
    ▸ The node with highest score wins

After selection: Scheduler writes the node name to the pod spec via API Server. kubelet on that node sees
the assignment and starts the pod.

Manual override: Use nodeName or nodeSelector to bypass the scheduler.

•••••• kubectl / YAML
# See why a pod is Pending (scheduling failure):
kubectl describe pod <pod-name>
# Look for: Events section — 'FailedScheduling'

# Force pod to specific node (bypass scheduler):
# In pod spec:
# nodeName: worker-node-1

# Node selector (schedule on labeled nodes):
# nodeSelector:
# disktype: ssd

# Label a node:
kubectl label node worker-node-1 disktype=ssd

# View node resources:
kubectl describe nodes | grep -A 5 'Allocated resources'

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ Scheduler = filter → score → assign (two-        Mention the filter-then-score two-phase process
         phase process)                                — it shows deep understanding. Real scenario: 'In
                                                       one project, pods were stuck in Pending state. I
    ▸ Scheduler only assigns — kubelet does the        ran kubectl describe pod and saw the scheduler
         actual pod creation                           couldn't find a node with enough memory. Adding
                                                       a node with more RAM resolved it immediately.'
    ▸ nodeName in pod spec bypasses scheduler
         completely

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                   Sandhya · Page 6

        ▸ Custom schedulers can be deployed
            alongside default scheduler
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; all devops interview; devops interview; devops over all/1785088563664</sub>

## 121. What is a ConfigMap in Kubernetes? How do you use it in pods?

```text
✅ANSWER

A ConfigMap stores non-sensitive configuration data as key-value pairs. It decouples configuration from
container images, so the same image can run in dev, staging, and production with different configs.

What to store in ConfigMaps:
    ▸ Application config files (nginx.conf, application.properties)
    ▸ Environment-specific settings (feature flags, log levels, timeouts)
    ▸ Connection strings without credentials
    ▸ Command-line arguments

Three ways to use ConfigMaps in pods:

     22. Environment variables — inject config as env vars:
   - env: - name: LOG_LEVEL, valueFrom: configMapKeyRef

     23. Volume mount — inject as files:
   - Mount ConfigMap as a file inside the container
   - Changes to ConfigMap are reflected in the mounted file (eventually consistent)
   - Best for config files (nginx.conf, application.yaml)

   24. Command arguments — pass ConfigMap values as container args

                      © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                         Sandhya · Page 28

Important: ConfigMaps are NOT encrypted. Do NOT store passwords, tokens, or secrets in ConfigMaps —
use Secrets for that.

•••••• kubectl / YAML

# Create ConfigMap from literal:
kubectl create configmap app-config --from-literal=LOG_LEVEL=INFO --from-
literal=PORT=8080

# Create from file:
kubectl create configmap nginx-config --from-file=nginx.conf

# Use as env vars in pod:

# env:

# - name: LOG_LEVEL

# valueFrom:

#       configMapKeyRef:

#       name: app-config

#       key: LOG_LEVEL

# Use as volume mount:

# volumes:

# - name: config

# configMap:

#       name: nginx-config

# volumeMounts:

# - name: config

# mountPath: /etc/nginx/conf.d

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ ConfigMap = non-sensitive config. Secret =       Show separation of config from code: 'I store all
         sensitive data.                               environment-specific configuration in ConfigMaps
                                                       — log levels, feature flags, timeouts. The Docker
    ▸ ConfigMap changes auto-update mounted            image is identical in all environments. Only the
         volume files (eventual consistency)           ConfigMap changes between dev/staging/prod.
                                                       This means I never rebuild the image for config
    ▸ Env var injection does NOT auto-update —         changes — just update the ConfigMap and rolling
         requires pod restart                          restart the deployment.'

    ▸ Maximum ConfigMap size: 1MB
```

<sub>Source: 300 devops ; Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; devops over all/300+ Devops scenario</sub>

## 122. How does DNS work in Kubernetes? How do pods find each other by name?

```text
✅ANSWER
   Kubernetes runs an internal DNS service (CoreDNS) that automatically creates DNS records for all Services
   and Pods, enabling name-based service discovery.

   CoreDNS:
       ▸ Runs as a Deployment in the kube-system namespace
       ▸ Every pod has /etc/resolv.conf pointing to CoreDNS
       ▸ Creates DNS records for every Service automatically

   Service DNS format:
       ▸ Short name: myservice (works within same namespace)
       ▸ Full name: myservice.mynamespace.svc.cluster.local
       ▸ Cross-namespace: myservice.other-namespace.svc.cluster.local

                        © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                          Sandhya · Page 21

     How it works in practice:
         ▸ You create a Service named 'postgres' in namespace 'production'
         ▸ Any pod in 'production' namespace can connect to 'postgres:5432'
         ▸ A pod in 'staging' namespace must use 'postgres.production.svc.cluster.local:5432'

Pod DNS (less commonly used):
    ▸ Format: <pod-ip-dashes>.<namespace>.pod.cluster.local
    ▸ Example: 10-244-1-15.default.pod.cluster.local
    ▸ StatefulSet pods get stable DNS: myapp-0.myapp-svc.default.svc.cluster.local

•••••• kubectl / YAML
# Check CoreDNS pods:
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Test DNS from inside a pod:
kubectl exec -it <pod-name> -- nslookup kubernetes
kubectl exec -it <pod-name> -- nslookup myservice
kubectl exec -it <pod-name> -- cat /etc/resolv.conf

# Full service DNS resolution:
# myservice.default.svc.cluster.local
# myservice.production.svc.cluster.local

# Debug DNS issues:
kubectl run dnsutils --image=gcr.io/kubernetes-e2e-test-images/dnsutils --
restart=Never
kubectl exec -it dnsutils -- nslookup myservice

•••••• KEY POINTS                                            •••••• INTERVIEW TIP

    ▸ CoreDNS runs in kube-system — internal             Show you apply this: 'In my microservices, I
         DNS for the cluster                             configure connection strings using short service
                                                         names within the same namespace — e.g.,
    ▸ Service DNS:                                       DB_HOST=postgres. Cross-namespace
         <service>.<namespace>.svc.cluster.local         connections use the full DNS. I never hardcode IPs
                                                         — if the pod restarts on a new IP, the DNS name
    ▸ Same namespace: just use service name.             still resolves correctly.'
         Cross-namespace: use full DNS

    ▸ StatefulSet pods get stable per-pod DNS via
```

<sub>Source: Kubernetes/K8s_1</sub>

## 123. What is a Job and CronJob in Kubernetes? When would you use them?

```text
© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                          Sandhya · Page 14

     ✅ANSWER
     JOB:

         ▸ A Job creates one or more pods and ensures they complete successfully
         ▸ Unlike Deployments, Jobs run to completion — they are not long-running services
         ▸ If a pod fails, Job creates a replacement until the task succeeds
         ▸ After successful completion, pods are kept (for log inspection) but not restarted

Job use cases:
    ▸ Database migrations before new app version deploys
    ▸ Batch data processing (ETL pipelines)
    ▸ Sending emails or notifications in bulk
    ▸ Report generation
    ▸ ML model training runs

CRONJOB:
    ▸ Runs a Job on a recurring schedule (cron syntax)
    ▸ Creates a new Job object at each scheduled time
    ▸ Manages history of completed and failed Jobs

CronJob use cases:
    ▸ Nightly database backups
    ▸ Hourly report generation
    ▸ Scheduled cache clearing
    ▸ Periodic health check reports
    ▸ Automated cleanup of old data

•••••• kubectl / YAML

# Create a one-time job:
kubectl create job db-migrate --image=myapp:latest -- python migrate.py

# Watch job completion:
kubectl get jobs -w
kubectl logs job/db-migrate

# CronJob (every day at 2am):

# kind: CronJob

# spec:

# schedule: '0 2 * * *'

# jobTemplate:

#  spec:

#        template:

#        spec:

#         containers:

#         - name: backup

#         image: backup-tool:latest

#         restartPolicy: OnFailure

# List cronjobs:
kubectl get cronjobs

                      © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 15

    •••••• KEY POINTS                                      •••••• INTERVIEW TIP

        ▸ Job = run to completion. Deployment = run    Real scenario: 'Before every deployment, I run a
            forever.                                   Kubernetes Job to execute database migrations.
                                                       The Job must complete successfully before the
        ▸ Job retries on failure until                 new Deployment pods start — I implement this in
            successfulCompletions reached              my CI/CD pipeline by waiting for the Job to
                                                       succeed before applying the Deployment
        ▸ CronJob creates a new Job object at each     manifest.'
            schedule

        ▸ completions + parallelism controls batch
            processing scale
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts </sub>

## 124. What is etcd in Kubernetes? Why is it critical?

```text
✅ANSWER

etcd is a distributed, consistent key-value store that serves as Kubernetes' entire backend database — it
stores the complete state of the cluster.

What etcd stores:
    ▸ All pod definitions and their current state
    ▸ Node registrations and status

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                   Sandhya · Page 4

         ▸ ConfigMaps and Secrets
         ▸ Service definitions and endpoints
         ▸ Deployment, ReplicaSet, and StatefulSet specs
         ▸ RBAC policies and ServiceAccounts
         ▸ Namespace definitions

Key characteristics of etcd:
    ▸ Uses Raft consensus algorithm — guarantees consistency across multiple etcd instances
    ▸ Strongly consistent — reads always return the latest committed data
    ▸ Highly available — typically run as 3 or 5 node cluster (odd numbers for quorum)
    ▸ Watch mechanism — clients (like API Server) subscribe to key changes for real-time updates

Why etcd is critical:
    ▸ If etcd is lost and has no backup, the ENTIRE cluster state is gone
    ▸ ALL Kubernetes API calls ultimately read from or write to etcd
    ▸ Production clusters must back up etcd regularly using etcdctl snapshot save

•••••• kubectl / YAML
# etcd backup (run on control plane node):
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \

   --endpoints=https://127.0.0.1:2379 \
   --cacert=/etc/kubernetes/pki/etcd/ca.crt \
   --cert=/etc/kubernetes/pki/etcd/server.crt \
   --key=/etc/kubernetes/pki/etcd/server.key

# Verify snapshot:
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot.db

# etcd is on port 2379 (client) and 2380 (peer)

•••••• KEY POINTS                                             •••••• INTERVIEW TIP

    ▸ etcd = single source of truth for all cluster       The backup point is what separates experienced
         state                                            engineers. Say: 'In production, I schedule
                                                          automated etcd snapshots every hour using
    ▸ Raft consensus — requires (n/2)+1 nodes             etcdctl snapshot save. Before any major cluster
         for quorum                                       upgrade, I take a manual snapshot. Losing etcd
                                                          without a backup means rebuilding the entire
    ▸ Run odd number of etcd nodes (3 or 5) for           cluster from scratch.' This shows production
         HA                                               maturity.

    ▸ Back up etcd regularly — losing it = losing
         the cluster
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; devops over all/Ace Your DevOps Interview</sub>

## 125. What is RBAC in Kubernetes?

```text
Explain Role, ClusterRole, RoleBinding,

    ClusterRoleBinding.

✅ANSWER

RBAC (Role-Based Access Control) is Kubernetes' authorization mechanism. It controls who (subjects) can
perform what actions (verbs) on which resources.

Four core RBAC objects:

ROLE — namespace-scoped permissions:
    ▸ Defines what actions are allowed on which resources within ONE namespace
    ▸ Example: allow get, list, watch on pods in 'production' namespace

CLUSTERROLE — cluster-scoped permissions:
    ▸ Same as Role but applies cluster-wide (all namespaces) OR to cluster-level resources (nodes, PVs)
    ▸ Example: cluster-admin, view, edit are built-in ClusterRoles

ROLEBINDING — binds a Role or ClusterRole to subjects in ONE namespace:
    ▸ Subject types: User, Group, ServiceAccount
    ▸ Can bind a ClusterRole to a specific namespace (scope-down pattern)

CLUSTERROLEBINDING — binds a ClusterRole to subjects cluster-wide:
    ▸ Gives subjects the ClusterRole permissions across ALL namespaces

Subjects:
    ▸ User — human user (authenticated via certificates, OIDC)
    ▸ Group — group of users
    ▸ ServiceAccount — pod identity for machine-to-machine auth

•••••• kubectl / YAML

# Create Role (allow reading pods in production namespace):
kubectl create role pod-reader \

   --verb=get,list,watch \
   --resource=pods \
   --namespace=production

# Bind role to user:
kubectl create rolebinding jane-pod-reader \

   --role=pod-reader \
   --user=jane \
   --namespace=production

                         © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                  Sandhya · Page 41

    # Check permissions:
    kubectl auth can-i get pods --namespace=production --as=jane

# View RBAC:
kubectl get roles,rolebindings -n production
kubectl describe clusterrole cluster-admin

•••••• KEY POINTS                                   •••••• INTERVIEW TIP

    ▸ Role = namespace. ClusterRole = cluster-  Show the mental model: 'I always think in three
         wide or cluster resources.             questions: WHO needs access (user/SA)? WHAT
                                                do they need (get pods? create services?)? WHERE
    ▸ Binding = connect Role/ClusterRole to     (one namespace or cluster-wide)? Then: Role for
         subjects (user/SA/group)               one namespace, ClusterRole for cluster-wide.
                                                RoleBinding to scope. Least privilege by default.'
    ▸ ServiceAccount = pod's identity for API
         access

    ▸ Always follow least privilege — grant
         minimum permissions needed
```

<sub>Source: 2/DevOps Interview Cheat Sheet; Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/kubernets interview; Kubernetes/kubernetsinterview; devops interview; devops over all/1785088617045; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 126. What is a DaemonSet in Kubernetes?

```text
Give real-world use cases.

✅ANSWER

A DaemonSet ensures that ONE copy of a pod runs on EVERY node in the cluster (or a subset of nodes via
node selectors). When a new node joins the cluster, the DaemonSet automatically adds the pod to it.
When a node is removed, the pod is garbage collected.

Key characteristics:
    ▸ Exactly one pod per node (not per cluster)
    ▸ Automatically adds pod to new nodes as they join

                     © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                           Sandhya · Page 13

         ▸ Automatically removes pod from nodes that leave
         ▸ Can be limited to specific nodes using nodeSelector or affinity

Real-world use cases:
    ▸ Log collection — Fluentd or Filebeat on every node to ship container logs to Elasticsearch/Splunk
    ▸ Monitoring agents — Prometheus node-exporter on every node to collect host-level metrics
    ▸ Network plugins — Calico, Flannel, Weave CNI plugins run as DaemonSets
    ▸ Security scanning — Falco runtime security agent on every node
    ▸ Storage drivers — Ceph or GlusterFS storage drivers on every node
    ▸ System-level tools — kube-proxy itself runs as a DaemonSet

DaemonSet vs Deployment:
    ▸ Deployment: 'run N replicas somewhere in the cluster'
    ▸ DaemonSet: 'run exactly one pod on EVERY node'

•••••• kubectl / YAML

# Get all DaemonSets:
kubectl get daemonsets --all-namespaces

# See DaemonSet pods per node:
kubectl get pods -o wide -l app=fluentd

# DaemonSet YAML:

# kind: DaemonSet

# spec:

# selector:

#  matchLabels:

#        app: node-exporter

# template:

#  spec:

#        containers:

#        - name: node-exporter

#        image: prom/node-exporter

#        ports:

#        - containerPort: 9100

#        tolerations:

#        - operator: Exists # run on ALL nodes including control plane

•••••• KEY POINTS                                    •••••• INTERVIEW TIP

    ▸ DaemonSet = one pod per node               Name-drop real tools: 'In my cluster, I run Fluentd
         automatically                           as a DaemonSet for log collection, Prometheus
                                                 node-exporter as a DaemonSet for metrics, and
    ▸ New nodes auto-get the DaemonSet pod       Falco as a DaemonSet for runtime security. Every
    ▸ kube-proxy and CNI plugins are DaemonSets  node automatically gets all three — I never have
    ▸ Perfect for node-level monitoring and log  to think about node-level agents.' This shows
                                                 production-level thinking.
         collection
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; devops over all/1785088617045</sub>

## 127. What is ImagePullBackOff? How do you fix it?

```text
✅ANSWER

ImagePullBackOff (also shown as ErrImagePull) means Kubernetes cannot pull the container image
specified in the pod spec. K8s tries, fails, waits (backoff), and retries.

Common causes and fixes:

  61. Image does not exist or wrong tag:
- nginx:ltest instead of nginx:latest
- Fix: correct the image name/tag in the pod spec

  62. Private registry — no credentials:
- Image is in a private registry (ECR, GCR, ACR) but no pull secret configured
- Fix: create imagePullSecret and reference in pod spec

63. Registry authentication expired:

                          © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                 Sandhya · Page 50

       - AWS ECR tokens expire after 12 hours
       - Fix: refresh the imagePullSecret, or use IAM role for ECR access

  64. Registry unreachable:
- Network policy blocking egress, or registry is down
- Fix: check network connectivity from node to registry

  65. Image too large — timeout:
- Large image takes too long and times out
- Fix: use multi-stage builds to reduce image size

Diagnosis: kubectl describe pod → Events show exact error message from registry.

•••••• kubectl / YAML
# Check image pull error:
kubectl describe pod <pod-name>
# Events: Failed to pull image: ...unauthorized

# Create Docker registry pull secret:
kubectl create secret docker-registry ecr-secret \

   --docker-server=123.dkr.ecr.us-east-1.amazonaws.com \
   --docker-username=AWS \
   --docker-password=$(aws ecr get-login-password --region us-east-1)

# Reference in pod spec:
# spec:
# imagePullSecrets:
# - name: ecr-secret

# Test image pull manually on node:
# ssh to node
# docker pull <image> # see exact error

•••••• KEY POINTS                                            •••••• INTERVIEW TIP

    ▸ ImagePullBackOff = cannot pull image.              ECR expiry is a real production incident. Say: 'I've
         Check name, tag, credentials.                   seen production outages from ECR credential
                                                         expiry. The fix is to use IAM roles for EKS worker
    ▸ ECR credentials expire every 12 hours — use        nodes instead of static imagePullSecrets — the
         IAM roles instead                               ECR authorization happens automatically via
                                                         instance role. No credentials to expire. This is the
    ▸ kubectl describe pod Events section shows          correct production pattern for AWS.'
         exact registry error

    ▸ imagePullSecrets in pod spec required for
         private registries
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 128. A pod is stuck in 'Pending' status. How do you troubleshoot it?

```text
✅ANSWER

A pod in Pending state means the Scheduler could not find a suitable node to place it. The pod is not
running yet. kubectl describe pod is the critical first command.

Common reasons for Pending pods:

  55. Insufficient resources (most common):
- No node has enough CPU or memory to satisfy the pod's requests
- Fix: add nodes, reduce requests, or remove other pods

  56. Node selector / affinity not satisfied:
- Pod requires a label that no node has
- Fix: add label to node, or fix the selector

  57. Taint without toleration:
- All nodes are tainted and pod has no matching toleration
- Fix: add toleration to pod, or remove taint from a node

  58. PVC not bound (PersistentVolumeClaim stuck in Pending):
- No PV matches the PVC's storage class or size
- Fix: create matching PV or check StorageClass

  59. Too many pods per node:
- Node has reached max pod limit (default 110 per node)
- Fix: add nodes

  60. ImagePullBackOff as next step:
- Pod scheduled but image cannot be pulled

•••••• kubectl / YAML

                   © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                              Sandhya · Page 49

    # First command for any Pending pod:
    kubectl describe pod <pod-name>
    # Look for Events section:
    # Warning FailedScheduling 0/3 nodes are available:
    # 3 Insufficient memory

# Check node resources:
kubectl describe nodes | grep -A 5 'Allocated resources'

# Check all events sorted by time:
kubectl get events --sort-by=.lastTimestamp

# Check if PVC is bound:
kubectl get pvc

# Check node labels (for nodeSelector issues):
kubectl get nodes --show-labels

# Check node taints:
kubectl describe nodes | grep Taints

•••••• KEY POINTS                                      •••••• INTERVIEW TIP

    ▸ kubectl describe pod → Events section        Structured approach impresses: 'My Pending pod
         shows EXACTLY why it's Pending            checklist: 1) kubectl describe pod — read the
                                                   FailedScheduling event message. 2) kubectl
    ▸ FailedScheduling event = scheduler couldn't  describe nodes — check allocatable vs requested
         find suitable node                        resources. 3) kubectl get pvc — check if PVC is
                                                   bound. 4) kubectl get events --sort-
    ▸ kubectl describe node → shows allocatable    by=.lastTimestamp — cluster-wide event timeline.
         vs allocated resources                    Usually the answer is in step 1.'

    ▸ PVC Pending = no matching PV or
```

<sub>Source: Kubernetes/K8s_1</sub>

## 129. You update the Deployment image version

```text
34. K8s creates a new ReplicaSet with the new image
    35. New pods come up one by one (or in batches)
    36. Old pods are terminated one by one as new ones become ready
    37. Traffic shifts gradually from old pods to new pods via readiness probes
    38. Process continues until all pods run new version

Key configuration parameters:
    ▸ maxSurge — how many EXTRA pods can exist above desired count during update (default: 25%)
    ▸ maxUnavailable — how many pods can be UNAVAILABLE during update (default: 25%)

Example: 4 replicas, maxSurge=1, maxUnavailable=0:
    ▸ Temporarily creates 5 pods (4 old + 1 new)
    ▸ Waits for new pod to be ready
    ▸ Terminates 1 old pod → 3 old + 1 new
    ▸ Continues until 4 new pods running

Zero-downtime key: set maxUnavailable=0 to ensure traffic is never disrupted.

•••••• kubectl / YAML
# Deployment rolling update strategy:

              © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                           Sandhya · Page 35

# spec:

# strategy:

#  type: RollingUpdate

#  rollingUpdate:

#        maxSurge: 1        # allow 1 extra pod above desired
                            # no pods can be unavailable = zero downtime
#        maxUnavailable: 0

# Trigger rolling update:
kubectl set image deployment/myapp myapp=myapp:v2

# Monitor rollout:
kubectl rollout status deployment/myapp

# Pause rollout (check the new pods):
kubectl rollout pause deployment/myapp

# Resume rollout:
kubectl rollout resume deployment/myapp

# Rollback:
kubectl rollout undo deployment/myapp

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ Default update strategy = RollingUpdate          Always mention readiness probes: 'Rolling
         (not Recreate)                                updates only work for zero-downtime if readiness
                                                       probes are configured. Without them, K8s sends
    ▸ maxSurge: extra pods during update.              traffic to new pods before they're ready. I always
         maxUnavailable: pods that can be down.        add a readiness probe that checks the /health
                                                       endpoint returns 200 before K8s removes the old
    ▸ maxUnavailable=0 guarantees zero                 pod from the Service endpoints.'
         downtime (requires extra capacity)

    ▸ Readiness probes control when old pods
         receive no more traffic
```

<sub>Source: Kubernetes/K8s_1</sub>

## 130. What is the reclaim policy for PersistentVolumes? What happens when a Medium PVC is deleted?

```text
✅ANSWER

The reclaim policy defines what happens to a PersistentVolume when the PersistentVolumeClaim that was
bound to it is deleted.

Three reclaim policies:

25. Retain (most common for production):
▸ PV is NOT deleted when PVC is deleted
▸ PV enters 'Released' state — data is preserved
▸ Administrator must manually reclaim the PV (delete and recreate, or clean and re-bind)
▸ Best for: databases, important data you want to keep

26. Delete:
▸ PV AND the underlying cloud storage (EBS volume, GCP disk) are automatically deleted
▸ Default for dynamically provisioned PVs with StorageClass
▸ Best for: temporary or easily regeneratable data

27. Recycle (DEPRECATED):
▸ Runs rm -rf on the volume and makes it available again
▸ Deprecated — use dynamic provisioning instead

PVC lifecycle states:
    ▸ Pending — waiting for a PV to bind to
    ▸ Bound — successfully bound to a PV
    ▸ Lost — underlying PV has been deleted while PVC still exists

•••••• kubectl / YAML
# Check PV reclaim policy:
kubectl get pv
# RECLAIM POLICY column shows Retain/Delete

# Change reclaim policy of existing PV:
kubectl patch pv <pv-name> -p
'{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'

# PV states after PVC deletion:
kubectl get pv
# STATUS: Released (data intact, not auto-deleted)

# StorageClass default reclaim policy:
# kind: StorageClass
# reclaimPolicy: Retain # override default Delete

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

                         © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                         Sandhya · Page 31

        ▸ Retain = keep data, manual cleanup. Delete       Production war story: 'I always set reclaim policy
            = auto-delete storage.                         to Retain for database PVs. I've seen developers
                                                           delete a PVC thinking it's safe, and the Delete
        ▸ Default for dynamic provisioning                 policy auto-deleted the EBS volume with all
            StorageClass = Delete                          production data. With Retain, even if the PVC is
                                                           accidentally deleted, the underlying volume and
        ▸ Check reclaim policy before deleting PVCs in     data survive.'
            production!

        ▸ PV in 'Released' state: data intact but not re-
            bindable automatically
```

<sub>Source: Kubernetes/K8s_1</sub>

## 131. What is a Headless Service in Kubernetes? When would you use one?

```text
✅ANSWER

A Headless Service is a Service with clusterIP: None. Unlike regular Services which provide a single stable
virtual IP with load balancing, Headless Services return the IPs of all individual pod endpoints directly via
DNS.

Regular Service DNS:
    ▸ Returns ClusterIP (virtual) → iptables routes to one pod
    ▸ myservice.default.svc.cluster.local → 10.96.0.100 (VIP)

Headless Service DNS:
    ▸ Returns multiple A records — one per pod endpoint
    ▸ myservice.default.svc.cluster.local → 10.244.1.2, 10.244.2.5, 10.244.3.8
    ▸ Also provides per-pod DNS: pod-name.myservice.default.svc.cluster.local

When to use Headless Services:
    18. StatefulSets — enables stable per-pod DNS (myapp-0.myapp-svc)
    19. Client-side load balancing — client (e.g., Cassandra driver) connects to all nodes directly
    20. Databases with primary/replica awareness — app needs to know WHICH pod is primary
    21. Service discovery — discover all pod IPs, not just one

StatefulSets REQUIRE a Headless Service to provide stable per-pod DNS entries.

•••••• kubectl / YAML

# Headless Service YAML:

# kind: Service

# metadata:

# name: postgres-svc

# spec:

# clusterIP: None         # THIS makes it headless

# selector:

#  app: postgres

# ports:

# - port: 5432

# DNS lookup returns ALL pod IPs:
kubectl exec -it debug -- nslookup postgres-svc

# Per-pod DNS (StatefulSet):
# postgres-0.postgres-svc.default.svc.cluster.local
# postgres-1.postgres-svc.default.svc.cluster.local

•••••• KEY POINTS                                       •••••• INTERVIEW TIP

    ▸ clusterIP: None = Headless Service            Connect to StatefulSet knowledge: 'Headless
    ▸ Headless DNS returns all pod IPs (not a VIP)  Services are the networking backbone of
    ▸ StatefulSets need Headless Services for       StatefulSets. A StatefulSet without a Headless
                                                    Service loses stable pod identity — the primary
         stable pod DNS                             use case. I always create the Headless Service first,

                   © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                               Sandhya · Page 24

        ▸ Used when clients need to connect to         then the StatefulSet that references it via
            specific pods, not any pod                 serviceName.'
```

<sub>Source: Kubernetes/K8s_1; devops interview</sub>

## 132. What is kubelet? What is its role in a Kubernetes cluster?

```text
✅ANSWER

kubelet is the primary node agent that runs on every worker node in a Kubernetes cluster. It is the bridge
between the Control Plane and the actual container runtime on each node.

What kubelet does:
    1. Watches the API Server for pod specs assigned to its node
    2. Ensures the containers described in pod specs are running and healthy
    3. Communicates with the container runtime (containerd) via CRI (Container Runtime Interface) to
         start/stop containers
    4. Runs liveness and readiness probes to check container health
    5. Reports node and pod status back to the API Server
    6. Manages container lifecycle: start, restart on failure, stop
    7. Mounts volumes into containers
    8. Handles log collection from containers

Important: kubelet does NOT manage containers not created by Kubernetes (e.g., containers run directly
with docker run).

kubelet vs kube-proxy:
    ▸ kubelet = manages POD lifecycle on the node
    ▸ kube-proxy = manages NETWORK RULES for Service routing on the node

•••••• kubectl / YAML
# Check kubelet status on a node:
systemctl status kubelet

# kubelet config location:
cat /var/lib/kubelet/config.yaml

# kubelet logs:
journalctl -u kubelet -f

# kubelet runs containers via containerd:
# kubelet → CRI → containerd → runc → container

# View pods on a specific node:
kubectl get pods --field-selector spec.nodeName=<node-name>

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ kubelet runs on EVERY worker node as a           A common interview trap: 'Is kubelet a pod?' —
         systemd service                               No! kubelet is a systemd service running directly
                                                       on the node, not a pod managed by K8s. It's the

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                       Sandhya · Page 7

        ▸ kubelet = the only K8s component that runs   component that bootstraps itself and then starts
            containers directly                        managing pods. This detail shows genuine
                                                       architecture knowledge.
        ▸ kubelet communicates with container
            runtime via CRI

        ▸ kubelet does NOT manage containers
            created outside K8s
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/kubenetts q; Kubernetes/kubernetsinterview</sub>

## 133. When traffic hits the ClusterIP:port, iptables/IPVS rewrites the destination to a real pod IP

```text
13. Traffic reaches the pod directly via the cluster network

kube-proxy modes:
    ▸ iptables mode (default) — creates iptables rules for each Service. Simple but can be slow at scale
         (10,000+ Services).
    ▸ IPVS mode — uses Linux kernel's IP Virtual Server. Hash table lookups = O(1) vs iptables O(n). Better
         for large clusters.
    ▸ userspace mode (legacy) — deprecated. kube-proxy itself proxies traffic.

•••••• kubectl / YAML
# See iptables rules created by kube-proxy:
sudo iptables -t nat -L KUBE-SERVICES -n

# Switch to IPVS mode (edit kube-proxy configmap):
kubectl edit configmap kube-proxy -n kube-system
# Change mode: 'iptables' to 'ipvs'

# Check kube-proxy logs:
kubectl logs -n kube-system -l k8s-app=kube-proxy

# See IPVS rules (if using IPVS mode):
sudo ipvsadm -ln

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                          Sandhya · Page 8

    •••••• KEY POINTS                                         •••••• INTERVIEW TIP

        ▸ kube-proxy runs on EVERY node — manages         The 'ClusterIP is virtual' point is gold. Say:
            iptables/IPVS rules                           'ClusterIP doesn't actually exist on any interface.
                                                          It's a virtual IP that exists only in iptables rules.
        ▸ ClusterIP is virtual — iptables rewrites it to  When a pod connects to 10.96.0.1:80, the kernel
            pod IP                                        intercepts and rewrites the destination to a real
                                                          pod IP before routing. kube-proxy just maintains
        ▸ IPVS mode preferred for clusters with 1000+     these rules.' This shows kernel-level networking
            Services                                      understanding.

        ▸ kube-proxy does NOT proxy traffic directly
            — it sets up kernel rules

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                     Sandhya · Page 9

02       Core Workloads

         Q07–Q13 · Pods, Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs, CronJobs
```

<sub>Source: Kubernetes/K8s_1</sub>

## 134. Readiness probe failing causing restart?

```text
(No — that's restart policy, not CrashLoop)
    48. Permissions error — app can't read mounted config/secret files

Troubleshooting steps:
    49. kubectl describe pod <name> → Events section shows exit code and reason
    50. kubectl logs <pod> → see application error before crash
    51. kubectl logs <pod> --previous → logs from previous crashed container
    52. Exit code 1 = application error. Exit code 137 = OOMKilled. Exit code 126/127 = wrong command.
    53. kubectl exec -it <pod> -- bash → if pod briefly stays up, get inside
    54. Override command: kubectl run debug --image=myimage -- sleep 3600 → inspect without app
         starting

•••••• kubectl / YAML
# Check pod status:
kubectl get pods
# STATUS: CrashLoopBackOff

# Get events and exit code:
kubectl describe pod <pod-name>
# Events: Back-off restarting failed container
# Last State: Terminated, Exit Code: 1

# Get logs from crashed container:
kubectl logs <pod-name> --previous

# Run debugging container (override CMD):
kubectl run debug --image=myapp:latest -- sleep 3600
kubectl exec -it debug -- bash

# Test ENV vars and config inside:
env | grep DB_

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 48

    curl http://postgres-svc:5432                      •••••• INTERVIEW TIP
                                                       The --previous flag saves lives: 'The most valuable
    •••••• KEY POINTS                                      command for CrashLoopBackOff is kubectl logs
        ▸ --previous flag shows logs from crashed      <pod> --previous. By the time you look, the
            container (critical!)                      current container is already crashed and the new
        ▸ Exit code 137 = OOMKill. Exit code 1 = app   one may not have logs yet. --previous gets logs
            error. Code 127 = command not found.       from the just-crashed container — this almost
        ▸ Exponential backoff: 10s → 20s → 40s →       always shows the exact error line that caused the
            80s → 160s → 5min max                      crash.'
        ▸ kubectl run with sleep command overrides
```

<sub>Source: Kubernetes/K8s_1</sub>

## 135. If desired != current, updates the Deployment replica count

```text
32. Kubernetes scheduler places new pods on available nodes

HPA requires Metrics Server to be installed in the cluster.

HPA scaling behavior:
    ▸ Scale up: aggressive (responds quickly to load spikes)
    ▸ Scale down: conservative (waits before scaling down to avoid thrashing)
    ▸ Default scale-down stabilization: 5 minutes

Example: target CPU 50%, current replicas 2, current CPU 80%:
desiredReplicas = ceil(2 × (80/50)) = ceil(3.2) = 4 replicas

Custom metrics HPA: scale on requests-per-second, queue depth, latency using Prometheus Adapter or
KEDA.

•••••• kubectl / YAML

# Create HPA (target 70% CPU):
kubectl autoscale deployment myapp --cpu-percent=70 --min=2 --max=10

# HPA YAML with CPU and memory:

# kind: HorizontalPodAutoscaler

# spec:

# scaleTargetRef:

#  apiVersion: apps/v1

#  kind: Deployment

#  name: myapp

# minReplicas: 2

# maxReplicas: 10

# metrics:

# - type: Resource

#  resource:

                    © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                      Sandhya · Page 34

#  name: cpu                                           •••••• INTERVIEW TIP
                                                       Show real-world usage: 'I set HPA target CPU at
#  target:                                             70% for my API service. At 70%, pods are busy but
                                                       not overwhelmed. This gives headroom to handle
#  type: Utilization                                   traffic spikes while new pods are scaling up (which
                                                       takes 30-60 seconds). I also set minReplicas=2 so
#  averageUtilization: 70                              there's always redundancy, even at low traffic.'

# Watch HPA in action:
kubectl get hpa -w
kubectl describe hpa myapp

•••••• KEY POINTS

    ▸ HPA requires Metrics Server installed
    ▸ Default check interval: 15 seconds
    ▸ Scale-down stabilization window: 5 minutes

         (prevents thrashing)
    ▸ KEDA enables scaling on custom metrics like

         queue depth
```

<sub>Source: Kubernetes/K8s_1</sub>

## 136. If someone manually changes cluster, Argo CD reverts it (drift detection)

```text
•••••• kubectl / YAML

# Argo CD — install:
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-
cd/stable/manifests/install.yaml

# Create Argo CD Application:

# kind: Application

# spec:

# source:

#  repoURL: https://github.com/myorg/myapp-config

#  path: manifests/production

#  targetRevision: HEAD

# destination:

#  server: https://kubernetes.default.svc

#  namespace: production

# syncPolicy:

#  automated:

#        prune: true   # remove resources deleted from Git

#        selfHeal: true # fix manual drift

# Sync manually:
argocd app sync myapp

•••••• KEY POINTS                                         •••••• INTERVIEW TIP

    ▸ GitOps = Git as source of truth. No direct      Show strategic awareness: 'GitOps is how I
         kubectl in production.                       manage production K8s at scale. No engineer runs
                                                      kubectl apply in production — everything goes
    ▸ Argo CD = most popular GitOps operator for      through a PR to the GitOps repo. Argo CD syncs
         Kubernetes                                   automatically. This gives us: audit trail of every
                                                      change, rollback by reverting a commit, and
    ▸ Drift detection: if cluster diverges from Git,  disaster recovery by re-running Argo CD against a
         operator auto-corrects                       fresh cluster. The cluster becomes cattle, not
                                                      pets.'
    ▸ GitOps enables full audit trail — every
         change linked to a Git commit

                      © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions
```

<sub>Source: Kubernetes/K8s_1</sub>

## 137. ExternalName

```text
▸ Maps a service to an external DNS name
▸ Returns a CNAME record, no proxying
▸ Use for: accessing external databases or services by a K8s-internal name

•••••• kubectl / YAML
# ClusterIP (internal only):
kubectl expose deployment myapp --port=80 --target-port=8080

# NodePort:
kubectl expose deployment myapp --type=NodePort --port=80

# LoadBalancer:
kubectl expose deployment myapp --type=LoadBalancer --port=80

# Get service details:
kubectl get svc myapp
kubectl describe svc myapp

© Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                                 Sandhya · Page 19

    # ExternalName YAML:
    # kind: Service
    # spec:
    # type: ExternalName
    # externalName: my-database.company.com

•••••• KEY POINTS                                          •••••• INTERVIEW TIP

    ▸ ClusterIP = internal only (default)              The hierarchy is important: LoadBalancer builds
    ▸ NodePort = static port on every node             on NodePort which builds on ClusterIP. When you
                                                       create a LoadBalancer service, K8s also creates a
         (30000-32767)                                 NodePort and ClusterIP automatically. The cloud
    ▸ LoadBalancer = cloud LB with public IP           LB sends traffic to the NodePort. Understanding
                                                       this chain separates strong candidates.
         (costs money)
    ▸ ExternalName = CNAME to external service

         (no proxying)
```

<sub>Source: Kubernetes/K8s_1</sub>

## 138. What is GitOps and how does Kubernetes enable it?

```text
What tools implement

GitOps?

✅ANSWER

GitOps is an operational framework where Git is the single source of truth for declarative infrastructure
and application configuration. All changes to the cluster go through Git commits and pull requests — never
through direct kubectl commands.

GitOps principles:
    ▸ Declarative — all desired cluster state defined in YAML files in Git
    ▸ Versioned — Git history = full audit trail of every change
    ▸ Automated — a GitOps operator continuously syncs cluster state with Git
    ▸ Reconciled — if cluster state drifts from Git, the operator auto-corrects

How Kubernetes enables GitOps:
    ▸ Kubernetes is declarative by design (YAML manifests describe desired state)

         © Sandhya · DevOps Engineer · Kubernetes (K8s) · 40 Interview Questions

DevOps Engineering · Kubernetes (K8s) Interview Guide                                          Sandhya · Page 54

         ▸ K8s API is idempotent — applying the same manifest twice is safe
         ▸ Controllers are reconciliation loops — perfect model for GitOps operators

GitOps tools:
    ▸ Argo CD — most popular. Monitors Git repos and syncs to K8s. Visual UI.
    ▸ Flux CD — CNCF project. Lightweight. Kubernetes-native GitOps.
    ▸ Jenkins X — CI/CD + GitOps for K8s native apps

GitOps workflow:
    66. Developer commits YAML change to Git (new image tag)
    67. PR reviewed and merged
    68. Argo CD detects Git change
    69. Argo CD applies new manifests to K8s cluster automatically
```

<sub>Source: Kubernetes/K8s_1</sub>

## 139. What is CrashLoopBackOff? How do you troubleshoot it?

```text
✅ANSWER

CrashLoopBackOff is a Kubernetes pod status indicating the container is crashing repeatedly. K8s restarts
it, it crashes again, K8s waits increasingly longer (exponential backoff: 10s, 20s, 40s, 80s, 160s, 300s max)
before retrying.

Common causes of CrashLoopBackOff:
    43. Application error on startup — missing env var, missing config file, wrong command
    44. Missing dependencies — DB not reachable, required service down
    45. Wrong CMD/ENTRYPOINT in Dockerfile — container starts and exits immediately
    46. OOM kill — container needs more memory than its limit allows
```

<sub>Source: 2/DevOps Interview Cheat Sheet; Kubernetes/K8s_1; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 140. What is kube-proxy and how does Service routing work in Kubernetes?

```text
✅ANSWER

kube-proxy is a network proxy that runs on each node in a Kubernetes cluster. It maintains network rules
that allow network communication to pods from inside or outside the cluster.

What kube-proxy does:
    ▸ Watches the API Server for Service and Endpoints objects
    ▸ When a Service is created, kube-proxy creates network rules to route traffic to the appropriate
         pods
    ▸ Implements load balancing across pod endpoints

How Service routing works:
```

<sub>Source: Kubernetes/K8s_1</sub>

## 141. Explain the four Kubernetes Service types — ClusterIP, NodePort,

```text
LoadBalancer, ExternalName.

✅ANSWER
A Service provides a stable network endpoint for a set of pods, regardless of pod restarts or rescheduling.

14. ClusterIP (default):
▸ Exposes the service on an internal IP within the cluster
▸ Only accessible from within the cluster
▸ Use for: internal microservice communication (API → Database, API → Cache)
```

<sub>Source: Kubernetes/K8s_1</sub>

## 142. What is a rolling update strategy in Kubernetes? How do you configure it?

```text
✅ANSWER

A rolling update is the default Deployment update strategy in Kubernetes. It incrementally replaces old
pods with new pods, ensuring the application remains available during the update — zero-downtime
deployment.

How rolling updates work:
```

<sub>Source: Kubernetes/K8s_1</sub>

## 143. NodePort

```text
▸ Exposes the service on each node's IP at a static port (30000-32767)
▸ External access: NodeIP:NodePort
▸ Not recommended for production (depends on node IPs, limited port range)
▸ Use for: development, on-premise without load balancer
```

<sub>Source: Kubernetes/K8s_1</sub>

## 144. LoadBalancer

```text
▸ Creates a cloud load balancer (AWS ALB/NLB, GCP LB, Azure LB) automatically
▸ Gives a public IP/DNS for external access
▸ Works on cloud providers. On bare-metal: use MetalLB.
▸ Use for: production external-facing services
```

<sub>Source: Kubernetes/K8s_1; jenkins/1773685499226</sub>

## 145. You create a Service with a ClusterIP (virtual IP, e.g., 10.96.0.1)

```text
10. kube-proxy watches this Service and gets the list of pod endpoints
11. kube-proxy creates iptables rules (or IPVS rules) on every node
```

<sub>Source: Kubernetes/K8s_1</sub>

## 146. Kubernetes Service Mesh

```text
● Istio: Open platform to connect, manage, and secure microservices.
    ● Linkerd: Another popular service mesh for Kubernetes.

Kubernetes Commands & Usages:

1- Basic Cluster Information:

             ○ kubectl cluster-info: Display information about the cluster.
             ○ kubectl version: Display version info.

2- Working with Nodes and Cluster:

             ○ kubectl get nodes: List nodes in a cluster.
             ○ kubectl describe node <node-name>: Show details of a speciﬁc

                  node.

3- Working with Pods:

             ○ kubectl get pods: List all pods in all namespaces.
             ○ kubectl run <name> --image=<image>: Deploy a new Pod with a

                  given image.
             ○ kubectl describe pod <pod-name>: Describe a speciﬁc pod.
             ○ kubectl logs <pod-name>: Fetch the logs from a pod.
             ○ kubectl delete pod <pod-name>: Delete a speciﬁc pod.

4- Working with Deployments:

             ○ kubectl create deployment <name> --image=<image>: Create a new
                  deployment.

             ○ kubectl get deployments: List all deployments.
             ○ kubectl describe deployment <deployment-name>: Describe a

                  speciﬁc deployment.
             ○ kubectl scale deployment <deployment-name> --replicas=<num>:

                  Scale up/down a deployment.

5- Working with Services:

             ○ kubectl expose deployment <name> --type=LoadBalancer
                  --port=8080: Expose a deployment as a service.

             ○ kubectl get services: List all services.
             ○ kubectl describe service <service-name>: Describe a speciﬁc

                  service.

6- Conﬁg and Storage:

             ○ kubectl get configmaps: List all conﬁg maps.
             ○ kubectl create configmap <name> --from-file=<path>: Create a

                  conﬁg map from a ﬁle.
             ○ kubectl get secrets: List all secrets.
             ○ kubectl create secret: Create a secret.
             ○ kubectl get pv: List all persistent volumes.
             ○ kubectl get pvc: List all persistent volume claims.

7- Namespaces and Context:

             ○ kubectl get namespaces: List all namespaces.
             ○ kubectl config get-contexts: Show all contexts.
             ○ kubectl config use-context <context-name>: Switch to a

                  different context.

8- Others:

             ○ kubectl apply -f <filename>: Apply a conﬁguration from a ﬁle.
             ○ kubectl delete -f <filename>: Delete resources deﬁned in a

                  ﬁle.
             ○ kubectl exec -it <pod-name> -- /bin/sh: Execute a command

                  inside a running pod.
             ○ kubectl port-forward <pod-name> <local-port>:<pod-port>:

                  Forward a port from a running pod to a local port.

9- Advanced:

             ○ kubectl get all: List all resources.
             ○ kubectl rollout status deployment/<deployment-name>: View the

                  rollout status of a deployment.
             ○ kubectl rollout history deployment/<deployment-name>: View the

                  history of a deployment.
             ○ kubectl rollout undo deployment/<deployment-name>: Rollback to

                  a previous version of a deployment.

10- Monitoring & Logging:

    ● kubectl top nodes: Display resource (CPU/Memory/Storage) usage of
         nodes.

    ● kubectl top pods: Display resource (CPU/Memory/Storage) usage of
         pods.

11- Autoscaling:

    ● kubectl autoscale deployment <deployment-name> --min=<min-pods>
         --max=<max-pods> --cpu-percent=<cpu-util-percentage>: Auto scale a
         deployment based on CPU utilization.

12- Working with Helm:

    ● helm list: List releases.
    ● helm install <chart>: Install a helm chart.
    ● helm uninstall <release-name>: Uninstall a helm release.

13- Using Network Policies:

    ● kubectl get networkpolicies: List all network policies.
    ● kubectl describe networkpolicy <policy-name>: Describe a speciﬁc

         network policy.

14- Using CronJobs and Jobs:

    ● kubectl get cronjobs: List all cronjobs.
    ● kubectl get jobs: List all jobs.
    ● kubectl logs job/<job-name>: Fetch logs from a job.

15- Working with RBAC:

    ● kubectl get roles: List all roles in the current namespace.
    ● kubectl get clusterroles: List all cluster roles.

16- Using kubectl Plugins:

    ● kubectl krew search: Search plugins available for kubectl.
    ● kubectl krew install <plugin-name>: Install a kubectl plugin.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 147. Workloads & Controllers

```text
● Deployments: Manages a replicated application.
● ReplicaSets: Ensures that a speciﬁed number of replicas of a Pod

     are running at all times.
● StatefulSets: Manages the deployment and scaling of a set of Pods,

     providing guarantees about ordering and uniqueness.
● DaemonSets: Ensures that all (or some) nodes run a copy of a Pod.
● Jobs: Creates one or more Pods and ensures that a speciﬁed number

     of them successfully terminate.
● CronJobs: Manages time-based Jobs, such as running a Job at a

     speciﬁc time or periodic intervals.
● Horizontal Pod Autoscaler: Automatically scales the number of Pods

     in a deployment, replica set, or replication controller based on
     observed CPU or memory usage.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 148. Kubernetes Basics

```text
● Pods: Smallest deployable units in Kubernetes that can hold one or
     multiple containers.
● Nodes: Worker machines in Kubernetes.
● Clusters: A set of worker machines, called nodes, that run
     containerized applications.
● Kubectl: Command-line tool for interacting with a Kubernetes
     cluster.
● Kubelet: An agent running on each node in the cluster.
● API Server: Front-end to the cluster's control plane.
● Etcd: Consistent and highly-available key-value store used as
     Kubernetes' backing store for all cluster data.
● Control Plane: The collection of processes that control Kubernetes
     nodes.
● Namespace: Virtual clusters backed by the same physical cluster.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 149. Advanced Features

```text
● Service Mesh (e.g., Istio): Manage microservices in a transparent
     way.

● Pod Priority & Preemption: Speciﬁes priorities for Pods and allows
     preemption of lower-priority Pods.

● Taints and Tolerations: Allows a node to repel a set of Pods.

● Node Afﬁnity: Controls where a Pod runs based on labels on nodes
     and conditions called node afﬁnity rules.

● Pod Presets: Injects information like secrets, volume mounts, and
     environment variables into pods at creation time.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 150. Kubernetes Development Tools

```text
● Minikube: Runs a single-node Kubernetes cluster inside a VM on
     your laptop for users looking to try out Kubernetes or develop
     with it day-to-day.

● Skaffold: Command line tool that facilitates continuous
     development for Kubernetes applications.

● Kompose: Conversion tool for all Docker Compose users to help them
     move to Kubernetes.

● Kubeadm: Tool for bootstrapping a best-practice Kubernetes
     cluster.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 151. Kubernetes Automation and Autoscaling

```text
● Cluster Autoscaler: Automatically adjusts the size of the cluster,
     scaling it up or down as necessary.

● Vertical Pod Autoscaler: Automatically adjusts the amount of CPU
     and memory requested by containers in a Pod.

● Horizontal Pod Autoscaler (HPA): Automatically scales the number
     of Pods in a deployment or replica set based on observed CPU or
     memory utilization.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 152. Other Essential Concepts

```text
● Quotas: Constraints applied to resources like Pods, Persistent
     Volumes.

● Annotations: Attach arbitrary non-identifying metadata to objects.
● Labels and Selectors: Labels are key/value pairs attached to

     objects and selectors are used to select objects based on labels.
● Liveness and Readiness Probes: Health checks for running

     applications.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 153. Conﬁguration & Secrets

```text
● ConﬁgMaps: Manage conﬁguration data separately from container
     images.

● Secrets: Manages sensitive information, such as passwords, OAuth
     tokens, and ssh keys.

● Environment Variables: Used within Kubernetes for service
     discovery.

● Volumes: Persistent storage in Kubernetes.
● Persistent Volume Claims (PVCs): Request for storage by a user.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 154. Kubernetes Best Practices

```text
● Logging Best Practices: Guidelines for logging in Kubernetes.
● Monitoring Best Practices: Guidelines for monitoring in

     Kubernetes.
● Security Best Practices: Guidelines for securing your applications

     in Kubernetes.
● Performance Best Practices: Guidelines for ensuring optimal

     performance in Kubernetes.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 155. Extending Kubernetes

```text
● Custom Resources: Extension of the Kubernetes API.
● API Server Extension: Custom endpoints in the Kubernetes API.
● Custom Controllers: Automate handling of Custom Resources.
● Operators: Application-speciﬁc controllers to create, conﬁgure,

     and manage instances of complex stateful applications.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 156. Security & Authorization

```text
● Role-Based Access Control (RBAC): Access control system.
● Security Policies: Security constraints applied to a Pod.
● Service Account: Identity attached to Pods to interact with the

     Kubernetes API Server.
● Transport Layer Security (TLS): Protocol for privacy and data

     integrity.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 157. Continuous Deployment/Integration in Kubernetes

```text
● Jenkins: Popular open-source tool to perform continuous
     integration and build automation.

● GitLab CI: Continuous integration service included with GitLab
     that builds and tests the software whenever a developer pushes
     code to the application.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 158. Kubernetes Add-ons

```text
● DNS: DNS server for service name resolution.
● Web UI (Dashboard): Web-based Kubernetes user interface.
● Container Resource Monitoring: Time-series monitoring of resource

     utilization.
● Cluster-level Logging: Save container logs to a logging backend.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 159. Advanced Kubernetes Networking

```text
● Network Plugins: Extend Kubernetes networking.
● CNI (Container Network Interface): Standard for writing plugins to

     conﬁgure network interfaces in Linux containers.
● Flannel: Overlay network provider.
● Calico: Provides secure network connectivity.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 160. Kubernetes Cluster Maintenance

```text
● Node Maintenance: Taking a node down for service or replacing a
     failing node.

● Cluster Upgrades: Upgrading the cluster to a newer version.
● Backup and Disaster Recovery: Ensuring data continuity and

     integrity.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 161. Kubernetes Community and Development

```text
● Special Interest Groups (SIGs): The Kubernetes project is divided
     into several Special Interest Groups or SIGs.

● Contributing to Kubernetes: Guide to becoming an active
     contributor to the Kubernetes project.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 162. Kubernetes Storage

```text
● Persistent Volumes (PVs): Offers storage to the cluster that is
     independent of Pod life cycles.

● Storage Classes: Allow administrators to describe the "classes" of
     storage offered.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 163. Kubernetes Cloud Integration

```text
● Amazon EKS: Managed Kubernetes service on AWS.
● Google Kubernetes Engine (GKE): Managed Kubernetes service on

     Google Cloud.
● Azure AKS: Managed Kubernetes service on Azure.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 164. Kubernetes Performance Tuning

```text
● Kubelet Garbage Collection: Cleanup of unused images or
     containers.

● Kernel Tuning: Adjusting Linux kernel parameters to optimize
     performance.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 165. Helm: Kubernetes Package Manager

```text
● Helm Charts: Packages of pre-conﬁgured Kubernetes resources.
● Helm Repository: A collection of charts for Kubernetes packages.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 166. Kubernetes Custom Scheduling

```text
● Custom Scheduler: You can implement a custom scheduler to have
     more control over the scheduling of your Pods.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 167. Kubernetes Failure Handling

```text
● Pod Disruption Budgets (PDBs): Provides constraints that limit
     voluntary disruptions for Pods.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 168. Windows in Kubernetes

```text
● Windows Nodes: Support for Windows worker nodes and Windows
     containers in Kubernetes.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 169. Kubernetes Testing

```text
● Kubetest: Kubernetes end-to-end testing.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 170. How do you secure a Kubernetes cluster?

```text
Securing a Kubernetes cluster involves multiple layers of security:
Best Practices:

   1. Role-Based Access Control (RBAC):
           o Limit user permissions to only what is necessary.

   2. Pod Security:
           o Use PodSecurityPolicies or OPA Gatekeeper.
           o Run containers as non-root.

   3. Network Security:
           o Implement NetworkPolicies to control traffic between pods.

   4. Secrets Management:
           o Use tools like HashiCorp Vault or Kubernetes KMS to
               encrypt secrets.

           5. API Server Access:
                   o Restrict API server access using firewalls or VPNs.

           6. Auditing:
                   o Enable audit logs to monitor API usage.

     Conclusion

   Kubernetes has transformed the way organizations build, deploy, and manage
       applications, making it an essential skill for modern DevOps professionals.
       This guide, with its 50 detailed interview questions, has covered critical topics
       such as Kubernetes architecture, scaling, networking, resource management,

security, and advanced deployment strategies.

   By understanding these concepts, you are not only preparing for interviews but
       also building a foundation for solving real-world challenges in Kubernetes
       environments. The ability to debug issues, optimize resources, and secure
       workloads are vital for ensuring smooth operations in production clusters.

Key Takeaways:
   A solid grasp of Kubernetes components (e.g., Pods, Deployments, StatefulSets,
       Services) is essential.
   Mastery of advanced features like HPA, RBAC, Ingress, and CRDs demonstrates
       your capability to handle complex scenarios.
   Security and scalability should always be prioritized in Kubernetes cluster
       management.
   Remember, Kubernetes is a constantly evolving ecosystem. Staying up to date
       with new features, tools, and best practices is crucial for long-term success.
   With the knowledge from this guide, you are well-prepared to ace your
       interviews and confidently tackle Kubernetes challenges in your career.

                        Good luck, and happy learning!
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/kubernets interview; devops over all/Ace Your DevOps Interview</sub>

## 171. What is Kubernetes, and what are its key components?

```text
Kubernetes is an open-source container orchestration platform that
       automates the deployment, scaling, and management of containerized
       applications. It allows developers to focus on building applications while
       handling the complexities of managing container lifecycles and infrastructure.

       Key Components:

           1. Control Plane:

                   o API Server: The front-end for Kubernetes that processes
                       RESTful API requests.

               o etcd: A distributed key-value store that holds cluster state
                   and configuration.

               o Controller Manager: Handles core control loops like
                   node controller, job controller, etc.

               o Scheduler: Assigns pods to nodes based on resource
                   requirements and policies.

       2. Worker Nodes:

               o Kubelet: An agent that runs on nodes, ensures the desired state
                   of the containers, and communicates with the API server.

               o Kube-proxy: Manages network routing and load balancing
                   within the cluster.

               o Container Runtime: Executes the containers (e.g.,
                   Docker, containerd, CRI-O).

       3. Additional Components:

               o Pods: The smallest deployable units, typically containing
                   one or more containers.

               o Services: Expose applications running in pods to other pods
                   or external clients.

               o ConfigMaps/Secrets: Store configuration data and
                   sensitive information, respectively.

               o Volumes: Manage storage for persistent or ephemeral use.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/kubenetts q</sub>

## 172. How does Kubernetes achieve high availability for applications?

```text
Kubernetes ensures high availability (HA) by using multiple
   mechanisms at the infrastructure, control plane, and application levels:

       1. Infrastructure-Level HA:

               o Deploy the control plane across multiple nodes to avoid
                   single points of failure.

               o Use external load balancers to distribute traffic across
                   control plane nodes.

       2. Application-Level HA:

               o ReplicaSets: Maintain a desired number of pod replicas. If a
                   pod fails, Kubernetes automatically recreates it on another
                   node.

               o Rolling Updates: Gradually update applications with
                   zero downtime by updating pods incrementally.

               o Readiness Probes: Ensure only healthy pods receive traffic.

       3. Self-Healing:

               o Failed containers are restarted automatically.

               o Failed nodes trigger rescheduling of pods to other healthy nodes.

       4. Persistent Storage:

               o Use PersistentVolumes (PVs) to ensure data persists even if
                   pods are terminated.

       5. Cluster Autoscaler:

               o Scales the cluster up or down to handle resource
                   demands efficiently.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; all devops interview; devops over all/1785088563664</sub>

## 173. What is the Kubernetes Control Plane?

```text
The Kubernetes Control Plane is responsible for managing the cluster and
   ensuring that the desired state of the system matches the actual state. It
   consists of the following components:

   Control Plane Components:

       1. API Server:

               o The front-end for Kubernetes.

           o Handles all RESTful API requests and acts as the central hub
               for communication between components.

   2. etcd:
           o A distributed key-value store that holds the cluster's state
               and configuration data.
           o Used for leader election, secrets, and service discovery.

   3. Scheduler:

           o Assigns pods to nodes based on resource
               requirements and availability.

   4. Controller Manager:
           o Runs control loops to maintain the desired state.
           o Includes node controller, replication controller, and more.

   5. Cloud Controller Manager:
           o Integrates Kubernetes with the cloud provider for features
               like load balancers, storage provisioning, and node
               management.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 174. What are Network Policies in Kubernetes?

```text
A NetworkPolicy is a Kubernetes resource used to control the flow
of network traffic to and from pods. It helps secure the cluster by defining
rules for pod communication.
Key Features:

   1. Ingress Rules: Control incoming traffic to pods.

           2. Egress Rules: Control outgoing traffic from pods.
           3. Selectors: Use pod labels to define which pods the policy applies to.
       Example Configuration:
       apiVersion:
       networking.k8s.io/v1 kind:
       NetworkPolicy
metadata:
     name: allow-app-traffic namespace:
         default
spec:
 podSelector:
  matchLabels:
           app: my-app
         policyTypes:
          - Ingress
          - Egress
         ingress:
          - from:
             - podSelector:

               matchLabels:
                 app:
         frontend
         egress:
          - to:
             - ipBlock:
        cidr: 192.168.1.0/24
       Use Cases:

• Restrict access to sensitive pods.

• Allow specific pods to communicate within a namespace.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernetes_1; Kubernetes/kubenetts q; Kubernetes/kubernets_interview</sub>

## 175. How does Kubernetes manage Secrets securely?

```text
Kubernetes Secrets store sensitive information (e.g., passwords,
tokens, certificates) in a base64-encoded format. To enhance security:
Security Features:

   1. RBAC: Restricts access to secrets based on user roles.
   2. Encryption at Rest:

           o Kubernetes can encrypt secrets in etcd using
               encryption providers like KMS.

   3. Mounting as Volumes:
           o Secrets can be mounted into pods, avoiding direct exposure in
               the environment.

Example:
apiVersion: v1
kind: Secret
metadata:
 name: db-secret
type: Opaque
data:
 username: YWRtaW4= # base64-encoded value of "admin"
password: cGFzc3dvcmQ= # base64-encoded value of "password"
Best Practices:

   • Use tools like HashiCorp Vault or AWS Secrets Manager for
       enhanced security.

   • Limit access to secrets via RBAC policies.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 176. How does Kubernetes handle Secrets?

```text
Secrets in Kubernetes are objects used to store sensitive information
like passwords, tokens, and certificates. They prevent sensitive data from being
hardcoded into pod specifications.
Key Features:

   1. Encoding:
           o Secrets are base64-encoded, not encrypted by default.
           o Use external tools like Kubernetes KMS or HashiCorp Vault
               for encryption.

   2. Types:
           o Generic: Arbitrary key-value pairs.
           o Docker-registry: Authentication credentials for private registries.
           o TLS: Store certificates and keys.

   3. Usage:
           o Mount as a

volume: volumeMounts:
 - name: secret-volume
  mountPath: "/etc/secret"

           o Inject as environment variables:
env:
 - name: SECRET_KEY

  valueFrom:
    secretKeyRef:
     name: my-secret
     key: secret-key
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 177. What are Kubernetes Volumes?

```text
Explain their types.
Answer: A Volume in Kubernetes provides storage for pods, allowing data to

   persist across container restarts.
   Common Volume Types:

       1. emptyDir:
               o Temporary storage that is deleted when the pod terminates.
               o Example: Scratch space for processing tasks.

       2. hostPath:
               o Maps a directory on the host node to a pod.

           o Example: Accessing system logs.
    3. PersistentVolume (PV):

           o Long-term storage provisioned at the cluster level.
           o Example: Databases requiring durable storage.
    4. ConfigMap/Secret Volumes:
           o Mounts configuration or secrets into a pod.
    5. Cloud Provider Volumes:
           o Examples: AWS EBS, Azure Disk, Google Persistent Disk.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 178. What is the difference between ReplicaSets and Deployments?

```text
Feature ReplicaSet                      Deployment

Purpose  Maintains a stable set of pod  Manages ReplicaSets and allows
         replicas                       updates

Rollbacks Not supported                 Supports rollbacks to previous
                                        versions

Updates Manual                          Supports rolling updates and other
                                        strategies

Use Case Rarely used directly           Preferred for managing applications

Explanation:

• Deployments provide a higher-level abstraction over ReplicaSets and
   are generally used to manage application lifecycles, including
   updates and rollbacks.

• ReplicaSets are used internally by Deployments and can be
   used independently, though this is uncommon.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; devops interview; devops over all/Ace Your DevOps Interview</sub>

## 179. What is the role of kube-proxy in Kubernetes?

```text
The kube-proxy is a network proxy that runs on each node in a
Kubernetes cluster. It facilitates communication between pods and services by
managing the cluster's network rules.
Key Responsibilities:

   1. Service Discovery:
           o Ensures pods can discover and communicate with
               services using DNS or IP.

   2. Load Balancing:
           o Distributes traffic across all healthy pods in a service.

   3. Network Rules:
           o Uses iptables or IPVS to forward traffic to the correct pod.

How It Works:
   • When a service is created, kube-proxy sets up routing rules to
       direct traffic to the appropriate pod endpoints.
   • It monitors the API server for service and endpoint changes.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 180. What is the difference between Kubernetes Services and Ingress?

```text
FeatureServices                        Ingress
  PurposeExposes pods as a network
                 endpoint              Manages external HTTP/HTTPS
                                       traffic
Types      ClusterIP, NodePort,
           LoadBalanceSrin                gle entry point for multiple
                                          services
ProtocolsTC P/UDP
                                       HTTP/HTTPS

Load       Basic traffic distribution  Layer 7 routing with rules
Balancing

Explanation:

• Services are ideal for basic pod exposure, such as internal traffic
   or exposing a single service.

• Ingress provides advanced routing and is suited for managing
   external web traffic.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 181. How does Kubernetes handle application scaling?

```text
Kubernetes supports both horizontal and vertical scaling
applications.
Horizontal Scaling:

   1. Manual Scaling:
           o Use kubectl scale to manually increase or decrease pod replicas.
           o Example:

kubectl scale deployment my-app --replicas=5
   2. Automatic Scaling (HPA):
           o Automatically adjusts pod replicas based on CPU, memory,
               or custom metrics.
           o Requires metrics-server to function.

Vertical Scaling:
   • Adjusts CPU and memory requests/limits for existing pods.
   • Managed by the Vertical Pod Autoscaler.

Cluster Autoscaler:
   • Scales the number of nodes in the cluster based on pending pods
       and resource demands.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 182. What is the difference between PersistentVolume (PV) and PersistentVolumeClaim (PVC)?

```text
Feature rsistentVolume (PV)     PersistentVolumeClaim (PVC)

Pe                    resource
PurposeCluster-level            definition
                                          User  request  for  storage

Cre ated By min                 User or application
                                Claims a PV that matches requirements
       Ad
       Binding Bound to PVC

LifecycleExists independently of PVC Bound to a specific PV
Explanation:

   • A PV represents physical storage, while a PVC is a user-defined
       request to use that storage.

   • The cluster matches PVCs to available PVs based on criteria like
       storage size and access modes.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; devops interview</sub>

## 183. What is Kubernetes Federation?

```text
Kubernetes Federation allows you to manage multiple Kubernetes
clusters as a single entity. It enables global deployment, scaling, and
synchronization across clusters.
Key Features:

   1. Multi-Cluster Management:
           o Manage multiple clusters centrally.

   2. High Availability:
           o Distribute workloads across clusters in different regions.

   3. Disaster Recovery:
           o Failover workloads to other clusters in case of a regional failure.

Use Cases:
   • Running applications across multiple geographic locations for
       latency reduction.
   • Cross-cluster load balancing and failover.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts; Kubernetes/Kubernetes Concepts </sub>

## 184. What is Kubernetes CRD (Custom Resource Definition)?

```text
A Custom Resource Definition (CRD) allows you to define your own
resource types in Kubernetes. This extends the Kubernetes API to support
custom functionality.
Use Cases:

   • Define custom objects like MySQLCluster, KafkaCluster, etc.
   • Extend Kubernetes functionality for specific applications.
Example:
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
 name: crd-example
spec:
 group: custom.io
 names:
  kind: CustomResource
 listKind: CustomResourceList
 plural: customresources
 singular: customresource
 scope: Namespaced
 versions:
  - name: v1
    served: true

    storage: true
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 185. What is Kubernetes Helm?

```text
Helm is a package manager for Kubernetes that simplifies application

       deployment and management.
       Key Features:

           1. Charts:
                   o Pre-configured templates for deploying applications.

           2. Version Control:
                   o Manage versions of applications and roll back to previous versions.

           3. Customization:
                   o Use values.yaml to override default configurations.

       Use Case:
   Deploying a complex application like a database with multiple dependent

       resources.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; devops over all/1785088617045</sub>

## 186. What is Kubernetes StatefulSet, and when should you use it?

```text
A StatefulSet manages stateful applications by ensuring predictable
pod identities and persistent storage.
Key Features:

   1. Stable Pod Names:
           o Pods are named sequentially (e.g., app-0, app-1).

   2. Persistent Storage:
           o Each pod gets its own PersistentVolumeClaim (PVC) for
               data retention.

   3. Ordered Deployment:
           o Pods are started and terminated in a specific order.

Use Cases:

• Databases (e.g., MySQL, Cassandra).
• Distributed systems requiring stable network identities.
```

<sub>Source: 300 devops ; Kubernetes/Kubernetes Concepts ; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 187. How does Kubernetes perform load balancing?

```text
Kubernetes performs load balancing at two levels:

   1. Internal Load Balancing:
           o Achieved through Services.
           o For example, a ClusterIP service distributes traffic across
               pods within the cluster using kube-proxy.

   2. External Load Balancing:
           o Achieved using LoadBalancer services.
           o A cloud provider-specific external load balancer (e.g., AWS
               ELB, Azure LB) routes external traffic to the service.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 188. What is Kubernetes Kubeconfig?

```text
The kubeconfig file is a configuration file used to authenticate and
interact with a Kubernetes cluster. It contains details about clusters, users, and
contexts.
Key Components:

   1. Clusters:
           o The Kubernetes API server endpoints.

   2. Users:
           o Credentials to authenticate with the cluster.

   3. Contexts:
           o Combines clusters and users for easier management.

Command:

To set the
kubectl config use-context <context-name>
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 189. How does Kubernetes handle application updates?

```text
Kubernetes handles application updates using rolling updates and
blue-green deployments (custom implementation).
Rolling Updates:

   • Gradually replaces old pods with new ones.
   • Ensures zero downtime if readiness probes are configured correctly.
   • Managed via Deployments.
Blue-Green Deployment:
   • Two separate environments: production (blue) and staging (green).

• Traffic is switched to the new environment upon successful
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 190. What are Kubernetes Labels and Annotations?

```text
Labels and Annotations are key-value pairs used to organize and
manage Kubernetes resources.
Labels:

   • Used for grouping, selecting, and filtering resources.
   • Example:
metadata:
 labels:
  app: frontend
  env: production
Annotations:
   • Provide non-identifying metadata (e.g., build info, documentation links).

          • Example:
      metadata:
annotations:
 build-date: "2025-01-20"
 git-repo: "https://github.com/example"
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 191. What are Kubernetes Endpoints?

```text
Endpoints are objects that map a Kubernetes Service to the pods or
external resources it routes traffic to.
How It Works:

   • When a service is created, Kubernetes automatically creates an
       Endpoints object containing the IP addresses of the pods matching
       the service's selector.

   • Example:
kubectl get endpoints <service-name>
Use Case:

   • Ensures traffic is routed to the correct set of pods or external
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 192. How do you debug a pod in Kubernetes?

```text
Debugging a pod involves several steps:

   1. Check Pod Status:
           o Use kubectl get pods to identify pods in
               Pending, CrashLoopBackOff, or Error
               states.

   2. Inspect Pod Logs:
           o Use kubectl logs <pod-name> to check logs for errors
               or unexpected behavior.
           o For multi-container pods, use kubectl logs <pod-name> -c

       <container-name>.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 193. What is the difference between Kubernetes Horizontal and Vertical Pod Autoscalers?

```text
Feature Horizontal Pod Autoscaler       Vertical Pod Autoscaler

Sca ling Scales pods by adding/removing Ad justs CPU/Memory limits for
Type  replicas                          existing pods

Metrics Based on CPU, memory, or        alyzes pod resource usage trends
             customAn metrics

Use CaseHandling sudden traffic spikes  Optimizing long-running
                                           workloads
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 194. How does Kubernetes handle rolling updates and rollbacks?

```text
Rolling Updates:
   • Gradually replaces old pods with new ones while
       ensuring application availability.
   • Controlled by the strategy field in a deployment.
   • Example:

strategy:
 type: RollingUpdate
 rollingUpdate:
  maxUnavailable: 1
  maxSurge: 1
Rollbacks:

   • Reverts to a previous deployment version in case of issues.
   • Command:
kubectl rollout undo deployment/<deployment-name>
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 195. What is Kubernetes Canary Deployment?

```text
A Canary Deployment is a release strategy where a new version of an
application is gradually rolled out to a small subset of users before full
deployment.
Steps:

   1. Deploy a small percentage of pods with the new version.
   2. Monitor performance and behavior.
   3. Gradually increase the percentage of traffic to the new version.
Use Case:
   • Reduce risks when deploying new features.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 196. What are Probes in Kubernetes?

```text
Probes are used to check the health of a container. Kubernetes
   supports three types of probes:

       1. Liveness Probe: Ensures the container is running. If the probe fails,
           the container is restarted.

       2. Readiness Probe: Ensures the container is ready to accept traffic.

       3. Startup Probe: Ensures the container has started successfully.
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 197. What is Kubernetes Cluster Autoscaler?

```text
The Cluster Autoscaler automatically adjusts the number of nodes in a
cluster based on pod requirements.
Key Features:

   • Adds nodes when pending pods can’t be scheduled.
   • Removes underutilized nodes when workloads decrease.
How to Enable:
   1. Install the Cluster Autoscaler.
   2. Configure it with max and min node limits.
Example:
--nodes=1:10 <node-group>
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 198. How does Kubernetes manage resource quotas?

```text
Resource quotas limit the amount of resources (CPU,
memory,
storage) a namespace can use. They prevent resource overconsumption by one
namespace.
Example Configuration:
apiVersion: v1
kind: ResourceQuota
metadata:
 name: namespace-quota
 namespace: dev
spec:
 hard:

  requests.cpu: "4"

  requests.memory: "16Gi"
  limits.cpu: "8"
  limits.memory: "32Gi"
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 199. What is the difference between Kubernetes Horizontal and Vertical

```text
Pod Autoscalers?
```

<sub>Source: Kubernetes/Kubernetes Concepts </sub>

## 200. Scheduler (kube-scheduler)

```text
Decides which worker node should run a new Pod based on:
    ● CPU/RAM availability
    ● node selectors
    ● taints and tolerations
    ● affinity / anti-affinity rules

6) etcd Cluster

etcd is the cluster’s key-value database that stores:
    ● cluster state
    ● node info
    ● workloads
    ● configurations

✅ etcd is critical for Kubernetes.

•••••• Add-ons in Kubernetes

✅ DNS (CoreDNS)

Provides name resolution inside the cluster.

✅ Web UI (Dashboard)

A visual dashboard to manage and troubleshoot the cluster.

✅ Container Runtime

Kubernetes supports runtimes such as:
    ● Docker
    ● containerd
    ● CRI-O

⚙ Worker Node Components

1) kubelet

The kubelet runs on each node and:
    ● connects the node to the master
    ● ensures Pods are running
    ● reports node health

2) kube-proxy

Handles networking and routing by:
    ● forwarding traffic to the correct Pod
    ● maintaining iptables rules
    ● enabling Services to work

•••••• kubectl (Kubernetes CLI)

kubectl is the command-line tool used to send commands to Kubernetes API Server.
Every kubectl command becomes an API call to the master.

3️⃣ Kubernetes Core Concepts

•••••• Pod

A Pod is the smallest deployable unit in Kubernetes.
A Pod can run:

✅ One container (most common)
✅ Multiple tightly coupled containers (advanced use case)
•••••• Key Pod notes:

    ● Every Pod gets one IP address
    ● Containers inside the same Pod share:

              ○ network namespace
              ○ IP address
              ○ resources
    ● Communication between different Pods happens via Pod IPs

•••••• Deployment

A Deployment provides declarative updates for your app.
It can:

    ● deploy Pods via ReplicaSets
    ● update and rollback versions
    ● scale replicas
    ● pause/resume deployments

•••••• Service

A Service provides a stable endpoint to access Pods.
Pods are volatile (can be recreated), but Services provide:

✅ stable IP
✅ stable DNS name
✅ load balancing across replicas

•••••• Namespace

A Namespace is a logical partition inside a cluster.

✅ Used for:

    ● team isolation
    ● project separation
    ● resource quota allocation

•••••• Resources inside the same namespace must be unique.

•••••• Desired State

Kubernetes works using desired state declared in YAML files.
Example:

    ● Desired: 3 replicas

 ✅ ● Current: 2 replicas
               Kubernetes automatically creates 1 more Pod.

•••••• Secret

Secrets store sensitive values like:
    ● passwords
    ● tokens
    ● API keys
    ● SSH keys

Secrets can be used as:

✅ environment variables
✅ mounted files

⚠ Note: Kubernetes stores secrets as Base64 encoded, not encrypted by default.

•••••• CoreDNS

CoreDNS provides DNS resolution inside Kubernetes clusters.

•••••• ReplicaSet & Deployment

ReplicaSet ensures a number of replicas are running.
Deployment manages ReplicaSets and supports:

    ● rolling updates

    ● rollback
    ● scaling

✅ ReplicaSet is part of Deployment.

•••••• DaemonSet

DaemonSet ensures that a specific Pod runs on:

✅ all nodes
✅ or selected nodes

Use cases:
    ● log collection (e.g., fluentd, logstash)
    ● node monitoring (collectd)
    ● storage daemons (glusterd)

•••••• Labels & Selectors

✅ Labels

Key/value pairs attached to objects:
stage=production
owner=ahmed

Example: Add labels

kubectl get pods --show-labels
kubectl label pod labelex owner=ahmed
kubectl get pods --show-labels

✅ Selectors

Select objects using labels:
kubectl get pods -l owner=ahmed
kubectl get pods -l stage=production
kubectl get pods -l 'stage in (production, development)'

•••••• Annotations

✅Annotations store non-identifying metadata used by external tools.
     No selectors apply here (unlike labels).

•••••• Node Affinity & Anti-Affinity

Affinity is a more powerful version of nodeSelector. It supports:
    ● flexible matching rules
    ● soft preferences
    ● pod-to-pod placement rules

•••••• Taints & Tolerations

Taints repel Pods from nodes.
Example:
kubectl taint nodes node1 key=value:NoSchedule

Remove taint:
kubectl taint nodes node1 key=value:NoSchedule-

⚙ ConfigMap

ConfigMaps store configuration like:
    ● env values

    ● configs

    ● ports

    ● args

✅ keeps configuration separated from Pod YAML.

•••••• Volume

Volumes are Pod-level storage shared across containers in the Pod.

✅ Data survives container restarts
❌ Removed when the Pod is removed (unless PV/PVC used)

4️⃣ kubectl Commands (Essentials)

✅ kubectl Syntax

kubectl [command] [TYPE] [NAME] [flags]

Examples:

kubectl get pod pod1
kubectl get pods pod1
kubectl get po pod1
kubectl get pods
kubectl describe pod pod1
kubectl delete pod pod1

✅ Most Common kubectl Commands

PODs

kubectl get pods
kubectl get pods -A
kubectl describe pod <pod>
kubectl get pod <pod> -o wide
kubectl logs <pod>
kubectl exec -it <pod> -- sh

Deployments

kubectl get deploy
kubectl create -f deployment.yaml
kubectl apply -f deployment.yaml
kubectl rollout status deploy/<name>
kubectl rollout history deploy/<name>
kubectl rollout undo deploy/<name> --to-revision=2

Services

kubectl get svc
kubectl describe svc <svc>
kubectl expose deploy nginx --port=80 --type=NodePort

5️⃣ Kubernetes YAML Basics

✅ Why YAML?

YAML is a superset of JSON, but:

    ● easier to read

    ● supports comments

    ● uses fewer characters

✅ Required Fields in Kubernetes YAML

Every Kubernetes YAML must include:
    ● apiVersion

    ● kind

    ● metadata

    ● spec

Example Pod YAML:
apiVersion: v1
kind: Pod
metadata:

   name: website
   labels:

       name: web
spec:

   containers:
       - name: web-server
          image: nginx
          ports:
              - containerPort: 80

6️⃣ Kubernetes Installation (kubeadm on
CentOS)

✅ Step 1: Prepare All Nodes

Configure /etc/hosts

vim /etc/hosts

Example:
192.168.179.133 k8s-master
192.168.179.131 node01
192.168.179.132 node02

Firewall Configuration (Master)

firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=2379-2380/tcp
firewall-cmd --permanent --add-port=10250/tcp
firewall-cmd --permanent --add-port=10251/tcp
firewall-cmd --permanent --add-port=10252/tcp
firewall-cmd --permanent --add-port=10255/tcp
firewall-cmd --reload

Worker nodes:
firewall-cmd --permanent --add-port=10251/tcp
firewall-cmd --permanent --add-port=10252/tcp
firewall-cmd --reload

Check firewall rules:
firewall-cmd --list-all

Enable Kernel Module + IPTables

cat <<EOF > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1

EOF

sysctl --system
modprobe br_netfilter
echo '1' > /proc/sys/net/bridge/bridge-nf-call-iptables

Disable SELinux

setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

Disable Swap

swapoff -a

Edit /etc/fstab and comment swap line.

✅ Install Docker

yum install -y yum-utils device-mapper-persistent-data
yum-config-manager --add-repo
https://download.docker.com/linux/centos/docker-ce.repo
yum install -y docker-ce
systemctl enable docker
systemctl start docker

✅ Install Kubernetes Packages

Create repo:
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes

baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86
_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg

            https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF

Install:

yum install -y kubelet kubeadm kubectl
systemctl enable kubelet
systemctl start kubelet

✅ Step 2: Initialize Master Node

kubeadm init --apiserver-advertise-address=10.0.15.10
--pod-network-cidr=10.244.0.0/16

Setup kubeconfig:

mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

Install flannel:

kubectl apply -f
https://raw.githubusercontent.com/coreos/flannel/master/Documentation/
kube-flannel.yml

Verify:

kubectl get nodes
kubectl get pods -A

✅ Step 3: Join Worker Nodes

Run this on workers (from init output):
kubeadm join <MASTER_IP>:6443 --token <TOKEN>
--discovery-token-ca-cert-hash sha256:<HASH>

Verify in master:
kubectl get nodes
kubectl get pods -A
```

<sub>Source: Kubernetes/Kubernetes Interview Handbook; Kubernetes/kubenetts q; Kubernetes/kubernetsinterview</sub>

## 201. API Server (kube-apiserver)

```text
The main entry point for all cluster operations.
It:

    ● receives commands from kubectl, UI, or automation
    ● validates requests
    ● coordinates everything in Kubernetes
```

<sub>Source: Kubernetes/Kubernetes Interview Handbook</sub>

## 202. Replication Controller

```text
Ensures the specified number of Pod replicas are running at all times.
```

<sub>Source: Kubernetes/Kubernetes Interview Handbook</sub>

## 203. How does Kubernetes networking work?

```text
Explain the Pod-to-Pod communication.
Answer:
Kubernetes networking is based on a flat network model, where all pods can communicate
with each other without NAT (Network Address Translation), regardless of the node they’re
on.
Core Networking Rules:

    1. Every pod gets its own IP address.
    2. All pods can reach each other directly via IP.
    3. Containers within a pod share the same network namespace (localhost).
    4. Communication between pods across nodes is handled by CNI plugins (e.g., Calico,

         Flannel, Cilium).
Pod-to-Pod Communication Steps:

    • Pod A wants to reach Pod B using Pod B’s IP.
    • If both pods are on the same node: traffic stays local.
    • If on different nodes: the packet is routed via virtual network interfaces provided by

         the CNI plugin.
Example Tools:

    • kubectl exec to test network:
kubectl exec -it pod-a -- curl <pod-b-ip>:<port>
Why It Matters:
Understanding pod communication helps in debugging network issues, setting up network
policies, and optimizing inter-service communication.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; all devops interview; devops over all/1785088563664</sub>

## 204. What is the difference between a Deployment and a StatefulSet in Kubernetes?

```text
A Deployment is used for stateless applications where the state of the application does not
need to be preserved. It manages replica sets and ensures that the desired number of pod
replicas are running.
A StatefulSet, on the other hand, is used for stateful applications where each pod needs to
be uniquely identified and must retain its state even after rescheduling. It assigns a stable
identity (DNS name and persistent volume) to each pod.
Key differences:

    • Pod Identity: StatefulSet pods have stable hostnames (e.g., web-0, web-1) while
         Deployment pods do not.

    • Storage: StatefulSets are typically used with persistent volume claims (PVCs) that are
         retained even when pods are deleted.

    • Scaling behavior: StatefulSets create/delete pods in order, while Deployments do it
         in parallel.

Example Use Case:
    • Deployment: Web servers, microservices.
    • StatefulSet: Databases like MySQL, MongoDB, Kafka.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; all devops interview; devops over all/1785088563664</sub>

## 205. Explain how Kubernetes handles rolling updates and rollbacks.

```text
Kubernetes supports rolling updates using the Deployment controller. It updates pods in a
controlled fashion to minimize downtime. The process gradually replaces old pods with new
ones, ensuring that some pods are always running.
Key Concepts:

    • RollingUpdate Strategy: Default update strategy in Deployments.
             o maxUnavailable: How many pods can be unavailable during the update.
             o maxSurge: How many extra pods can be created during the update.

Rollback:
If a rollout fails or a bug is introduced, Kubernetes allows you to rollback to the previous
version using:
bash
CopyEdit
kubectl rollout undo deployment <deployment-name>
Commands:
bash
CopyEdit
kubectl rollout status deployment my-deployment
kubectl rollout history deployment my-deployment
kubectl rollout undo deployment my-deployment
Benefits:

    • Zero-downtime deployment.
    • Version tracking of rollouts.
    • Fast recovery from bad deployments.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 206. How does Kubernetes handle pod scheduling?

```text
Kubernetes uses the Scheduler to assign pods to nodes in the cluster based on resource
availability, constraints, and other scheduling policies.
Scheduling Steps:

    1. Predicate Phase: Filters nodes that don't meet pod requirements (e.g., resource
         requests, taints).

    2. Priority Phase: Prioritizes nodes based on constraints like affinity and anti-affinity
         rules, resource usage, etc.

    3. Binding Phase: Assigns the pod to the selected node.
Types of Scheduling Constraints:

    • Node Affinity: Scheduling based on node labels.
    • Taints and Tolerations: Restricting pod scheduling on specific nodes.
    • Pod Affinity/Anti-Affinity: Scheduling based on other pods in the cluster.
Example:
affinity:
 nodeAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
    nodeSelectorTerms:
    - matchExpressions:
     - key: "kubernetes.io/hostname"

      operator: In
      values:
      - node1
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 207. What is the role of Kubernetes Ingress and how does it differ from a Service?

```text
An Ingress is a Kubernetes resource that manages external access to services, typically
HTTP/HTTPS traffic. It acts as a Layer 7 (application layer) reverse proxy.

Service vs Ingress:

Feature Service                   Ingress

Layer  L4 (TCP/UDP)               L7 (HTTP/HTTPS)

Purpose Expose internal or external service Expose multiple services under a single IP

Port-based Yes                    No (path/host-based rules)

TLS Support Manually via Service/LoadBalancer Built-in SSL termination

Example Ingress YAML:
apiVersion: networking.k8s.io/v1

kind: Ingress
metadata:
 name: web-ingress
spec:
 rules:
 - host: example.com

  http:
    paths:
    - path: /app1
     pathType: Prefix
     backend:

      service:
        name: app1-service
        port:
         number: 80
Ingress Controllers (e.g., NGINX, Traefik) are required to implement ingress rules.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 208. What is a Kubernetes Job and how does it differ from a Deployment?

```text
A Job in Kubernetes is used to run one-time or batch tasks that terminate once completed
successfully. It ensures that a pod runs to completion (success or failure) and can be retried
if it fails.
A Deployment, by contrast, is used for long-running, stateless applications that must be
kept running continuously.
Use Cases for Job:

    • Database migrations
    • Sending notification emails
    • Data backups
Types of Jobs:
    • One-off Job: Runs a pod to completion once.

    • Parallel Job: Runs multiple pods in parallel.
    • Completions & Parallelism: Controls number of successful completions and

         concurrent pods.
Example YAML:
apiVersion: batch/v1
kind: Job
metadata:
 name: hello
spec:
 template:

  spec:
    containers:
    - name: hello
     image: busybox
     command: ["echo", "Hello World"]
    restartPolicy: Never
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 209. Explain Kubernetes Pod affinity and anti-affinity with examples.

```text
Affinity allows you to constrain which nodes or pods your pod can be scheduled with.

    • Node Affinity: Schedule pods based on node labels.
    • Pod Affinity: Schedule pods near other pods (e.g., same zone).
    • Pod Anti-Affinity: Schedule pods away from other pods (e.g., for high availability).
Pod Affinity Example:
affinity:
 podAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - labelSelector:
     matchLabels:

      app: myapp
    topologyKey: "kubernetes.io/hostname"
Pod Anti-Affinity Example:
affinity:
 podAntiAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - labelSelector:
     matchLabels:

      app: myapp
    topologyKey: "kubernetes.io/hostname"
Benefits:
    • High availability
    • Resource optimization
    • Fault isolation
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 210. What is Kubernetes Horizontal Pod Autoscaler (HPA) and how is it configured?

```text
The Horizontal Pod Autoscaler (HPA) automatically adjusts the number of replicas of a pod
based on observed metrics (e.g., CPU, memory, custom metrics).
How it works:

    • HPA monitors the metrics (usually from the Metrics Server) and adjusts pod replicas
         to meet the target utilization.

Configuration Example:
kubectl autoscale deployment myapp --cpu-percent=50 --min=1 --max=10
Custom Metrics:
To scale based on custom metrics, you need to use an adapter like the Prometheus Adapter.
HPA YAML Example:

apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
 name: myapp-hpa
spec:
 minReplicas: 2
 maxReplicas: 10
 metrics:

  - type: Resource
    resource:
     name: cpu
     target:

      type: Utilization
      averageUtilization: 50
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 211. Describe the pod:

```text
kubectl describe pod <pod-name>
Check events at the bottom — look for image pull errors, scheduling issues, resource limits.

    2. Check logs:
kubectl logs <pod-name>
If multiple containers:
kubectl logs <pod-name> -c <container-name>

    3. Check status:

kubectl get pods
Look for status like CrashLoopBackOff, ImagePullBackOff, Pending.

    4. Exec into container (if running):
kubectl exec -it <pod-name> -- /bin/sh

    5. Use ephemeral debug containers:
kubectl debug -it <pod-name> --image=busybox

    6. Check node status:
kubectl get nodes
kubectl describe node <node-name>
Common Issues:

    • Missing ConfigMap/Secret
    • Insufficient resources
    • Incorrect image or tag
    • Network policy restrictions
    • Node taints or affinity rules
```

<sub>Source: 2/devops-interview-part-04; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; Kubernetes/kubernetes resources ; Kubernetes/kubernetsinterview</sub>

## 212. What is the difference between Horizontal and Vertical Pod Autoscaling?

```text
Feature     Horizontal Pod Autoscaler (HPA) Vertical Pod Autoscaler (VPA)

What it scales Number of pods                    CPU/memory requests and limits

Based on    CPU, memory, custom metrics Historical and current resource usage

Common use case Scale web apps                   Optimize resource usage in batch jobs

Challenges  Needs metrics server                 May restart pods to apply changes

Horizontal Example:

kubectl autoscale deployment myapp --cpu-percent=70 --min=2 --max=5
Vertical Example (VPA Custom Resource):
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
 name: myapp-vpa
spec:
 targetRef:

  apiVersion: "apps/v1"
  kind: Deployment
  name: myapp
 updatePolicy:
  updateMode: "Auto"
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 213. What are Kubernetes Volumes and how do they differ from Docker volumes?

```text
In Kubernetes, a Volume is a directory accessible to containers in a pod that is preserved
across container restarts.
Differences from Docker Volumes:

    • Kubernetes volumes are tied to the pod's lifecycle, not the container.
    • Kubernetes supports different volume types (e.g., hostPath, emptyDir, configMap,

         persistentVolumeClaim).
Common Volume Types:

    • emptyDir: Temporary storage shared between containers.
    • hostPath: Maps a file/directory from the host node.
    • persistentVolumeClaim: For persistent storage (e.g., AWS EBS, NFS).
Example:
volumes:
- name: data
 emptyDir: {}
Benefits:
    • Share data between containers.
    • Preserve logs or cache.
    • Mount external storage (persistent).
```

<sub>Source: Kubernetes/Kubernetes Ques Answer; Kubernetes/kubenetts q</sub>

## 214. What are Kubernetes Affinity and Anti-Affinity rules?

```text
Affinity and Anti-Affinity rules are used to influence pod scheduling based on the presence
or absence of other pods or node characteristics.

    • Pod Affinity: Ensures pods are scheduled on nodes that already have certain pods.
    • Pod Anti-Affinity: Ensures pods are not scheduled on nodes that have certain pods.
Example of Pod Affinity:
affinity:
 podAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - labelSelector:
     matchLabels:

      app: myapp
    topologyKey: "kubernetes.io/hostname"
Example of Pod Anti-Affinity:
affinity:
 podAntiAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - labelSelector:
     matchLabels:

      app: myapp

    topologyKey: "kubernetes.io/hostname"
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 215. How do Kubernetes Probes (liveness, readiness, startup) work?

```text
Probes check the health and status of containers:

    1. Liveness Probe:
             o Checks if the app is alive.
             o If it fails, the container is restarted.

    2. Readiness Probe:
             o Checks if the app is ready to serve traffic.
             o If it fails, the pod is removed from Service endpoints.

    3. Startup Probe:
             o Checks if the app has started correctly (for slow-starting apps).
             o Disables liveness/readiness checks until success.

Example Liveness Probe:
livenessProbe:
 httpGet:

  path: /healthz
  port: 8080
 initialDelaySeconds: 5
 periodSeconds: 10
Importance:

    • Prevents sending traffic to broken apps.
    • Enables self-healing behavior.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 216. What are Init Containers in Kubernetes and why are they used?

```text
Init Containers are specialized containers that run before the main application container in
a pod. They are used to perform setup tasks such as:

    • Waiting for a service to become available
    • Cloning a git repository
    • Setting environment preconditions
Features:
    • Run sequentially before app containers.
    • Must complete successfully before main containers start.
    • Support different images and tools than main containers.
Example:

initContainers:
- name: wait-for-db
 image: busybox
 command: ['sh', '-c', 'until nslookup mydb; do echo waiting; sleep 2; done']
Benefits:

    • Separation of concerns.
    • Improved modularity and debugging.
    • Retry logic before main workload runs.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 217. Explain Kubernetes PersistentVolumes (PV) and PersistentVolumeClaims (PVC).

```text
PersistentVolume (PV) is a piece of storage in the cluster that has been provisioned by an
admin or dynamically via StorageClass.
PersistentVolumeClaim (PVC) is a request for storage by a user, specifying size and access
mode.
Workflow:

    1. Admin creates a PV or defines a StorageClass.
    2. User creates a PVC.
    3. Kubernetes binds a matching PV to the PVC.
    4. Pod mounts the PVC.
Example PVC:
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: mypvc
spec:

 accessModes:
  - ReadWriteOnce
 resources:
  requests:
    storage: 1Gi
Access Modes:

    • ReadWriteOnce — one node read/write.
    • ReadOnlyMany — multiple nodes read-only.
    • ReadWriteMany — multiple nodes read/write.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 218. How does Kubernetes handle high availability (HA) for control plane components?

```text
To achieve high availability for the Kubernetes control plane:

    1. Multiple API Servers: Deploy multiple kube-apiserver instances behind a load
         balancer.

    2. Etcd Cluster: Set up a distributed etcd cluster with an odd number of nodes (3, 5,
         etc.) to ensure quorum.

    3. Control Plane Pods: Deploy multiple replicas of components like kube-scheduler and
         kube-controller-manager.

Example:
apiVersion: v1
kind: Service
metadata:
 name: api-server
spec:

 ports:
  - port: 6443
 selector:
  app: kube-apiserver
Best Practices:

    • Use an external load balancer to distribute traffic to API servers.
    • Ensure proper backup and disaster recovery strategies for etcd.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 219. What is the role of etcd in a Kubernetes cluster?

```text
etcd is a distributed key-value store used by Kubernetes to store all cluster data. It acts as
the source of truth for the Kubernetes control plane.
Responsibilities:

    • Stores configuration data, cluster state, secrets, and service discovery info.
    • Supports consistent reads and writes across the cluster.
Key Features:
    • Highly available and distributed.
    • Uses Raft consensus algorithm for leader election and consistency.
    • Requires backup and disaster recovery strategy.

Security Considerations:
    • TLS encryption.
    • Authentication and access control.

Command Example:
To view keys in etcd (if directly accessing):
ETCDCTL_API=3 etcdctl get "" --prefix --keys-only
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 220. How does Kubernetes handle cluster upgrades?

```text
Kubernetes handles cluster upgrades in a rolling fashion to minimize downtime. The upgrade
process includes:

    1. Control Plane Upgrades:
             o Upgrade kube-apiserver, kube-controller-manager, kube-scheduler first.
             o Ensure backward compatibility with existing nodes.

    2. Node Upgrades:
             o Upgrade nodes one at a time to avoid disrupting the entire cluster.
             o Use kubectl drain to evict pods and kubectl uncordon to bring nodes back
                  online.

Best Practices:
    • Test the upgrade in a non-production environment.
    • Upgrade kubelet and kubectl to the matching version after upgrading the control
         plane.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 221. What are Kubernetes DaemonSets and give a real-world use case?

```text
A DaemonSet ensures that a copy of a pod runs on every node (or a subset of nodes) in the
cluster.
Use Cases:

    • Running a node-level monitoring agent (e.g., Prometheus Node Exporter).
    • Running a log collector (e.g., Fluentd, Filebeat).
    • Running a storage driver or system daemon.
Behavior:
When a new node is added to the cluster, the DaemonSet controller automatically schedules
the pod on the new node.
Sample YAML:
yaml

CopyEdit
apiVersion: apps/v1
kind: DaemonSet
metadata:
 name: fluentd
spec:
 selector:

  matchLabels:
    name: fluentd
 template:
  metadata:
    labels:
     name: fluentd
  spec:
    containers:
    - name: fluentd
     image: fluent/fluentd
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 222. How does Kubernetes handle Secrets and how can you access them in a pod?

```text
Secrets in Kubernetes store sensitive data such as passwords, OAuth tokens, and SSH keys in
base64-encoded format.
Creating a Secret:
kubectl create secret generic db-secret --from-literal=username=admin --from-
literal=password=pass123
Accessing in Pod (Environment Variables):
env:
- name: DB_USER
 valueFrom:

  secretKeyRef:
    name: db-secret
    key: username
Accessing as Volume:
volumes:
- name: secret-volume
 secret:

  secretName: db-secret
Security Best Practices:

    • Use RBAC to restrict access.
    • Use external secret managers (e.g., HashiCorp Vault, AWS Secrets Manager).
    • Enable encryption at rest for etcd.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 223. What are taints and tolerations in Kubernetes?

```text
Taints are applied to nodes to prevent pods from being scheduled on them unless the pod
has a matching toleration.
Syntax for taint:
kubectl taint nodes <node-name> key=value:NoSchedule
Toleration in Pod:
tolerations:
- key: "key"
 operator: "Equal"
 value: "value"
 effect: "NoSchedule"
Taint Effects:

    • NoSchedule: Pod will not be scheduled unless it tolerates the taint.
    • PreferNoSchedule: Avoid scheduling if possible.
    • NoExecute: Pod is evicted if already running.
Use Cases:
    • Reserve nodes for specific workloads (e.g., GPU jobs).
    • Ensure critical workloads get priority on dedicated nodes.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer</sub>

## 224. What are sidecar containers and how are they used in Kubernetes?

```text
A sidecar container is a helper container that runs in the same pod as the main application
and provides supporting functionality.
Common Use Cases:

    • Logging agents (e.g., Filebeat)
    • Proxies (e.g., Envoy in Istio)
    • Data synchronization tools
    • Service mesh communication
Example:
containers:
- name: app
 image: myapp
- name: sidecar
 image: busybox
 command: ["tail", "-f", "/dev/null"]
Key Points:
    • Shares the same network namespace and volumes.
    • Can start and stop independently of the main container.
    • Promotes modularity and separation of concerns.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 225. What is Kubernetes' kubectl and what are some useful commands?

```text
kubectl is the command-line tool for interacting with the Kubernetes cluster. It
communicates with the Kubernetes API server to perform actions on the cluster.
Common Commands:

    • Get Resources: kubectl get pods, kubectl get services
    • Create Resources: kubectl apply -f <file>.yaml
    • Describe Resources: kubectl describe pod <pod-name>
    • Delete Resources: kubectl delete pod <pod-name>
    • Logs: kubectl logs <pod-name>
    • Exec: kubectl exec -it <pod-name> -- /bin/bash
Useful Flags:
    • -n <namespace>: Specify the namespace.
    • -o wide: Show extra details.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 226. How do you perform a rolling restart of a deployment in Kubernetes?

```text
To trigger a rolling restart of a Deployment (without changing the image or YAML), use:
kubectl rollout restart deployment <deployment-name>
Why It's Used:

    • To pick up new ConfigMap or Secret values.
    • To refresh application state without downtime.
    • To clear out memory leaks or stuck connections.
Alternative Method:
Patch a dummy label to trigger the rollout:
kubectl patch deployment <deployment-name> -p \
'{"spec":{"template":{"metadata":{"annotations":{"restartedAt":"'$(date +%s)'"}}}}}'
Check Progress:
kubectl rollout status deployment <deployment-name>
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 227. What is Kubernetes Pod Disruption Budget (PDB)?

```text
A PodDisruptionBudget ensures that a minimum number or percentage of pods in a
deployment/statefulset remain available during voluntary disruptions, such as:

    • Node drain
    • Rolling updates
    • Maintenance tasks
PDB Example:
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
 name: myapp-pdb
spec:
 minAvailable: 2
 selector:
  matchLabels:
    app: myapp
Key Parameters:
    • minAvailable: Minimum pods that must be running.
    • maxUnavailable: Maximum pods that can be down.

Note:
PDB does not apply to involuntary disruptions (e.g., hardware failure).
```

<sub>Source: Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 228. How does Kubernetes manage container resource limits?

```text
Resource limits are set using resources.requests and resources.limits in pod specs.

    • requests: Minimum guaranteed resources.
    • limits: Maximum allowed resources.
Example:
resources:
 requests:
  memory: "128Mi"
  cpu: "500m"
 limits:
  memory: "256Mi"
  cpu: "1"
Impact:
    • Scheduler uses requests to place pods.
    • Container exceeding limits can be throttled (CPU) or OOMKilled (memory).
Best Practices:
    • Set both requests and limits to avoid over-provisioning or contention.
    • Use LimitRange and ResourceQuota to enforce defaults and caps.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 229. What is the purpose of kubelet in Kubernetes?

```text
The kubelet is an agent that runs on each node in the cluster and ensures the containers in
the pods are running as expected.
Responsibilities:

    • Watches the API server for pod specifications and ensures the desired state is met on
         the node.

    • Monitors containers and restarts them if necessary (e.g., if they crash).
    • Reports node health to the API server.
Example:
kubectl get nodes
Key Points:
    • Runs as a background process on each node.
    • Communicates with the kube-apiserver.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer</sub>

## 230. What is Kubernetes ServiceAccount and how is it used for API access?

```text
A ServiceAccount provides an identity for pods to interact with the Kubernetes API.
Key Features:

    • Service accounts are used for API authentication.
    • They allow fine-grained RBAC policies to control access.
    • A default service account is automatically created in each namespace.
Usage Example:
    1. Create a service account:
    2. kubectl create serviceaccount myapp-sa
    3. Grant permissions using RBAC:
    4. apiVersion: rbac.authorization.k8s.io/v1
    5. kind: RoleBinding

6. metadata:
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 231. What is the purpose of kubectl drain and kubectl cordon?

```text
These commands are used for node maintenance.

    • kubectl cordon: Marks a node as unschedulable, preventing new pods from being
         scheduled on it.

    • kubectl drain: Evicts all pods from the node, marking the node as unschedulable and
         preparing it for maintenance.

Example:
kubectl cordon node1
kubectl drain node1 --ignore-daemonsets
Use Cases:

    • Draining a node before maintenance (e.g., upgrading hardware or OS).
    • Temporarily isolating a node from the cluster.
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 232. What are Kubernetes Endpoints and how are they related to Services?

```text
Endpoints are objects that represent the IP addresses of the pods that back a Kubernetes
Service.

    • When a Service is created, Kubernetes automatically creates Endpoints objects that
         match the pods selected by the Service's label selector.

How They Work:
    • The Service proxy forwards requests to the endpoints associated with the service.
    • When a pod is added or removed, the list of endpoints is updated.

Example:
kubectl get endpoints my-service
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 233. Define a PV (storage resource).

```text
2. Create a PVC (a pod requesting storage).
    3. Kubernetes binds the PVC to an appropriate PV.

Example:
apiVersion: v1
kind: PersistentVolume
metadata:
 name: my-pv

spec:
 capacity:
  storage: 10Gi
 accessModes:
  - ReadWriteOnce
 persistentVolumeReclaimPolicy: Retain
 hostPath:
  path: "/mnt/data"
Example of PVC:
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: my-pvc
spec:
 resources:
  requests:

    storage: 5Gi
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 234. What are Kubernetes Persistent Volumes (PV) and Persistent Volume Claims (PVC)?

```text
Persistent Volumes (PVs) are resources in the cluster that provide durable storage,
independent of the lifecycle of individual pods.

    • A Persistent Volume Claim (PVC) is a request for storage, specifying size and access
         modes.

Workflow:
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 235. How do you perform debugging in Kubernetes when a pod is not starting?

```text
When a pod fails to start, you can debug it using several tools:
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 236. name: myapp-sa

```text
11. namespace: default
12. roleRef:
13. kind: Role
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 237. name: admin

```text
15. apiGroup: rbac.authorization.k8s.io
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 238. name: myapp-sa-binding

```text
8. subjects:
9. - kind: ServiceAccount
```

<sub>Source: Kubernetes/Kubernetes Ques Answer</sub>

## 239. We either.

```text
• Add the secret in our pod YAML using imagePullSecrets , or
 • Attach it once to the service account (like default ) so all pods

    can use it.

4. Kubernetes uses that secret to login to the registry and pull the
image.

Network Policy (Kubernetes)

A NetworkPolicy in Kubernetes is a resource that controls how pods
communicate with each other and with the outside world.

It helps allow or block traffic between pods based on rules like
labels, namespaces, ports, and IP blocks.

•••••• 1. Application Architecture Example

Imagine a typical 3-tier app deployed in Kubernetes:

  • Frontend Pod (Web) → Port 80

  • Backend Pod (App logic) → Port 443

  • Database Pod (DB) → Port 3306

The flow of a user request looks like this:

User → Frontend → Backend → Database

This is the normal communication flow — it happens in two
directions:

•••••• 2. Types of Network Flows

 1. Ingress
     Traffic coming into a pod from outside (e.g., User to Frontend)

 2. Egress
     Traffic going out of a pod (e.g., Backend calling the Database)

⚠️ 3. Default Kubernetes Behavior

By default:

•••••• All pods can talk to all other pods in the cluster!
 ✅ • Frontend can talk to Backend
 ✅ • Backend can talk to Database

 • But Frontend can also talk directly to Database

  ⚠️Traffic going out of a pod (e.g., Backend calling the Database)
        3. Default Kubernetes Behavior
    By default:

•••••• • All pods can talk to all other pods in the cluster!
  ✅ Frontend can talk to Backend
  ✅ Backend can talk to Database

    But Frontend can also talk direc

 • Database can also reply directly to Frontend

This is not secure — it breaks the proper layered access.

•••••• 4. Why We Need Network Policies

We want to control which pods can talk to which — for security and
proper design.

So we write Network Policies like:

 • Frontend cannot access Database

 • Frontend can only talk to Backend

 • Backend can talk to DB

 • DB cannot talk to Frontend directly

•••••• 5. CNI Plugins and Policy Enforcement

 • Kubernetes needs a CNI plugin that supports Network Policies.

 • Kind uses kindnet by default — it does not support enforcing
    network policies.

 • So we install Calico (or Cilium) to support and enforce network
    policies in Kind.

️ Scenario: NetworkPolicy to Control Access

Between Frontend → Backend → DB

We’ll do this in a structured way:

1️⃣ Create 3 Deployments + 3 Services

 • frontend
 • backend
 • database
Each Deployment will:
 • Have labels like role: front , role: back , role: db
 • Have its own ClusterIP service

2️⃣ Default Behavior (No Network Policy)

 • We kubectl exec into any pod (e.g., frontend pod)
 • We can curl all services (backend, db)

 • That means: all pods can access all pods

 curl backend → OK
 curl db → OK
 curl frontend from db → OK

⚠️ This is insecure

3️⃣ Use telnet Instead of curl for DB Testing

Since DB doesn’t give response on curl , we’ll use telnet :

     apt update && apt install -y telnet
     telnet db 3306

4️⃣ Create Initial Network Policy

Now we want to restrict the access:
 • Frontend can talk to Backend
 • Backend can talk to Database
 • Frontend should NOT talk to Database

 • Database should NOT talk to Frontend

5️⃣ How to Write the Network Policy

We’ll write a NetworkPolicy that allows Ingress traffic only from the
pod that has role=front .

Example:

     apiVersion: networking.k8s.io/v1
     kind: NetworkPolicy
     metadata:

        name: allow-front-to-back
     spec:

        podSelector:
            matchLabels:
               role: back

        policyTypes:
        - Ingress
        ingress:
        - from:

            - podSelector:
                  matchLabels:
                     role: front

 • This means: Only frontend pods can talk to backend

❌ • All others (e.g., DB or other) → denied

Repeat similar for backend → db

6️⃣ Add Egress Control (Optional)

We can also control who a pod can talk to (egress)

Example: Backend should only be allowed to talk to DB:

     apiVersion: networking.k8s.io/v1
     kind: NetworkPolicy
     metadata:

        name: back-egress-to-db
     spec:

        podSelector:
            matchLabels:
               role: back

        policyTypes:
        - Egress
        egress:
        - to:

            - podSelector:
                  matchLabels:
                     role: db

7️⃣ Test the Policy

Now test again:

✅ •  curl backend from frontend → OK

• curl db from frontend → Denied

• telnet db 3306 from backend → OK

• curl frontend from db → Denied

✅ Final Setup Flow:

Frontend → Backend → DB

❌| ^
    — — — — — — — — — — — |

Visual Guide: How TLS, mTLS, and
Certificates Work in Kubernetes

A simplified look at how Kubernetes uses certificates for secure
communication and authentication between components.

Traditional TLS vs Mutual TLS (mTLS)

The diagram shows the key difference between traditional TLS and
mutual TLS:

 • In Traditional TLS, only the server presents a certificate. It’s
    like when we visit a website — our browser checks if the site is
    secure, but the site doesn’t check who we are.

                                         Secure Connection Proof:
           Our browser shows this like to confirm the site is real and the connection is safe.

 • In Mutual TLS (mTLS), both the client and the server present
    certificates. It’s like a secure handshake where both parties
    verify each other’s identity.

•••••• This extra layer of trust is especially important in Kubernetes

environments — like when two internal services (e.g., frontend and

backend) communicate. mTLS ensures that only trusted
components talk to each other.

                          ...

The diagram shows how cert-manager helps handle certificates
automatically inside Kubernetes.
It works with tools like Let’s Encrypt, Vault, or Venafi (called Issuers)
to request and renew certificates for us.
These certificates are saved as Kubernetes secrets and used to secure
communication using TLS or mTLS.

Mutual TLS Authentication — MySQL Example

The diagram shows how mutual TLS (mTLS) works between a
MySQL client and server.

Both the client and server get certificates from the same Certificate
Authority (CA).

Before connecting, they check each other’s certificates to make sure
they’re trusted.

This way, both sides are verified, making the connection secure and
trustworthy.

https://medium.com/@shirishareddy.yasa
```

<sub>Source: Kubernetes/Kubernetes Security Interview Concepts</sub>

## 240. Assigning Permissions

```text
Just like human users, we can assign roles to service accounts using:

 • RoleBinding (within a namespace)

 • ClusterRoleBinding (for cluster-wide access)

 1. Example:
     If Jenkins needs to deploy apps, we create a jenkins-service-
    account , and bind it to a role that gives it the required access
    (like create pods, manage deployments, etc.).

•••••• Analogy

Imagine we join a new department in a company (a namespace in
Kubernetes).

 • The company automatically gives every department a generic
    access badge (default service account).

 • If a machine (pod) is installed in that department, it gets that
    default badge unless we request a specific one.

This ensures the machine has some identity if it ever needs to ask for
internal resources or perform tasks.

•••••• Why Not Use Human Users?

Let’s say there are 100 people in the Operations team. If we use their
personal accounts to run automation like Jenkins pipelines:

 • Logs will show who ran it, even if it was triggered by code.

 • If a person leaves the company, automation breaks.

 • It’s insecure, unscalable, and hard to manage.

Service accounts solve all this: consistent identity, proper RBAC,
easily manageable.

Use Case:

When a pod runs, it pulls the container image from a registry (like
Docker Hub or ECR).
If the image is in a public registry, no login is needed.
But if the image is in a private registry, Kubernetes needs
credentials to pull that image.

Solution: Image Pull Secret

Kubernetes uses an imagePullSecret to store Docker registry
credentials securely.
Then, it can use that secret to log in and pull the private image.

•••••• How to create an image pull secret?

Let’s say our Docker registry username is myuser and password is
mypassword .

     kubectl create secret docker-registry my-registr
        --docker-username=myuser \
        --docker-password=mypassword \
        --docker-server=https://index.docker.io/v1/

This creates a secret of type kubernetes.io/dockerconfigjson .

•••••• How to use it in a Pod?

In the pod YAML:

     apiVersion: v1
     kind: Pod
     metadata:

        name: private-image-pod
     spec:

        containers:
        - name: myapp

            image: myuser/myprivateimage:latest
        imagePullSecrets:
        - name: my-registry-secret

This tells the pod to use my-registry-secret to log in and pull the
image.

•••••• Do We need to add it for every pod?

Yes — by default, we have to specify imagePullSecrets for each pod
using a private image.

But we can attach this once to a ServiceAccount, and all pods using
that SA will use the secret.

•••••• Attach Image Pull Secret to Service Account

     kubectl patch serviceaccount default \
        -p '{"imagePullSecrets": [{"name": "my-registr

This adds the image pull secret to the default service account in the
namespace.
So now, any pod using the default SA will use the secret
automatically.

••••••

•••••• Where is the token stored?

When a pod is created using a service account, the API token (used
to talk to Kubernetes API) is auto-mounted at:

     /var/run/secrets/kubernetes.io/serviceaccount/to

But this is different from image pull secret.
This is for API access, while imagePullSecret is for pulling container
images.

•••••• In Simple Steps
```

<sub>Source: Kubernetes/Kubernetes Security Interview Concepts</sub>

## 241. Usage by Pods

```text
Every pod automatically uses the default service account of its
    namespace — unless we tell it to use a specific one.

                                                 Default

•••••• Why Does Every Namespace Have a Default

Service Account?

When Kubernetes creates a new namespace, it automatically creates
a default service account inside it.

•••••• The Reason: So Pods Can Talk to the Kubernetes

API (If Needed)

Here’s why:

 • When we deploy a Pod, that Pod might need to communicate
    with the Kubernetes API server — for example:

 • To check its own status.

 • To watch for ConfigMap changes.

 • To interact with other services.

 • Kubernetes needs a way to authenticate that Pod to the API
    server.

 • That’s where the default service account comes in — it’s like
    giving every Pod a badge saying:
     “Hi, I’m from namespace X. Here’s my identity.”

 • If we don’t explicitly assign a service account in our pod spec,
    Kubernetes assigns the default one in that namespace.
```

<sub>Source: Kubernetes/Kubernetes Security Interview Concepts</sub>

## 242. The Connection to the Server Was Refused

```text
22. Pods Stuck in ContainerCreating State
   23.RBAC Permission Denied Error
   24.Pod IP Not Reachable
   25.Kubelet Service Not Running
   26.Deployment Not Updating
   27. FailedAttachVolume
   28.Namespace Deletion Stuck
   29. Pods Stuck in Init State
   30. Ingress Shows 404
31-40
   31. Invalid Memory/CPU Requests
   32.Service NodePort Not Accessible
   33.Pods Not Being Scheduled
   34.Pod Cannot Connect to External Services
   35.Deployment Not Scaling Properly
   36.Cluster Autoscaler Not Adding Nodes
   37. API Server Timeout
   38. Pod Cannot Access ConfigMap
   39.DaemonSet Pods Not Deploying
   40. Pods Cannot Pull Secrets
41-50
   41.Service External-IP Pending

   42. Pod Terminated With Exit Code 137
   43.Failed to Start Pod Sandbox
   44.Helm Release Stuck in PENDING_INSTALL
   45.Ingress Returning 502 Bad Gateway
   46.Error: context deadline exceeded
   47. Volume Mount Permissions Denied
   48. Pods Exceeding Resource Quota
   49. Cluster Certificate Expired
   50.HPA Not Responding to Metrics
51-60
   51. Pod IP Conflict
   52.Service Account Not Found
   53.Pod Fails Liveness Probe
   54. Cannot Delete Namespace
   55.Cannot Access API from External Client
   56. Ingress Controller Pods CrashLooping
   57. Kubelet Certificate Rotation Failing
   58.Metrics Server Shows No Data
   59.DNS Resolution Intermittent
   60. Pod Cannot Access PersistentVolume
61-70
   61.Error: Forbidden when Running kubectl Commands
   62.Node Cannot Join Cluster
   63. API Server High Latency
   64.DaemonSet Pods Not Running on Specific Node
   65.Service Not Forwarding Traffic

   66.Error: Unauthorized when Accessing API Server
   67.Pod Logs Not Available
   68. Cannot Delete Stuck Pod
   69. Pods Restarting Frequently
   70.Cluster Nodes Unreachable
71-80
   71. Pods Stuck in ImagePullBackOff
   72.Node Disk Pressure Causes Pod Evictions
   73. Pod Cannot Access Secret
   74.PVC Pending Due to StorageClass Issues
   75.Cannot Scale Deployment Beyond Node Capacity
   76.CoreDNS Pods CrashLooping
   77.HPA Not Responding to Custom Metrics
   78.Pod Scheduling Ignored Node Selector
   79. Ingress SSL/TLS Configuration Fails
   80. Kube-proxy Failing
81-90
   81. Cluster Autoscaler Scaling Too Slowly
   82. Pod Logs Truncated
   83.Pods Stuck in Evicted State
   84.Pod Cannot Access Cluster Internal DNS
   85. PersistentVolume Stuck in Released State
   86.Job Failing to Complete
   87. ConfigMap Too Large
   88. Services Intermittently Unreachable
   89.Error: Connection Refused When Accessing Service

   90. Cluster High CPU Usage
91-100

   91.Pod Stuck in Pending Due to Node Affinity
   92.Control Plane Components Not Starting
   93. Pods Stuck in Terminating State
   94. Cluster Upgrade Fails
   95.Network Policy Blocking Traffic
   96.Pods Stuck in Unknown State
   97. PersistentVolume Not Resizing
   98. Ingress Redirect Loop
   99. Pod Security Context Misconfiguration
   100. Pods Overloaded Due to Missing HPA

                           Introduction

Kubernetes has become the de facto standard for container orchestration,
   enabling organizations to deploy, manage, and scale applications with ease.
   Despite its immense power and flexibility, managing Kubernetes clusters can be
   challenging, especially for newcomers and even experienced practitioners.

Kubernetes environments often present complex scenarios, with errors stemming
   from configuration mistakes, resource limitations, or underlying infrastructure
   issues.

This guide is designed to serve as a comprehensive resource for identifying and
   resolving the most common Kubernetes errors. From beginner-level issues such
   as CrashLoopBackOff and ImagePullBackOff to more advanced challenges like
   Ingress Redirect Loops or PersistentVolume Resizing, this guide covers a wide
   spectrum of scenarios. Each problem is broken down into its cause, along with
   step-by-step solutions, ensuring clarity and actionable insights.

Whether you are troubleshooting problems in development or production, the
   solutions provided here aim to reduce downtime, improve system reliability,
   and enhance your overall Kubernetes expertise. By systematically addressing
   these errors, Kubernetes practitioners can build robust, scalable, and resilient
   infrastructure for their applications.

This guide is an essential companion for developers, DevOps engineers, and
   administrators working with Kubernetes, providing not just solutions but also
   best practices to prevent these issues from recurring. Let’s dive into the world
   of Kubernetes problem-solving and unlock the full potential of this powerful
   orchestration platform.

Before diving into specific Kubernetes errors, start by checking these essential
   aspects to quickly identify potential root causes:

10 Most Important Things to Check for Diagnosing Kubernetes
Errors

Before diving into specific Kubernetes errors, start by checking these essential
aspects to quickly identify potential root causes:

Category           What to Check                   Command/Action

1. Pod Status      Verify if the pod is running,   kubectl get pods
                   pending, or in a failed state.

2. Pod Events      Check events for detailed       kubectl describe pod <pod-
                   information about the           name>
                   error.

3. Pod Logs        Review the application logs     kubectl logs <pod-name>
                   to identify runtime issues.

4. Node Status     Verify the status of nodes      kubectl get nodes
                   and ensure they are
                   healthy.

                   Ensure nodes have

5. Node Resources  sufficient CPU, memory,         kubectl describe node
                   and disk resources for          <node-name>

                   scheduling pods.

6. Service         Verify if endpoints for the     kubectl get endpoints
Endpoints          service are available and       <service-name>
                   correctly mapped.

7. Image           Ensure the container image kubectl describe pod <pod-
Availability
                   exists in the registry and is name> (Check for

                   accessible.                     ImagePullBackOff)

8. Resource        Check if the namespace has      kubectl describe
Quotas             sufficient quotas to allow      namespace <namespace-
                   the deployment of new           name>
                   pods.

Category           What to Check                Command/Action

9.                 Verify if PVCs are bound     kubectl get pvc

PersistentVolumes and available for the pods.

10. Ingress Rules  Check ingress configuration  kubectl describe ingress
                   and backend services to      <ingress-name>
                   ensure proper routing.

These are the first key areas to investigate when diagnosing Kubernetes errors
to quickly identify and resolve issues.

Error 1: CrashLoopBackOff Error

Cause:
The container is unable to start successfully and keeps restarting.

Solution:

   1. Check the logs of the failing pod to identify the issue.
       Example:
       kubectl logs <pod-name>

   2. Review the logs to understand the root cause of the issue. Common
       reasons include application misconfiguration, missing environment
       variables, or incorrect startup commands.

   3. Verify that the container image is built and pushed correctly to the
       registry.
       Example:
       docker build -t <image-name> .
       docker push <image-name>
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 243. Describe the namespace to identify the finalizers.

```text
Example:
       kubectl describe namespace <namespace-name>

   2. Remove the finalizers manually.
       Example:
       kubectl edit namespace <namespace-name>

   3. Delete the namespace again.
       Example:
       kubectl delete namespace <namespace-name>

Error 55: Cannot Access API from External Client
Cause:
The external client is unable to connect to the Kubernetes API.
Solution:

   1. Check the API server's endpoint and ensure it’s accessible.
       Example:
       kubectl cluster-info

   2. Verify the external client is using the correct kubeconfig.
   3. Open the API server port in the firewall if necessary.
   4. Test the connection using:

       Example:
       curl -k https://<api-server-ip>:<port>

Error 56: Ingress Controller Pods CrashLooping
Cause:
The ingress controller is unable to start due to configuration errors.
Solution:

   1. Check the ingress controller pod logs.
       Example:
       kubectl logs <ingress-pod-name>

   2. Verify the ingress controller configuration.
   3. Restart the ingress controller pods.

       Example:
       kubectl rollout restart deployment <ingress-controller-name>
   4. Test ingress functionality with a basic configuration.

Error 57: Kubelet Certificate Rotation Failing
Cause:
The kubelet cannot rotate its certificate due to permissions or expiration.
Solution:

   1. Check the kubelet logs for rotation errors.
       Example:
       journalctl -u kubelet

   2. Manually renew the kubelet certificate.
       Example:
       kubeadm certs renew kubelet

   3. Restart the kubelet service.
       Example:
       systemctl restart kubelet

Error 58: Metrics Server Shows No Data
Cause:
The metrics server is not collecting or reporting data.
Solution:

   1. Check the metrics server pod logs.
       Example:
       kubectl logs <metrics-server-pod> -n kube-system

   2. Verify that the metrics server is deployed with valid configurations.
   3. Restart the metrics server deployment.

       Example:
       kubectl rollout restart deployment metrics-server -n kube-system
   4. Test metrics collection using:
       Example:
       kubectl top pod

Error 59: DNS Resolution Intermittent
Cause:
CoreDNS is experiencing intermittent issues due to high load or configuration
errors.
Solution:

   1. Check the CoreDNS pod logs.
       Example:
       kubectl logs <coredns-pod-name> -n kube-system

   2. Scale up the CoreDNS deployment if the cluster has grown.
       Example:
       kubectl scale deployment coredns -n kube-system --replicas=<number>

   3. Update the CoreDNS ConfigMap with optimized configurations.

Error 60: Pod Cannot Access PersistentVolume
Cause:
The volume is not attached to the pod due to misconfiguration.
Solution:

   1. Check the PVC and PV status.
       Example:
       kubectl get pvc and kubectl get pv

   2. Ensure the PV and PVC are bound correctly.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 244. Describe the DaemonSet to identify the issue.

```text
Example:
       kubectl describe daemonset <daemonset-name>

   2. Check the node selector or tolerations in the DaemonSet configuration.
   3. Ensure that the nodes have sufficient resources to schedule the pods.
   4. Restart the DaemonSet.

       Example:
       kubectl rollout restart daemonset <daemonset-name>

Error 40: Pods Cannot Pull Secrets
Cause:
The pod is unable to access the secret due to incorrect permissions or
configuration.
Solution:

   1. Verify the secret exists.
       Example:
       kubectl get secret

   2. Check the pod description to ensure the secret is referenced correctly.
       Example:
       kubectl describe pod <pod-name>

   3. Recreate the secret if it's missing.
       Example:
       kubectl create secret generic <secret-name> --from-
       literal=<key>=<value>

   4. Restart the pods to apply the updated secret.

Error 41: Service External-IP Pending
Cause:
A LoadBalancer service is stuck in the Pending state because the cloud
provider's load balancer is not being provisioned.
Solution:

   1. Verify the cloud provider integration with the cluster.
       Example:
       kubectl get nodes -o wide (Check if the nodes have the correct cloud
       provider labels)

   2. Check the service description for details.
       Example:
       kubectl describe svc <service-name>

   3. Ensure that the cloud provider account has sufficient permissions to
       create load balancers.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 245. Describe the pod to see why it is not being scheduled.

```text
Example:
       kubectl describe pod <pod-name>

   2. Check for node taints that might prevent scheduling.
       Example:
       kubectl describe node <node-name>

   3. Update the pod's tolerations or affinity rules if necessary.
   4. Ensure sufficient resources are available on the nodes.

Error 34: Pod Cannot Connect to External Services
Cause:
The pod is unable to reach external services due to network configuration
issues.
Solution:

   1. Check the pod's network configuration.
       Example:
       kubectl exec <pod-name> -- ifconfig

   2. Verify the cluster's DNS configuration.
       Example:
       kubectl get svc -n kube-system | grep coredns

   3. Test external connectivity from within the pod.
       Example:
       kubectl exec <pod-name> -- curl <external-service-url>

   4. Update the network policies to allow egress traffic.

   Error 35: Deployment Not Scaling Properly
   Cause:
The deployment is not scaling the number of replicas as expected.
   Solution:

       1. Verify the current number of replicas.
           Example:
           kubectl get deployment <deployment-name>

       2. Check for resource constraints on the nodes.
       3. Scale the deployment manually to test scaling functionality.

           Example:
           kubectl scale deployment <deployment-name> --replicas=<number>
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 246. If environment variables are missing, update the deployment configuration.

```text
Example:
       Edit the deployment using:
       kubectl edit deployment <deployment-name>
       Add the missing environment variables under the env section.

Error 2: ImagePullBackOff
Cause:
Kubernetes is unable to pull the container image from the registry.

Solution:

   1. Check the pod description to identify the error details.
       Example:
       kubectl describe pod <pod-name>

   2. Verify the image name and tag in your deployment configuration. Ensure
       the image exists in the registry.

       3. Authenticate with the container registry if required. For private
       registries, create a secret and link it to your deployment:

           Example:
           Create a secret:
           kubectl create secret docker-registry <secret-name> --docker-
           server=<registry-server> --docker-username=<username> --docker-
           password=<password>
Update the deployment to use the secret:
kubectl edit deployment <deployment-name>
Add the secret under the imagePullSecrets section.

Error 3: Pending Pods Cause:
The pod remains in a Pending state because Kubernetes cannot schedule it.

   Solution:
       1. Check the pod's events for scheduling details.
           Example:
           kubectl describe pod <pod-name>
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 247. Describe the DaemonSet to review its configuration.

```text
Example:
       kubectl describe daemonset <daemonset-name>

   2. Verify the node selector or affinity rules.
   3. Check the node capacity and ensure there are sufficient resources for the

       DaemonSet pods.

       4. Restart the DaemonSet to reapply its configuration.
           Example:
           kubectl rollout restart daemonset <daemonset-name>

Error 21: Error: The connection to the server was refused Cause:
This occurs when the Kubernetes API server is not running or the kubeconfig is

   misconfigured.
   Solution:

       1. Verify that the API server is running on the master node.
           Example:
           systemctl status kube-apiserver

       2. Check if the kubeconfig file is correctly set up.
           Example:
           Ensure KUBECONFIG points to the correct file:
           export KUBECONFIG=/path/to/config

       3. Restart the API server if it's not running.
           Example:
           systemctl restart kube-apiserver

       4. Test the connection to the cluster using:
           kubectl cluster-info

Error 22: Pods Stuck in ContainerCreating State
   Cause:

This usually happens due to missing container images, insufficient resources, or
   issues with volume mounting.
   Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 248. If the service is stopped, start it:

```text
Example:
           systemctl start kubelet
       3. Review the kubelet logs for errors.
           Example:
           journalctl -u kubelet
       4. Fix any issues mentioned in the logs and restart the service.

Error 26: Deployment Not Updating Cause:
Changes to the deployment are not being applied.

   Solution:
       1. Verify the deployment status.
           Example:
           kubectl get deployment <deployment-name>
       2. Check if there is an update strategy specified in the deployment
           configuration.
       3. Force a rollout restart to apply the changes.
           Example:
           kubectl rollout restart deployment <deployment-name>

   4. Monitor the rollout progress.
       Example:
       kubectl rollout status deployment <deployment-name>

Error 27: FailedAttachVolume
Cause:
The volume cannot be attached to the pod.
Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 249. If missing, create the service account.

```text
Example:
           kubectl create serviceaccount <account-name>
       3. Ensure the pod references the correct service account in its
           configuration.

Error 53: Pod Fails Liveness Probe
   Cause:

The liveness probe is failing, causing the pod to restart.
   Solution:
       1. Check the pod events for liveness probe failures.
           Example:
           kubectl describe pod <pod-name>
       2. Test the liveness probe endpoint manually to confirm its response.
       3. Update the liveness probe configuration to match the correct path or
           timeout.
           Example:
       kubectl edit deployment <deployment-name>
           Update the livenessProbe section.

   Error 54: Cannot Delete Namespace

Cause:
The namespace is stuck due to finalizers on resources.
Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 250. Identify the evicted pod and reason.

```text
Example:
       kubectl get pods
       kubectl describe pod <pod-name>

   2. Free up resources on the node by terminating unused pods or increasing
       node capacity.

   3. Add more nodes to the cluster if resource requirements consistently
       exceed availability.

   4. Adjust resource requests and limits in deployments.
       Example:
       Edit the deployment:

       kubectl edit deployment <deployment-name>
       Modify the resources section under containers.

Error 6: Pod Stuck in Terminating State
Cause:
The pod cannot terminate properly, often due to hanging processes or stuck
volumes.
Solution:

   1. Check the pod details and reason for termination delay.
       Example:
       kubectl get pods
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 251. If the pod is stuck, force-delete it.

```text
Example:
       kubectl delete pod <pod-name> --grace-period=0 --force

   3. Investigate the application or volumes to identify the root cause.
   4. Update the terminationGracePeriodSeconds in the deployment to allow

       graceful shutdown.
       Example:
       kubectl edit deployment <deployment-name>
       Modify the terminationGracePeriodSeconds value.

Error 7: Service Not Accessible
Cause:
The service is not exposing the application correctly.
Solution:

   1. Check the service details.
       Example:
       kubectl get services

   2. Verify the service configuration.
       Example:
       kubectl describe service <service-name>

   3. Ensure the target port matches the container's exposed port.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 252. Describe the ClusterRoleBinding to review its configuration.

```text
Example:
       kubectl describe clusterrolebinding <binding-name>

   2. Edit the ClusterRoleBinding to add the required permissions.
       Example:
       Edit the binding:
       kubectl edit clusterrolebinding <binding-name>
       Update the rules section.

   3. Test the permissions using:
       Example:
       kubectl auth can-i <action> <resource>

Error 19: Pod Status Unknown
Cause:
The pod status is Unknown due to node communication issues.
Solution:

   1. Check the node status.
       Example:
       kubectl get nodes

   2. Verify the pod's node allocation.
       Example:
       kubectl describe pod <pod-name>

   3. Restart the kubelet service on the problematic node.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 253. If CoreDNS pods are not running, describe the pods to identify the issue.

```text
Example:
       kubectl describe pod <coredns-pod> -n kube-system

   3. Verify the kube-dns service is running.
       Example:
       kubectl get svc -n kube-system

   4. Restart the CoreDNS pods if necessary.
       Example:
       kubectl rollout restart deployment coredns -n kube-system

Error 17: PVC in Lost State
Cause:
The PersistentVolumeClaim (PVC) is in a Lost state because the underlying
storage is unavailable.
Solution:

   1. Check the PV and PVC status.
       Example:
       kubectl get pv
       kubectl get pvc
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 254. Describe the problematic node to find the cause.

```text
Example:
       kubectl describe node <node-name>

   3. Address the specific issue:

           o If disk pressure is mentioned, free up disk space.

           o If memory pressure is mentioned, reduce resource consumption
               or increase node capacity.

   4. Restart the kubelet service on the affected node if necessary.

Error 5: Evicted Pods

Cause:
Pods are evicted due to insufficient resources on the node.

Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 255. If the ConfigMap is missing, recreate it.

```text
Example:
       kubectl create configmap <configmap-name> --from-
       literal=<key>=<value>

   4. Restart the affected pods to load the updated ConfigMap.

Error 39: DaemonSet Pods Not Deploying
Cause:
DaemonSet pods are not being deployed to all nodes.
Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 256. If insufficient resources are the issue, verify node capacity and usage.

```text
Example:
    kubectl get nodes
    kubectl describe node <node-name>
3. Adjust the resource requests and limits in your deployment.
    Example:
    Edit the deployment:
kubectl edit deployment <deployment-name>
    Modify the resources section under containers.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 257. If the service is exposed through a specific interface, ensure the external

```text
IP is accessible.

   4. Test connectivity to the NodePort using:
       Example:
       curl <node-ip>:<node-port>

Error 33: Pods Not Being Scheduled
Cause:
The scheduler cannot find a suitable node for the pod due to resource
constraints or taints.
Solution:
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 258. Describe the pod to find details about the volume attachment error.

```text
Example:
    kubectl describe pod <pod-name>

2. Verify that the PersistentVolumeClaim is bound and available.
    Example:
    kubectl get pvc

3. Ensure that the node where the pod is scheduled has access to the
    storage backend.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 259. If the node is unreachable, remove it from the cluster.

```text
Example:
       kubectl delete node <node-name>

Error 20: DaemonSet Not Deploying Pods on All Nodes
Cause:
The DaemonSet is not deploying pods on all nodes due to affinity rules or
insufficient resources.
Solution:
```

<sub>Source: Kubernetes/Kubernetes-2</sub>

## 260. Describe the PV to find the reason for the Lost state.

```text
Example:
    kubectl describe pv <pv-name>

3. Verify that the storage backend (e.g., NFS, EBS, etc.) is accessible and
    functioning.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 261. Describe the pod to get more details about the issue.

```text
Example:
    kubectl describe pod <pod-name>
2. Verify that the required container images are available in the registry.
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 262. If a volume mount is causing the problem, ensure that the referenced

```text
PersistentVolume is bound correctly.
```

<sub>Source: Kubernetes/Kubernetes-2</sub>

## 263. Explain the core components of Kubernetes architecture.

```text
o Answer: Kubernetes architecture consists of two main parts:

         ▪ Control Plane (Master Node):

                  ▪ Kube-apiserver: The front-end of the Kubernetes control
                       plane, exposing the Kubernetes API. All communication
                       with the cluster goes through the API server.

                  ▪ etcd: A highly available, distributed key-value store that
                       stores all cluster data (configurations, state, metadata).

                  ▪ Kube-scheduler: Selects a node for newly created Pods
                       based on resource requirements, constraints, and other
                       policies.

                  ▪ Kube-controller-manager: Runs controller processes that
                       regulate the cluster's state (e.g., Node Controller,
                       Replication Controller, Endpoints Controller, Service
                       Account & Token Controllers).

         ▪ Worker Nodes:

                  ▪ Kubelet: An agent that runs on each node in the cluster,
                       ensuring containers are running in a Pod. It communicates
                       with the control plane.

                  ▪ Kube-proxy: A network proxy that runs on each node,
                       maintaining network rules on nodes and enabling network
                       communication to your Pods from inside or outside of the
                       cluster.

                  ▪ Container Runtime (e.g., containerd, CRI-O, Docker): The
                       software responsible for running containers.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets interview; Kubernetes/kubernets_interview</sub>

## 264. What is the Cloud Native Computing Foundation (CNCF)?

```text
o Answer: The CNCF is an open-source foundation that hosts and
              promotes cloud-native technologies, including Kubernetes, Prometheus,
              Envoy, Helm, and many others. Its goal is to make cloud-native computing
              ubiquitous.

54. Briefly explain the purpose of some popular CNCF projects related to
     Kubernetes (e.g., Prometheus, Grafana, Helm, Istio, Envoy, Cilium).

         o Answer:

                  ▪ Prometheus: Open-source monitoring and alerting toolkit
                       designed for reliability and scalability.

                  ▪ Grafana: Open-source platform for analytics and interactive
                       visualization. Often used with Prometheus to create dashboards.

              ▪ Helm: The package manager for Kubernetes, used to define,
                  install, and upgrade complex Kubernetes applications.

              ▪ Istio: An open-source service mesh that provides traffic
                  management, security, and observability for microservices.

              ▪ Envoy: An open-source edge and service proxy designed for cloud-
                  native applications. Used as a sidecar proxy in service meshes like
                  Istio.

              ▪ Cilium: A networking and security solution for Kubernetes that
                  uses eBPF to provide high-performance networking, security
                  policies, and observability.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 265. Scenario: You notice high CPU utilization on one of your worker nodes. How would you investigate and resolve it?

```text
o Answer:

         1. kubectl top nodes: Identify which node has high CPU.

         2. kubectl describe node <node-name>: Check resource usage and
             events.

         3. kubectl top pods --all-namespaces --sort-by='cpu': Identify which
             Pods on that node are consuming the most CPU.

         4. kubectl logs <pod-name>: Check logs of the high-CPU Pod for
             application issues.

         5. kubectl exec -it <pod-name> -- top: Go inside the container to see
             process-level CPU usage.

         6. Resolution:

                  ▪ Scale Pods: If the application can be scaled horizontally,
                      increase the replica count of the high-CPU Pod's
                      Deployment/StatefulSet.

                  ▪ Resource Limits/Requests: Adjust CPU limits and
                      requests for the Pods to better fit the workload.

                  ▪ Optimize Application: Profile the application for
                      performance bottlenecks.

                  ▪ Node Autoscaling: If the overall cluster is consistently high
                      on CPU, consider configuring Cluster Autoscaler to add
                      more nodes.

                      ▪ Taints/Tolerations/Affinity: Use these to ensure critical
                           workloads get dedicated resources or are spread across
                           nodes.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 266. Your company is moving from a monolithic application to microservices on Kubernetes. What are some key design considerations for this migration?

```text
o Answer:

         ▪ Containerization: Ensuring all services are properly containerized
              (Dockerfiles, optimized images).

         ▪ Service Decomposition: Breaking down the monolith into
              manageable, independent microservices.

         ▪ API Design: Defining clear API contracts between microservices.

         ▪ Service Discovery: Leveraging Kubernetes Services for inter-
              service communication.

         ▪ Configuration Management: Using ConfigMaps and Secrets for
              dynamic configuration.

         ▪ State Management: Identifying stateful components and using
              StatefulSets or external databases.

         ▪ Networking: Designing appropriate network policies for security.

         ▪ Logging and Monitoring: Implementing centralized logging and
              monitoring for distributed services.

         ▪ CI/CD Pipeline: Automating deployments with tools like Helm and
              GitOps.

         ▪ Scalability: Designing services to be horizontally scalable.

         ▪ Resilience: Implementing liveness/readiness probes, retries,
              circuit breakers (potentially with a service mesh).

         ▪ Security: Implementing RBAC, Pod Security Standards, and image
              scanning.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 267. You have a legacy application that requires a specific kernel module to be loaded on the host. How would you deploy this application in Kubernetes?

```text
o Answer: This is a tricky one as Kubernetes abstracts away the host OS.

         ▪ Option 1 (Not ideal for production): Use a hostPath volume to
              mount the kernel module directory into the Pod, and potentially
              run an initContainer to load the module (if allowed by security
              policies). This ties the Pod to specific nodes.

         ▪ Option 2 (Better): Re-architect the application to not require host
              kernel modules if possible, or deploy it on bare metal/VMs outside
              Kubernetes.

         ▪ Option 3 (Advanced/Specific): If the kernel module is part of a
              standard distribution and can be enabled, use DaemonSets to
              ensure the module is loaded on all relevant nodes. For more
              complex scenarios, consider using a Kubernetes Operator that can
              manage node-level configurations.

         ▪ Most practical for a legacy app: Deploy the application on
              dedicated nodes with the necessary kernel module pre-loaded,
              and use nodeSelector or nodeAffinity to schedule the Pods on
              those nodes.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 268. What is the difference between an emptyDir volume and a hostPath volume?

```text
When would you use each?

     o Answer:

              ▪ emptyDir: A volume that is created when a Pod is first assigned to
                  a node and exists as long as that Pod is running on that node. It's

                       initially empty and data is lost when the Pod is removed from the
                       node.

                           ▪ Use case: Temporary storage for scratch space, caching, or
                                inter-container communication within a Pod.

                  ▪ hostPath: Mounts a file or directory from the host node's
                       filesystem into a Pod. Data persists across Pod restarts but is tied
                       to the specific node.

                           ▪ Use case: Accessing node-level data (e.g., logs, monitoring
                                agents), or for applications that need to interact directly
                                with the host filesystem (though generally discouraged for
                                application data due to portability and persistence issues).
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 269. What is GitOps and how does it relate to Kubernetes?

```text
o Answer: GitOps is an operational framework that uses Git as the single
                  source of truth for declarative infrastructure and applications. In
                  Kubernetes, this means:

                      ▪ All desired states of your cluster (Kubernetes manifests, Helm
                           charts) are stored in Git.

                      ▪ Changes to the cluster are made by creating pull requests to the
                           Git repository.

                      ▪ An automated agent (e.g., Flux, Argo CD) continuously observes
                           the Git repository and applies any discrepancies to the cluster,
                           ensuring the cluster's actual state matches the desired state in
                           Git.

             o Benefits: Auditable deployments, faster disaster recovery, improved
                  collaboration, and higher reliability.

VII. Real-World Scenarios and Troubleshooting
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 270. What is an Admission Controller in Kubernetes?

```text
Give an example.

             o Answer: Admission controllers are plugins that intercept requests to the
                  Kubernetes API server after authentication and authorization but before
                  the object is persisted in etcd. They can mutate (change) or validate
                  requests.

             o Example:

                      ▪ LimitRanger: Enforces resource limits on Pods within a
                           namespace.

                      ▪ ResourceQuota: Ensures that namespaces don't exceed their
                           allocated resource quotas.

                      ▪ PodSecurityPolicy (deprecated, replaced by PSS): Used to
                           enforce security policies on Pods.

                      ▪ MutatingAdmissionWebhook/ValidatingAdmissionWebhook:
                           Allows you to define custom admission controllers using
                           webhooks.
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 271. Scenario: You have a database running as a StatefulSet, and you need to scale it down. What considerations do you need to make?

```text
o Answer: StatefulSets scale down gracefully by terminating Pods in
    reverse ordinal order (e.g., db-2, db-1, db-0). Before scaling down, ensure:

         ▪ Data integrity: The database is designed for graceful shutdown
             and data consistency during scale-down (e.g., by performing
             graceful shutdowns of database instances).

         ▪ Data migration/rebalancing: If the database sharded data,
             ensure data is rebalanced or migrated off the terminating
             instances.

         ▪ PersistentVolumeClaims: Understand that scaling down a
             StatefulSet does not automatically delete the associated PVCs.
             You'll need to manually delete them if the data is no longer
             needed.

         ▪ Quorum: Ensure you don't scale down below the minimum
             required replicas for your database to maintain quorum and
             availability.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 272. What are some challenges you've faced working with Kubernetes in a production environment?

```text
o Answer: (Be honest and show problem-solving skills)

                  ▪ Networking complexities: Troubleshooting NetworkPolicy issues
                      or CNI plugin problems.

                  ▪ Resource management: Optimizing CPU/memory requests and
                      limits, dealing with OOMKilled Pods.

                  ▪ Stateful application management: Handling persistent storage
                      and data integrity for databases.

                  ▪ Security: Implementing RBAC, managing secrets, and
                      understanding Pod Security Standards.

                      ▪ Debugging: Identifying root causes of issues in a distributed
                           system.

                      ▪ Learning curve: The initial complexity of Kubernetes.

                      ▪ Upgrades: Performing cluster upgrades with minimal disruption.

IX. Deeper Dive into Kubernetes Concepts
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 273. How would you handle application configuration that differs between development, staging, and production environments in Kubernetes?

```text
o Answer:

         ▪ ConfigMaps and Secrets: Store environment-specific
              configuration in separate ConfigMaps and Secrets.

         ▪ Helm Charts: Use Helm charts with values.yaml files. Create
              separate values.yaml files (e.g., values-dev.yaml, values-
              staging.yaml, values-prod.yaml) for each environment. When
              deploying with Helm, specify the appropriate values file (helm
              install -f values-prod.yaml ...).

         ▪ Kustomize: A native Kubernetes configuration management tool
              that allows you to customize raw YAML files without templating.
              You can define a base manifest and then create overlays for each
              environment to patch specific values.

         ▪ Environment Variables: Inject environment-specific values as
              environment variables into containers.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 274. Describe a situation where you would use a ServiceAccount and a

```text
ClusterRoleBinding together.

     o Answer:

              ▪ Scenario: You have an application running in a Pod that needs to
                  list all Nodes in the cluster for monitoring purposes.

              ▪ Solution:

                       1. Create a ServiceAccount for your application Pod.

                       2. Create a ClusterRole that defines permissions to get and
                           list the nodes resource.

                       3. Create a ClusterRoleBinding that binds this ClusterRole to
                           your ServiceAccount.

                       ▪ By using a ClusterRoleBinding, you grant the
                           ServiceAccount permissions across the entire cluster,
                           allowing it to see all nodes, regardless of the namespace
                           the application Pod runs in.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 275. How does Kubernetes handle storage orchestration?

```text
o Answer: Kubernetes provides a flexible storage orchestration framework
                  using:

                      ▪ PersistentVolume (PV): A cluster-wide resource representing a
                           piece of networked storage provisioned by an administrator or
                           dynamically provisioned.

                      ▪ PersistentVolumeClaim (PVC): A request for storage by a user,
                           specifying the size and access mode. Kubernetes matches PVCs
                           to available PVs.

                      ▪ StorageClass: Defines different classes of storage (e.g., "fast",
                           "slow") and their provisioner. This allows for dynamic provisioning
                           of PVs when a PVC requests a specific StorageClass.

II. Networking in Kubernetes
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 276. What is a Multi-Cluster Kubernetes setup? Why would you need one?

```text
o Answer: A multi-cluster Kubernetes setup involves managing multiple
    independent Kubernetes clusters.

o Reasons for using it:

         ▪ High Availability/Disaster Recovery: Distributing workloads
             across different geographical regions or cloud providers to ensure
             business continuity.

         ▪ Geographical Proximity/Latency: Deploying applications closer
             to users in different regions.

         ▪ Regulatory Compliance/Data Sovereignty: Meeting data
             residency requirements.

         ▪ Isolation: Providing strong isolation for different teams or sensitive
             workloads.

         ▪ Hybrid Cloud: Running workloads across on-premise and cloud
             environments.

         ▪ Resource Limits: Overcoming the scaling limits of a single cluster.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 277. Have you worked with any CI/CD pipelines for Kubernetes?

```text
If so, describe your experience.

         o Answer: (Focus on your actual experience here)

                  ▪ Example: "Yes, I've worked with GitLab CI/CD for deploying
                      applications to Kubernetes. We used a pipeline that involved
                      stages for building Docker images, pushing them to a registry, and
                      then using Helm charts to deploy and update our applications in
                      different environments (dev, staging, prod). We leveraged kubectl
                      commands within the pipeline scripts for specific tasks like
                      checking deployment status and performing rollbacks."

                  ▪ Mention tools like Jenkins, Argo CD, Flux CD, CircleCI, GitHub
                      Actions, etc., if you have experience.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 278. How do you effectively manage secrets in Kubernetes?

```text
o Answer:

         ▪ Use Kubernetes Secrets: For storing sensitive data.

         ▪ Avoid storing secrets in Git: Never commit plain text secrets to
             version control.

         ▪ External Secret Management: Integrate with external secret
             management systems (e.g., HashiCorp Vault, AWS Secrets
             Manager, Azure Key Vault, Google Secret Manager) using tools like
             ExternalSecrets Operator or Secrets Store CSI Driver.

         ▪ RBAC: Restrict access to Secrets using RBAC policies.

             ▪ Encryption at rest and in transit: Ensure etcd is encrypted and all
                  communication is TLS-encrypted.

             ▪ Rotate secrets regularly.

             ▪ Pod Security Standards: Apply PSS to restrict how Pods can
                  access secrets.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 279. What are some best practices for writing Dockerfiles for Kubernetes applications?

```text
o Answer:
         ▪ Use a minimal base image: (e.g., alpine, distroless) to reduce
              image size and attack surface.
         ▪ Multi-stage builds: Separate build dependencies from runtime
              dependencies to create smaller final images.
         ▪ Cache layers effectively: Place frequently changing instructions
              later in the Dockerfile.
         ▪ Don't run as root: Use USER instruction to run as a non-root user.
         ▪ Copy only necessary files: Use .dockerignore to exclude
              irrelevant files.
         ▪ Expose ports: Use EXPOSE instruction.
         ▪ CMD/ENTRYPOINT: Define how the application starts.
         ▪ Environment variables: Use for dynamic configuration.

     ▪ Scan images for vulnerabilities: Integrate image scanning into
         CI/CD.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 280. What is kube-proxy and what are its modes of operation?

```text
o Answer: kube-proxy is a network proxy that runs on each node in the
     cluster. It's responsible for implementing the Kubernetes Service
     abstraction by maintaining network rules on nodes and enabling network
     communication to Pods from inside or outside of the cluster.

o Modes of operation:

         ▪ iptables (default): Uses iptables rules to perform load balancing
              and network address translation (NAT). Efficient for a large number
              of services.

         ▪ ipvs: Uses IP Virtual Server (IPVS) for load balancing, which offers
              better performance for high-traffic services.

         ▪ userspace (deprecated): The oldest and slowest mode, which
              involves kube-proxy acting as a proxy in userspace.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 281. Explain Liveness and Readiness Probes. Why are they important?

```text
o Answer:

         ▪ Liveness Probe: Determines if a container is running and healthy.
              If the liveness probe fails, Kubernetes will restart the container.
              This prevents deadlocked containers from perpetually consuming
              resources.

         ▪ Readiness Probe: Determines if a container is ready to serve
              traffic. If the readiness probe fails, Kubernetes will remove the
              Pod's IP from the Service endpoints, preventing traffic from being
              routed to an unready Pod. This ensures no traffic is sent to
              applications that are still starting up or experiencing issues.

o Importance: They enable Kubernetes to self-heal and manage
     application availability and reliability.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 282. Differentiate between ClusterIP, NodePort, and LoadBalancer Service types.

```text
o Answer:

         ▪ ClusterIP: Exposes the Service on an internal IP in the cluster. It's
             only reachable from within the cluster. Default type.

         ▪ NodePort: Exposes the Service on each Node's IP at a static port
             (the NodePort). Makes the Service accessible from outside the
             cluster by NodeIP:NodePort.

         ▪ LoadBalancer: Exposes the Service externally using a cloud
             provider's load balancer. This type automatically provisions a load
             balancer and routes external traffic to your Service. (Requires
             cloud provider integration).

         ▪ ExternalName: Maps the Service to a DNS name, not a cluster IP
             or NodePort. Used for services external to the cluster.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 283. How would you secure a Kubernetes cluster from a network perspective (beyond Network Policies)?

```text
o Answer:

             ▪ Firewalls/Security Groups: Configure network firewalls (e.g.,
                  cloud provider security groups) to restrict ingress/egress traffic
                  to/from nodes and control plane components.

             ▪ Private Endpoints for API Server: Access the Kubernetes API
                  server only through private network endpoints if available.

             ▪ VPC Peering/VPN: Securely connect Kubernetes clusters to other
                  private networks.

             ▪ Egress Network Policies: Control outbound traffic from Pods.

             ▪ Service Mesh: Implement mTLS and granular traffic control.

             ▪ IDS/IPS: Deploy intrusion detection/prevention systems at the
                  network edge.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 284. How would you troubleshoot a failed Deployment?

```text
o Answer:

         1. kubectl get deployments (check status)

         2. kubectl describe deployment <deployment-name> (check events,
             conditions, replica status)

         3. kubectl get replicasets (check associated ReplicaSets)

         4. kubectl get pods -l app=<label> (check Pod status)

         5. kubectl describe pod <pod-name> (check events, container
             status, volumes)

         6. kubectl logs <pod-name> (check application logs)

         7. kubectl exec -it <pod-name> -- /bin/sh (debug inside the container)

         8. Check kube-apiserver and kube-scheduler logs if no Pods are
             scheduling.

         9. Check kubelet logs on the node if Pods are stuck in a pending
             state.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 285. Explain the lifecycle of a Pod.

```text
o Answer: A Pod goes through several phases:

         ▪ Pending: The Pod has been accepted by Kubernetes but one or
              more container images have not been created.

         ▪ Running: All containers in the Pod have been created and at least
              one container is running, or is in the process of starting or
              restarting.

         ▪ Succeeded: All containers in the Pod have terminated
              successfully, and will not be restarted.

         ▪ Failed: All containers in the Pod have terminated, and at least one
              container has terminated in failure (e.g., non-zero exit code or by
              system).

         ▪ Unknown: The state of the Pod could not be determined.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 286. Explain Kubernetes Operators in more detail. What problems do they solve?

```text
o Answer: Kubernetes Operators are a method of packaging, deploying,
         and managing a Kubernetes application. They extend the Kubernetes API

    to manage complex stateful applications. An Operator is essentially a
    Custom Controller that understands the domain-specific knowledge of
    an application (like a database or a message queue) and automates its
    operational tasks.

o Problems they solve: Automating day-2 operations for complex
    applications, including:

         ▪ Deployment and upgrades

         ▪ Scaling

         ▪ Backup and restore

         ▪ Failure recovery

         ▪ Cluster rebalancing

         ▪ Applying security patches

         ▪ Handling application-specific configurations
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 287. What are Node Affinity and Anti-Affinity?

```text
o Answer:

         ▪ Node Affinity: Forces Pods to be scheduled on nodes with specific
             labels. It's a "pull" mechanism where Pods "attract" nodes.

                  ▪ requiredDuringSchedulingIgnoredDuringExecution: Must
                      meet the rule, but ignored if node labels change later.

                  ▪ preferredDuringSchedulingIgnoredDuringExecution:
                      Kubernetes tries to meet the rule but doesn't guarantee it.

         ▪ Node Anti-Affinity: Prevents Pods from being scheduled on nodes
             with specific labels, often to spread Pods across different nodes
             for high availability.

o Use cases: Ensuring performance, compliance, or high availability.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 288. How do you manage certificates and TLS in Kubernetes?

```text
o Answer:

         ▪ Kubernetes Secrets: You can store TLS certificates as Kubernetes
              Secrets of type kubernetes.io/tls.

         ▪ Ingress: Ingress resources can use these TLS Secrets to terminate
              SSL/TLS at the Ingress Controller.

         ▪ Cert-manager: A popular open-source tool that automates the
              issuance and renewal of TLS certificates from various issuing
              sources (e.g., Let's Encrypt) within Kubernetes. It integrates with
              Ingress and creates/manages TLS Secrets.

         ▪ Service Mesh (e.g., Istio): Service meshes can manage mTLS
              (mutual TLS) between services, providing strong identity and
              encryption.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 289. Explain tolerations and nodeSelector in Pod scheduling.

```text
o Answer:

                      ▪ nodeSelector: A simple way to constrain Pods to nodes with
                           specific labels. The Pod will only be scheduled on nodes that have
                           all the specified labels. It's a hard requirement.

                      ▪ tolerations: Works with taints. A Pod with tolerations can be
                           scheduled on a node that has a matching taint. Without the
                           toleration, the Pod would not be scheduled on that tainted node.
                           It's about allowing scheduling on tainted nodes, not forcing it.

X. Scenario-Based Questions (for 2 years experience, focus on practical
application)
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 290. How can you ensure high availability of the Kubernetes control plane?

```text
o Answer:

         ▪ Multiple Master Nodes: Run multiple kube-apiserver instances
             behind a load balancer.

         ▪ Distributed etcd: Run etcd in a highly available, clustered
             configuration (e.g., 3 or 5 members).

         ▪ Redundant Controllers/Schedulers: kube-controller-manager
             and kube-scheduler can be run as multiple instances, with only
             one active at a time (leader election).

         ▪ Backup and Restore: Regularly back up etcd data.

         ▪ Cloud Provider Managed Services: Utilize managed Kubernetes
             services (EKS, GKE, AKS) where the cloud provider manages
             control plane HA.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 291. What are Pod Security Standards (PSS) and why are they important?

```text
o Answer: PSS define a set of security best practices for Pods in
                  Kubernetes. They are divided into three levels:
                      ▪ Privileged: Unrestricted capabilities, used for highly privileged
                           workloads.
                      ▪ Baseline: Minimally restrictive, prevents known privilege
                           escalations.
                      ▪ Restricted: Highly restrictive, enforces hardening best practices.
             o They are important for improving the security posture of your cluster by
                  preventing common security vulnerabilities in Pods.

V. Monitoring and Logging
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 292. Explain Role-Based Access Control (RBAC) in Kubernetes.

```text
o Answer: RBAC is a mechanism that allows you to define who (Subjects:
     Users, Groups, Service Accounts) can do what (Verbs: get, list, create,
     delete) to which resources (Resources: Pods, Deployments, Services) in
     which namespaces.

o Key components:

         ▪ Role: Defines permissions within a specific namespace.

         ▪ ClusterRole: Defines permissions across the entire cluster.

         ▪ RoleBinding: Grants the permissions defined in a Role to a
              Subject within a namespace.

         ▪ ClusterRoleBinding: Grants the permissions defined in a
              ClusterRole to a Subject across the entire cluster.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 293. Scenario: A new application deployment is failing, and the Pods are stuck in ImagePullBackOff. What's wrong?

```text
o Answer: ImagePullBackOff indicates that Kubernetes is unable to pull the
    container image. Common causes:

         ▪ Incorrect image name or tag: Double-check the image name and
             tag in the Pod/Deployment manifest.

         ▪ Private registry authentication: If using a private registry, ensure
             imagePullSecrets are correctly configured in the Pod and linked to
             a Secret with valid credentials.

         ▪ Network issues: Node cannot reach the image registry (firewall,
             DNS, proxy).

         ▪ Image doesn't exist: The image might have been deleted from the
             registry.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 294. How does Kubernetes handle self-healing?

```text
o Answer: Kubernetes self-healing capabilities include:

         ▪ Restarting failed containers: Liveness probes detect unhealthy
             containers and restart them.

         ▪ Rescheduling Pods on failed nodes: If a node goes down, the
             controller manager detects it and reschedules its Pods to healthy
             nodes.

         ▪ Maintaining desired replicas: ReplicaSets and Deployments
             ensure the specified number of Pod replicas are always running.

         ▪ Rolling back failed deployments: If a new deployment fails, it can
             automatically roll back to the previous stable version.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 295. How do you monitor a Kubernetes cluster? What tools are commonly used?

```text
o Answer: Monitoring a Kubernetes cluster involves collecting metrics,
     logs, and events. Commonly used tools include:

         ▪ Metrics: Prometheus (for scraping metrics) and Grafana (for
              visualization).

         ▪ Logging: Fluentd/Fluent Bit, Logstash, Elasticsearch, Kibana (ELK
              stack).

         ▪ Tracing: Jaeger, Zipkin.

         ▪ Built-in tools: kubectl top, kubectl describe, Kubernetes
              Dashboard (though often not used in production).

         ▪ Cloud-native solutions: Google Cloud Monitoring, AWS
              CloudWatch Container Insights, Azure Monitor for Containers.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 296. How does Kubernetes handle garbage collection?

```text
o Answer: Kubernetes performs garbage collection to clean up resources
    that are no longer needed. This includes:

         ▪ Finished Pods/Jobs: Deleting Pods associated with completed
             Jobs.

         ▪ Orphaned Objects: Deleting objects that are no longer referenced
             by their owners (e.g., a ReplicaSet deleting Pods that no longer
             match its selector).

         ▪ Unused images and containers: kubelet regularly cleans up old
             images and containers on the nodes.

         ▪ kube-controller-manager: Contains a garbage collector that
             cleans up various objects.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 297. Describe a scenario where you would use a Custom Resource Definition (CRD) and a Custom Controller/Operator.

```text
o Answer: You would use CRDs and Operators to extend Kubernetes's
    functionality for managing complex, stateful applications that have
    specific operational knowledge.

o Scenario: Managing a distributed database like Cassandra or MongoDB.
    A CRD would define the desired state of your database cluster (e.g.,
    number of nodes, version, backup schedule). An Operator (Custom
    Controller) would then watch for changes to this CRD, understand the
    operational complexities of Cassandra, and automate tasks like
    provisioning new nodes, handling upgrades, performing backups, and
    recovering from failures.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 298. How do you collect logs from applications running in Kubernetes?

```text
o Answer:

         ▪ Standard output/error: Applications should write logs to stdout
              and stderr.

         ▪ Logging agents: Deploy a logging agent (like Fluentd, Fluent Bit, or
              Logstash) as a DaemonSet on each node to collect logs from
              container runtimes and forward them to a centralized logging
              system (e.g., Elasticsearch, cloud logging services).

         ▪ Sidecar containers: For applications that can't write to
              stdout/stderr, a sidecar container can be deployed in the same
              Pod to tail logs from a shared volume and forward them.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 299. How do you perform application-level load balancing within a Kubernetes cluster (without using cloud provider load balancers)?

```text
o Answer:

         ▪ Service (ClusterIP): The default Service type provides basic
             round-robin load balancing among healthy Pods.

         ▪ Ingress: For HTTP/HTTPS traffic, an Ingress controller acts as a
             reverse proxy, distributing traffic based on hostnames and paths to
             different Services.

         ▪ Service Mesh (e.g., Istio, Linkerd): Provides advanced traffic
             management features like intelligent routing, canary deployments,
             A/B testing, circuit breaking, and more granular load balancing
             policies at the application level.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 300. Explain ConfigMaps and Secrets. What's the difference?

```text
o Answer:

         ▪ ConfigMaps: Used to store non-sensitive configuration data as
             key-value pairs. They allow you to decouple configuration from
             application code, making it easier to manage and update.

         ▪ Secrets: Similar to ConfigMaps but designed for storing sensitive
             data like passwords, API keys, and tokens. Kubernetes handles
             Secrets more securely by encoding them (Base64) and providing
             mechanisms for secure distribution and access.

o Difference: Sensitivity of data and how they are handled securely.
```

<sub>Source: 100devopsinterview; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 301. What is a mutating webhook and a validating webhook?

```text
o Answer: These are types of Admission Webhooks that allow you to extend
    the Kubernetes API with custom logic.

         ▪ MutatingAdmissionWebhook: Can modify or "mutate" the
             objects before they are stored in etcd. For example, injecting
             sidecar containers, adding labels, or setting default values.

         ▪ ValidatingAdmissionWebhook: Can only validate requests and
             either allow or deny them. It cannot change the objects. For
             example, enforcing specific security policies or preventing certain
             configurations.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 302. What is a Helm chart? Why is it useful?

```text
o Answer: Helm is the package manager for Kubernetes. A Helm chart is a
    collection of files that describe a related set of Kubernetes resources. It's
    useful for:

         ▪ Packaging: Bundling all Kubernetes resources for an application
             into a single, versionable unit.

         ▪ Deployment: Easily deploying complex applications with a single
             command.

         ▪ Templating: Parameterizing configurations for different
             environments.

         ▪ Management: Managing releases, upgrades, and rollbacks of
             applications.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; Azure/Azure devops interview guide ; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; The Ultimate Azure & DevOps Interview Answer Guide; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 303. What is the significance of the targetPort and port fields in a Kubernetes Service?

```text
o Answer:

         ▪ port: The port that the Service itself exposes within the cluster.
             Other services or external clients will connect to this port.

         ▪ targetPort: The port on the Pod(s) that the Service will forward
             traffic to. This is the port your application within the container is
             listening on.

o Significance: port allows the Service to have a stable external port, while
    targetPort allows flexibility in how the application inside the Pod is
    configured, decoupling the service port from the actual container port.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 304. What is a headless Service? When is it used?

```text
o Answer: A headless Service does not have a ClusterIP. Instead of acting
     as a load balancer, it provides direct access to the Pod IPs via DNS. When
     you query the DNS name of a headless service, it returns the IP addresses
     of the Pods selected by the service.

o Use cases:

         ▪ Stateful applications that need stable network identities for each
              replica (e.g., peer discovery in a distributed database like
              Cassandra).

         ▪ When you want to control load balancing yourself within your
              application.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 305. Explain Namespaces in Kubernetes. When would you use them?

```text
o Answer: Namespaces provide a mechanism for isolating groups of
    resources within a single Kubernetes cluster. They are essentially virtual
    clusters within a physical cluster. You would use them for:

         ▪ Resource isolation: Separating resources for different teams,
             projects, or environments (e.g., dev, staging, prod).

         ▪ Access control: Applying RBAC policies at a namespace level to
             restrict user access.

         ▪ Resource quotas: Setting resource limits (CPU, memory) per
             namespace.
```

<sub>Source: 100devopsinterview; Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; all devops interview; devops interview1; devops over all/1785088563664; devops over all/Ace Your DevOps Interview</sub>

## 306. How does Kubernetes handle DNS for services and pods?

```text
o Answer: Kubernetes uses an internal DNS service (typically CoreDNS) to
                  provide service discovery.

                      ▪ Pods: Each Pod gets a DNS A record in the form pod-ip-
                           address.namespace.pod.cluster.local.

                      ▪ Services: Each Service gets a DNS A record in the form service-
                           name.namespace.svc.cluster.local. Headless services also get A
                           records for their individual Pods.

III. Deployment and Scaling
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 307. Scenario: Your application's Pods are constantly restarting. How do you investigate?

```text
o Answer:

         1. kubectl get pods: Check the RESTARTS column.

         2. kubectl describe pod <pod-name>: Look at the Events section for
              clues (e.g., OOMKilled, CrashLoopBackOff, failed
              liveness/readiness probes).

         3. kubectl logs <pod-name>: Check the application logs for errors or
              exceptions.

         4. kubectl logs <pod-name> -p: Check logs from the previous
              container instance if it's restarting.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 308. What is the relationship between Kubernetes and Docker?

```text
o Answer: Docker is a containerization platform that enables you to
    package and run applications in isolated environments called containers.
    Kubernetes is a container orchestration platform that manages and
    automates the deployment, scaling, and operation of Docker containers
    (or any other OCI-compliant container runtime) across a cluster of
    machines. Docker builds the house (container), Kubernetes manages the
    neighborhood (cluster).
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 309. What are Service Accounts? How are they used?

```text
o Answer: Service Accounts provide an identity for processes that run in
     Pods. When a Pod makes API calls to the Kubernetes API server, it
     authenticates using the credentials of its Service Account. They are used
     for:
         ▪ Allowing Pods to interact with the Kubernetes API.
         ▪ Controlling access to resources within the cluster.
         ▪ Integrating with external systems that need to authenticate to
              Kubernetes.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 310. How do you secure access to the Kubernetes API server?

```text
o Answer:
         ▪ Authentication: Using client certificates, tokens, or integrated
              cloud provider authentication.
         ▪ Authorization (RBAC): Defining granular permissions.
         ▪ Admission Controllers: Enforcing policies before objects are
              created or modified.
         ▪ Network Policies: Restricting network access to the API server.
         ▪ Encryption in transit: Using TLS for all communication.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 311. Explain the concept of Immutable fields in Kubernetes API objects.

```text
o Answer: Certain fields in Kubernetes API objects are immutable after
     creation. This means once the object is created, you cannot change the
     value of these fields directly. If you need to change an immutable field,
     you typically have to delete and recreate the object (e.g., changing the
     selector on a Service, or the volumeMounts on a Pod). This is done to
     maintain consistency and prevent unexpected behavior.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 312. What are Labels and Selectors in Kubernetes?

```text
o Answer:

         ▪ Labels: Key-value pairs that are attached to Kubernetes objects
             (e.g., Pods, Services, Deployments). They are used to organize,
             identify, and categorize objects.

         ▪ Selectors: Used to filter objects based on their labels. Services
             use selectors to identify the Pods they should route traffic to, and
             Deployments use them to manage their associated Pods.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 313. Explain the Kubernetes networking model.

```text
o Answer: Kubernetes enforces a "flat" networking model where:

         ▪ All Pods can communicate with all other Pods without NAT.

         ▪ All Nodes can communicate with all Pods without NAT.

         ▪ The IP that a Pod sees itself as is the same IP that others see it as.

o This model relies on a Container Network Interface (CNI) plugin (e.g.,
     Calico, Flannel, Cilium) to implement the actual network fabric.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 314. How do you secure your Kubernetes cluster at the image level?

```text
o Answer:

         ▪ Image scanning: Use tools (e.g., Trivy, Clair, Anchore) to scan
             container images for known vulnerabilities.

         ▪ Trusted registries: Use private, trusted container registries.

         ▪ Image signing and verification: Ensure images come from trusted
             sources and haven't been tampered with.

         ▪ Least privilege: Build images with minimal necessary privileges.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 315. Scenario: You need to deploy a new version of your application with zero downtime. How would you achieve this?

```text
o Answer: Use a Kubernetes Deployment with a rollingUpdate strategy.
    Ensure your Pods have properly configured Liveness and Readiness
    Probes. The rollingUpdate strategy will gracefully replace old Pods with
    new ones, ensuring continuous availability. Consider using
    maxUnavailable and maxSurge to control the rollout speed and resource
    consumption during the update.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 316. What is the difference between a Job and a CronJob?

```text
o Answer:

         ▪ Job: Creates one or more Pods and ensures that a specified
             number of them successfully terminate. Jobs are used for batch
             processing or one-off tasks.

         ▪ CronJob: Manages Jobs on a repeating, time-based schedule (like
             cron on a Linux system). It creates Job objects at specified
             intervals.
```

<sub>Source: 300 devops ; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; devops over all/300+ Devops scenario</sub>

## 317. How does Kubernetes handle resource limits and requests on a Pod with multiple containers?

```text
o Answer: Resource requests and limits are defined per container within a
     Pod. The scheduler sums up the requests of all containers in a Pod to find
     a node with sufficient aggregate resources. Limits are also applied per
     container. If one container exceeds its limit, only that specific container is
     affected (throttled or killed), not the entire Pod.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 318. What is the containerRuntimeInterface (CRI)?

```text
o Answer: CRI is a plugin interface that enables Kubernetes to use different
     container runtimes (like containerd, CRI-O, Docker's dockershim - now
     deprecated) to run containers. It provides a gRPC API for the kubelet to
     interact with the container runtime. This abstraction allows Kubernetes to
     be independent of the specific container runtime used.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 319. What is a ReadWriteMany PersistentVolume access mode, and what storage solutions support it?

```text
o Answer: ReadWriteMany allows a volume to be mounted as read-write by
    many nodes simultaneously. This is typically supported by network file
    systems (NFS) or distributed file systems (e.g., CephFS, GlusterFS). Cloud
    providers often offer managed file storage services (e.g., AWS EFS, Azure
    Files, Google Filestore) that support this mode.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 320. What is a CronJob in Kubernetes?

```text
Give an example use case.

             o Answer: A CronJob creates Jobs on a repeating schedule. They are used
                  for performing scheduled tasks.

             o Example Use Case: Running a daily database backup, generating weekly
                  reports, or cleaning up old logs.

IV. Security and Access Control
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 321. Describe the process of a rolling update in Kubernetes.

```text
o Answer: A rolling update gradually updates application instances with a
     new version without downtime. When you update a Deployment,
     Kubernetes creates new Pods with the new image, waits for them to
     become healthy, and then slowly terminates old Pods. This ensures
     continuous availability during the update.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 322. Explain the concept of VolumeClaimTemplates in StatefulSets.

```text
o Answer: VolumeClaimTemplates are used in StatefulSets to
    automatically provision PersistentVolumeClaims for each replica of the
    StatefulSet. Each Pod managed by the StatefulSet will get its own unique
    PVC based on the template. This ensures that each stateful Pod has its
    own dedicated, persistent storage.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 323. What is kubeadm?

```text
o Answer: kubeadm is a tool that helps you bootstrap a minimum viable
    Kubernetes cluster. It handles the provisioning of control plane
    components, certificates, and setting up worker nodes to join the cluster.
    It's not a complete cluster lifecycle manager but a good starting point for
    self-managed clusters.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 324. What is Vertical Pod Autoscaling (VPA)?

```text
o Answer: VPA automatically adjusts the CPU and memory requests and
    limits for containers in a Pod based on historical usage. It helps optimize
    resource allocation and prevent over-provisioning or under-provisioning.
    (Note: VPA is still in beta and has implications for Pod rescheduling.)
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 325. Explain how kubectl exec works.

```text
o Answer: kubectl exec allows you to execute commands inside a
    container running in a Pod. It establishes a secure, bidirectional stream

         (similar to SSH) between your local machine and the container, enabling
         you to interact with the container's shell or run specific commands.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 326. Scenario: You want to ensure that a critical application always has at least 3 Pods running, even during node maintenance. How would you configure this?

```text
o Answer: Implement a Pod Disruption Budget (PDB) for your application
    with minAvailable: 3 (or minAvailable: 100% if you want all of them). This
    will tell Kubernetes that it should try to keep at least 3 Pods of that
    application running during voluntary disruptions like kubectl drain.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 327. What is kubeconfig and how is it used?

```text
o Answer: kubeconfig is a YAML file that contains information about your
    Kubernetes clusters, users, and contexts. It allows kubectl (and other
    Kubernetes clients) to connect to and authenticate with different
    Kubernetes clusters. It typically resides at ~/.kube/config.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 328. What is Cluster Autoscaler?

```text
o Answer: Cluster Autoscaler automatically adjusts the number of nodes in
    your Kubernetes cluster based on resource requests and actual usage. If
    Pods cannot be scheduled due to insufficient resources, it adds new
    nodes. If nodes are underutilized, it removes them.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 329. What is kubectl diff?

```text
o Answer: kubectl diff shows a diff between the current live configuration of
    a Kubernetes object and a potential new configuration from a local file.
    It's a useful tool for previewing changes before applying them, helping to
    prevent unintended modifications.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 330. What is Horizontal Pod Autoscaling (HPA)? How does it work?

```text
o Answer: HPA automatically scales the number of Pod replicas in a
    Deployment or ReplicaSet based on observed CPU utilization, memory
    utilization, or custom metrics. It periodically checks the metrics and
    adjusts the replicas field of the target resource.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 331. How does Pod-to-Pod communication work across different nodes?

```text
o Answer: Pods across different nodes communicate via the overlay
     network created by the CNI plugin. The CNI plugin encapsulates Pod
     traffic (e.g., using VXLAN, IPIP) and routes it between nodes.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 332. How do you perform a rollback of a Deployment?

```text
o Answer: You can use kubectl rollout undo deployment <deployment-
    name>. You can also specify a specific revision to roll back to using --to-
    revision=<revision-number>.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 333. Check resource limits and requests in the Pod definition. Is the container running out of memory or CPU?

```text
6. Examine the application code for bugs or misconfigurations.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 334. You need to restrict network access to a sensitive database Pod, allowing only specific application Pods to connect to it. How would you achieve this?

```text
o Answer: Use Kubernetes Network Policies.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 335. PersistentVolume Pending

```text
• Why it happens: Storage class not found, no matching nodes, or quota exhausted.
• How to fix: Verify storage class, check PV availability, ensure nodes support requested

   volume type.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 336. Database Latency / Connection Leaks

```text
• Why it happens: Too many open connections, slow queries, lack of connection pooling.
• How to fix: Optimize queries, enable pooling, increase DB instance size, tune max

   connections.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 337. CrashLoopBackOff Pods

```text
• Why it happens: Wrong env variables, missing dependencies, app crash on startup.
• How to fix: Check pod logs, correct env/configs, ensure dependencies are present, fix code

   crash.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 338. OOMKilled

```text
• Why it happens: Container exceeds memory limit defined in resource requests/limits.
• How to fix: Optimize app memory usage, increase memory limits, or fix memory leaks.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 339. Secrets Mismanagement

```text
• Why it happens: Expired tokens, secrets not rotated, hardcoded secrets in code.
• How to fix: Use Vault/Secrets Manager, rotate regularly, avoid storing in plain text.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 340. Pod Pending State

```text
• Why it happens: Not enough resources (CPU/RAM), affinity/taint mismatch.
• How to fix: Increase cluster capacity, fix taints/tolerations, relax scheduling rules.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 341. Node Disk Pressure

```text
• Why it happens: Node runs out of disk due to logs, temp files, or large images.
• How to fix: Clean unused Docker images/logs, add more disk, or move workloads.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 342. CPU Throttling

```text
• Why it happens: CPU limits too low, noisy neighbors on shared nodes.
• How to fix: Adjust CPU limits, use dedicated node pools, monitor usage with metrics.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 343. Configuration Drift

```text
• Why it happens: Manual changes in production not tracked in Git/IaC.
• How to fix: Use GitOps (ArgoCD/Flux), enforce IaC pipelines, avoid manual changes.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 344. Node NotReady / Node Evictions

```text
• Why it happens: Node crash, taints not handled, resource starvation.
• How to fix: Replace or restart nodes, configure tolerations, enable auto-healing.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 345. Log Flooding / Noisy Logs

```text
• Why it happens: Excessive debug logs or recursive logging.

• How to fix: Reduce log level, rotate logs, use centralized logging with rate limits.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 346. Application Memory Leaks

```text
• Why it happens: App doesn’t release memory, leading to OOMKilled.
• How to fix: Profile memory, fix leaks, set pod limits, restart policy.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 347. Cloud Provider Quota Limits

```text
• Why it happens: Running out of IPs, EBS volumes, or API limits.
• How to fix: Request quota increase, monitor usage, optimize resources.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 348. Health Probe Misconfiguration

```text
• Why it happens: Wrong liveness/readiness endpoints.
• How to fix: Set correct healthcheck URLs, adjust timeouts, test before deploying.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 349. Service Discovery Failures

```text
• Why it happens: Misconfigured Ingress/Service/DNS.
• How to fix: Check service endpoints, verify DNS records, review ingress rules.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 350. Time Sync Issues (NTP Drift)

```text
• Why it happens: Nodes not synced with NTP → token/auth failures.
• How to fix: Enable NTP/chrony, sync clocks across cluster.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 351. Rate Limiting from External APIs

```text
• Why it happens: Too many requests to third-party API.
• How to fix: Implement retry/backoff, caching, request throttling.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 352. Kubernetes API Server

```text
The API Server is the central management entity. All Kubernetes components (kubectl, controllers, etc.) communicate with it. It exposes a RESTful interface, validates requests, and updates the etcd store. It’s stateless and can be horizontally scaled.
6. kubelet and kube-proxy
● kubelet: An agent running on each node, it reads the pod specs and ensures containers are running as defined.
● kube-proxy: Handles networking on the node. It manages IPtables or IPVS rules to route traffic to the appropriate pod.

7. etcd – The Brain of Kubernetes
etcd is a distributed, consistent key-value store used for storing all cluster data — configurations, state, metadata. It's a critical component of the control plane. It
uses the Raft consensus algorithm to ensure consistency across distributed systems.
8. Control Plane vs Node Components
The Control Plane orchestrates the cluster (API Server, etcd, Scheduler, Controller Manager). The Node Components run actual workloads (kubelet, kube-proxy, container runtime). This separation allows clear responsibility and scaling models.
9. Kubernetes Installation Methods (Minikube, kubeadm, k3s)
● Minikube: Local development, single-node cluster.
● kubeadm: Production-grade cluster installer using CLI.
● k3s: Lightweight Kubernetes distribution for edge/IoT.
10. Pods – The Smallest Deployable Unit
A pod is a group of one or more containers with shared storage/network. Containers in a pod share the same network namespace. Pods are ephemeral — they can die and be replaced automatically by controllers like Deployments.

11. ReplicaSets and Scaling Pods
ReplicaSet ensures a specified number of pod replicas are running at all times. If a pod crashes, it spins up a new one. It supports declarative scaling — just change the replica count, and Kubernetes reconciles it.
12. Deployments – Declarative Updates
A Deployment provides declarative updates to ReplicaSets and Pods. You can perform rolling updates, rollbacks, and pause/resume deployments. It’s the most commonly used workload controller.
13. StatefulSets – Managing Stateful Applications
StatefulSets manage stateful applications like databases. Each pod gets a unique identity and stable storage. Ideal for use cases requiring persistent identity, hostname, and stable storage like MongoDB, Kafka, etc.
14. DaemonSets – Running a Pod on All Nodes
DaemonSet ensures that a pod runs on every (or selected) node. Common for log collection, monitoring agents (e.g., Fluentd, Prometheus Node Exporter).
15. Jobs and CronJobs
● Job: One-time task. Runs until successful completion. ● CronJob: Scheduled task. Uses cron syntax to run jobs periodically.

16. Services – ClusterIP, NodePort, LSeoravidceBsaplraonvicdeerstable IPs and DNS for pods. Types:
● ClusterIP: Internal access only. ● NodePort: Exposes a service on a static port on each node. ● LoadBalancer: Integrates with cloud load balancers (AWS ELB, GCP LB).
17. Ingress Controllers and Ingress Resources
Ingress exposes HTTP/HTTPS services externally. It manages routing rules, TLS termination, and path-based routing. Requires an Ingress Controller (e.g., NGINX, Traefik).
18. ConfigMaps – Managing Configuration
ConfigMaps store non-sensitive key-value configuration for pods. They decouple configuration from application code and can be mounted as files or injected as environment variables.
19. Secrets – Secure Storage of Sensitive Data
Secrets store confidential data like passwords, tokens, keys. They are base64-encoded and can be used like ConfigMaps, but with RBAC restrictions
and stricter access.

20. Namespaces – Logical Separation
Namespaces logically isolate resources within the same cluster. Useful for multi-tenancy, environment separation (dev, staging, prod), and access control.
21. Labels and Selectors
Labels are key-value pairs used to identify objects. Selectors help group objects using labels (e.g., Deployments selecting pods).
22. Annotations
Annotations store non-identifying metadata about objects (e.g., build timestamp, release ID). Unlike labels, they are not used for selection.
23. Kubernetes Volumes and Persistent Volumes
Volumes provide data persistence to pods. Kubernetes supports various volume types (hostPath, NFS, EBS, CSI drivers). Volumes can outlive container restarts.
24. PersistentVolumeClaim (PVC) & Dynamic Provisioning
PVCs are user requests for storage. PVs are actual storage. Dynamic provisioning automatically creates a PV when a PVC is requested, using a StorageClass.

25. Storage Classes
StorageClasses define types of storage (e.g., fast SSD, slow HDD). PVCs reference a StorageClass to request dynamically provisioned volumes.
26. Networking in Kubernetes (CNI, Pod-to-Pod, Service Discovery)
K8s requires all pods to communicate freely. CNI plugins (Calico, Flannel, Cilium) provide this networking. DNS is automatically provided via CoreDNS for service discovery.
27. Network Policies
Network Policies control pod-level traffic. They use label selectors and rules to restrict ingress/egress, adding a security layer in the cluster.
28. RBAC (Role-Based Access Control)
RBAC controls access to the Kubernetes API using Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings. Essential for multi-tenant environments.
29. Service Accounts
Service accounts provide identity for pods to access the Kubernetes API securely. Useful in CI/CD and automation.

30. Taints and Tolerations
Taints repel pods from nodes, and tolerations allow exceptions. This controls which pods can run on which nodes, ensuring workload isolation.
31. Node Affinity and Pod Affinity/Anti-Affinity
● Node Affinity: Schedule pods to specific nodes. ● Pod Affinity/Anti-Affinity: Schedule pods based on proximity to
or separation from other pods.
32. Init Containers
Init containers run before app containers in a pod and are ideal for setup tasks (e.g., wait-for-service, init DB). They run sequentially.
33. Sidecar Containers
Sidecars extend the primary container in a pod — e.g., logging agents, proxy (Envoy in Istio), or data sync agents. They share storage and network with the main container.
34. Liveness and Readiness Probes
● Liveness Probe: Checks if a pod is alive; restarts if failed.

● Readiness Probe: Checks if a pod is ready to serve traffic.
35. Horizontal Pod Autoscaler (HPA)
HPA scales pods based on CPU/memory usage or custom metrics. It’s configured to maintain performance under load automatically.
36. Vertical Pod Autoscaler (VPA)
VPA automatically adjusts CPU and memory resource requests and limits for containers based on usage patterns.
37. Cluster Autoscaler
Cluster Autoscaler adds/removes nodes from the cluster based on pending pod requirements. Supported on AWS, GCP, Azure, etc.
38. Helm – Kubernetes Package Manager
Helm simplifies deployment of applications using “charts” (pre-configured Kubernetes resources). It supports templating, versioning, and lifecycle hooks.
39. Custom Resource Definitions (CRDs)
CRDs extend Kubernetes APIs by allowing users to define custom resources. Used with controllers/operators to build custom Kubernetes-native APIs.

40. Operators in KOpuebreatronrseatuetsomate complex applications in Kubernetes by encoding domain
knowledge. Built on CRDs and controllers, they manage app lifecycle (e.g., Prometheus Operator, etcd Operator).
41. Kubernetes Dashboard
A web UI to monitor and manage clusters — view resources, deploy apps, inspect logs, and manage workloads.
42. Logging and Monitoring with Prometheus & Grafana
● Prometheus: Metrics collection and alerting. ● Grafana: Visualizes metrics from Prometheus. ● Together, they form a robust observability stack for Kubernetes.
43. Troubleshooting Kubernetes (kubectl tips)
Use kubectl describe, kubectl logs, kubectl get events, and kubectl exec to inspect, debug, and interact with pods, services, and resources.
44. Kubernetes Events and Logs

Events (kubectl get events) provide cluster activity. Pod/container logs (kubectl logs) help debug runtime issues.
45. Backup and Restore Strategies (Velero, etcd backup)
● Velero: Backup/restore Kubernetes resources and volumes. ● etcd: Snapshot-based backups for control plane data. ● Best practice: automate regular backups.
46. Security Best Practices (Pod Security, Network Policies)
Enforce: ● RBAC and least privilege. ● PodSecurityAdmission (PSPs are deprecated). ● Restrict hostPath, runAsRoot. ● Enable audit logs, image scanning.
47. Kubernetes Upgrades and Versioning
Kubernetes follows a quarterly release cycle. Upgrades must be planned carefully, ensuring etcd and control plane compatibility. Use kubeadm upgrade for managed upgrades.

48. GitOps with ArgoCD or FGlituOxps uses Git as the source of truth for deployment. ArgoCD/Flux sync Git
changes to the cluster automatically. It improves visibility, traceability, and automation.
49. CI/CD in Kubernetes (GitHub Actions, Jenkins Pipelines)
Use tools like: ● GitHub Actions to build, test, and deploy containers to Kubernetes. ● Jenkins with Kubernetes plugin for dynamic agent creation and Kubernetes-native workflows.
50. Real-World Kubernetes Architecture Design
Production-ready architecture includes: ● Multi-zone clusters ● Node pools (separate compute types) ● Monitoring/alerting ● CI/CD integration ● Secrets management ● Security policies

● Auto-scaling ● Logging pipeline (ELK/EFK stack) ● GitOps workflows
```

<sub>Source: Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernets Guide; Kubernetes/kubenetts q; all devops interview; devops over all/1785088563664</sub>

## 353. What is Kubernetes?

```text
12.Deployments – Declarative Updates 13.StatefulSets – Managing Stateful Applications 14.DaemonSets – Running a Pod on All Nodes 15. Jobs and CronJobs 16. Services – ClusterIP, NodePort, LoadBalancer 17. Ingress Controllers and Ingress Resources 18.ConfigMaps – Managing Configuration
19.Secrets – Secure Storage of Sensitive Data 20.Namespaces – Logical Separation
21.Labels and Selectors 22.Annotations 23.Kubernetes Volumes and Persistent Volumes
24.PersistentVolumeClaim (PVC) & Dynamic Provisioning 25. Storage Classes 26. Networking in Kubernetes (CNI, Pod-to-Pod, Service Discovery) 27. Network Policies 28. RBAC (Role-Based Access Control)

29. Service Accounts 30. Taints and Tolerations 31. Node Affinity and Pod Affinity/Anti-Affinity 32. Init Containers 33. Sidecar Containers 34. Liveness and Readiness Probes 35.Horizontal Pod Autoscaler (HPA) 36.Vertical Pod Autoscaler (VPA) 37. Cluster Autoscaler 38. Helm – Kubernetes Package Manager 39. Custom Resource Definitions (CRDs) 40.Operators in Kubernetes 41.Kubernetes Dashboard 42.Logging and Monitoring with Prometheus & Grafana 43.Troubleshooting Kubernetes (kubectl tips) 44.Kubernetes Events and Logs 45.Backup and Restore Strategies (Velero, etcd backup)

46.Security Best Practices (Pod Security, Network Policies) 47.Kubernetes Upgrades and Versioning 48.GitOps with ArgoCD or Flux 49.CI/CD in Kubernetes (GitHub Actions, Jenkins Pipelines) 50.Real-World Kubernetes Architecture Design

Introduction
Kubernetes, originally developed by Google and now maintained by the Cloud Native Computing Foundation (CNCF), is a powerful open-source container orchestration platform. It automates the deployment, scaling, and management of containerized applications. As enterprises increasingly adopt microservices and containers, Kubernetes has become the de facto standard for container orchestration in both cloud-native and hybrid infrastructures.
This guide is your all-in-one resource for mastering Kubernetes—from fundamental concepts to advanced deployment patterns, security, observability, and production-grade practices. Whether you are a beginner looking to get started or a professional aiming to deepen your understanding, this document is structured to provide value at every level.
```

<sub>Source: Kubernetes/K8s_1; Kubernetes/Kubernetes_1; Kubernetes/Kubernets Guide; Kubernetes/kubenetts q; Kubernetes/kubernets interview; Kubernetes/kubernets_interview; Kubernetes/kubernetsinterview; adavance interview questions; all devops interview; devops over all/1785088563664; devops over all/1785088617045; devops over all/Ace Your DevOps Interview; quetions ; real time devops commands</sub>

## 354. Key Kubernetes Components (Master and Node)

```text
● Control Plane (Master):
○ API Server: Frontend for Kubernetes; all operations go through it.
○ Controller Manager: Watches the cluster state and performs automated reconciliation.
○ Scheduler: Assigns pods to nodes based on constraints and resource availability.
○ etcd: Distributed key-value store used as the source of truth.

● Node Components: ○ kubelet: Ensures containers are running in pods. ○ kube-proxy: Handles networking, routes traffic to appropriate pods. ○ Container Runtime: Executes containers (e.g., containerd, Docker).
```

<sub>Source: Kubernetes/Kubernets Guide</sub>

## 355. Kubernetes Architecture Overview

```text
Kubernetes has a client-server architecture that includes the Control Plane (master components) and Worker Nodes. The Control Plane manages the cluster’s overall state, while nodes run the actual workloads. Core architectural components include the API server, controller manager, scheduler, etcd, kubelet, and kube-proxy. It’s a modular and extensible system designed for high availability and fault tolerance.
```

<sub>Source: Kubernetes/Kubernets Guide</sub>

## 356. Understanding Kubernetes Clusters

```text
A Kubernetes cluster consists of one or more master nodes (control plane) and worker nodes. It provides a unified system to manage all the containerized applications across multiple machines. It uses a declarative model, where you define the desired state, and Kubernetes reconciles it continuously.
```

<sub>Source: Kubernetes/Kubernets Guide</sub>

## 357. Pods are running but traffic isn’t reaching them. What do you do?

```text
Verify in this order:
1. Pod readiness probe 2. Service selector vs Pod labels 3. Service endpoints: kubectl get endpoints <svc-name> 4. Ingress rules / ALB target health (in AWS) Most issues are label mismatch or failed readiness probes.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 358. One Pod works, multiple replicas don’t. Why?

```text
Usually:
▪ App is not stateless ▪ Shared file system issue ▪ Cache/session stored locally
Confirm by checking logs across replicas and fix by: ▪ Externalising session storage (Redis, DynamoDB) ▪ Making the app stateless
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 359. Deployment rollout failed. How do you rollback without downtime?

```text
Check rollout status: kubectl rollout status deployment app Then rollback: kubectl rollout undo deployment app In production, always use RollingUpdate strategy with proper readiness probes to avoid downtime.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 360. CPU low, memory increasing. What do you do?

```text
Memory leak suspicion. Mostly action and remediation will be taken care by Developers Actions:
▪ Increase memory limit temporarily ▪ Restart pods ▪ Ask dev team to profile ▪ Use VPA in recommendation mode
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 361. NodePort vs Ingress — when do you use which?

```text
@ Dr. Venkata Ramana, Cloud& DevOps Consultant

• NodePort → quick testing, non-prod • Ingress (ALB) → production
Ingress gives: ▪ TLS termination ▪ Path-based routing ▪ One ALB for multiple services
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 362. Service works internally but not externally. Fix?

```text
Check:
▪ Service type (NodePort / LoadBalancer) ▪ Security groups on worker nodes ▪ ALB health checks (for EKS)
Most AWS issues come from security group or subnet routing.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 363. HPA configured but not scaling. Why?

```text
Common reasons:
• Metrics server missing • Resource requests not defined • CPU usage below threshold Verify: kubectl get hpa && kubectl top pods
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 364. Pod gets killed randomly. How do you identify why?

```text
Run kubectl describe pod <pod-name>
If you see OOMKilled, it’s memory. Then: • Increase memory limits • Enable VPA recommendations if required
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 365. Pods on different nodes can’t communicate. Debug?

```text
Check:
▪ CNI plugin (AWS VPC CNI) ▪ Security groups ▪ NetworkPolicies (if enabled)
In EKS, most of the time it’s SG or NACL misconfiguration.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 366. One node goes down. What happens?

```text
▪ Node marked NotReady ▪ Pods rescheduled to healthy nodes ▪ ReplicaSet ensures desired count
@ Dr. Venkata Ramana, Cloud& DevOps Consultant
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 367. StatefulSet vs Deployment — can you describe real use case?

```text
▪ StatefulSet → MySQL, Kafka, Elasticsearch ▪ Deployment → APIs, microservices Stateful apps need stable identity and storage.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 368. DB pod restarted and data lost. Why?

```text
Because:
• No Persistent Volume & used Deployment instead of StatefulSet Fix it using
• Use StatefulSet • Use EBS-backed PVC
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 369. PVC stuck in Pending. What do you check?

```text
▪ StorageClass ▪ EBS CSI driver ▪ AZ mismatch Most common issue in AWS is AZ mismatch (EBS Volume are AZ specific)
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 370. Restrict one service talking to another?

```text
Can be done using NetworkPolicies. implement “Default deny + explicit allow” critical for zero-trust architecture.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 371. How do you expose multiple apps using one LoadBalancer?

```text
Using Ingress with ALB:
• Path-based routing & Host-based routing This reduces cost and simplifies management.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 372. Run Pod only on specific nodes. How?

```text
Using:
• NodeSelector (simple) • NodeAffinity (preferred in prod)
Example: GPU workloads, infra workloads.
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 373. Traffic spike happens suddenly. How does K8s help?

```text
Keep:
▪ HPA already configured ▪ Enough node capacity ▪ Cluster Autoscaler enabled
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 374. How do you give a developer access to only one namespace in Kubernetes To give a developer access to only one namespace, you can use Kubernetes RBAC with a Role and RoleBinding. The Role limits permissions to that specific namespace, and the RoleBinding assigns it to the developer. This ensures least-privilege access and prevents impact on other teams or environments.

```text
@ Dr. Venkata Ramana, Cloud& DevOps Consultant
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 375. List the Kubernetes volume you are aware of.

```text
The following are some of the Kubernetes volume which are widely used:

NFS: Network File System lets an ongoing NFS to let you mount on your pod. Though you
remove the pod from the node, NFS volume will not be erased but only the volume is unmounted.

Flocker: Flocker is available open source and is used to control and administer data volumes. It is
a manager for data volume for a clustered container. Through Flocker volume, user can create a
Flocker dataset and mount the same to the pod. If in case, there is no such dataset available in
Flocker, the user has to create the same through Flocker API.

EmptyDIR: Once a pod is assigned to a node, EmptyDIR is created. This volume stay active till
the pod is alive and running on that particular node. EmptyDIR volume does not contain anything
in the initial state and is empty; the user can read or write files from this volume. The data
present in the volume gets erased once the pod is removed from that particular node.

AWS Elastic Block Store: This volume mounts Amazon Web Services Elastic Block Store on to

your pod. Though you remove the pod from the node, data in the volume remains.

GCE Persistent Disk: This volume mounts Google Compute Engine Persistent Disk on to your
pod. Similar to AWS Elastic Block store, the data in the volume remains even after removing the
pod from the node.

Host path: Host path mounts a directory or file from the file system of the host on to your pod.

RBD: Rados Block Device volume lets a Rados Block device to be mounted on to your pod.
Similar to AWS Elastic Block store and GCE Persistent Disk Volumes, even after removing the
pod from the node, the data in the volume remain.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 376. Explain how will you setup Kubernetes.

```text
Virtual Data Center is the basic setup before installing Kubernetes. Virtual Data center is actually
believed to be set of machines which can interact with each of them through a network. If the
user does not have any existing infrastructure for cloud, he can go for setting up Virtual Data
Center in the PROFITBRICKS. Once completing this setup, the user has to setup and configure
the master and node. For an instance, we can consider the setup in Linux Ubuntu. Same setup
can be followed in other Linux machines.

Installation of Docker is the basic setup to run Kubernetes. But, there are some prerequisites
needed before installing Kubernetes. We shall install Docker initially to start with. Following steps
should be followed to install Docker.

User has to provide login credentials and login as a root user

Install the apt package and update it if necessary. If update is needed, use the commands:

sudo apt-get update

sudo apt-get install apt-transport-https ca-certificates.

Q41) Once update is installed, add new key for GPG using the
command:

sudo apt-key adv

This key will be extracted from the Docker list

Further, update the image of the API package using the command:

sudo apt-get update

Install Docker Engine. Check whether the kernel version you are using is the right one.

After installing Docker Engine, install etcd. Now, install Kubernetes on the machines.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 377. What are the components of Kubernetes Master machine?

```text
Explain

The following are the key components of Kubernetes Master machine:

ETCD: ETCD is used to store the configuration data of every node present in the cluster. It can
store good amount of key values which can be shared with several nodes in the cluster. Because
of its sensitivity, Kubernetes API Server can only access ETCD. But, it contain a shared key
value store which can be accessed by everyone.

API Server: Kubernetes itself is an API server controls and manages the operations in cluster
through API Server. This server provides an interface to access various system libraries and
tools to communicate with it.

Process Planner(Scheduler): Scheduling is the major component of Kubernetes Master machine.
Scheduler shares the workload. Scheduler is responsible to monitor the amount of workload
distributed and used in the cluster nodes. It also keeps the workload after monitoring on the
available resources to receive the workload.

Control Manager: This component is responsible to administer the current position of cluster. It is
equivalent to a daemon process continuously runs in a unending loop which collects and sends
the collected data to the API server. It handles and controls various controllers.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 378. What are the differences between Docker Swarm and Kubernetes?

```text
Docker Swarm                    Kubernetes
                                Installing and Configuring the
Installing and Configuring the  clusters is very difficult but the
clusters is very easy but the   clusters were resilient (strong)
clusters were not resilient     Kubernetes dashboard is
                                present in a GUI
Docker Swarm does not           Scales faster but slower than
contain GUI                     Docker swarm
                                Kubernetes scales automatically
Scales good with five times
more faster than Kubernetes     Does not contain automatic load
                                balancing feature and therefore
Docker swarm does not scale     require manual help in case of
automatically                   any traffic between containers
                                and the pods.
Possess automatic load
balancing feature through
which it balances in case of
any traffic between docker
containers in cluster
```

<sub>Source: Kubernetes/kubenetts q; devops over all/Ace Your DevOps Interview; docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 379. What are the major differences between Kubernetes and Docker Swarm?

```text
Features Kubernetes               Docker Swarm

Applicati The application is set up In this, the applications are

on       using a consolidation of set as micro-services.

definition pods and deployments.

Logging Kubernetes supports It is supported for only
and moni multiple versions of auditing of third-party
toring monitoring and logging. applications.

Scalabilit Highly scalable        More scalable when
y                                 compared to Kubernetes

Networki In this the networking   The overlay of the network is
                                  created by joining a node
ng       model is flat.           with the cluster.

AFevaatiluarbeilsit KIt upbroevrindeetseas huge  DIt oaclskoepr rSowvidaerms large and
                                                 more availability for the
y  amount of availability                        services that are depicted
                                                 in Swarm
   among the nodes.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 380. Explain the node components of Kubernetes.

```text
The following are the major components of a server node to exchange information with
Kubernetes.

Docker: Every node contain Docker to run the containers smoothly and effectively. Docker is the
basic component of every node in a cluster.

Proxy service of Kubernetes: Proxy service is responsible to establish communication to the host.
Every node communicates with the host through proxy. Proxy service helps nodes to transmit
data to the containers upon its request and is also responsible for load balancing. It is also
responsible to control pods present in node, data volumes, creation of new containers, secrets
etc.,

Service of Kubelet: Kubelet service helps every node to share information from the control pane
and vice versa. Kubelet is responsible to read the details of node configuration and the write
values which were present in the ETCD store. This service administers the port forwarding,
protocols of network etc.,
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 381. What are the API versions available?

```text
Explain.

Kubernetes supports several versions of API in order to provide support to multiple structures.
Versioning is available at Alpha level, Beta level and Stable level. All these version features are in
multiple standards.

Alpha level versions have alpha values. This version is prone to errors but the user can drop for
support to rectify errors at any time. But, this version is limited to test in short time alone.

Beta level versions contain beta values. Scripts present in this version will be firm since because
they are completely tested. User can look for support any time in case of any errors. This version
is not recommended to use in commercial applications.

Stable level versions get many updates often. User has to get the recent version. Generally the

þÿversion name will be vX, where v refers to the version and x refers to an integer.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 382. What is are the reasons why Kubernetes is more useful by walking back in time?

```text
Kubernetes mainly contains three important deployments. They are:

     Traditional Deployment
     Virtualized Deployment
     Container Deployment

These three are the most crucial aspects that are useful by going back in time

Traditional Deployment:

Earlier in this era, applications can run on the physical servers by various organizations. This
causes allocation issues related to resources, which can be solved by running each and every
application on the different servers.

Virtualized Deployment:

The introduction of virtualization was done so, that it allows us to run many numbers of virtual
machines on only one server CPU.

Container Deployment:

Container deployment has flexible isolation properties in order to share an operating system
among applications.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 383. What do you know about Minions?

```text
Explain.

Minion is nothing but a node present in the Kubernetes cluster on a working machine. Minions
can either be a virtual machine, a physical one or a cloud sample. Every node present in a cluster
should meet the configuration specifications to run a pod on the node. Two prime services such

as kubelet and proxy services along with Docker were needed to establish interface and
communication with the nodes which runs the Docker containers present in the pod which were
created on the node. Minions were not actually formed by Kubernetes but could be formed by a
cluster manager present in virtual or physical machines or by a service provider for a cloud.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 384. Define the term Minikube in Kubernetes?

```text
To easily learn Kubernetes locally minikube tools is used. This runs on the single-node
Kubernetes cluster inside a virtual machine.

þÿQ24) What is Kubernete s load balancing?

Answer: The process of load balancing lets you show or display the services. There are two
types of load balancing in kubernetes, and they are:

     Internal load balancing
     External load balancing

Internal load balancing:

This balancing is used to balance the loads automatically and allocates the pods within the
necessary configuration.

External load balancing:

It transfers or drags the entire traffic from the external loads to backend pods.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 385. How do you create an application in Kubernetes?

```text
Creating an application in Kubernetes requires creating an application in Docker, since Docker is
essential for Kubernetes to perform its operation smoothly. User can do any of the following two
things to install Docker: can download or do the installation using Docker file. Since Docker is
available open source, the existing image from Docker hub can be downloaded and the same
has to be stored in a local Docker registry.

To create a new application using Docker file, user has to create a Docker file initially. Once
creating an image, the same can be transferred to the container after testing it completely.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 386. Describe a few words about Kuberntes Controller Manager?

```text
Kube-controller-manager is a divinity that embeds the crucial core control loops shipped
with the Kubernetes. In most of the robotic and automation applications, control loops are the
non-terminating loops that regulate the state of the particular system. In Kubernetes, the
controller itself is the control loop that watches the shared state of the cluster using the apiserver.
Examples of the controllers that ships today with Kubernetes are namespaces, replications, and
many more.

The representation for the Kube-controller-manager is given as:

kube-controller-manager [flags]
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 387. Describe in brief the working of the master node in Kubernetes?

```text
Kubernetes master is mainly designed to control the nodes and the nodes mainly consist
of a crucial part called containers. Now, here comes the pods these pods are made up of a group
of containers based upon the requirements and configurations. Every container which we utilize
is present inside a pod so, if the set-up for the pod is made then the ca deploy using CUI
(Command Line Interface). Scheduling of the pods is done based on the node and relevant

requirements. The connection between the node and the master components in the Kubernetes
is made using the Kube-apiserver.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 388. Mention the namespaces that initially the Kubernetes starts with?

```text
Initially the Kubernetes starts with three namespaces, and they are:

kube-public: This is created automatically and can be read by all the users and it is the most
reserved for cluster usage.

default: It is for the objects who do not contain namespaces.

kube-system: It is for the objects which are created by the Kubernetes system.

Example of the initial namespaces in Kubernetes is given below:

kubectl get namespace

NAME     STATUS   AGE
default   Active   1d

kNuAbMe-Esystem            SATcAtivTeUS     A1GdE
kube-public                Active             1d
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 389. Write commands to control the Namespace.

```text
To control the name space, we have to create a name space initially:
þÿkubet create f namespace.yml
Then, we have to check the available namespaces from the list:
kubet get namespace
To get a specific name space we require, use the following command:
kubet get namespace<xyz>
To describe the services offered by the namespace, use the command:
kubet describe namespace<xyz>
If you want to delete a namespace from the list, use the following command:
kubet deletenamespace<xyz>
Note: xyz is given for example. You can give any name in the namespace region.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 390. What do you mean byIngress network?

```text
Ingress network provides set of rules to enter into the Kubernetes cluster. This network is
responsible to provide the incoming connections further This allows inbound connections, further
configured according to the required specifications so as to offer give services through URLs
which are available externally,through load balance traffic, or by providing virtual hosting which is
name based. Therefore, Ingress network can be defines as an API object that controls and
administers external access to the services present in a cluster, through HTTP.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 391. What do you mean by application deployment in Kubernetes?

```text
Deployment is the process of transferring images to the container and assigning the images to
pods present in Kubernetes cluster. Application deployment automatically sets up the application
cluster thereby setting the pod, replication controller, replica set and the deployment of service.
Cluster set up is organized properly so as to ensure proper communication between the pods.

This set up also sets up a load balancer to divert traffic between pods. Pods exchange
information between one another through objects in Kubernetes.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 392. What do you know about Selectors and what are the types of selectors in Kubernetes API?

```text
Since multiple objects have the possibility of same labels, selectors are used in Kubernetes.
Label Selectors are unique and users use it to choose a set of objects. Till date, Kubernetes API
allows two kinds of Label selectors. They are:

Selectors based on Set: This kind of selector permits to filter the keys as per the set of values.

Selectors based on Equality: This kind of selector permit filter as per key and by value. If there
is any matching object found, it should meet the expectations of the specified labels.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 393. How will you do monitoring in Kubernetes?

```text
To manage larger clusters, monitoring is needed. Monitoring is yet another important support in
Kubernetes. To do monitoring, we have several tools. Monitoring through Promotheus is a
famous and widely used tool. This tool not monitors, but also comes with an alert system. It is
available as open source. Promotheus is developed at Sound Cloud. This method has the
capability to handle multi-dimensional data more accurately than other methods. Promotheus
needs some more components to do monitoring. They are
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 394. What do you know about Replica set?

```text
Replica set is considered as a substitute to the replication controller. The prime function of replica
set is to assure the number of pod replicas running. There are two types of Label selectors
supported by Kubernet API. They are: Equality based selectors and Set based selectors. The
primary difference between the replication controller and replica set is that, replication controller
supports equality based selector alone whereas the replica set allows both the types of selectors.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 395. What do you mean by Node Controller?

```text
Node controller are the group of services which were running in the Kubernetes Master. Node
controllers are responsible to observe the activities of the nodes present on a cluster. They do
this as per the identity of metadata name assigned to a node. Node controller checks for the
validity of a node. If the node is found valid, it assigns a fresh created pod to the valid node. If the
node is invalid, node controller will wait till the node becomes valid so as to assign a pod.
```

<sub>Source: Kubernetes/Kubernetes Interview Handbook; Kubernetes/kubenetts q</sub>

## 396. Define Autoscaling in Kubernetes.

```text
One of the important feature of Kubernetes is Autoscaling. Autoscaling can be defined as scaling
the nodes according to the demand for service response. Through this feature, cluster increases
the number of nodes as per the service response demand and decreases the nodes in case of
the decrease in service response requirement. This feature is supported currently in Google
Container Engine and Google Cloud Engine and AWS is expected to provide this feature at the
earliest.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 397. State the important features of Kubernetes.

```text
The features of Kubernetes are stated as follows:

     It provides better infrastructure for Container based applications
     It provides uninterrupted development services, deployment services and integration services.
     It schedules operations automatically.

     It restores a database or program to a previous defined state automatically.
     It grades operations according to a scale automatically.
     It corrects errors automatically.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 398. What are the functions of Replication controller?

```text
The following are the main functions of the replication controller:

It is responsible to control and administer the lifecycle of the pod.

It is responsible to monitor and verify whether the allowed number of pod replicas were running

It helps the user to check the running status of the pod

Replication controller lets the user to alter a particular pod. The user can drag its position to the
top or to the bottom.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 399. What is the function of Kube-apiserver?

```text
This API server of Kubernetes is mainly used to configure and validate API objects that
include replication controllers, services, pods, and many more. Kube-apiserver services the
þÿREST operations and provides the frontend to the cluster s shared region through which
interaction takes place between the components.

The representation for Kube-apiserver is provided as follows:

kube-apiserver [flags]
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 400. What will happen while adding new API to Kubernetes?

```text
If you add a fresh API to Kubernetes, the same will provide extra features to Kubernetes. So,
adding a new API will improve the functioning ability of Kubernetes. But, this will increase the
cost and maintenance of the entire system. So, there is a need to maintain the cost and
complexity of the system. This can be achieved by defining some sets for the new API.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 401. What do you know about Kubernetes Service?

```text
Kubernetes service is defined as analytical pairs of pods. As per the information present on top of
the pod, it will contain a DNS name and one IP address through which pods can be accessed.
Kubernetes service is very useful to regulate and administer load balancing as per specific
requirements. Kubernetes service also supports pods in scaling them too easily.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 402. Explain Kubectl command.

```text
Kubectl commands provides an interface to establish communication between pods. They are
also used to control and administer the pods present in the Kubernetes cluster. To communicate
with the Kubernetes cluster, user has to declare kubectl command locally. These commands are
also used to communicate and control the cluster and the Kubernetes objects.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 403. State the functions of Kubernetes name space.

```text
The primary functions of Kubernetes namespace are stated below:

Namespaces assist information exchange between pod to pod through the same namespace.
They are considered as virtual clusters which will be present on the same cluster.
Namespaces are used to deliver logical segregation of team and their corresponding
environments.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 404. How does the Kubernetes Cluster work?

```text
The master is the one who is responsible for managing clusters. Kubernetes automates the
scheduling and distribution of application containers across the cluster in a more effective
manner. In Kubernetes, Minikubes is used to create clusters. The Kubernetes cluster consists of
mainly two important sources, and they are:
```

<sub>Source: Kubernetes/kubenetts q; Kubernetes/kubernetsinterview</sub>

## 405. What do you understand by the term Kube-proxy?

```text
This is a network-proxy that runs on each and every node and also reflects as defined in
the Kubernetes API. This proxy can also perform stream forwarding across a set of backends. It
is one of the optional add-ons that provide the DNS cluster for the cluster APIs.

The syntax to configure Proxy is:

kube-proxy [flags]
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 406. Tell me about the functions of Kubernetes Jobs.

```text
The important function of Kubernetes job is to form a single or multiple pods and to monitor, log
how well they are running. Jobs reflect the running of pods and they assure how many pods
finished successfully. A job is said to be complete if the specified number of pods successfully
run and complete.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 407. What is kubectl drain?

```text
kubectl drain command is used to drain a specific node during maintenance. Once this command
is given, the node goes for maintenance and is made unavailable to any user. This is done to
avoid assigning this node to a new container. The node will be made available once it completes
maintenance.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubenetts q; Kubernetes/kubernets_interview; devops interview</sub>

## 408. What do you know about Pods in Kubernetes?

```text
Pods are actually contain a class of containers which are installed and run on the same host.
Containers were present on pods and therefore configuring the pods as per the specifications is
important. As per the requirement of the nodes in a cluster, scheduling of pods can be
established.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 409. Describe the history of Kubrnetes?

```text
Kubernetes word has been originated from Greek with a meaning pilot or helmsman. It
was foremostly designed by Google in 2014. It has become the building block for running the
workload productions at scale for Google. Later it has been maintained by Cloud Native
Computing Foundation.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 410. What do you know about Kubelets?

```text
Kubelet is nothing but a node agent which runs on every node on a cluster. Kubelet works on the
basis of the specifications in Pods. These Kubelets were responsible to check whether the
PodSpecs are working perfectly. For this purpose, Kubelets create logs and monitor the
PodSpecs.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 411. What do you mean by Kubernetes images?

```text
There is no specific support to Kubernetes images as on date and Docker images actually
support Kubernetes. To create an infrastructure for Containers, Docker images are the primary
elements to form it. Every container present inside a pod will contain a Docker image running on
it.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 412. How do you create secrets in Kubernetes?

```text
Secrets can be created in various ways in Kubernetes. Some of them are

Through Text (txt) files

Through Yaml File

To create secrets from these files, user has to create username and password using kubectl
command. The secret file has to be saved in the corresponding file format.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 413. Why do we need Kubernetes and what it can do?

```text
Kubernetes is the container that provides a good way to run and bundle your
applications. We need to effectively manage the containers in the production environment that

allows us to run applications. It also provides a framework to run distributed systems resiliently.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 414. How does Kubernetes relate to Docker?

```text
Kubernetes is a container for the Docker which is more comprehensive than Docker
Swarm and is designed to counterpart clusters of the nodes at a level in a well-defined manner.
Whereas, Docker is the platform tool for building and running the Docker containers.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 415. What do you mean by Persistent Volume Claim?

```text
Persistent Volume Claim is actually the storage provided to the pods in Kubernetes after the
request from Kubernetes. User is not expected to have knowledge in the provisioning and the
claims has to be created where the pod is created and in the same namespace.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 416. What do you mean by Kubernetes Name space?

```text
Namespaces are given to provide an identity to the user to differentiate them from the other
users. Namespace assigned to a user must be unique. Through namespaces, cluster resources
can be separated and shared within the assigned namespace itself.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 417. What is Kubernetes Log?

```text
Kubernetes container logs are much similar to Docker container logs. But, Kubernetes allows
users to view logs of deployed pods i.e running pods. Through the following functions in
Kubernetes, we can get even specific information as well.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 418. What do you know about Labels in Kubernetes?

```text
Keys will contain some values. Labels contain pair of key values connected to pods, associated
services and the replication controllers. Generally, labels were added to some object during
creation. During run time, they can be modified.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 419. What do you mean by the term etcd?

```text
Kubernetes uses etcd to store all its data. The reason behind it is that Kubernetes is a
distributed system so as to store distributed data it uses etcd. Etcd s a distributed, most reliable
key-value for storing the most critical data.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 420. What are the benefits of Kubernetes?

```text
The benefits of Kubernetes are as follows:

     It provides easy service organizations with pods.
     It works on any of the OS as it an open-source modular tool.
     It has a huge community among container orchestration tools.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 421. What are the kubectl commands you are aware of?

```text
kubectl apply
kubectl annotate
kubectl attach
kubectl api-versions
kubectl autoscale
kubectl config
kubectl cluster-info
kubectl cluster-info dump
kubectl set cluster
kubectl get clusters
kubectl set-credentials
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 422. What is the command Kubectl and its syntax?

```text
It is defined as a CLI (command-line interface) for performing and running commands
against Kubernetes clusters.

The syntax for Kubectl is

kubectl [command] [TYPE] [NAME] [flags]
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 423. What is the future scope for Kubernetes?

```text
Kubernetes will become one of the most used operating system (OS) for the cloud in the
future. The future of Kubernetes mostly lies in virtual machines (VM) than n containers.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 424. What are Kubernetes Minions?

```text
Node in the Kubernetes is called as minions previously, it is a work machine in the
Kubernetes. Each and every node in the Kuberntes contains the services to run the pods.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 425. How do you make changes in the API?

```text
Changes in the API server has to be done by the team members of Kubernetes. They are
responsible to add a new API without affecting the functions in the existing system.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 426. What is heapster?

```text
Heapster is a metrics collection and performance management system for the
Kubernetes versions. It allows us for a collection of workloads, pods, and many more.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 427. Write a command to check the status of deploymentand to update a deployment.

```text
To check the status: kubectl rollout status deployment/Deployment

To update a deployment: kubectl setimage deployment/Deployment tomcat = tomcat:6.0
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 428. What do you mean by Persistent Volume?

```text
Persistent Volume is a network storage unit controlled by the administrator. PV is a strategy used
to control an individual pod present in a cluster.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 429. What are the features of Kubernetes?

```text
The features of Kubernetes are as follows:

     Storage orchestration
     Automated rollbacks and rollouts
     self-healing
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 430. List out the components that interact with the node interface of Kubernetes?

```text
The following are the components that interact with the node interface of Kubernetes,
and they are:
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 431. How do you create a Namespace?

```text
To create a name space, the following command should be written:
þÿkubet create f namespace.yml
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 432. Write a command to create and fetch the deployment:

```text
þÿTo create: kubectl create f Deployment.yaml record

To fetch: kubectl get deployments
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 433. Name the process which runs on Kubernetes Master Node?

```text
The process that runs on Kubernetes Master Node is called the Kube-apiserver process.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 434. Using create command along with kubectl, what are the things possible?

```text
User can create several things using the create command with kubectl. They are:
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 435. Services

```text
A Service is a stable way to expose a set of pods to other services or external users.

✅ Why we use Services:

      To give pods a stable DNS name and IP despite changing pod IPs
      To enable load balancing across multiple pods
      To control how traffic reaches the application

sample manifest files

pod-service.yml

   apiVersion: v1
   kind: pod
   metadata:

      name: nginx
      labels:

          name: frontend
          environment: dev
   spec:
      containers:
          - name: app-nginx

             image: nginx

kubectl apply -f pod-service.yml

service.yml

   apiVersion: v1
   kind: Service
   metadata:

      name: nginx
   spec:

      selector:
          name: frontend
          environment: dev

      ports:
      - port: 80 # service port

          targetPort: 80 # target port

kubectl apply -f service.yml kubectl get service kubectl describe service nginx

10.1 NodePort

      Exposes the service on a static port on each node's IP
      Accessible from outside the cluster via NodeIP:NodePort

    ⚠️ Less flexible and secure for production

      Kubernetes opens a specific port (default range: 30000–32767) on all worker nodes.
      You can then access your app using:

          http://<NodeIP>:<NodePort>

•••••• Flow:

   Client --> NodeIP:NodePort --> Service --> Pod

Example:

   apiVersion: v1
   kind: Service
   metadata:

      name: my-service
   spec:

      type: NodePort
      selector:

          app: my-app
      ports:

          - port: 80
             targetPort: 8080
             nodePort: 30080

In this case:
      Traffic hits http://<NodeIP>:30080
      It forwards to the pod's port 8080

10.2 ClusterIP

      Default service type
      Exposes the service internally within the cluster
      Ideal for service-to-service communication

10.3 LoadBalancer

      Provisions an external load balancer (cloud-dependent)
      Exposes service to external traffic using a public IP
      Ideal for internet-facing applications

lb.yml

   apiVersion: v1
   kind: Service
   metadata:

      name: my-service
   spec:

      type: NodePort
      selector:

          app: my-app
      ports:

          - port: 80
             targetPort: 8080
             nodePort: 30081

Flow for a LoadBalancer Service in Kubernetes:

   Client
      ↓

   External Load Balancer (Provisioned by Cloud Provider)
      ↓

   NodePort (on Kubernetes Node)
      ↓

   ClusterIP (Service inside the cluster)
      ↓

   Pod (Application container)

•••••• Explanation:

      External Load Balancer: Created automatically when you use type: LoadBalancer on a
      supported cloud provider.
      NodePort: The load balancer forwards traffic to a NodePort on one of the cluster nodes.
      ClusterIP: The internal service that routes traffic to matching Pods.
      Pod: The actual container where your app is running.

•••••• End Section (Relationship between Pod, ReplicaSet, Deployment, and

Service)

---

## •••••• How Pod, ReplicaSet, Deployment, and Service Work Together

A typical application deployment in Kubernetes follows this flow:

1. **Pod**
    - The smallest unit that runs your container.
    - It can be manually created but is not recommended for production.

2. **ReplicaSet**
    - Ensures the desired number of pods are always running.
    - Automatically replaces failed pods.
    - Can be used directly but usually managed by a Deployment.

3. **Deployment**
    - Manages ReplicaSets and handles rollout/rollback strategies.
    - The recommended way to manage stateless apps in Kubernetes.

4. **Service**
    - Provides a stable endpoint to expose your pods (via selectors).
    - Ensures traffic is distributed across healthy pod replicas.

### ✅ Real-World Flow:

You define a **Deployment** → it creates and manages a **ReplicaSet** →
which ensures multiple copies of a **Pod** → these pods are exposed using a

   **Service**.

This architecture ensures **resilience**,
   **scalability**, and **reliable communication**
   between components in your application.
```

<sub>Source: Kubernetes/kubernetes resources </sub>

## 436. Multi-Container Pod

```text
A multi-container pod runs two or more containers in the same pod.These containers work together
and can communicate over localhost .

✅ Why We Use Multi-Container Pods

      To create sidecar containers for logging, monitoring, or proxying
      To run helper processes alongside the main application
      To share files and memory via shared volumes

      To use init containers for startup tasks like waiting for dependencies, setting up config files, or
      initializing volumes before the main container starts

    ⚙️ Workload separation allows auxiliary tasks—such as log forwarding, data synchronization, or

      certificate renewal—to run in separate containers, keeping the main container focused on its
      core responsibilities (e.g., handling API requests)

•••••• Example: A sidecar like Fluentd can handle log shipping, offloading that task from the backend

container, which improves performance and maintains separation of concerns.

Sidecar Container

In Kubernetes, a sidecar container runs alongside the main application container within the same pod
to handle supporting tasks.
For example, rather than having the backend container push logs—which adds unnecessary load—we
deploy a sidecar like Fluentd to collect and forward logs.
Fluentd then sends logs to Elasticsearch, our centralized logging solution. Since Elasticsearch is
managed via AWS, we benefit from scalable and reliable log storage without burdening application
containers.
This approach enhances performance, improves observability, and supports separation of concerns
within our microservices architecture.

Init Container

An init container in Kubernetes runs before the main application container starts. It performs
preparation tasks that must succeed before the app begins execution.
For instance, if the application depends on a service like a database, the init container can run a script
to wait for the database to become available or to initialize configuration files or shared volumes.
By handling such setup logic outside the main container, we:

      Improve startup reliability
      Keep application code simpler
      Enforce a consistent startup sequence

•••••• Best Practices:

      Use multi-container pods only when containers must work together
      Use init containers for setup tasks before main containers start

      Design containers to be loosely coupled and independently replaceable when possible

03.multi-containers.yml

   Kind: pod
   apiVersion: v1
   metadata:

          name: multi-container
   spec:

          containers:
          - name: nginx

             image: nginx
          - name: alma

             image: "almalinux:9"
             command: ["sleep", "2000"]

kubectl apply -f multi-containers.yml
kubectl exec -it <pod-name> -c <container-name> -- bash # Access a specific container in a pod
```

<sub>Source: Kubernetes/kubernetes resources </sub>

## 437. Resources

```text
In Kubernetes, resources refer to the compute limits and requests (CPU and memory) assigned to
containers within a pod.

   In Kubernetes, resource requests specify the minimum CPU and memory required for a pod to
   be scheduled on a node, while resource limits define the maximum CPU and memory the pod
   can use on that node.

✅ Why we use them:

      To prevent a container from using too many resources and affecting others on the same node
      To schedule containers efficiently based on available node capacity
      To enforce stability and fairness in multi-tenant environments

Types of Resource Settings:

  1. Requests

            Minimum amount of CPU or memory guaranteed to the container
            Kubernetes uses this to decide where to schedule the pod

            If resources are tight, a pod may not be scheduled unless its request can be met

  2. Limits

            The maximum amount of CPU or memory a container is allowed to use
            If a container exceeds its memory limit, it will be terminated (OOMKilled)
            CPU overuse can be throttled, not killed

How to determine appropriate values:

      Start with baseline usage: Monitor your app locally or in test environments

      Use Kubernetes tools like:

       kubectl top pod (CPU/memory usage)

      Metrics server, Prometheus, or Datadog

      Gradually tune requests and limits based on observed behavior

      Set conservative defaults, then adjust as needed to avoid underutilization or crashes

sample manifest file

   kind: Pod
   apiVersion: v1
   metadata:

      name: project
      labels:

          name: project
          environment: dev
   spec:
      containers:
      - name: app
          image: nginx
          resources:

             # soft limit
             requests:

                memory: "64Mi"
                cpu: "250m" # 1 cpu = 1000m
             # limits should be atleast same or more than requests i.e hard limit
             limits:
                memory: "128Mi"
                cpu: "500m"
```

<sub>Source: Kubernetes/kubernetes resources </sub>

## 438. ConfigMaps

```text
A ConfigMap is a Kubernetes object used to store configuration data (key-value pairs) separately
from application code. This allows you to inject dynamic configuration into your containers without
rebuilding images.

sample manifest file configMap.yml

Kind: pod
apiVersion: v1
metadata:

      name: labels
      labels:

         author: aravind
         project : k8s
spec:
      containers:
      - name: nginx
         image: ngiapiVersion: v1
kind: ConfigMap
metadata:
   name: project
data:
   github: "https://github.com/xaravind/k8s-resources.git"
   db: "jdbc:mysql://mysql:3306/sample"

Pod-configMap.yml

apiVersion: v1

Kind: pod

metadata:

name: pod-config

spec:

containers:

- name: app

   image: nginx

envFrom: # to refer all values at once in configmaps

- configMapKeyRef:

   name: project

# env:

# # to refer single values

# - name: db

# valueFrom:

#      configMapKeyRef:

#          name: project # The ConfigMap name this value comes from.

#          key: db # The key to fetch.

✅ Why we use ConfigMaps:

      To externalize app configuration (e.g., URLs, feature flags, file paths)
      To keep containers environment-agnostic
      To manage changes to app settings without restarting or redeploying images
      To reuse configurations across multiple pods or deployments

Common ways to use ConfigMaps:
  1. As environment variables in a container
  2. Mounted as files inside a container (useful for config files)
  3. Accessed programmatically via Kubernetes API (advanced use cases)

•••••• Best Practices:

      Use ConfigMaps for non-sensitive data only (use Secrets for sensitive info)
      Combine with Deployment strategies to roll out config changes
      Keep your ConfigMaps under version control (e.g., as YAML files in Git)

kubectl get configmap # to list configmaps
kubectl describe configmap <configmap-name> # to show the details
```

<sub>Source: Kubernetes/kubernetes resources </sub>

## 439. Secrets

```text
A Secret in Kubernetes is used to store sensitive data such as passwords, API keys, tokens, or
certificates. Like ConfigMaps, Secrets decouple configuration from your application code — but with
added security.

✅ Why we use Secrets:

      To securely store and manage sensitive information
      To avoid hardcoding secrets in container images or configuration files
      To inject secrets into pods via environment variables or mounted volumes
      To support TLS, authentication, and encrypted credentials management

Key Features:
      Secrets are base64-encoded in etcd (not encrypted by default, but can be with encryption-at-
      rest)

      They are only shared with pods that need them
      Kubernetes RBAC controls who can access Secrets

Common use cases:

      Database credentials
      SSH keys or TLS certificates
      Access tokens for external services (e.g., AWS, GitHub)

•••••• Best Practices:

      Use Secrets only for confidential data
      Enable encryption at rest for etcd on your cluster
      Limit access with RBAC policies
      Avoid printing or logging secrets accidentally
      Use tools like Sealed Secrets, HashiCorp Vault, or external secret stores for advanced secret
      management

sample manifest files secrets.yml

   apiVersion: v1
   kind: Secret
   metadata:

      name: pod-secret
   data:

      username: "YWRtaW4K" # echo admin | base64
      password: "YWRtaW4xMjMK" #echo admin123 | base64

pod-secrets.yml

   apiVersion: v1
   kind: Pod
   metadata:

      name: pod-secrets
   spec:

      containers:
      - name: nginx

          image: nginx
          envFrom:
          - secretRef:

                name: pod-secret
```

<sub>Source: Kubernetes/kubernetes resources </sub>

## 440. Environment Variables

```text
Environment variables are used to inject configuration values into containers at runtime.

✅ Why we use Environment Variables:

      To configure applications without modifying code or images
      To provide settings like database URLs, feature flags, or API keys
      To make containers portable across environments

•••••• Best Practices:

      Use them for simple values (e.g., strings, paths, ports)
      Store values in ConfigMaps or Secrets and reference them in pods
      Avoid hardcoding credentials—use Secrets for sensitive info

sample manifest file

   Kind: pod
   apiVersion: v1
   metadata:

          name: labels
          labels:

             author: aravind
             project : k8s
   spec:
          containers:
          - name: nginx
             image: nginx

once you create pod with env variables, log into pod check env

   kubectl exec -it <pod-name> -- bash

   root@env-test:/# env
   practice=k8s
   project=micro-services
   practice=k8s
```

<sub>Source: Kubernetes/kubernetes resources ; cloud_computing/comands</sub>

## 441. Labels

```text
Labels are key-value pairs used to organize and identify Kubernetes resources.
   Labels are mandatory in Kubernetes as they help services identify which pods they belong to and
   which ones they should target.

✅ Why we use Labels:

      To group resources logically (e.g., app=frontend , env=prod )
      To select resources for services, deployments, and policies
      To filter and manage resources using kubectl or tools like Helm

•••••• Best Practices:

      Define consistent label naming conventions (e.g., app , tier , version )
      Use labels to enable rolling updates, monitoring, and scaling
      Avoid putting sensitive or unique data in labels
sample manifest files, uploaded in below github repo https://github.com/xaravind/k8s-resources.git
```

<sub>Source: Kubernetes/kubernetes resources </sub>

## 442. Annotations

```text
Annotations are also key-value metadata, but they store non-identifying information about
Kubernetes objects.

✅ Why we use Annotations:

      To attach descriptive or operational data (e.g., build info, monitoring configs)
      To support external tools and integrations (e.g., Ingress controllers, CI/CD)
      To provide context or configuration without affecting selection or grouping

•••••• Best Practices:

      Use annotations for metadata that shouldn’t affect behavior
      Avoid storing sensitive data (use Secrets instead)
      Use standardized annotation keys where possible (e.g., kubectl.kubernetes.io/last-applied-
      configuration )
sample manifest files, uploaded in below github repo https://github.com/xaravind/k8s-resources.git
```

<sub>Source: Kubernetes/kubernetes resources </sub>

## 443. APPLY & DELETE (151-160)

```text
No. Command
      151 kubectl apply -f <file.yaml>
      152 kubectl apply -k <directory>
      153 kubectl create -f <file.yaml>
      154 kubectl replace -f <file.yaml>
      155 kubectl delete -f <file.yaml>
      156 kubectl delete <resource> <name>
      157 kubectl delete <resource> -l <key>=<value>
      158 kubectl delete all --all
      159 kubectl delete all --all -n <namespace>
      160 kubectl delete ns <name>

kubectl Commands - The Complete Reference Guide                                                  Sushil Pattebahadur

HANDY ONE-LINERS

 • Get all running pods in all namespaces
 kubectl get pods -A --field-selector=status.phase=Running
 • Restart a deployment
 kubectl rollout restart deployment/<name>
 • Get pod IPs
 kubectl get pods -o wide -A | awk '{print $1, $2, $6}'
 • Find the image used by a pod
 kubectl get pod <name> -o jsonpath='{.spec.containers[*].image}'
 • Tail logs of all pods with label app=web
 kubectl logs -l app=web -f --all-containers=true

RESOURCE HIERARCHY

                                                                        Cluster
                                                                             ↓

                                                                    Namespaces
                                                                             ↓

                                                      Resources (Pods, Services, etc.)
                                                                             ↓

                                                                      Containers
                                                                             ↓

                                                                        Images

RELATED COMMANDS TO EXPLORE

kubectl diff -f <file.yaml>                      Preview the changes an apply would make
kubectl wait --for=condition=Ready
pod/<name>                                       Block until a condition is met
kubectl auth can-i <verb> <resource>
kubectl api-resources                            Check your RBAC permissions
kubectl get --raw /healthz                       List all supported resource types
kubectl proxy                                    Query the API server health endpoint directly
kubectl cp <pod>:<path> <local-path>             Run a local proxy to the Kubernetes API server
                                                 Copy files to and from a container

kubectl Commands - The Complete Reference Guide                                        Sushil Pattebahadur

PRO TIPS

Use aliases                      alias k='kubectl'

Enable autocompletion            kubectl completion bash

Use context and namespace wisely Always confirm which cluster and namespace you are pointed at

Always dry-run before apply      kubectl apply -f file.yaml --dry-run=client -o yaml

Watch real-time changes          Add -w to any get command

Filter with labels               Labels give you powerful, precise resource filtering

“The best way to learn DevOps is to do Ops. Keep practicing, keep building.”
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 444. Define Define the desired state in a manifest / YAML file

```text
2. Apply           kubectl apply -f <file.yaml>
3. Validate        kubectl get / kubectl describe - check the current state
4. Monitor         kubectl logs / kubectl top / kubectl get events - observe and troubleshoot
5. Update /        kubectl edit / kubectl scale - change the desired state
Scale              kubectl delete <resource> - clean up
6. Delete

kubectl Commands - The Complete Reference Guide                                       Sushil Pattebahadur

RESOURCE TYPE SHORTCUTS

po       pods                                    ns           namespaces
svc      services                                no           nodes
deploy   deployments                             pv           persistentvolumes
rs       replicasets                             pvc          persistentvolumeclaims
sts      statefulsets                            ing          ingresses
ds       daemonsets                              ep           endpoints
cm       configmaps                              job          jobs
secret   secrets                                 cronjob      cronjobs

OUTPUT FORMATS (-o)

-o wide                                          Wide output with extra columns

-o yaml                                          YAML format

-o json                                          JSON format

-o jsonpath='{.items[*].metadata.name}' JSONPath expression

-o custom-columns=NAME:.metadata.name,NS Custom columns
:.metadata.namespace

-o go-template='{{range .items}}{{.metad Go template
ata.name}}{{"\n"}}{{end}}'

kubectl Commands - The Complete Reference Guide               Sushil Pattebahadur

COMMAND REFERENCE - ALL 160 COMMANDS

1. BASIC COMMANDS (1-10)

No. Command

1  kubectl version

2  kubectl cluster-info

3  kubectl config view

4  kubectl config get-contexts

5  kubectl config use-context <name>

6  kubectl config current-context

7  kubectl get all

8  kubectl get all -A

9  kubectl get <resource>

10 kubectl explain <resource>
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 445. MONITORING & DEBUGGING (131-140)

```text
No. Command
      131 kubectl top pods
      132 kubectl top nodes
      133 kubectl get events
      134 kubectl get events --sort-by=.lastTimestamp
      135 kubectl describe pod <name>
      136 kubectl logs <pod> --previous
      137 kubectl port-forward <pod> <local-port>:<pod-port>
      138 kubectl port-forward svc/<svc-name> <local-port>:<svc-port>
      139 kubectl debug pod/<name> -it --image=busybox
      140 kubectl exec pod/<name> -c <container> -- <cmd>

kubectl Commands - The Complete Reference Guide                   Sushil Pattebahadur
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 446. DEPLOYMENTS (31-40)

```text
No. Command
       31 kubectl get deployments
       32 kubectl describe deployment <name>
       33 kubectl create deployment <name> --image=<image>
       34 kubectl apply -f deployment.yaml
       35 kubectl edit deployment <name>
       36 kubectl delete deployment <name>
       37 kubectl rollout status deployment/<name>
       38 kubectl rollout history deployment/<name>
       39 kubectl rollout undo deployment/<name>
       40 kubectl scale deployment <name> --replicas=<n>

kubectl Commands - The Complete Reference Guide  Sushil Pattebahadur
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 447. STATEFULSETS (91-100)

```text
No. Command
       91 kubectl get statefulsets
       92 kubectl describe statefulset <name>
       93 kubectl create -f statefulset.yaml
       94 kubectl edit statefulset <name>
       95 kubectl delete statefulset <name>
       96 kubectl rollout status statefulset/<name>
       97 kubectl get sts -o wide
       98 kubectl get sts --show-labels
       99 kubectl scale statefulset <name> --replicas=<n>
      100 kubectl delete pod -l app=<app> # restart specific pods

kubectl Commands - The Complete Reference Guide          Sushil Pattebahadur
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 448. CONFIGMAPS (51-60)

```text
No. Command
    51 kubectl get configmaps
    52 kubectl describe configmap <name>
    53 kubectl create configmap <name> --from-literal=key=value
    54 kubectl create configmap <name> --from-file=<file>
    55 kubectl apply -f configmap.yaml
    56 kubectl edit configmap <name>
    57 kubectl delete configmap <name>
    58 kubectl get configmap <name> -o yaml
    59 kubectl get configmaps -o wide
    60 kubectl get configmaps --show-labels

kubectl Commands - The Complete Reference Guide                              Sushil Pattebahadur
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 449. INGRESSES (111-120)

```text
No. Command
      111 kubectl get ing
      112 kubectl get ingress
      113 kubectl describe ingress <name>
      114 kubectl create -f ingress.yaml
      115 kubectl edit ingress <name>
      116 kubectl delete ingress <name>
      117 kubectl get ing -o wide
      118 kubectl get ing --show-labels
      119 kubectl annotate ingress <name> <key>=<value>
      120 kubectl label ingress <name> <key>=<value>

kubectl Commands - The Complete Reference Guide                        Sushil Pattebahadur
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 450. NODES (71-80)

```text
No. Command
    71 kubectl get nodes
    72 kubectl get nodes -o wide
    73 kubectl describe node <name>
    74 kubectl get nodes --show-labels
    75 kubectl cordon <node-name>
    76 kubectl uncordon <node-name>
    77 kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
    78 kubectl taint nodes <node-name> key=value:NoSchedule
    79 kubectl top node
    80 kubectl get node <name> -o yaml

kubectl Commands - The Complete Reference Guide                    Sushil Pattebahadur
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 451. NAMESPACES (11-20)

```text
No. Command
    11 kubectl get ns
    12 kubectl get namespaces
    13 kubectl create ns <name>
    14 kubectl delete ns <name>
    15 kubectl describe ns <name>
    16 kubectl get all -n <namespace>
    17 kubectl config set-context --current --namespace=<ns>
    18 kubectl get ns --show-labels
    19 kubectl label ns <name> <key>=<value>
    20 kubectl annotate ns <name> <key>=<value>

kubectl Commands - The Complete Reference Guide             Sushil Pattebahadur
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 452. LABELS & ANNOTATIONS (141-150)

```text
No. Command
141 kubectl get pods --show-labels
142 kubectl label pod <name> <key>=<value>
143 kubectl label pod <name> <key>- # remove label
144 kubectl annotate pod <name> <key>=<value>
145 kubectl annotate pod <name> <key>- # remove annotation
146 kubectl get all -l <key>=<value>
147 kubectl get pods -l <key>=<value> -o wide
148 kubectl get pods -l <key>=<value> -o yaml
149 kubectl get nodes -l <key>=<value>
150 kubectl label ns <name> <key>=<value>
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 453. SERVICES (41-50)

```text
No. Command
 41 kubectl get svc
 42 kubectl get services
 43 kubectl describe svc <name>
 44 kubectl expose deployment <name> --port=<port> --target-port=<port> --type=ClusterIP
 45 kubectl expose deployment <name> --port=<port> --type=NodePort
 46 kubectl expose deployment <name> --port=<port> --type=LoadBalancer
 47 kubectl edit svc <name>
 48 kubectl delete svc <name>
 49 kubectl get svc -o wide
 50 kubectl get endpoints <name>
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 454. DAEMONSETS (81-90)

```text
No. Command
 81 kubectl get daemonsets
 82 kubectl describe daemonset <name>
 83 kubectl create -f daemonset.yaml
 84 kubectl edit daemonset <name>
 85 kubectl delete daemonset <name>
 86 kubectl rollout status daemonset/<name>
 87 kubectl rollout history daemonset/<name>
 88 kubectl get ds -o wide
 89 kubectl get ds --show-labels
 90 kubectl scale daemonset <name> --replicas=<n>
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 455. SECRETS (61-70)

```text
No. Command
 61 kubectl get secrets
 62 kubectl describe secret <name>
 63 kubectl create secret generic <name> --from-literal=key=value
 64 kubectl create secret generic <name> --from-file=<file>
 65 kubectl apply -f secret.yaml
 66 kubectl edit secret <name>
 67 kubectl delete secret <name>
 68 kubectl get secret <name> -o yaml
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 456. PODS (21-30)

```text
No. Command
 21 kubectl get pods
 22 kubectl get pods -A
 23 kubectl get pods -o wide
 24 kubectl describe pod <name>
 25 kubectl logs <pod-name>
 26 kubectl logs <pod-name> -f
 27 kubectl exec -it <pod-name> -- /bin/sh
 28 kubectl exec -it <pod-name> -- /bin/bash
 29 kubectl delete pod <name>
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 457. JOBS & CRONJOBS (101-110)

```text
No. Command
101 kubectl get jobs
102 kubectl describe job <name>
103 kubectl create -f job.yaml
104 kubectl delete job <name>
105 kubectl get cronjobs
106 kubectl describe cronjob <name>
107 kubectl create -f cronjob.yaml
108 kubectl edit cronjob <name>
109 kubectl delete cronjob <name>
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 458. STORAGE (121-130)

```text
No. Command
121 kubectl get pv
122 kubectl get pvc
123 kubectl describe pv <name>
124 kubectl describe pvc <name>
125 kubectl create -f pvc.yaml
126 kubectl delete pvc <name>
127 kubectl delete pv <name>
128 kubectl get storageclass
129 kubectl describe storageclass <name>
```

<sub>Source: Kubernetes/kubernets command s</sub>

## 459. What is Ingress and how does it work?

```text
• Ingress is a Kubernetes resource that manages external HTTP/HTTPS access to your services.

• It works like a reverse proxy / API gateway at the cluster edge.

• You need an Ingress Controller (NGINX, Traefik, AWS ALB) for it to actually work — Ingress alone

     does nothing.

• Supports host-based routing: api.myapp.com → api-service, app.myapp.com → frontend-service.

• Supports path-based routing: myapp.com/api → api-service, myapp.com/ → frontend.

• Handles SSL termination — attach a TLS secret and Ingress decrypts HTTPS for you.

 s Example

 # Ingress with host + path routing + TLS
 apiVersion: networking.k8s.io/v1
 kind: Ingress
 metadata:

     name: my-app-ingress
     annotations:

        nginx.ingress.kubernetes.io/rewrite-target: /
 spec:

     tls:
     - hosts:

        - myapp.com
        secretName: myapp-tls
     rules:
     - host: myapp.com
        http:

            paths:
            - path: /api

                pathType: Prefix
                backend:

                   service:
                       name: api-service
                       port:
                          number: 80

            - path: /
                pathType: Prefix
                backend:
                   service:
                       name: frontend-service
                       port:
                          number: 80

 s Key Insight

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 13

Ingress replaces the need for a LoadBalancer per service — one Ingress Controller handles all external traffic.
Saves significant cloud cost.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience                                                      Page 14
```

<sub>Source: 300 devops ; Kubernetes/kubernets interview; Kubernetes/kubernetsinterview; devops over all/300+ Devops scenario; devops over all/DevOps Cheat Sheet-3</sub>

## 460. What is a Deployment and how does it work?

```text
• A Deployment tells Kubernetes: 'I want 3 replicas of this app running at all times.'

• Kubernetes creates a ReplicaSet under the hood to maintain that count.

• When you update the image or config, it does a rolling update — kills old pods gradually, brings up

     new ones.

• If the new version has issues, you can rollback with one command.

• Deployments are the standard way to run stateless apps in production.

 s Example

 # deployment.yaml
 apiVersion: apps/v1
 kind: Deployment
 metadata:

     name: my-app
 spec:

     replicas: 3
     selector:

        matchLabels:
            app: my-app

     template:
        metadata:
            labels:
                app: my-app
        spec:
            containers:
            - name: app
                image: my-app:v2
                resources:
                   requests:
                       memory: '64Mi'
                       cpu: '250m'
                   limits:
                       memory: '128Mi'
                       cpu: '500m'

 # Rollback if something goes wrong
 kubectl rollout undo deployment/my-app

 # Check rollout status
 kubectl rollout status deployment/my-app

 s Key Insight

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 6

Always set resource requests and limits in your Deployment. Without them, a noisy pod can starve other pods
on the same node.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience                                     Page 7
```

<sub>Source: Kubernetes/kubernets interview; Kubernetes/kubernetsinterview</sub>

## 461. How would you perform zero-downtime deployment in Kubernetes?

```text
• Use RollingUpdate strategy in your Deployment — this is the default and replaces pods gradually.

• Set maxSurge: 1 (one extra pod during update) and maxUnavailable: 0 (no pods go down before new

     ones are ready).

• Configure readiness probes — new pods only receive traffic after they pass the readiness check.

• Use PreStop hook with a sleep — gives the load balancer time to deregister the pod before it shuts

     down.

• Set terminationGracePeriodSeconds long enough for in-flight requests to complete.

• For high-risk changes: use canary or blue-green deployments via Argo Rollouts.

 s Example

 # Zero-downtime deployment config
 spec:

     strategy:
        type: RollingUpdate
        rollingUpdate:
            maxSurge: 1
            maxUnavailable: 0

     template:
        spec:
            terminationGracePeriodSeconds: 30
            containers:
            - name: app
                lifecycle:
                   preStop:
                       exec:
                          command: ['/bin/sh', '-c', 'sleep 5']
                readinessProbe:
                   httpGet:
                       path: /ready
                       port: 8080
                   initialDelaySeconds: 10

 # Monitor rollout progress
 kubectl rollout status deployment/my-app

 s Key Insight

 maxUnavailable: 0 + readiness probe = no traffic hits a pod that isn't ready. These two together give you true
 zero-downtime deploys.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 30
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 462. How do you monitor and log Kubernetes workloads effectively?

```text
• Metrics: deploy Prometheus to scrape metrics + Grafana for dashboards. Use pre-built K8s

     dashboards (kube-state-metrics, node-exporter).

• Alerting: configure Alertmanager — PagerDuty for P1, Slack for P2/P3.
• Logging: deploy Fluent Bit as a DaemonSet — it collects logs from every node and ships to

     Elasticsearch or Loki.

• Use Grafana Loki + Promtail for a lightweight, cost-effective logging stack.
• Tracing: add OpenTelemetry SDK to your services, ship traces to Jaeger or Tempo.
• Unified: use kube-prometheus-stack Helm chart — installs Prometheus, Alertmanager, Grafana, and

     all dashboards in one go.

 s Example

 # Install full monitoring stack with Helm
 helm repo add prometheus-community \

     https://prometheus-community.github.io/helm-charts
 helm install monitoring prometheus-community/kube-prometheus-stack \

     --namespace monitoring --create-namespace

 # Fluent Bit DaemonSet for log shipping
 helm repo add fluent https://fluent.github.io/helm-charts
 helm install fluent-bit fluent/fluent-bit \

     --namespace logging --create-namespace

 # Quick log check
 kubectl logs -f deployment/my-app -n prod
 kubectl logs -f deployment/my-app -n prod --since=1h

 # Check resource usage
 kubectl top pods -n prod
 kubectl top nodes

 s Key Insight

 Install the kube-prometheus-stack Helm chart on day one of every new cluster. You want monitoring before
 you need it — not after an incident.

Simple English | Bullet Points | YAML & Commands Included
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 463. How do you handle high CPU/memory usage in a cluster?

```text
• Step 1: Find which pods are consuming the most — kubectl top pods -A --sort-by=cpu
• Step 2: Check if resource limits are set — unlimited pods can consume everything on the node.
• Step 3: Set or tighten resource requests and limits on heavy pods.
• Step 4: Enable HPA to automatically scale out when CPU spikes.
• Step 5: Enable VPA (Vertical Pod Autoscaler) to auto-tune requests/limits based on historical usage.
• Step 6: Enable Cluster Autoscaler — if all nodes are full, it provisions new nodes automatically.
• Step 7: Long-term: profile and optimize the app — sometimes a code change is better than throwing

     more nodes at it.

 s Example

 # Find top CPU/memory consuming pods
 kubectl top pods -A --sort-by=cpu
 kubectl top nodes

 # Check pods without resource limits (risk!)
 kubectl get pods -A -o json | jq '.items[] |

     select(.spec.containers[].resources.limits == null) |
     .metadata.name'

 # VPA to auto-tune resource requests
 apiVersion: autoscaling.k8s.io/v1
 kind: VerticalPodAutoscaler
 metadata:

     name: my-app-vpa
 spec:

     targetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: my-app

     updatePolicy:
        updateMode: Auto

 s Key Insight

 Pods without resource limits can OOMKill or CPU-starve your entire node. Always set limits — use
 LimitRange to enforce defaults at namespace level.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 32
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 464. How do you scale applications automatically in Kubernetes?

```text
• HPA (Horizontal Pod Autoscaler): scales pod replicas based on CPU, memory, or custom metrics.

     Best for stateless apps.

• VPA (Vertical Pod Autoscaler): adjusts CPU/memory requests automatically based on actual usage.

     Best for right-sizing.

• Cluster Autoscaler: adds or removes nodes when pods are pending or nodes are underutilized.

• KEDA (Kubernetes Event-Driven Autoscaler): scales based on external events — Kafka queue

     depth, SQS messages, HTTP request rate, cron schedule.

• Don't use HPA and VPA together on the same resource — they conflict. Use HPA for replicas, VPA

     for resource sizes.

 s Example

 # HPA on CPU
 kubectl autoscale deployment my-app --cpu-percent=70 --min=2 --max=20

 # KEDA: scale on Kafka consumer lag
 apiVersion: keda.sh/v1alpha1
 kind: ScaledObject
 metadata:

     name: kafka-scaler
 spec:

     scaleTargetRef:
        name: my-consumer

     minReplicaCount: 1
     maxReplicaCount: 30
     triggers:
     - type: kafka

        metadata:
            bootstrapServers: kafka:9092
            consumerGroup: my-group
            topic: my-topic
            lagThreshold: '100'

 # Watch HPA in action
 kubectl get hpa --watch

 s Key Insight

 HPA scales pods; Cluster Autoscaler scales nodes. You need both working together for a truly elastic cluster.
 Set up CA before you hit a scaling emergency.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 33
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 465. A Pod is stuck in CrashLoopBackOff — how do you troubleshoot it?

```text
• CrashLoopBackOff means the container keeps starting, crashing, and Kubernetes is backing off

     before restarting it.

• Step 1: Check events — kubectl describe pod — look at the Events section at the bottom.
• Step 2: Check the last crash logs — kubectl logs --previous (logs from the crashed container).
• Step 3: Check if it's OOMKilled — describe pod will show 'OOMKilled' under Last State. If yes,

     increase memory limit.

• Step 4: Check liveness probe — if the probe fires before the app is ready, it kills the pod. Increase

     initialDelaySeconds.

• Step 5: Check the container command/entrypoint — run it manually with kubectl run to test.
• Step 6: Exec into a running instance to inspect — kubectl exec -it -- /bin/sh

 s Example

 # Step-by-step debugging
 kubectl describe pod my-pod -n prod

 # Get logs from the previous crashed container
 kubectl logs my-pod --previous

 # If multi-container pod, specify container
 kubectl logs my-pod -c my-container --previous

 # Quickly test the container image manually
 kubectl run debug --image=my-app:v2 --restart=Never \

     --command -- /bin/sh -c 'sleep 3600'

 # Exec into the running debug pod
 kubectl exec -it debug -- /bin/sh

 s Key Insight

 The --previous flag on kubectl logs is the fastest way to see why the container crashed. Always check this first
 before anything else.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 28
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 466. Your application is not accessible via Service — what steps will you take?

```text
• Step 1: Check if the Service exists and has the right selector — kubectl get svc my-svc -o yaml
• Step 2: Check endpoints — kubectl get endpoints my-svc — if it shows , the selector doesn't match

     any pod.

• Step 3: Check pod labels — kubectl get pods --show-labels — compare with Service selector.
• Step 4: Check pod readiness — kubectl get pods — if pods show 0/1 READY, readiness probe is

     failing.

• Step 5: Test from inside the cluster — kubectl exec into another pod and curl the service directly.
• Step 6: Check NetworkPolicies — one might be blocking traffic to the pod.
• Step 7: Check Ingress config if external access is broken — verify host, path, and backend service

     name.

 s Example

 # Full diagnostic flow
 kubectl get svc my-svc -o wide
 kubectl get endpoints my-svc
 kubectl get pods -l app=my-app --show-labels

 # Test connectivity from inside the cluster
 kubectl run curl-test --image=curlimages/curl --restart=Never \

     --rm -it -- curl http://my-svc.default.svc.cluster.local

 # Check NetworkPolicy blocking traffic
 kubectl get networkpolicies -n default

 # Check Ingress rules
 kubectl describe ingress my-ingress

 s Key Insight

 Empty endpoints (kubectl get endpoints) = label mismatch 99% of the time. Always check this before digging
 into networking.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 29
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 467. What are affinity and anti-affinity rules?

```text
• Node Affinity: schedule a pod only on nodes with specific labels (e.g., only on SSD nodes, or

     us-east-1a zone).

• Pod Affinity: co-locate pods on the same node/zone — useful when services need low latency

     between them.

• Pod Anti-Affinity: spread pods across nodes/zones — so all replicas don't die if one node goes down.

• Required (hard rule): pod won't schedule if no matching node exists.

• Preferred (soft rule): Kubernetes tries to match, but schedules anyway if it can't.

 s Example

 # Anti-affinity: spread replicas across nodes
 spec:

     affinity:
        podAntiAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                   matchLabels:
                       app: my-app
                topologyKey: kubernetes.io/hostname

 # Node affinity: only schedule on SSD nodes
     nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
                - key: disk-type
                   operator: In
                   values:
                   - ssd

 s Key Insight

 Always add Pod Anti-Affinity to production Deployments with multiple replicas — otherwise all pods might land
 on the same node and go down together.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 25
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 468. A node is not ready — how do you investigate?

```text
• Step 1: kubectl describe node — check the Conditions section. Look for MemoryPressure,

     DiskPressure, PIDPressure, NetworkUnavailable.

• Step 2: Check kubelet logs on the node — journalctl -u kubelet -n 100 -- this shows why kubelet lost

     connection.

• Step 3: Check if the container runtime is running — systemctl status containerd
• Step 4: Check disk space — df -h — full disk is a very common reason for NotReady.
• Step 5: Check network connectivity from the node to the control plane API server.
• Step 6: If node is truly dead, drain it and let pods reschedule — kubectl drain --ignore-daemonsets

 s Example

 # Check node status and conditions
 kubectl describe node worker-node-1
 kubectl get node worker-node-1 -o yaml | grep -A5 conditions

 # SSH to node and check kubelet
 systemctl status kubelet
 journalctl -u kubelet -n 50 --no-pager

 # Check disk and memory on the node
 df -h
 free -m

 # Drain the node safely before maintenance
 kubectl drain worker-node-1 \

     --ignore-daemonsets \
     --delete-emptydir-data

 # Mark it unschedulable without draining
 kubectl cordon worker-node-1

 s Key Insight

 Full disk is the #1 cause of NotReady nodes in production. Set up disk usage alerts at 70% and 85% — don't
 wait until 100%.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 31
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 469. What is a DaemonSet and when would you use it?

```text
• A DaemonSet ensures exactly one pod runs on every node — automatically, even when new nodes

     are added.

• It's used for cluster-wide infrastructure tools that every node needs.

• Common use cases: log collectors (Fluentd, Fluent Bit), monitoring agents (Node Exporter), network

     plugins (Calico, Weave), security agents.

• When a node is removed, its DaemonSet pod is garbage collected automatically.

• You can restrict DaemonSet to specific nodes using nodeSelector or affinity.

 s Example

 # DaemonSet for log collection
 apiVersion: apps/v1
 kind: DaemonSet
 metadata:

     name: fluentd
     namespace: kube-system
 spec:
     selector:

        matchLabels:
            app: fluentd

     template:
        metadata:
            labels:
                app: fluentd
        spec:
            containers:
            - name: fluentd
                image: fluent/fluentd:v1.16
                volumeMounts:
                - name: varlog
                   mountPath: /var/log
            volumes:
            - name: varlog
                hostPath:
                   path: /var/log

 s Key Insight

 DaemonSets are the right tool whenever you need something running on every node — not a Deployment with
 replicas equal to node count.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 12
```

<sub>Source: 300 devops ; Kubernetes/Kubernetes_1; Kubernetes/kubernets interview; Kubernetes/kubernets_interview; Kubernetes/kubernetsinterview; devops interview; devops over all/300+ Devops scenario</sub>

## 470. What is Helm and how does it simplify deployments?

```text
• Helm is the package manager for Kubernetes — think of it like apt or npm but for K8s apps.
• A Helm Chart is a collection of YAML templates for an entire application (Deployment, Service,

     Ingress, ConfigMap, etc.).

• You can deploy a complex app with one command: helm install my-app ./my-chart
• Values files (values.yaml) let you customize the same chart for different environments — no

     duplicating YAML.

• Helm tracks releases — you can rollback to a previous version with one command.
• Public charts available on Artifact Hub — use community charts for tools like Prometheus, Grafana,

     Redis.

 s Example

 # Install an app using Helm
 helm repo add bitnami https://charts.bitnami.com/bitnami
 helm install my-redis bitnami/redis -f prod-values.yaml

 # Override values at install time
 helm install my-app ./my-chart \

     --set replicaCount=3 \
     --set image.tag=v2.1.0 \
     --namespace production

 # Upgrade and rollback
 helm upgrade my-app ./my-chart --set image.tag=v2.2.0
 helm rollback my-app 1 # roll back to revision 1

 # List all releases
 helm list -A

 s Key Insight

 Use Helm in production but always pin chart versions in your CI. A helm upgrade without a version pin can pull
 breaking changes from upstream.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 27
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 471. What is CNI and how does it function?

```text
• CNI (Container Network Interface) is a standard spec that defines how networking plugins should

     configure pod networking.

• When a pod is created, kubelet calls the CNI plugin to: assign an IP, create a network interface in the

     pod, and set up routing.

• When the pod is deleted, the CNI plugin cleans up — releases the IP, removes routes.

• Popular CNI plugins: Calico (BGP routing, NetworkPolicy support), Flannel (simple VXLAN), Cilium

     (eBPF, best observability), Weave.

• CNI also enforces NetworkPolicies — controls which pods can talk to each other.

 s Example

 # Install Calico CNI (common in production)
 kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

 # NetworkPolicy: only allow frontend to talk to backend
 apiVersion: networking.k8s.io/v1
 kind: NetworkPolicy
 metadata:

     name: allow-frontend
     namespace: prod
 spec:
     podSelector:

        matchLabels:
            app: backend

     ingress:
     - from:

        - podSelector:
                matchLabels:
                   app: frontend

 s Key Insight

 Without a CNI plugin that supports NetworkPolicies (like Calico or Cilium), your NetworkPolicy objects exist
 but are completely ignored.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience                                                 Page 21
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 472. What is the difference between Role and ClusterRole?

```text
• Role: permissions scoped to a specific namespace only. A Role in namespace 'dev' has no effect in

     'prod'.

• ClusterRole: permissions apply cluster-wide — across all namespaces, or for cluster-scoped

     resources.

• Cluster-scoped resources (nodes, PersistentVolumes, namespaces) can only be managed via

     ClusterRole.

• You can bind a ClusterRole with a RoleBinding — this limits its effect to one namespace. Useful for

     reusing common roles.

• ClusterRoleBinding gives full cluster-wide access — use sparingly.

 s Example

 # ClusterRole: read nodes cluster-wide
 apiVersion: rbac.authorization.k8s.io/v1
 kind: ClusterRole
 metadata:

     name: node-reader
 rules:
 - apiGroups: ['']

     resources: ['nodes']
     verbs: ['get', 'list', 'watch']

 # ClusterRoleBinding: apply cluster-wide
 apiVersion: rbac.authorization.k8s.io/v1
 kind: ClusterRoleBinding
 metadata:

     name: read-nodes-global
 subjects:
 - kind: ServiceAccount

     name: monitoring-agent
     namespace: monitoring
 roleRef:
     kind: ClusterRole
     name: node-reader
     apiGroup: rbac.authorization.k8s.io

 s Key Insight

 Prefer Role over ClusterRole whenever possible. Grant cluster-wide access only when the use case truly
 requires it.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 19
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 473. What is etcd and how do you manage its backup and restore?

```text
• etcd is the cluster's brain — it stores everything: pod specs, secrets, configs, node info, RBAC rules.
• If etcd data is lost without a backup, your entire cluster state is gone. This is critical to back up.
• It's a distributed key-value store — usually runs as 3 or 5 nodes for HA (tolerates 1 or 2 node

     failures).

• Backup: use etcdctl snapshot save — takes a point-in-time snapshot of the entire cluster state.
• Restore: stop the API server, restore the snapshot, update the etcd data dir path, restart services.
• Automate backups via a CronJob — snapshot to S3 or cloud storage every hour.

 s Example

 # Take a backup (run on etcd node or with certs)
 ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db \

     --endpoints=https://127.0.0.1:2379 \
     --cacert=/etc/etcd/ca.crt \
     --cert=/etc/etcd/server.crt \
     --key=/etc/etcd/server.key

 # Verify the backup
 ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-$(date +%F).db

 # Restore from backup
 ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-2024-01-01.db \

     --data-dir=/var/lib/etcd-restore

 s Key Insight

 Test your etcd restore process before you need it. A backup you've never tested is a backup you can't trust.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 23
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 474. What is Horizontal Pod Autoscaler (HPA)?

```text
• HPA automatically increases or decreases the number of pod replicas based on a metric — usually

     CPU or memory.

• It runs a control loop every 15 seconds, checks the metrics, and adjusts replicas if needed.

• Formula: desired replicas = ceil(current replicas x current value / target value).

• It requires metrics-server to be installed in the cluster — HPA queries it for CPU/memory data.

• For advanced use cases (scale on queue depth, HTTP requests), use KEDA instead of basic HPA.

• Scale-down has a 5-minute stabilization window by default to prevent flapping.

 s Example

 # hpa.yaml
 apiVersion: autoscaling/v2
 kind: HorizontalPodAutoscaler
 metadata:

     name: my-app-hpa
 spec:

     scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: my-app

     minReplicas: 2
     maxReplicas: 10
     metrics:
     - type: Resource

        resource:
            name: cpu
            target:
                type: Utilization
                averageUtilization: 70

 # Check HPA status
 kubectl get hpa my-app-hpa

 s Key Insight

 HPA needs resource requests set on pods to work. Without requests, the metrics-server can't calculate
 utilization percentage.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience  Page 17
```

<sub>Source: 100devopsinterview; 300 aws questions; 300 devops ; Kubernetes/K8s_1; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; Kubernetes/kubernets interview; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/DevOps Cheat Sheet-3</sub>

## 475. What are liveness and readiness probes?

```text
• Liveness probe: checks if the container is still alive. If it fails, Kubernetes kills and restarts the

     container.

• Readiness probe: checks if the container is ready to receive traffic. If it fails, the pod is removed from

     the Service endpoints.

• A pod can be alive (liveness passing) but not ready (readiness failing) — useful during app startup or

     warm-up.

• Both support 3 types: HTTP GET, TCP socket check, or exec (run a command inside the container).
• Misconfigured probes = most common cause of unnecessary pod restarts or traffic being sent to

     broken pods.

 s Example

# Probes configuration in a pod spec

containers:

- name: app

image: my-app:v1

livenessProbe:

httpGet:

path: /healthz

port: 8080

initialDelaySeconds: 15 # wait before first check

periodSeconds: 10       # check every 10s

failureThreshold: 3     # restart after 3 failures

readinessProbe:

httpGet:

path: /ready

port: 8080

initialDelaySeconds: 5

periodSeconds: 5

failureThreshold: 2

s Key Insight

Always add an initialDelaySeconds that's longer than your app's startup time — otherwise the liveness probe
kills the pod before it's even ready.

                        Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 16
```

<sub>Source: Kubernetes/Kubernetes Concepts ; Kubernetes/kubernets interview</sub>

## 476. How does Kubernetes handle service discovery?

```text
• Kubernetes uses CoreDNS for automatic DNS-based service discovery — no manual config needed.
• Every Service gets a DNS name: ..svc.cluster.local
• Same namespace: you can use just the service name — my-service.
• Cross namespace: you must use the full name — my-service.backend.svc.cluster.local
• Kubernetes also injects env vars into pods for each service: MY_SERVICE_HOST and

     MY_SERVICE_PORT.

• DNS is the preferred way — env vars are legacy and can cause ordering issues.

 s Example

# DNS names for a service called 'api-svc' in 'backend' namespace:

# From same namespace:  api-svc

# From other namespace: api-svc.backend

# Full FQDN (always works): api-svc.backend.svc.cluster.local

# Test DNS resolution from inside a pod
kubectl exec -it my-pod -- nslookup api-svc.backend.svc.cluster.local

# Check CoreDNS is running
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Debug DNS issues
kubectl exec -it my-pod -- cat /etc/resolv.conf

s Key Insight

Always use FQDNs for cross-namespace calls in production. Short names only resolve in the same
namespace — a very common production bug.

                        Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 22
```

<sub>Source: Kubernetes/kubernets interview; devops over all/Ace Your DevOps Interview</sub>

## 477. What are ConfigMaps and Secrets?

```text
• ConfigMap: stores non-sensitive config data as key-value pairs — like env vars, config files, feature

     flags.

• Secret: stores sensitive data like passwords, API keys, TLS certs — encoded in base64 (not

     encrypted by default).

• Both can be injected into pods as environment variables or mounted as files.
• Separating config from code means you don't rebuild the image just to change a config value.
• For real security, use Sealed Secrets or HashiCorp Vault — base64 is not encryption.

 s Example

# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:

   name: app-config
data:

   APP_ENV: production
   LOG_LEVEL: info

# secret.yaml

apiVersion: v1

kind: Secret

metadata:

name: db-secret

type: Opaque

stringData:              # k8s encodes to base64 automatically

DB_PASSWORD: mysecretpass

# Use in a pod
envFrom:
- configMapRef:

       name: app-config
- secretRef:

       name: db-secret

s Key Insight

Secrets are only base64-encoded, not encrypted. Enable Encryption at Rest in the API server and use
external secret managers in production.

                         Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience                                    Page 15
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3; 300 devops ; Kubernetes/kubernets interview; devops interview1; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 478. How does Kubernetes networking work internally?

```text
• Every pod gets a unique IP — pods can talk to each other directly without NAT.
• This flat network model is implemented by CNI plugins — Kubernetes doesn't handle networking

     itself.

• kube-proxy runs on every node and manages iptables/IPVS rules so Service IPs route to the right

     pods.

• Pod-to-pod on same node: traffic goes through the virtual bridge (cbr0 or similar).
• Pod-to-pod across nodes: traffic is routed via the CNI plugin (VXLAN overlay, BGP peering, etc.).
• Pod-to-Service: kube-proxy rewrites the destination IP from Service IP to a pod IP.

 s Example

 # Check pod IP addresses
 kubectl get pods -o wide

 # Check which CNI is installed
 ls /etc/cni/net.d/

 # Check kube-proxy mode
 kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode

 # Test pod-to-pod connectivity
 kubectl exec -it pod-a -- curl http://:8080

 s Key Insight

 Kubernetes networking relies entirely on the CNI plugin you install. Calico and Cilium are the most
 production-ready — Calico for simplicity, Cilium for eBPF-based performance.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 20
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 479. What is a Namespace and why is it used?

```text
• A Namespace is like a virtual cluster inside your real cluster — it isolates resources.
• Different teams or environments (dev, staging, prod) can share the same cluster without stepping on

     each other.

• You can set resource quotas per namespace — so the dev team can't consume all the cluster CPU.
• RBAC can be scoped per namespace — dev team only has access to their own namespace.
• Default namespaces: default, kube-system (system pods), kube-public, kube-node-lease.

 s Example

 # Create a namespace
 kubectl create namespace dev-team

 # Set resource quota for a namespace
 apiVersion: v1
 kind: ResourceQuota
 metadata:

     name: dev-quota
     namespace: dev-team
 spec:
     hard:

        requests.cpu: '4'
        requests.memory: 8Gi
        limits.cpu: '8'
        limits.memory: 16Gi

 # Run commands in a specific namespace
 kubectl get pods -n dev-team

 s Key Insight

 Never run everything in the default namespace in production. Use namespaces to enforce isolation and apply
 resource limits per team.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 10
```

<sub>Source: Kubernetes/kubernetes resources ; Kubernetes/kubernets interview; Kubernetes/kubernetsinterview</sub>

## 480. What are different types of Services — ClusterIP, NodePort, LoadBalancer?

```text
• ClusterIP (default): only accessible inside the cluster. Use this for internal service-to-service

     communication.

• NodePort: opens a port (30000-32767) on every node. External traffic can reach it via

     NodeIP:NodePort. Good for testing, not ideal for prod.

• LoadBalancer: creates a cloud load balancer (AWS ELB, GCP LB) automatically. The right choice for

     production external traffic.

• ExternalName: maps a Service to an external DNS name. Used to abstract third-party services.

 s Example

 # LoadBalancer service for production
 apiVersion: v1
 kind: Service
 metadata:

     name: my-app-lb
 spec:

     type: LoadBalancer
     selector:

        app: my-app
     ports:
     - port: 443

        targetPort: 8080

 # Check which external IP was assigned
 kubectl get svc my-app-lb

 s Key Insight

 In production, use LoadBalancer or Ingress — never expose NodePort directly. NodePort is fine for local
 clusters and quick testing.

Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 9
```

<sub>Source: Kubernetes/kubernets interview</sub>

## 481. What is a Service in Kubernetes?

```text
• Pods get a new IP every time they restart — a Service gives you a stable IP and DNS name that

     never changes.

• It acts as a load balancer — traffic sent to the Service is spread across all matching Pods.
• Services find Pods using label selectors — if your Pod has label app: my-app, the Service routes to it.
• Even if you scale from 3 to 10 pods, the Service automatically routes to all of them.

 s Example

# service.yaml           # matches pod labels
apiVersion: v1
kind: Service
metadata:

   name: my-app-svc
spec:

   selector:
       app: my-app

   ports:
   - port: 80

       targetPort: 8080
   type: ClusterIP

# Check if service has endpoints (pods)
kubectl get endpoints my-app-svc

s Key Insight

If kubectl get endpoints shows , your Service selector doesn't match your pod labels — that's the #1 cause of
'service not working' issues.

                         Simple English | Bullet Points | YAML & Commands Included

Kubernetes Interview Q&A | 3–5 Years Experience            Page 8
```

<sub>Source: 300 devops ; Kubernetes/Kubernetes Concepts ; Kubernetes/Kubernetes Ques Answer; Kubernetes/Kubernetes_1; Kubernetes/kubernets interview; Kubernetes/kubernets_interview; Kubernetes/kubernetsinterview; devops interview1; devops over all/300+ Devops scenario</sub>

## 482. A developer reports that their Pod cannot write to its mounted volume. What steps would you take to diagnose this?

```text
o Answer:

1. Check Pod events: kubectl describe pod <pod-name> for any volume mount
        errors.

2. Check PVC/PV status: kubectl get pvc <pvc-name> and kubectl describe pvc
<pvc-name>, then check the associated kubectl describe pv <pv-name>. Ensure the
PVC is Bound to a PV and the PV is available.

3. Check StorageClass: If dynamic provisioning is used, ensure the StorageClass
        is correctly defined and the provisioner is working.

4. Check underlying storage: Verify the actual storage (e.g., NFS server, cloud
        disk) is healthy and accessible from the node.

5. Check node logs: On the node where the Pod is running, check kubelet logs for
        volume mounting issues.

6. Permissions within the container: kubectl exec -it <pod-name> -- ls -ld
/path/to/mount. Check the permissions of the mounted directory inside the container.
The application might not have write permissions. You might need to adjust the
securityContext in the Pod definition (e.g., fsGroup, runAsUser).

7. Selinux/AppArmor (on host): If present, these security modules on the node
        might be preventing access.

XI. Advanced Kubernetes Concepts
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 483. Scenario: Your development team wants to deploy a new service, but they need to access a database running in a different namespace. How would you enable this communication securely?

```text
o Answer:

                      ▪ Service Discovery: The database service can be accessed using
                           its fully qualified domain name (FQDN): database-service-
                           name.database-namespace.svc.cluster.local.

                      ▪ Network Policies: Implement Network Policies to explicitly allow
                           ingress traffic from the application's namespace to the database
                           service's Pods in the database namespace. This ensures only
                           authorized communication is allowed.

                      ▪ Service Accounts s RBAC: If the application needs to interact
                           with the Kubernetes API to discover the database (less common
                           for direct database access), ensure the application's Service
                           Account has the necessary RBAC permissions.

VIII. Ecosystem and CNCF Projects (for 2 years experience, some familiarity
     expected)
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 484. How would you debug a Pod that is stuck in a Pending state?

```text
o Answer:

1. kubectl describe pod <pod-name>: Check the Events section for reasons like:

                               ▪ Insufficient CPU/Memory: The cluster doesn't have
                                    enough resources.

                               ▪ Node Selector/Taints/Tolerations: The Pod has a node
                                    selector or toleration that doesn't match any available
                                    nodes.

                               ▪ Volume Issues: PersistentVolumeClaim cannot be bound
                                    to a PersistentVolume.

                               ▪ Networking Issues: CNI plugin not working correctly on
                                    nodes.

2. kubectl get events --field-selector involvedObject.name=<pod-name>: More
        granular events.

3. Check kube-scheduler logs for scheduling decisions.

4. Check node resources: kubectl top nodes (if metrics server is running).
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/ScenarioBased-K8s; Kubernetes/kubernets_interview</sub>

## 485. How would you implement canary deployments in Kubernetes?

```text
o Answer:

1. Two Deployments: One for the stable version (main) and another for the canary
        (new version).

2. Ingress/Service Mesh: Use an Ingress controller or a service mesh (e.g., Istio,
        Linkerd) to manage traffic routing.

3. Gradual Traffic Shifting: Configure the Ingress/Service Mesh to gradually shift a
        small percentage of traffic (e.g., 5-10%) to the canary deployment.

4. Monitoring: Closely monitor metrics (errors, latency, performance) for the
        canary version.

5. Increase Traffic/Rollout: If the canary performs well, gradually increase the
        traffic to the canary until 100%. Then, the old stable deployment can be
        scaled down and removed.

6. Rollback: If issues are detected, immediately revert the traffic split to 0% to the
        canary.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 486. What is the kubectl debug command? When would you use it?

```text
• Answer: kubectl debug is a beta command in kubectl (as of recent versions) that
     allows you to create an ephemeral debug container in an existing Pod or create a
     new debug Pod from an existing Pod or node.

• Use cases:

         o Troubleshooting running Pods: Attach a debugger or run diagnostic tools
              without restarting the main application container.

         o Inspecting a crashlooping container: Get a shell into a container that's
              constantly restarting.

         o Debugging nodes: Create a debug Pod on a specific node to inspect its
              filesystem or processes.

         o Running network diagnostics: Use tools like tcpdump inside a debug
              container.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 487. How would you troubleshoot an issue where a Service is not routing traffic to any Pods?

```text
o Answer:

1. kubectl describe service <service-name>: Check the Endpoints field. If it's
        empty, no Pods are matching the Service's selector.

2. kubectl get pods -l <service-selector>: Verify that Pods with the correct labels
        exist and are in a Running state with healthy readiness probes.

3. Check the targetPort in the Service definition and containerPort in the Pod
        definition to ensure they match.

4. Verify network connectivity between the Pods and the Service's cluster IP (e.g.,
        kubectl exec into a Pod and try to curl the service IP/port).

5. Check kube-proxy logs on the node where the Service is being accessed for any
        errors.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 488. How would you implement blue/green deployments in Kubernetes?

```text
o Answer:

1. Two Deployments: Have two separate Deployments: "blue" (current version)
        and "green" (new version), each with its own set of Pods.

2. Service: A single Kubernetes Service points to the "blue" deployment.

3. Switch Traffic: To switch to "green," update the Service's selector to point to the
        "green" deployment's labels.

4. Rollback: If issues arise with "green," simply revert the Service's selector back to
        "blue."

                      ▪ This approach offers zero downtime and an immediate rollback
                           capability, but it doubles resource consumption during the switch.
```

<sub>Source: 300 devops ; Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview; devops over all/1785088617045; devops over all/300+ Devops scenario</sub>

## 489. Check Pod status: kubectl get pods -l app=<service-selector>. Are the Pods running and healthy (Readiness Probes passing)?

```text
4. Check Ingress (if used): kubectl describe ingress <ingress-name>. Verify rules,
        backend services, and events.

5. Check Ingress Controller: Ensure the Ingress Controller Pods are running and
        healthy. Check their logs.

6. Network Firewall/Security Groups: For NodePort or LoadBalancer, ensure
        external firewalls allow traffic to the NodePorts or the LoadBalancer IP.

7. DNS resolution: If using a custom domain with Ingress, verify DNS records are
        correctly pointing to the Ingress Controller's external IP/hostname.

8. kube-proxy: Ensure kube-proxy is running on all nodes and check its logs.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 490. Define a NetworkPolicy in the database's namespace.

```text
2. Use podSelector to target the database Pods.

3. Specify ingress rules with from clauses that use podSelector (and optionally
        namespaceSelector) to allow traffic only from the specific application
        Pods.

4. Ensure your CNI plugin supports Network Policies (e.g., Calico, Cilium).
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 491. Service Mesh (if applicable): If using a service mesh, check its components

```text
and configuration for any issues.

6. iperf or netperf: Deploy temporary Pods with network benchmarking tools to
        measure latency and bandwidth between them.

7. tcpdump: Use kubectl debug or kubectl exec to run tcpdump inside Pods to
        inspect network traffic.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 492. How does Pod-to-Pod communication work within the same node?

```text
o Answer: Pods on the same node communicate via the CNI bridge. The
    CNI plugin creates a virtual Ethernet pair for each Pod, with one end in the

               Pod's network namespace and the other connected to a bridge on the
               node.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 493. Check Service type: Is it NodePort or LoadBalancer?

```text
If ClusterIP, it's not exposed externally.

2. Verify Service endpoints: kubectl describe service <service-name>. Ensure it
        has healthy Pods as endpoints.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 494. Check CNI plugin: Verify the health and logs of your CNI plugin (e.g., Calico, Flannel). Are there any errors or warnings?

```text
3. Node network health: Check network interface statistics, CPU utilization, and
        general network performance on the affected nodes.
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 495. What is the difference between Kubernetes and OpenShift?

```text
Kubernetes               OpenShift

Nature        Open-source container    Red Hat’s enterprise
              orchestration project (CNCF) Kubernetes platform, built
                                       on top of Kubernetes

Installation  You assemble the pieces  Opinionated, fully integrated
              (kubeadm, kOps, managed  distribution installed via the
              services)                installer, with built-in
                                       operators for almost
                                       everything

Security defaults  Kubernetes                   OpenShift
                   Permissive by default (root  Stricter by default via
CLI                containers allowed unless    Security Context
Routing            restricted)                  Constraints (SCCs) —
Auth                                            containers don’t run as root
Build/CI           kubectl                      unless explicitly allowed
                   Ingress resources (need a    oc (superset of kubectl) plus
Registry           controller)                  a full web console
Operators          Bring your own (OIDC,        Native Route objects (plus
                   webhook, etc.)               supports Ingress) with an
Upgrades           Not included                 integrated HAProxy router
Support                                         Built-in OAuth server with
                   Not included                 identity providers out of the
                   You install OLM yourself if  box
                   wanted                       Built-in Source-to-Image
                                                (S2I)/BuildConfig for
                   Manual, version-by-version,  building images from source
                   tool-dependent               directly in-cluster
                   Community                    Integrated internal image
                                                registry
                                                Operator Lifecycle
                                                Manager and OperatorHub
                                                built in and used to manage
                                                the platform itself
                                                Largely automated via the
                                                Cluster Version Operator
                                                Red Hat commercial support
                                                + long-term support lifecycle

In short: OpenShift is a Kubernetes distribution — everything that runs on vanilla
Kubernetes runs on OpenShift, but OpenShift adds enterprise tooling, stricter security defaults,
and an integrated developer/operations experience on top.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 496. How do you perform a Kubernetes/OpenShift cluster upgrade step by step?

```text
General Kubernetes (self-managed, e.g., kubeadm): 1. Read the release notes for API
deprecations/removals between your current and target versions. 2. Back up etcd and critical
manifests/PVs before touching anything. 3. Upgrade the control plane first, one minor
version at a time (Kubernetes only supports upgrading one minor version per step, e.g., 1.28 →
1.29, not 1.28 → 1.30 directly): upgrade kubeadm itself, run kubeadm upgrade plan /
kubeadm upgrade apply, then upgrade kubelet and kubectl on control-plane nodes. 4.
Cordon and drain each worker node (kubectl cordon then kubectl drain --
ignore-daemonsets --delete-emptydir-data) so its Pods are rescheduled elsewhere.
5. Upgrade kubelet/kube-proxy and the container runtime on that node, then kubectl
uncordon it. 6. Repeat node-by-node (or use a managed node-group rolling upgrade if on a
managed service) to avoid downtime. 7. Upgrade add-ons: CNI plugin, CoreDNS, metrics-
server, ingress controllers, CSI drivers — checking compatibility matrices. 8. Validate: run

smoke tests, check kubectl get componentstatuses/pod health, confirm workloads are
Ready and API deprecations haven’t broken anything.

OpenShift (Cluster Version Operator-driven, much more automated): 1. Check OpenShift
Update Graph/Cincinnati for supported upgrade paths from your current version. 2. Ensure
cluster is healthy: oc get clusterversion, oc get co (ClusterOperators) all
Available=True/Progressing=False/Degraded=False, no stuck MachineConfigPools.
3. Back up etcd (automatic snapshotting is recommended and can also be scripted manually)
and take an etcdctl snapshot. 4. Trigger the update via the web console (Administration →
Cluster Settings) or CLI: oc adm upgrade --to=<version>. 5. The Cluster Version
Operator (CVO) orchestrates the upgrade of every ClusterOperator in dependency order
automatically. 6. The Machine Config Operator (MCO) then rolls out updated node
configuration/RHCOS by cordoning, draining, rebooting, and uncordoning nodes one
MachineConfigPool at a time (control plane pool first, then worker pools) — no manual node-
by-node steps needed. 7. Monitor with oc get clusterversion, oc adm upgrade
status, and watch ClusterOperators/MachineConfigPools until fully updated. 8. Validate
applications and Operators (OLM-managed operators may need their own separate channel
bump) post-upgrade.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 497. Why choose Kubernetes over Docker Swarm? What are the key differences?

```text
Kubernetes                   Docker Swarm

Complexity            Steeper learning curve, more Much simpler to set up and
                      moving parts                 operate

Ecosystem             Enormous — CNCF              Small, largely stagnant; far
                      landscape, Operators, Helm,  fewer third-party
                      service meshes, every major  integrations
                      cloud offers managed K8s

Scalability           Proven at very large scale   Scales well for
                      (thousands of nodes),        smaller/simpler
                      sophisticated scheduling     deployments, less
                                                   sophisticated scheduling

Auto-healing/scaling  Built-in HPA/VPA, cluster    Basic restart policies, no
                      autoscaler, rich probes      native autoscaling

Storage               Rich PV/PVC/CSI abstraction Much more limited volume
                      with a huge driver ecosystem support

Networking            Pluggable CNI,               Simple overlay networking,
                      NetworkPolicy, Gateway       limited policy control
                      API/Ingress

Configuration         Declarative CRDs,            Compose files, less extensible
                      Kustomize/Helm, GitOps
                      ecosystem

Community/commercial  Massive community, every     Effectively deprecated/legacy
support               major cloud/vendor invests   in most production
                      here                         discussions

Multi-tenancy/RBAC    Fine-grained RBAC,           Minimal built-in RBAC
                      namespaces, SCCs

Kubernetes                  Docker Swarm
(OpenShift), NetworkPolicy

Why Kubernetes wins for production in practice: it has become the de facto industry
standard, meaning better hiring pool, tooling, cloud-managed offerings
(EKS/AKS/GKE/OpenShift), and long-term vendor investment. Docker Swarm is easier for
small/simple setups or quick prototypes, but essentially stopped evolving relative to
Kubernetes and lacks the depth needed for complex, large-scale, or multi-team production
environments — most organizations that start on Swarm for simplicity eventually migrate to
Kubernetes as they grow.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 498. What is the role of Gateways in Kubernetes?

```text
“Gateway” refers primarily to the Gateway API, the newer, more expressive successor to the
Ingress API for managing external (and increasingly internal/mesh) traffic into a cluster:

   • Ingress (older) is a single, fairly limited resource type mixing routing rules and
         infrastructure config, with vendor-specific behavior pushed into annotations.

   • Gateway API splits responsibilities into distinct role-oriented resources:
            – GatewayClass — defines a type of load balancer/controller implementation
                  (cluster-operator managed).
            – Gateway — an actual listener/entry point (ports, protocols, TLS) provisioned
                  from a GatewayClass (infrastructure-team managed).
            – HTTPRoute / TCPRoute / GRPCRoute etc. — routing rules (path/header
                  matching, traffic splitting/weighting, header manipulation) that application
                  teams attach to a Gateway (app-team managed).

   • This role separation allows multi-tenant clusters where platform teams own the
         Gateway/networking while application teams safely manage their own routing rules
         without needing access to the underlying LoadBalancer config.

   • Gateways natively support traffic splitting/weighting (useful for canary/blue-green,
         tying back to Q6), header-based routing, and cross-namespace routing in a
         standardized, portable way — instead of every Ingress controller inventing its own
         annotation dialect.

   • Service mesh implementations (Istio, Linkerd, Cilium) are increasingly adopting
         Gateway API as their configuration interface as well, so it’s becoming a unifying
         standard for both north-south (external) and east-west (mesh) traffic management.

   • OpenShift’s Route object predates and functions similarly to a simplified
         Gateway/Ingress combination, and OpenShift is also adding Gateway API support via
         the OpenShift Service Mesh/Ingress Operator.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 499. Pods are not getting scheduled even though nodes are Ready. How do you troubleshoot?

```text
1. Check Pod events first: kubectl describe pod <pod> — the Events section
      usually states the exact scheduling failure reason (e.g., “0/5 nodes are available: 3
      Insufficient cpu, 2 node(s) had taints that the pod didn’t tolerate”).

2. Resource requests vs. available capacity: if requested CPU/memory exceeds what
      any node can offer (kubectl describe node → Allocatable vs. Allocated resources),
      the Pod stays Pending — either lower requests or add capacity/nodes.

3. Taints and tolerations: nodes may be tainted (e.g., NoSchedule for dedicated node
      pools, GPU nodes, spot instances) and the Pod may be missing the matching
      tolerations.

4. Node/Pod affinity and anti-affinity: overly strict
      nodeAffinity/podAntiAffinity rules can leave no eligible node, especially in
      small clusters.

5. Node selectors / labels: a nodeSelector referencing a label that no node actually
      has.

6. PersistentVolumeClaim binding: if the Pod needs a PVC and no matching
      PV/StorageClass can satisfy it (wrong zone, no dynamic provisioner, capacity
      mismatch), the Pod stays Pending waiting on the volume, not the scheduler per se —
      check kubectl describe pvc.

7. ResourceQuota/LimitRange: the namespace may be at its quota ceiling, silently
      rejecting new Pods.

8. Scheduler health: confirm kube-scheduler Pods are actually running and not
      crash-looping or leader-election-stuck (kubectl get pods -n kube-system / oc
      get pods -n openshift-kube-scheduler).

9. Pod Priority/Preemption: a low-priority Pod might be waiting behind higher-priority
      workloads that don’t leave room, and preemption may be disabled or unable to free
      enough capacity.

10. Image pull / admission issues masquerading as “not scheduled”: double-check
      the Pod actually reached Pending due to scheduling and not because an admission
      webhook is silently blocking creation.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 500. How do you troubleshoot a slow Kubernetes cluster?

```text
1. Check control plane health first: kubectl get componentstatuses (or oc get
      co on OpenShift), API Server latency (apiserver_request_duration_seconds in
      Prometheus), etcd health and disk latency (etcd is extremely latency-sensitive; slow
      disks are a very common root cause).

2. Check node resource pressure: kubectl top nodes, kubectl describe node
      <n> for MemoryPressure/DiskPressure/PIDPressure conditions, and look for
      nodes that are over-provisioned relative to actual capacity.

3. Look for scheduler bottlenecks: many Pending Pods, scheduler logs showing failed
      scheduling attempts, or excessive Pod churn.

4. Check for noisy-neighbor / missing resource limits: kubectl top pods -A --
      sort-by=cpu/memory, workloads without requests/limits that are starving others.

5. Inspect networking: DNS latency (CoreDNS overload is a very common, easy-to-miss
      cause of “everything feels slow” — check CoreDNS Pod CPU/restarts and query latency),
      CNI plugin health, and any Network Policies causing excessive iptables/eBPF rule
      evaluation on large clusters.

6. Check storage/CSI: slow PV attach/detach times, underlying storage backend latency,
      or PVs backed by degraded storage.

7. Review admission webhooks: a slow or failing mutating/validating webhook adds
      latency to every API call cluster-wide — check webhook response times and configured
      timeouts/failurePolicy.

8. Look at etcd object counts: excessive Events, ConfigMaps, or CRs (a common self-
      inflicted cause — e.g., an operator that never garbage-collects) can bloat etcd and slow
      every API request.

9. Correlate with metrics/traces from your monitoring stack (Q22–24) rather than
      guessing — start from the RED/USE dashboards to localize whether it’s compute,
      network, storage, or control-plane before digging into logs.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 501. How do you safely upgrade managed Kubernetes clusters such as AKS and EKS?

```text
1. Check compatibility: review the target version’s deprecated/removed APIs against
         what your workloads actually use (kubectl deprecations tooling, pluto, or the
         cloud provider’s own deprecation scanner).

   2. Upgrade non-production first and run your test suite / smoke tests there.
   3. Back up: on managed clusters etcd is provider-managed, but still snapshot critical

         application data (Velero) and export manifests as a safety net.
   4. Upgrade the control plane first — AKS: az aks upgrade --control-plane-

         only; EKS: aws eks update-cluster-version — both are one-minor-version-at-
         a-time operations, and the managed control plane handles this with minimal risk since
         it’s HA and provider-managed.

   5. Upgrade node pools/groups afterward, ideally via a rolling/surge upgrade
         strategy: AKS supports max-surge node pool upgrades; EKS supports managed node
         group rolling upgrades — new nodes on the new version are added, old nodes are
         cordoned/drained/removed incrementally, so capacity is never lost.

   6. Respect PodDisruptionBudgets during the node rolling upgrade so HA workloads
         keep enough replicas available throughout.

   7. Upgrade add-ons in step with the new version: CNI plugin (aws-vpc-cni/azure-cni),
         CoreDNS, kube-proxy, cluster autoscaler, ingress controllers, CSI drivers — cloud
         providers publish version compatibility matrices for these.

   8. Validate post-upgrade: check node readiness, workload health, and that any
         removed/changed APIs didn’t break controllers, webhooks, or CRDs.

   9. Automate this with Infrastructure-as-Code (bump the cluster version in Terraform
         and apply through the same PR-reviewed pipeline) rather than manual console
         changes, so upgrades are repeatable and auditable.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 502. What is the safest strategy for upgrading production Kubernetes clusters?

```text
• Upgrade one minor version at a time, never skip versions, and read the
         deprecated/removed API list for every version in between.

   • Test the exact upgrade path in a staging/pre-prod cluster that mirrors production
         workloads and API usage as closely as possible.

   • Scan workloads for use of deprecated/removed APIs beforehand (kubectl-
         convert, pluto, the API server’s deprecation audit logs) and fix them first.

   • Back up etcd and take application data snapshots immediately before starting.
   • Upgrade the (HA, multi-node) control plane first, verifying full health before

         touching any worker node.
   • Roll worker nodes gradually using surge/rolling node-pool upgrades (add new-

         version nodes, drain and remove old ones incrementally) so capacity is never lost —
         never upgrade all nodes at once.

• Respect PodDisruptionBudgets so rolling node drains never take critical services
      below their minimum available replica count.

• Upgrade during a low-traffic maintenance window, with monitoring/alerting fully
      active and a rollback plan defined in advance.

• Have a tested rollback path — for managed control planes this may mean restoring
      from an etcd/backup snapshot and re-provisioning, since Kubernetes control-plane
      downgrades aren’t generally supported; the real “rollback” safety net is usually good
      backups plus IaC-driven re-creation.

• Automate the whole process through CI/CD/IaC rather than manual commands, so
      it’s repeatable, auditable, and consistent across environments — and prefer
      managed/OpenShift’s automated upgrade orchestration over fully manual kubeadm-
      style upgrades where possible, since it removes a large class of human error.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 503. How are Pods created?

```text
A Pod is created through a declarative workflow that always passes through the API Server:
   1. Submission — A user (via kubectl apply), a CI/CD pipeline, or a higher-level
         controller (Deployment, StatefulSet, Job, DaemonSet) sends a Pod manifest
         (YAML/JSON) to the kube-apiserver, usually over HTTPS/REST.
   2. Authentication & Authorization — The API Server authenticates the caller and
         checks RBAC permissions, then runs Admission Controllers (validating/mutating
         webhooks, PodSecurity, ResourceQuota, LimitRange, etc.).
   3. Persistence — The validated Pod object is written to etcd with status Pending and no
         node assigned (spec.nodeName empty).
   4. Scheduling — The kube-scheduler watches for unscheduled Pods, filters nodes
         (predicates: resources, taints/tolerations, affinity/anti-affinity, node selectors) and
         scores the remaining candidates, then binds the Pod to the best node by updating
         spec.nodeName.
   5. Kubelet takes over — The kubelet on the chosen node watches the API Server,
         notices a Pod assigned to its node, and asks the container runtime (via the CRI —
         containerd, CRI-O) to pull images and create containers.
   6. Networking & storage — The CNI plugin assigns Pod IP/networking; the CSI driver
         mounts any requested volumes.
   7. Status reporting — The kubelet continuously reports Pod/container status back to the
         API Server, which updates etcd; the Pod transitions Pending → ContainerCreating →
         Running.

In practice, most Pods aren’t created directly — a
Deployment/ReplicaSet/StatefulSet/DaemonSet/Job controller creates and manages the
Pod spec (via a PodTemplate) so Pods can be recreated automatically on failure.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 504. What are the best practices for deploying applications in OpenShift?

```text
• Never run as root unless required — respect the restricted SCC; build images that
      run as an arbitrary non-root UID (OpenShift assigns one per namespace by default).

• Set resource requests and limits on every container so the scheduler and quotas
      work correctly and noisy neighbors can’t starve other workloads.

• Use readiness and liveness probes so the platform can route traffic correctly and
      self-heal stuck containers.

• Externalize configuration via ConfigMaps and Secrets rather than baking config into
      images; use Secrets for anything sensitive (and consider an external secret manager like
      Vault or the External Secrets Operator).

• Use namespaces/Projects for isolation, apply ResourceQuotas and LimitRanges per
      team/environment.

• Prefer Deployments/DeploymentConfigs appropriately — Kubernetes-native
      Deployment is generally preferred today over the legacy OpenShift-specific
      DeploymentConfig.

• Use Routes with TLS termination (edge/passthrough/re-encrypt as appropriate)
      instead of exposing NodePorts.

• Adopt GitOps (OpenShift GitOps/Argo CD) so cluster and application state is
      declarative, versioned, and auditable rather than applied ad hoc.

• Use Health checks + PodDisruptionBudgets for HA workloads to survive node
      drains/upgrades.

• Scan images (integrated with quay.io/Clair or similar) and avoid :latest tags — pin
      digests for reproducibility.

• Use Horizontal Pod Autoscaler and appropriately sized requests/limits rather than
      manually guessing replica counts.

• Leverage NetworkPolicies to restrict Pod-to-Pod traffic to what’s actually needed
      (default-deny, then allow specific paths).
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 505. How do you preserve application data during a cluster upgrade?

```text
• Persistent storage stays external to the node lifecycle: use PersistentVolumes
      backed by durable storage (cloud block/file storage, Ceph/Rook, NFS, etc.) rather than
      node-local emptyDir or hostPath, so draining/rebooting a node never destroys data —
      the PVC simply reattaches to wherever the Pod is rescheduled.

• Drain nodes properly (kubectl drain --delete-emptydir-data=false by
      default, and never force-delete Pods that own data unless you’re certain) so StatefulSet
      Pods shut down cleanly and flush data before termination — use preStop hooks and
      adequate terminationGracePeriodSeconds for databases.

• Respect PodDisruptionBudgets for stateful workloads so drains don’t take down
      quorum-based systems (etcd, Kafka, Cassandra) below their minimum available replica
      count.

• Take application-level backups/snapshots before upgrading: database dumps,
      volume snapshots (VolumeSnapshot/CSI snapshot APIs), or tools like Velero for full
      cluster/namespace backup-and-restore (PVs, objects, and optionally in-place data via
      restic/Kopia).

• Backup etcd itself (the source of truth for all cluster objects) via etcdctl snapshot
      save before any control-plane upgrade.

• Test the upgrade path in a staging cluster first, and where possible do a
      rolling/canary upgrade of a subset of nodes/workloads before the whole fleet.

• For OpenShift, the MachineConfigPool-driven rolling reboot combined with
      PodDisruptionBudgets and properly provisioned PVs already handles most of this
      automatically, but Velero-style backups remain the recommended safety net for
      anything business-critical.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 506. Where is Shell Scripting used in infrastructure automation, Kubernetes, and Terraform?

```text
• Bootstrapping/glue code: wiring together CLI tools (kubectl, oc, terraform,
         aws/az/gcloud) inside CI/CD pipelines where a dedicated tool would be overkill.

   • Kubernetes: initContainers and preStop/postStart lifecycle hooks are
         frequently plain shell; kubectl exec-based health/debug scripts; entrypoint scripts

         inside container images (env substitution, waiting for dependencies, generating config
         files at startup).
   • Terraform: local-exec and remote-exec provisioners invoke shell scripts for tasks
         Terraform’s declarative model can’t express directly (though these are considered a last
         resort, since they’re imperative and not tracked in state); external data sources can
         shell out to a script and ingest its JSON output.
   • Cluster/node bootstrap: cloud-init/user-data scripts that prepare a VM before
         kubeadm/kubelet even starts.
   • Operational tooling: backup/restore scripts, log rotation, certificate renewal cron jobs,
         ad hoc troubleshooting (grepping logs, parsing kubectl get -o json with jq).
   • CI/CD pipeline steps: GitHub Actions/GitLab CI/Jenkins stages are very often just shell
         commands strung together, even when higher-level tools orchestrate the pipeline itself.

The general principle: shell scripting is the duct tape underneath higher-level declarative tools
— used at the edges (bootstrap, glue, one-off ops tasks) rather than as the primary automation
layer.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 507. Define RTO/RPO per workload — not everything needs the same DR tier; tier your applications and design backup frequency/retention accordingly.

```text
3. Multi-region / multi-cluster strategy:
         – Active-passive: a standby cluster in another region, kept in sync via GitOps
               (Argo CD/Flux applying the same manifests) and periodic data replication
               (database async replication, storage replication); promoted (DNS/traffic
               cutover) if the primary fails.
         – Active-active: multiple clusters simultaneously serving traffic behind a global
               load balancer/DNS, with data layer replication (multi-region databases) —
               higher complexity/cost but near-zero RTO.

4. GitOps as the DR source of truth: since cluster/app configuration lives in Git,
      rebuilding a cluster’s workload state is just a matter of pointing Argo CD/Flux at the
      repo again — the harder part is data (databases, PVs), which is why storage/DB
      replication and Velero backups matter most.

5. Regularly test restores (not just backups) — a backup you’ve never restored is
      unverified; run DR drills/game days.

6. Automate cluster (re)provisioning with Infrastructure-as-Code (Terraform) so a
      replacement cluster can be stood up quickly and consistently rather than manually.

7. Cross-region etcd/control-plane backup storage so a total regional outage doesn’t
      also destroy your backups.

8. Document and rehearse the failover runbook, including DNS/traffic cutover steps,
      so DR isn’t purely theoretical.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 508. What happens when a Pod goes down? Which controller creates a replacement Pod?

```text
When a Pod’s container(s) crash or the Pod is deleted/evicted: - If the Pod was created directly
(a “bare” Pod, no owning controller), it is not automatically recreated — Kubernetes will
restart containers in place per the Pod’s restartPolicy, but if the whole Pod object is gone,
nothing replaces it. - If the Pod is managed by a ReplicaSet (directly, or indirectly via a
Deployment), the ReplicaSet controller continuously reconciles the actual replica count
against spec.replicas. It notices the Pod is missing/not-ready and creates a new Pod from

the PodTemplate to restore the desired count. This is the answer to “which controller creates a
replacement Pod” in the vast majority of production cases. - For StatefulSets, the StatefulSet
controller performs the same reconciliation but creates a replacement Pod with the same
stable name and identity, and reattaches the same PersistentVolumeClaim. - For
DaemonSets, the DaemonSet controller ensures a Pod is (re)created on every matching node. -
For Jobs, the Job controller recreates Pods until the specified number of successful completions
is reached (subject to backoffLimit). - The kubelet itself handles container-level restarts
(per restartPolicy: Always/OnFailure/Never) without involving these controllers —
that’s a lower-level self-healing mechanism than Pod replacement.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 509. What is the difference between PodDisruptionBudget (PDB) and Horizontal Pod Autoscaler (HPA)?

```text
They solve completely different problems and are often used together:

   • PodDisruptionBudget (PDB) protects availability during voluntary disruptions
         — node drains, cluster upgrades, kubectl evict calls. It declares the minimum
         number/percentage of replicas that must remain available (minAvailable) or the
         maximum that can be unavailable (maxUnavailable) at any time, and the eviction
         API refuses to evict a Pod if doing so would violate the budget. It does not affect how
         many Pods you have or scale anything — it only constrains disruption operations.

   • Horizontal Pod Autoscaler (HPA) dynamically changes the number of replicas in
         response to observed load — CPU/memory utilization, or custom/external metrics (via
         the metrics API) — scaling a Deployment/StatefulSet up under load and back down
         when idle, to match capacity to demand.

In short: HPA decides how many Pods you should have based on load; PDB decides how
many of those Pods are allowed to be taken away at once during planned maintenance.
A production HA workload typically wants both: HPA for elasticity, PDB so a node drain during
a traffic spike doesn’t take out more replicas than the service can tolerate.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 510. How does the API Server communicate with the Kubelet?

```text
Communication is normally API Server → Kubelet, initiated by the control plane, not the
other way around: - The API Server opens an HTTPS connection directly to the kubelet’s HTTPS
endpoint (default port 10250) for operations like kubectl exec, kubectl logs, kubectl
port-forward, and fetching metrics/status. - This connection is secured with mutual TLS:
the kubelet presents a certificate (often signed via the certificates.k8s.io bootstrap flow), and
the API Server authenticates as itself using its own client certificate. Authorization on the
kubelet side is handled by the Node authorizer and webhook authorization. - For general state
reconciliation, the relationship is inverted: the kubelet watches the API Server (not the
reverse) using long-lived HTTP watch connections, polling for Pods assigned to its node and
reporting back Pod/Node status, events, and conditions on a regular heartbeat (NodeStatus,
lease objects for node heartbeats since v1.13+). - If the API Server cannot reach the kubelet
directly (e.g., NAT’d nodes), it can be configured to route exec/log traffic through the
Konnectivity service (a reverse tunnel), common in managed Kubernetes (EKS/AKS/GKE).
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 511. Which deployment models or operators are commonly used in production?

```text
Common production patterns/tools include: - Rolling updates (Kubernetes Deployment
default) for most stateless services. - Blue-Green and Canary deployments, often via Argo
Rollouts or Flagger, for risk-sensitive releases with automated metric-based
promotion/rollback. - GitOps delivery via Argo CD or Flux (OpenShift GitOps is Red Hat’s
supported Argo CD distribution) — the cluster state is continuously reconciled from a Git repo.
- Helm for templated, versioned packaging of applications. - Widely-used production
Operators: Prometheus Operator (monitoring), cert-manager (TLS certificate lifecycle),
External Secrets Operator/Vault, Strimzi (Kafka), Percona/Postgres Operators (databases),
Cluster Autoscaler, Ingress-Nginx/OpenShift Router, Istio/Service Mesh Operator,
Elastic/OpenSearch Operator for logging. - On OpenShift specifically: Cluster Version
Operator, Machine Config Operator, Cluster Autoscaler Operator, OpenShift GitOps,
OpenShift Pipelines (Tekton), OpenShift Service Mesh, OpenShift Logging/Loki
Operator, OpenShift Monitoring (Prometheus stack) are the standard building blocks most
production clusters run.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 512. What are the key Kubernetes control plane components and their responsibilities?

```text
• kube-apiserver — the front door: exposes the REST API, handles
         authentication/authorization/admission, and is the only component that talks directly
         to etcd.

   • etcd — distributed, strongly-consistent key-value store holding all cluster state (the
         single source of truth).

   • kube-scheduler — watches for unscheduled Pods and assigns them to nodes based on
         resource requirements, constraints, and policies.

   • kube-controller-manager — runs the core reconciliation control loops (Node
         controller, ReplicaSet controller, Job controller, Endpoint controller, ServiceAccount
         controller, etc.), each driving actual state toward desired state.

   • cloud-controller-manager — (when running in a cloud) integrates with the
         underlying cloud provider for load balancers, node lifecycle, and routes, decoupling
         cloud-specific logic from core Kubernetes.

Together these form the control plane, typically run in a highly-available (multi-replica)
configuration across dedicated control-plane nodes.
```

<sub>Source: 100devopsinterview; Kubernetes/Kubernetes Ques Answer; Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 513. What are the major Kubernetes components and their roles?

```text
Control plane (see Q10): API Server, etcd, Scheduler, Controller Manager, Cloud Controller
Manager.

Node (worker) components: - kubelet — the primary node agent; ensures containers
described in PodSpecs are running and healthy, reports node/Pod status. - kube-proxy —
maintains network rules on each node (iptables/IPVS/eBPF) to implement the Service
abstraction, enabling load-balanced access to Pods. - Container runtime (containerd, CRI-O)
— actually pulls images and runs containers, via the CRI.

Add-ons/other core pieces: - CoreDNS — cluster-internal DNS for Service/Pod discovery. -
CNI plugin (Calico, Cilium, Flannel, OVN-Kubernetes, etc.) — provides Pod networking and
network policy enforcement. - CSI drivers — plug in external storage systems as
PersistentVolumes. - Ingress controller — implements Ingress resources to route external
HTTP(S) traffic into the cluster.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 514. Define RBAC via kubebuilder markers (+kubebuilder:rbac:...) so the generated

```text
ClusterRole only grants the permissions the operator actually needs.

6. Build and package: generate CRD manifests (make manifests), build the controller
      image, and package it as an OLM (Operator Lifecycle Manager) bundle with a
      ClusterServiceVersion (CSV) describing installation, permissions, owned CRDs,
      and upgrade metadata.

7. Publish/install: push the bundle to a catalog (or use operator-sdk run bundle
      for local testing), and install it in OpenShift via OperatorHub or a
      Subscription/CatalogSource, letting OLM manage installation, RBAC, and
      upgrades.

8. Test: use envtest/kuttl/operator-sdk test for unit and integration tests
      against a real or simulated API Server.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 515. How do you divert traffic during a Blue-Green deployment?

```text
Blue-Green keeps two full, independent environments (“blue” = current live, “green” = new
version) running simultaneously, then flips traffic atomically:

   1. Deploy the new version as a completely separate set of Pods/Deployment (“green”)
         alongside the existing “blue” one — both fully running and health-checked.

   2. Traffic is diverted at the layer that owns routing, most commonly by changing a
         Service’s label selector (or an Ingress/Route backend) from pointing at version:
         blue Pods to version: green Pods. Because the switch is just a selector/endpoint
         change, it’s effectively instant and reversible.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 516. The cluster is subscribed to an update channel (e.g., stable-4.16, fast-4.16, candidate-4.16) that determines which versions Cincinnati (the update graph

```text
service) will offer.

2. oc adm upgrade (or the console) queries the update graph to show
      available/recommended target versions reachable from the current one.

3. Triggering the update tells the Cluster Version Operator (CVO) to pull the new
      release image (a single signed container image referencing every component’s image

         by digest) directly from the registry — this is the “over-the-air” part: no manual media,
         ISO, or node rebuild is required.
   4. CVO applies the manifests for that release in dependency order, updating each
         ClusterOperator.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 517. The Machine Config Operator rolls the corresponding RHCoreOS updates out to nodes (including OS-level updates) via controlled, pool-by-pool, cordon-drain-reboot-

```text
uncordon cycles — nodes update their OS image in place without needing to be
         manually reimaged.
   6. Progress and health are tracked with oc get clusterversion, oc adm upgrade
         status, and oc get co.

This is what differentiates OpenShift’s update model from plain kubeadm clusters — the whole
platform (control plane, operators, and even the node OS) updates as one coordinated, network-
delivered release.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 518. How do you write a Custom Operator in OpenShift?

```text
The standard approach uses the Operator SDK (part of the Operator Framework):

   1. Choose a plugin/language: Go (controller-runtime/Kubebuilder-based, most
         common), Ansible, or Helm-based operators.

   2. Scaffold the project: operator-sdk init --domain example.com --repo
         github.com/you/my-operator.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 519. How do you implement Disaster Recovery (DR) for Kubernetes clusters?

```text
1. Back up cluster state: etcd snapshots (control plane) plus, at the application layer,
      tools like Velero to back up Kubernetes objects, PersistentVolume data (via CSI
      snapshots or restic/Kopia), and optionally sync backups to a remote object store (S3,
      Azure Blob) in a different region.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 520. In cloud/ingress setups this can also be done at the load balancer or DNS level (e.g., swap target groups in an ALB, or update a Service type: LoadBalancer’s backend).

```text
5. Keep “blue” running for a rollback window — if the new version misbehaves, simply
         flip the selector/Route back.

Tools like Argo Rollouts or Flagger automate this pattern (including automated
analysis/rollback) on top of native Kubernetes primitives.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 521. In OpenShift specifically, this is typically done by updating a Route to point to the new

```text
Service, or using two Services and re-pointing the Route’s to: target — OpenShift
Routes support weighted backends, so you can also do a gradual (canary-style) shift
between blue and green instead of a hard cut.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 522. Implement the reconciliation loop in the generated Reconcile() function: read the desired state from the CR, compare against actual cluster state (Deployments,

```text
Services, ConfigMaps, etc. that the operator owns), and create/update/delete resources
to converge — following the standard controller-runtime pattern (Get → compute diff →
apply → requeue on error/change).
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 523. How do you perform an OTA (Over-the-Air) deployment in OpenShift?

```text
“OTA” in OpenShift refers to the built-in, network-based cluster update mechanism (as opposed
to manually reinstalling/rebuilding nodes):
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 524. Define a Custom Resource Definition (CRD): operator-sdk create api -- group app --version v1alpha1 --kind MyApp --resource --

```text
controller. This generates the Go types for your CR’s Spec/Status and a controller
skeleton.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 525. How do you troubleshoot a Pod stuck in Pending state?

```text
Start with kubectl describe pod and cluster events. Pending normally means the
       scheduler cannot place the Pod, or a required dependency such as storage is not ready.

        kubectl describe pod <pod-name>
        kubectl get events --sort-by=.metadata.creationTimestamp
        kubectl get nodes
        kubectl describe node <node-name>

           • Insu cient CPU or memory
           • An unbound PersistentVolumeClaim
           • Node selector, a nity or topology constraints
           • Node taints without matching tolera ons
           • Unavailable or NotReady worker nodes

Final interview checklist

   • Prac se kubectl get, describe, logs, exec, top and rollout commands.
   • Prepare two real troubleshoo ng examples from a project or lab environment.
   • Be ready to explain the desired state, current state and controller reconcilia on loop.
   • Revise the complete request ow from a client to Service, Pod and container.
   • Keep each ini al answer concise, then add an example when the interviewer asks for detail.

   Need more technical resources? Contact WhatsApp @shalominfoso

Contact WhatsApp @shalominfoso  Page 9

it f f it i l t f tf i ff it i i f t f
```

<sub>Source: 100devopsinterview; Kubernetes/kubernetsinterview; devops interview1</sub>

## 526. What is CrashLoopBackO , and how do you troubleshoot it?

```text
CrashLoopBackO means a container repeatedly starts, exits and is restarted with an
       increasing delay. Inspect its current and previous logs, Pod events, command, con gura on,
       probes, dependencies and resource limits.

        kubectl describe pod <pod-name>
        kubectl logs <pod-name>
        kubectl logs <pod-name> --previous
        kubectl get events --sort-by=.metadata.creationTimestamp

           • Applica on errors or an incorrect entry point
           • Missing Con gMaps, Secrets or dependent services
           • Liveness probe failures
           • Permission problems or read-only lesystems
           • Out-of-memory termina on or invalid resource se ngs

Contact WhatsApp @shalominfoso  Page 8

it i i f t it it i tt f tt if it ff tf ff i i t t ff if it it

KUBERNETES INTERVIEW HANDBOOK | ShalominfoSo
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 527. What are resource requests and limits?

```text
A request is the amount of CPU or memory used by the scheduler when placing a Pod. A
       limit is the maximum resource usage allowed for a container. Exceeding a memory limit can cause
       an OOMKill; CPU usage is normally thro led at the limit.

        resources:
            requests:
               cpu: "250m"
               memory: "256Mi"
            limits:
               cpu: "500m"
               memory: "512Mi"
```

<sub>Source: 100devopsinterview; Kubernetes/kubernetsinterview</sub>

## 528. What is CoreDNS?

```text
CoreDNS provides DNS-based service discovery inside the cluster. A Service can normally
       be reached using a name such as the following.

        service-name.namespace-name.svc.cluster.local

Contact WhatsApp @shalominfoso  Page 5

it it it it i i t f i ff it f it tf it if ff it

KUBERNETES INTERVIEW HANDBOOK | ShalominfoSo

4. Con gura on, Storage and Security
```

<sub>Source: Kubernetes/kubernetsinterview; devops interview</sub>

## 529. What is a ReplicaSet?

```text
A ReplicaSet ensures that a speci ed number of iden cal Pod replicas are running. In
       normal prac ce, ReplicaSets are managed through Deployments instead of being created directly.

Contact WhatsApp @shalominfoso  Page 3

it i i f f f it i i t ff it it i i t i t t f if it it tf it ff it i i i t t t it i if f

KUBERNETES INTERVIEW HANDBOOK | ShalominfoSo
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 530. What is kube-apiserver?

```text
The API server is the front end of the Kubernetes control plane. Users, command-line
       tools and cluster components communicate with Kubernetes through its API.

Contact WhatsApp @shalominfoso  Page 2

it i i t f it ft it i f i t t i i t i t i t t it if if t i f t it it i it t it i if f

KUBERNETES INTERVIEW HANDBOOK | ShalominfoSo
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 531. What is the Horizontal Pod Autoscaler?

```text
The Horizontal Pod Autoscaler, or HPA, automa cally changes the replica count of
       supported workloads based on observed metrics such as CPU, memory or custom applica on
       metrics.

Contact WhatsApp @shalominfoso  Page 7

it it it i ff it i i t i t i t t it f i t t t it tf it it

KUBERNETES INTERVIEW HANDBOOK | ShalominfoSo
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 532. What are taints and tolera ons?

```text
A taint applied to a node repels Pods that do not have a matching tolera on. Taints and
       tolera ons help reserve nodes for specialised workloads, but they do not force a Pod onto a node
       by themselves.

        kubectl taint nodes worker-1 dedicated=database:NoSchedule
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 533. What are labels and selectors?

```text
Labels are key-value metadata a ached to resources. Selectors iden fy resources with
       matching labels. Deployments, Services and scheduling rules rely on labels to associate and
       organise resources.

        metadata:
            labels:
               app: nginx
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 534. What happens when a Pod is deleted?

```text
If the Pod is managed by a controller such as a Deployment, ReplicaSet, StatefulSet or
       DaemonSet, the controller creates a replacement to restore the desired state. A standalone Pod is
       not automa cally recreated.

3. Networking and Service Discovery
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 535. What is the di erence between HPA, VPA and Cluster Autoscaler?

```text
HPA changes the number of Pod replicas. Ver cal Pod Autoscaler adjusts Pod CPU and
       memory recommenda ons or requests. Cluster Autoscaler adds or removes worker nodes when
       Pods cannot be scheduled or nodes are underused.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 536. How do Pods communicate with one another?

```text
Each Pod receives a cluster-routable IP address. The Kubernetes networking model
       expects Pods to communicate directly without network address transla on between them; the
       CNI plugin implements the underlying network.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 537. What is a StorageClass?

```text
A StorageClass describes a category of storage and the provisioner used to create it
       dynamically. It can de ne parameters such as disk type, performance characteris cs, reclaim
       policy and volume binding mode.
```

<sub>Source: Kubernetes/kubernetsinterview; devops interview</sub>

## 538. What is a startup probe?

```text
A startup probe determines whether an applica on has completed its ini al startup.
       Un l it succeeds, liveness and readiness checks are delayed, which protects slow-star ng
       applica ons from premature restarts.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 539. What is a Kubernetes Volume?

```text
A Volume provides storage that containers in a Pod can mount and share. Its life me and
       persistence depend on the volume type; for example, emptyDir is temporary, while persistent
       storage can outlive a Pod.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 540. What is the di erence between a Con gMap and a Secret?

```text
Con gMaps are intended for non-sensi ve con gura on. Secrets are intended for
       con den al data and can be handled through ghter access controls, encryp on at rest and
       external secret-management integra ons.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 541. What is the di erence between Ingress and a LoadBalancer Service?

```text
A LoadBalancer Service generally exposes one Service through one external load
       balancer. Ingress can share one external entry point across mul ple Services and route requests
       by hostname or URL path.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 542. What is etcd?

```text
etcd is a distributed, strongly consistent key-value database that stores the cluster's
       con gura on and state. Regular backups are essen al because losing etcd can mean losing the
       cluster state.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 543. Can mul ple containers run inside one Pod?

```text
Yes. Containers in the same Pod should be ghtly coupled. A common example is a main
       applica on container accompanied by a sidecar container that handles logging, proxying or
       con gura on updates.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 544. What is the di erence between a Deployment and a ReplicaSet?

```text
A ReplicaSet maintains a desired number of Pod replicas. A Deployment manages
       ReplicaSets and adds rollout history, declara ve updates, rolling deployment strategies and
       rollback support.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 545. What is kube-controller-manager?

```text
It runs controllers that con nuously compare the current cluster state with the desired
       state. When they di er, the controllers take correc ve ac on, such as crea ng a replacement Pod.
```

<sub>Source: Kubernetes/Kubernetes Interview Handbook; Kubernetes/kubernetsinterview</sub>

## 546. What is a LoadBalancer Service?

```text
A LoadBalancer Service asks the infrastructure provider to provision an external load
       balancer. The load balancer forwards external tra c to the Service and then to its selected Pods.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 547. What is a Kubernetes Job?

```text
A Job runs one or more Pods un l a speci ed number of tasks complete successfully. It is
       suited to nite opera ons such as batch processing, data migra on or report genera on.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 548. What is a CNI plugin?

```text
A Container Network Interface plugin con gures Pod networking. Examples include
       Calico, Cilium, Flannel and AWS VPC CNI. Some plugins also provide network policy enforcement.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 549. What is a NodePort Service?

```text
NodePort exposes a Service through a sta c port on every node. External clients can
       connect using a node IP and that port. The default NodePort range is 30000 to 32767.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 550. What are the main control-plane components?

```text
The main control-plane components are kube-apiserver, etcd, kube-scheduler and kube-
       controller-manager. A cloud-based cluster may also run cloud-controller-manager.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 551. What is a liveness probe?

```text
A liveness probe checks whether a container is s ll func oning. If the probe fails
       repeatedly, kubelet restarts the container according to the Pod's restart policy.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 552. What is a readiness probe?

```text
A readiness probe checks whether a container is ready to receive tra c. When it fails,
       the Pod remains running but is removed from the endpoints used by Services.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 553. What is a ClusterIP Service?

```text
ClusterIP exposes a Service only inside the cluster. It is the default Service type and is
       commonly used for communica on between internal applica on components.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 554. What is a PersistentVolumeClaim?

```text
A PersistentVolumeClaim, or PVC, is a user's request for storage with a speci ed size and
       access mode. Kubernetes binds the claim to a suitable PersistentVolume.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 555. What is a Con gMap?

```text
A Con gMap stores non-sensi ve con gura on as key-value data. Pods can consume it
       through environment variables, command arguments or les mounted into a volume.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 556. What is a PersistentVolume?

```text
A PersistentVolume, or PV, is a cluster-level storage resource provisioned manually by an
       administrator or dynamically through a StorageClass.
```

<sub>Source: Kubernetes/kubernetsinterview</sub>

## 557. Treat output as a draft

```text
• Read, test, and own every suggestion before it reaches a pull request.
    • Review AI-generated code for logic, security, and edge cases more closely than for formatting.
    • Ask the assistant to explain any code you do not fully understand before you accept it.

                                                                                                            The Practical Handbook of Claude Code & GitHub Copilot

  THE HARNESS MINDSET The most productive teams stop chasing every new tool and instead build a
  stable harness: a plan-implement-verify-review loop with shared context, checks the agent can run, and
  disciplined review. The workflow is the product; the model is swappable.

Chapter 38. Claude Code — Specific Best Practices

    • Run /init in a new repository, then trim the generated CLAUDE.md to essentials and front-load
        the rules Claude would otherwise get wrong.

    • Cycle into plan mode (Shift+Tab or /plan) for anything non-trivial; approve the plan before
        dropping to acceptEdits or auto.

    • Match the model to the task: Haiku for lookups, Sonnet to implement, Opus (or opusplan) to
        plan; give subagents a cheaper model in their frontmatter.

    • Prefer .claude/skills/ over the legacy .claude/commands/; use disable-model-invocation: true for
        manual-only commands like deploy.

    • Add a PostToolUse hook to auto-lint or format after every Edit/Write — a cheap, deterministic
        quality gate.

    • Enable sandboxing for autonomous runs, and use worktree isolation (or /batch) whenever several
        agents edit files.

    • Escalate to parallel work deliberately: subagents for side tasks, agent view to hand off, teams or
        dynamic workflows only when the job truly needs them.

    • Lean on /rewind and checkpoints instead of arguing in a polluted context; script routine jobs with
        claude -p and --bare.

Chapter 39. GitHub Copilot — Specific Best Practices

    • Create .github/copilot-instructions.md and path-specific *.instructions.md so Copilot sees your
        stack, style, and test commands.

    • Route work to the right surface: inline/NES for micro-edits, Ask for explanations, Edit for scoped
        changes, Agent for multi-file work, cloud agent for background issue-to-PR tasks.

    • Curate durable context with Copilot Spaces for architecture notes, runbooks, domain terms, and
        migration playbooks.

    • Build custom agents (Planner, Reviewer, Implementer) with handoffs to enforce a phased
        workflow and tool boundaries.

    • Match the model to the task: small models to implement and clean up, frontier models to plan;
        consider Auto model selection.

    • Govern agentic work: define allowed tools, sandbox defaults, approval gates, and paths agents
        may never touch without a human.

    • Track AI Credit spend and outcomes (PR cycle time, defects, reviewer load) so you measure
        delivery, not just activity.

                                                                                                            The Practical Handbook of Claude Code & GitHub Copilot

Chapter 40. A Complete Task-Based Workflow

The features in this book compose into a single, repeatable loop. Here is one such workflow, expressed in
Claude Code terms but equally realisable in Copilot with instructions, custom agents, prompt files, and
hooks.

                       Figure. A repeatable task workflow with an approval gate between planning and implementation.

    8. Setup — CLAUDE.md carries the standards ("write tests first", "don't commit until approved"); a
        load-context skill (manual-only) primes a new chat with project state; a hook lints after every
        edit.

    9. Plan — in plan mode, the main agent (or a Planner custom agent) produces a detailed task file:
        overview, approach, files to change, and a testing strategy. No code is written yet.
```

<sub>Source: Kubernetes/scenerio interview questions</sub>

## 558. Manage context deliberately

```text
• Work one task per session; start fresh for the next one. Focused context produces better results.
• In Claude Code, run /compact when history grows, /clear between tasks, and /rewind to escape a
    polluted context.
• In Copilot, open only the files that matter and close the rest; offload heavy work to agent mode
    or the cloud agent.
```

<sub>Source: Kubernetes/scenerio interview questions</sub>

## 559. Break work into reviewable steps

```text
• Ask for a plan before execution so you can catch problems before fifteen files change.
• Request a small function, test, or migration slice rather than a whole feature in one prompt.
• Commit before big changes so you are always one git reset from a known-good state.
```

<sub>Source: Kubernetes/scenerio interview questions</sub>

## 560. What are resource taints in Terraform, and how do you manually taint a resource?

```text
• Resource Tainting:
           o Marks a resource for destruction and recreation during the
               next apply.

   • Command:
terraform taint <resource_name>

   • Removing Taint:
terraform untaint <resource_name>

   • Use Case:
           o Forcefully replace resources when updates are not supported.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 561. What are the different kinds of namespaces available in a Container?

```text
In a Container we have an isolated environment with namespace for each resource that a kernel provides. There are mainly six types of
namespaces in a Container.

         I. UTS Namespace : UTS stands for Unix Timesharing System. In UTS namespace every container gets its own hostname and
              domain name.

        II. Mount Namespace : This namespace provides its own file systemwithin a container. With this namespace we get root like / in the
              file system on which rest of the file structure is based.

       III. PID Namespace : This namespace contains all the processes that run within a Container. We can run ps command to see the
              processes that are running within a Docker container.

       IV. IPC Namespace : IPC stands for Inter Process Communication. This namespace covers shared memory, semaphores, named
              pipes etc resources that are shared by processes. The items in this namespace do not cross the container boundary.

        V. User Namespace : This namespace contains the users and groups that are defined within a container.
       VI. Network Namespace : With this namespace, container provides its own network resources like- ports, devices etc. With this

              namespace, Docker creates an independent network stack within each container.
```

<sub>Source: adavance interview questions; quetions </sub>

## 562. What is the architecture of Kubernetes?

```text
The architecture of Kubernetes consists of following components:

Master : There is a master node that is responsible for managing the cluster. Master performs following functions in a cluster.
         I. Scheduling Applications

        II. Maintaining desired state of applications
       III. Scaling applications
       IV. Applying updates to applications
Nodes : A Node in Kubernetes is responsible for running an application. The Node can be a Virtual Machine or a Computer
in the cluster. There is software called Kubelet on each node. This software is used for managing the node and communicating
with the Master node in cluster.

There is a Kubernetes API that is used by Nodes to communicate with the Master. When we deploy an application on
Kubernetes, we request Master to start application containers on Nodes.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts; adavance interview questions; devops over all/Ace Your DevOps Interview; quetions </sub>

## 563. How does Kubernetes provide high availability of applications in a Cluster?

```text
In a Kubernetes cluster, there is a Deployment Controller. This controller monitors the instances created by Kubernetes in a
cluster. Once a node or the machine hosting the node goes down, Deployment Controller will replace the node.
It is a self-healing mechanism in Kubernetes to provide high availability of applications.
Therefore in Kubernetes cluster, Kubernetes Deployment Controller is responsible for starting the instances as well as
replacing the instances in case of a failure.
```

<sub>Source: adavance interview questions; quetions </sub>

## 564. Manager?

```text
The Nexus web UI provides basic usage and performance stats, built-in health check reports monitor repository
status, and integrating Nexus with external tools like Prometheus or Grafana gives more detailed metrics and alerting
on performance and usage.

   2 COMBINED: GITHUB ACTIONS, ARGOCD &
   5 KUBERNETES

                 How would you deploy a Kubernetes application using GitHub Actions and
       Q281 ArgoCD?

GitHub Actions handles the CI side -- linting manifests, running tests, building and pushing the image, then updating
the Kubernetes manifests or Helm values in the Git repo ArgoCD watches. ArgoCD picks up that change and
automatically syncs the cluster to match, so GitHub Actions never needs direct write access to the cluster itself.

                 Can you explain the GitOps workflow in Kubernetes using ArgoCD and
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 565. Explain how you've set up a Kubernetes cluster.

```text
For a managed setup I'd use a cloud provider's offering like EKS, GKE, or AKS, letting the provider handle the control
plane. For a self-managed cluster, I'd use kubeadm init to set up the control plane node and kubeadm join to add
worker nodes, install a CNI networking plugin like Calico or Weave immediately since pods can't communicate
without one, then deploy applications as Deployments, Services, and ConfigMaps, and finally set up Prometheus and
Grafana for cluster monitoring.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 566. How do you secure your Ingress Controller?

```text
TLS on all traffic, authentication mechanisms like OAuth or JWT where appropriate, network policies restricting
access to the controller itself, rate limiting to guard against DDoS-style abuse, and keeping the controller updated to
the latest stable version to avoid known vulnerabilities.

   1 INFRASTRUCTURE AS CODE: TERRAFORM &
   4 ANSIBLE

                 What is Infrastructure as Code (IaC), and how does it benefit a DevOps
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 567. What are Kubernetes services, and how do they differ from Pods?

```text
Pods are the smallest unit in Kubernetes, representing one or more tightly coupled containers sharing network and
storage, and they're ephemeral -- they come and go as deployments roll out or nodes fail. A Service provides a
stable IP address and DNS name for a set of Pods identified by a label selector, so traffic keeps reaching healthy
Pods even as the underlying Pods themselves are replaced.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 568. What are some common features of an Ingress Controller?

```text
Path-based and host-based routing, TLS termination with SSL certificate management, load balancing across
backend Services, integration with external authentication and authorization, and rate limiting or caching for traffic
control.

          KEY POINTS TO MENTION
          • Path/host-based routing, TLS termination, load balancing, auth integration, rate limiting/caching
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 569. How does Kubernetes handle storage?

```text
PersistentVolumes represent actual durable storage resources in the cluster, PersistentVolumeClaims are requests
from a Pod for storage matching certain criteria, and a StorageClass defines the type of storage -- SSD versus HDD,
for instance -- enabling dynamic provisioning so a PV is created automatically to satisfy a PVC instead of needing to
be pre-provisioned manually.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 570. What is the role of annotations in an Ingress resource?

```text
Annotations configure controller-specific behavior beyond the standard Ingress spec -- load balancing algorithm, SSL
settings, rate limits, custom rewrite rules -- and exactly which annotations are available depends on which Ingress
Controller is actually implementing the resource.

                 Can you explain what a Virtual Service is in the context of Ingress
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 571. What is Kubernetes, and how does it help in container orchestration?

```text
Kubernetes automates the deployment, scaling, and management of containerized applications -- it handles
automatic scaling based on traffic or resource usage, load balancing across containers, self-healing by restarting
failed containers and killing unresponsive ones, automated rollouts and rollbacks with zero downtime, and resource
allocation across the cluster.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 572. What are the key components of ArgoCD?

```text
An Application resource defines what to deploy, which Git repo to pull from, and which cluster to target; the
Repository is the Git source holding manifests, Helm charts, or Kustomize configs; Sync is the reconciliation process
that brings the live cluster in line with Git; and ArgoCD's monitoring continuously shows the diff between desired and
current state.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 573. What is etcd and why is it important in Kubernetes?

```text
etcd is the distributed key-value store holding all cluster state -- Pods, Secrets, ConfigMaps, Services, everything. It's
the actual source of truth for cluster configuration, and it ensures data consistency and high availability across control
plane nodes, which is why losing etcd quorum is one of the most serious things that can happen to a cluster.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 574. How do you handle subnetting in a Kubernetes environment?

```text
Kubernetes needs CIDR ranges allocated for nodes, pods, and services, and getting that sizing right up front matters
a lot because it's painful to change after the cluster is running -- I make sure the pod CIDR is large enough to support
the cluster's eventual scale, since running out of pod IPs is a hard wall to hit later.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 575. How does Kubernetes handle scaling?

```text
Manual scaling with kubectl scale to directly adjust replica count; Horizontal Pod Autoscaler, which automatically
scales replica count based on CPU/memory or custom metrics; and Vertical Pod Autoscaler, which adjusts a Pod's
resource requests and limits based on observed consumption rather than the number of replicas.
```

<sub>Source: all devops interview; devops over all/1785088563664; devops over all/Ace Your DevOps Interview</sub>

## 576. What is ArgoCD and what problem does it solve?

```text
ArgoCD is a declarative GitOps continuous delivery tool for Kubernetes that tracks and continuously synchronizes
the live state of a cluster with the desired state defined in a Git repository, so Git becomes the actual single source of
truth for what's running rather than just the starting point for a one-time deploy.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 577. Controllers?

```text
A Virtual Service, from service mesh technologies like Istio, defines finer-grained request routing, traffic splitting, and
service-level policies within the mesh -- more advanced than what a standard Ingress resource provides, which
handles the external entry point rather than internal service-to-service routing.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 578. What are some best practices when configuring an Ingress Controller?

```text
Always use TLS for anything public-facing, keep Ingress rules simple rather than over-engineering routing logic,
implement monitoring and logging for troubleshooting, use annotations for controller-specific configuration like
timeouts, and add rate limiting to protect backend services from being overwhelmed.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 579. How do you troubleshoot issues with an Ingress Controller?

```text
Check the Ingress resource configuration is correct and pointing at the right Service and port, inspect the Ingress
Controller pod's logs for errors, test connectivity directly with curl, verify DNS actually points at the controller's
external IP, and confirm the backend Service has healthy endpoints at all.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 580. How do you expose a Kubernetes application to external traffic?

```text
A Service of type LoadBalancer provisions a cloud load balancer for the app; Ingress provides HTTP/HTTPS routing
with support for features like SSL termination and host/path-based rules; and NodePort exposes the app on a static
port on every node, which I mostly use for quick testing rather than production.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 581. What is a Kubelet, and what role does it play?

```text
The Kubelet is the agent running on every worker node, making sure the containers described in Pod specs are
actually running correctly, communicating with the control plane to receive instructions and report node/pod status,
and interacting with the container runtime to manage container lifecycle.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 582. How do you use Python to interact with a Kubernetes cluster?

```text
The official kubernetes Python client lets me load the kubeconfig and call the API directly -- listing pods in a
namespace with v1.list_namespaced_pod(), for example -- which is also how I've built custom automation like scripts
that find and report every pod stuck in a bad state across a cluster.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 583. How does Mesh Topology benefit DevOps?

```text
A mesh topology, where nodes connect to multiple other nodes rather than a single central point, gives redundancy
and failover -- which is exactly the resilience model behind Kubernetes cluster networking and service mesh
architectures like Istio, where losing one path doesn't isolate a service.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 584. Can you explain how to set up an Ingress Controller in a Kubernetes cluster?

```text
Choose a controller like NGINX, deploy it via a Helm chart or manifest into the cluster, then define Ingress resources
specifying host and path rules pointing at backend Services, and finally update DNS to point at the Ingress
Controller's external IP or load balancer endpoint.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 585. What is the significance of a Service in Kubernetes?

```text
A Service defines a logical set of Pods and a policy to access them, providing a stable IP address and DNS name
even as the underlying Pods are dynamically created or destroyed -- exposing an app either internally via ClusterIP
or externally via a LoadBalancer-type Service.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 586. How do you perform application synchronization in ArgoCD?

```text
Sync can be manual, triggered from the UI or via argocd app sync APP_NAME, or automatic, where ArgoCD
continuously applies Git changes as they land, optionally with self-healing enabled so any manual drift in the cluster
gets automatically reverted back to match Git.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 587. What is an Ingress Controller in Kubernetes?

```text
An Ingress Controller is a specialized load balancer for the cluster that interprets Ingress resources and routes
external HTTP/S traffic to the right services based on host and path rules -- NGINX, Traefik, and HAProxy are
common ones I've worked with.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 588. If necessary, delete the pod and let it restart (kubectl delete pod

```text
<pod- name>).

56. ALB Not Routing Traffic to ECS
Tasks Troubleshooting Steps:

   1. Ensure that the target group is correctly attached to the ALB (EC2
       → Load Balancers → Target Groups).

   2. Verify that ECS tasks are registered in the target group (Target Group
       → Registered Targets).

   3. Check health check settings (Target Group → Health Check).
   4. Inspect ALB access logs (S3 → Check ALB logs if logging is enabled).
   5. Test connectivity to the ECS tasks manually using curl or telnet.

57. Lambda Function Execution Role
Issues Troubleshooting Steps:

   1. Check IAM role permissions (IAM → Roles → Lambda Execution Role).
   2. Verify that required policies are attached

       (AWSLambdaBasicExecutionRole, AWSLambdaVPCAccessExecutionRole).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 589. If using AWS Fargate, ensure that the pod execution role has

```text
correct permissions.
   5. Restart the worker nodes and check logs for errors.

55. Kubernetes Pod CrashLoopBackOff in
EKS Troubleshooting Steps:

   1. Get pod logs using kubectl logs <pod-name>.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 590. Describe the pod for additional details (kubectl describe pod

```text
<pod- name>).
3. Check if the container is running out of memory (kubectl top pod).
4. Ensure the container image is correct and accessible (ECR

    → Repositories).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 591. How do you implement Horizontal Pod Autoscaling (HPA) in Kubernetes?

```text
HPA automatically scales the number of Pods in a Deployment based on observed metrics. The
classic trigger is CPU utilization, but modern HPA supports custom metrics from Prometheus,
memory, or even external metrics (like queue depth in SQS).

Basic CPU-based HPA:

a # hpa-cpu.yaml
m apiVersion: autoscaling/v2
er kind: HorizontalPodAutoscaler
V metadata:
 d name: my-app-hpa
 in namespace: production
v spec:
 Ar scaleTargetRef:

  y apiVersion: apps/v1
  b kind: Deployment
  d name: my-app
 re minReplicas: 3
 a maxReplicas: 20
 p metrics:
  Pre - type: Resource

         resource:

         name: cpu

         target:

         type: Utilization

         averageUtilization: 70 # Scale when avg CPU > 70%

- type: Resource

resource:

         name: memory

         target:

         type: Utilization

                          averageUtilization: 80  # Scale when avg memory > 80%

behavior:

scaleUp:

stabilizationWindowSeconds: 30 # Wait 30s before scaling up again

policies:

- type: Pods

value: 4                  # Add at most 4 pods at once

periodSeconds: 60

scaleDown:

stabilizationWindowSeconds: 300 # Wait 5min before scaling down

policies:

- type: Percent

                          # Remove at most 10% of pods at once
value: 10

a periodSeconds: 60
erm Custom metrics HPA (e.g., requests per second from Prometheus):
d V # Requires prometheus-adapter to be installed
in apiVersion: autoscaling/v2
rv kind: HorizontalPodAutoscaler
A metadata:
 by name: my-app-hpa-custom
   namespace: production

d spec:
 re scaleTargetRef:
  a apiVersion: apps/v1
  ep kind: Deployment
  Pr name: my-app

minReplicas: 2

maxReplicas: 50

metrics:

- type: Pods

pods:

metric:

name: http_requests_per_second # Custom metric from Prometheus

target:

type: AverageValue

averageValue: "100"       # Scale when > 100 req/s per pod

     - type: External

     external:

     metric:

          name: sqs_messages_visible  # SQS queue depth (via CloudWatch

adapter)

          selector:

          matchLabels:

          queue: order-processing

     target:

          type: AverageValue

          averageValue: "50"          # Scale when queue depth > 50 per

pod                                                               a

m Monitoring HPA behavior:
Ver # Watch HPA status in real time
d kubectl get hpa -n production -w
in # Describes the current scaling status and recent events
rv kubectl describe hpa my-app-hpa -n production
A # Output includes:
by # Metrics: 85% / 70% (current / target) ← will trigger scale-up
# Min replicas: 3, Max replicas: 20

d # Deployment pods: 3 current / 5 desired ← scaling in progress
re # Generate load to test autoscaling
a kubectl run load-generator --image=busybox --restart=Never -- \
 ep /bin/sh -c "while true; do wget -q -O- http://my-app-service/api; done"
Pr # Watch pods scale up

kubectl get pods -n production -w

Pro Tip: Always set scaleDown.stabilizationWindowSeconds to at least 300 seconds (5
minutes) for production workloads. Aggressive scale-down followed by sudden traffic spikes
creates a "yo-yo effect" where pods are constantly being created and destroyed, causing latency
spikes. The stabilization window prevents this.

Q28. [Advanced] What is a Kubernetes Ingress, and how does it differ from

a LoadBalancer Service?

Answer:

Understanding the difference between Services and Ingress is crucial for designing Kubernetes
networking correctly.

LoadBalancer Service: Creates an external cloud load balancer (like an AWS ALB or NLB)
for each Service. If you have 10 microservices, you get 10 load balancers — 10 bills.

Ingress: A single entry point (one load balancer) that routes HTTP/HTTPS traffic to different
Services based on host names and URL paths. One load balancer, many services.

Without Ingress:                                    a

   api.myapp.com → ALB #1 → api-service

 rm web.myapp.com → ALB #2 → web-service
 e admin.myapp.com → ALB #3 → admin-service
 V (3 load balancers = 3 bills)
d With Ingress:
 in api.myapp.com ─┐
 rv web.myapp.com ─┤→ ALB #1 → Ingress Controller → routes to correct Service
 A admin.myapp.com ─┘
 by (1 load balancer = 1 bill, + Ingress Controller overhead)
ed Complete NGINX Ingress example:
par # ingress.yaml
re apiVersion: networking.k8s.io/v1
P kind: Ingress

metadata:

name: my-app-ingress

namespace: production

annotations:

kubernetes.io/ingress.class: "nginx"

nginx.ingress.kubernetes.io/ssl-redirect: "true"

nginx.ingress.kubernetes.io/proxy-body-size: "50m"

nginx.ingress.kubernetes.io/rate-limit: "100"

# Automatic TLS certificate via cert-manager

cert-manager.io/cluster-issuer: "letsencrypt-prod"

spec:
   tls:
      - hosts:
             - api.myapp.com
             - web.myapp.com
         secretName: myapp-tls-secret # cert-manager creates this
   rules:
      # Route based on hostname
      - host: api.myapp.com
         http:
             paths:
                - path: /v1

      a pathType: Prefix
      m backend:
       er service:

        V name: api-v1-service
        d port:
         in number: 80
     v - path: /v2
      Ar pathType: Prefix
      y backend:
       b service:
        d name: api-v2-service
        re port:
         a number: 80
  p - host: web.myapp.com
   Pre http:

             paths:
                - path: /
                   pathType: Prefix
                   backend:
                       service:
                          name: web-frontend-service
                          port:
                             number: 80

          AWS-specific: Using AWS Load Balancer Controller (ALB Ingress):  Page 17P9aogfe271749 of 274

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:

   name: my-app-ingress
   namespace: production
   annotations:

      kubernetes.io/ingress.class: alb
      alb.ingress.kubernetes.io/scheme: internet-facing
      alb.ingress.kubernetes.io/target-type: ip
      alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-south-
1:123456789:certificate/abc

  a alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'

      alb.ingress.kubernetes.io/actions.ssl-redirect: >

erm {"Type":"redirect","RedirectConfig":{"Protocol":"HTTPS","Port":"443","StatusCo
V de":"HTTP_301"}}

  d alb.ingress.kubernetes.io/group.name: my-app # Share ALB across
in ingresses
rv spec:
 A rules:

  by - http:
             paths:
     d - path: /api/*
      re pathType: ImplementationSpecific
      a backend:
       ep service:
        Prname: api-service
                          port:
                             number: 80
                - path: /*
                   pathType: ImplementationSpecific
                   backend:
                       service:
                          name: web-service
                          port:
                             number: 80

Key Takeaways — Kubernetes

• Pods are ephemeral; Deployments manage Pod lifecycle and rolling updates
• Services provide stable DNS endpoints; Ingress routes external HTTP traffic
• Always set resource requests (for scheduling) and limits (for stability)
• HPA autoscales based on CPU, memory, or custom Prometheus metrics — tune scale-

     down carefully
• Use External Secrets Operator to sync secrets from AWS Secrets Manager — don't store

     plain secrets in K8s

Common Pitfalls — Kubernetes  a

•  m Not setting resource requests/limits — the cluster scheduler makes poor decisions
•  Ver Using latest image tag — no way to track what's actually deployed

•  Not configuring liveness and readiness probes — Kubernetes can't detect unhealthy apps
•
   ind Ignoring Pod Disruption Budgets — rolling updates can take down too many pods at
•  v once
   by Ar Running privileged containers — major security risk in multi-tenant clusters
   Prepared

CHAPTER 7: PROMETHEUS & GRAFANA

Introduction to Observability

Observability answers the question: "What is my system doing right now, and why?" Prometheus
and Grafana form the industry-standard monitoring stack. Prometheus collects and stores
metrics; Grafana visualizes them in dashboards and sends alerts. Together, they give engineering
teams the visibility needed to operate production systems confidently.

a Q29. [Beginner] What is Prometheus, and how does it collect metrics?
rm Answer:
Ve Prometheus is an open-source time-series metrics collection and alerting system. It works on
ind a pull model — instead of applications pushing metrics to a central server,
v Prometheus scrapes (polls) metrics endpoints at regular intervals.
by Ar The pull model explained:
d [Application] exposes metrics at GET /metrics

   re ↑
a [Prometheus] scrapes /metrics every 15 seconds

   ep ↓
Pr [Prometheus TSDB] stores time-series data

         ↓
[Grafana / AlertManager] reads and visualizes

What metrics look like at /metrics endpoint:

# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET", endpoint="/api/users", status="200"} 15234
http_requests_total{method="GET", endpoint="/api/users", status="500"} 23
http_requests_total{method="POST", endpoint="/api/orders", status="201"} 4521

# HELP http_request_duration_seconds HTTP request duration in seconds
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.1"} 9800
http_request_duration_seconds_bucket{le="0.5"} 14900
http_request_duration_seconds_bucket{le="1.0"} 15200
http_request_duration_seconds_bucket{le="+Inf"} 15234
http_request_duration_seconds_sum 1523.4
http_request_duration_seconds_count 15234

Prometheus configuration (prometheus.yml):

global:                                              a

rm evaluation_interval: 15s # Evaluate alerting rules every 15 seconds
scrape_interval: 15s      # Scrape every 15 seconds

e alerting:
V alertmanagers:
d - static_configs:
         in - targets: ['alertmanager:9093']
rv rule_files:
A - "alerts/*.yml"
by scrape_configs:
# Scrape Prometheus itself

d - job_name: 'prometheus'
 re static_configs:
  a - targets: ['localhost:9090']
ep # Scrape Kubernetes nodes via node-exporter
Pr - job_name: 'kubernetes-nodes'

kubernetes_sd_configs:

- role: node

relabel_configs:

- action: labelmap

         regex: __meta_kubernetes_node_label_(.+)

# Scrape all pods with annotation prometheus.io/scrape: "true"

- job_name: 'kubernetes-pods'

kubernetes_sd_configs:

- role: pod

relabel_configs:

- source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]

         action: keep

         regex: true

- source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]

         action: replace

         target_label: __metrics_path__

         regex: (.+)

- source_labels: [__address__,

__meta_kubernetes_pod_annotation_prometheus_io_port]

         action: replace

         regex: ([^:]+)(?::\d+)?;(\d+)

             replacement: $1:$2                            Verma
             target_label: __address__

The four metric types:

Type       d Description                                 Example
Counter    in Always increases; resets on restart        http_requests_total
Gauge      rv Can go up or down                          memory_usage_bytes
Histogram  A Samples observations in buckets             request_duration_seconds
Summary    by Similar to histogram, client-side quantilesrpc_duration_seconds
ared Q30. [Intermediate] How do you write PromQL queries for practical alerting
Prep scenarios?

Answer:

PromQL (Prometheus Query Language) is a functional query language for time-series data.
Writing effective PromQL is a core skill — it powers both Grafana dashboards and Alertmanager
rules.

The four key PromQL operations:

1. Instant vector selectors:

# Current value of a metric with label filter
http_requests_total{job="api-server", status="500"}
# All HTTP 5xx errors across all jobs
http_requests_total{status=~"5.."} # =~ means regex match

2. Range vector + rate() — the most used pattern:

# Request rate over the last 5 minutes (requests per seco
...
```

<sub>Source: devops interview</sub>

## 592. What is Argo Rollouts, and how does it implement progressive delivery?

```text
Argo Rollouts extends Kubernetes with advanced deployment strategies — Canary and
Blue/Green — with automatic analysis and rollback. It replaces the standard
Kubernetes Deployment with a Rollout resource that provides fine-grained traffic control.

# rollout.yaml

apiVersion: argoproj.io/v1alpha1

a kind: Rollout
m metadata:
 er name: my-api
 V namespace: production
d spec:
 in replicas: 10
 rv selector:

  A matchLabels:
   y app: my-api
 b template:
  d metadata:
   re labels:
    a app: my-api
  ep spec:
   Pr containers:

             - name: app

image: myregistry/my-api:1.0.0

ports:

           - containerPort: 8080

resources:

           requests:

           memory: "256Mi"

           cpu: "250m"

strategy:

canary:

# Traffic is split between stable and canary using the Ingress

       canaryService: my-api-canary

       stableService: my-api-stable

       trafficRouting:

       nginx:

          stableIngress: my-api-ingress

       steps:

       - setWeight: 5                # Send 5% of traffic to canary

       - pause: {duration: 5m} # Wait 5 minutes

       - analysis:                   # Run automated analysis

          templates:

               - templateName: success-rate-analysis

          args:
               a - name: service-name
               m value: my-api-canary
       er - setWeight: 20
       V - pause: {duration: 10m}
       d - setWeight: 50
       in - pause: {duration: 10m}
       v - setWeight: 100
       Ar # Automatically abort if analysis fails
                                     # Full rollout

       y autoPromotionEnabled: false
b ***
d # Analysis template — queries Prometheus
re apiVersion: argoproj.io/v1alpha1
a kind: AnalysisTemplate
p metadata:
Pre name: success-rate-analysis
namespace: production

spec:

args:

- name: service-name

metrics:

- name: success-rate

       interval: 1m

       successCondition: result >= 0.95 # 95% success rate required

       failureLimit: 3                             # Allow 3 failures before

aborting

                    provider:                                        Page 23P6aogfe272346 of 274

             prometheus:
                address: http://prometheus:9090
                query: |
                   sum(rate(http_requests_total{
                       service="{{args.service-name}}",
                       status!~"5.."
                   }[5m]))
                   /
                   sum(rate(http_requests_total{
                       service="{{args.service-name}}"
                   }[5m]))

                                  a

Argo Rollouts kubectl commands:

erm # Install Argo Rollouts plugin
V kubectl argo rollouts version
d # Watch rollout progress in real time
in kubectl argo rollouts get rollout my-api -n production --watch
rv # Promote rollout to next step
A kubectl argo rollouts promote my-api -n production
by # Abort rollout (triggers automatic rollback)

kubectl argo rollouts abort my-api -n production

d # Retry a failed rollout
re kubectl argo rollouts retry rollout my-api -n production
Prepa Q47. [Intermediate] What is Vault by HashiCorp, and how does it integrate

with Kubernetes for secrets management?

Answer:

HashiCorp Vault is an enterprise-grade secrets management platform. Unlike Kubernetes
Secrets (which are base64-encoded and stored in etcd), Vault encrypts secrets with AES-256-
GCM, provides fine-grained access control, maintains an audit log of every secret access, and can
generate short-lived, dynamic credentials.

          Vault Agent Injector — the sidecar pattern:  Page 23P7aogfe272347 of 274

Vault's Kubernetes integration works via a sidecar injector. When a Pod has specific annotations,
Vault automatically injects a sidecar container that:

     1. Authenticates with Vault using the Pod's Kubernetes service account
     2. Fetches the required secrets
     3. Writes them to a shared volume as files or environment variables
     4. Periodically renews leases for dynamic secrets

# deployment-with-vault.yaml

apiVersion: apps/v1

kind: Deployment                                         a
metadata:
   name: my-api

 rm namespace: production
e spec:
 V template:

  ind metadata:
   v annotations:
    r # Enable Vault Agent injection
    A vault.hashicorp.com/agent-inject: "true"
    by vault.hashicorp.com/role: "my-api-production"
             # Inject database credentials as a file

    ed vault.hashicorp.com/agent-inject-secret-db-creds: "database/creds/my-
ar api-role"

    p vault.hashicorp.com/agent-inject-template-db-creds: |
     re {{- with secret "database/creds/my-api-role" -}}
     P export DB_USER="{{ .Data.username }}"

       export DB_PASSWORD="{{ .Data.password }}"

       {{- end }}

# Inject API key

vault.hashicorp.com/agent-inject-secret-api-key:

"secret/data/production/api"

vault.hashicorp.com/agent-inject-template-api-key: |

       {{- with secret "secret/data/production/api" -}}

       {{ .Data.data.key }}

       {{- end }}

spec:

serviceAccountName: my-api # Must match the Vault role
containers:

   - name: app
      image: myregistry/my-api:1.0
      command: ["/bin/sh", "-c"]
      args:
         -|
             source /vault/secrets/db-creds
             node src/index.js

Configuring Vault for Kubernetes authentication:

                                  a

# Enable Kubernetes auth method

rm vault auth enable kubernetes
e # Configure it with the cluster's API server
V vault write auth/kubernetes/config \
 d kubernetes_host="https://kubernetes.default.svc" \
 in kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
 rv token_reviewer_jwt=@/var/run/secrets/kubernetes.io/serviceaccount/token
A # Create a policy that grants access to specific secrets
by vault policy write my-api-production - <<EOF

path "secret/data/production/*" {

 d capabilities = ["read"]
re }
a path "database/creds/my-api-role" {
 ep capabilities = ["read"]
Pr }

EOF
# Create a role that binds the policy to a Kubernetes service account
vault write auth/kubernetes/role/my-api-production \

   bound_service_account_names=my-api \
   bound_service_account_namespaces=production \
   policies=my-api-production \
   ttl=1h
# Enable database secrets engine for dynamic credentials
vault secrets enable database
vault write database/config/my-postgres \

plugin_name=postgresql-database-plugin \

connection_url="postgresql://{{username}}:{{password}}@postgres:5432/mydb" \

allowed_roles="my-api-role" \

username="vault_admin" \

password="vault_admin_password"

vault write database/roles/my-api-role \

db_name=my-postgres \

creation_statements="CREATE ROLE '{{name}}' WITH LOGIN PASSWORD

'{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT, INSERT, UPDATE ON

ALL TABLES IN SCHEMA public TO '{{name}}';" \

default_ttl="1h" \

max_ttl="24h"                                                 a

m Why dynamic database credentials matter: Each time an application starts, Vault creates a new,
er unique database user with a 1-hour TTL. When the application stops, the user is automatically
V deleted. This means: no shared passwords, no stale credentials, and every access is auditable.
ind Q48. [Intermediate] What is Nexus/JFrog Artifactory, and why do you need
Arv an artifact repository in CI/CD?
by Answer:
ed An artifact repository is a centralized storage and management system for build artifacts —
ar Docker images, Maven JARs, npm packages, Helm charts, Python wheels, and more.
Prep Why you need one:

Without an artifact repository, teams typically push Docker images to Docker Hub or store JARs
on S3. This works, but creates problems at scale:

• No caching of external dependencies — every build re-downloads from the internet

(slow, fragile)

• No access control on who can pull/push what

• No vulnerability scanning of artifacts before they're used

• No immutability — anyone can overwrite a published version

• No single inventory of what versions are deployed where

Nexus Repository Manager — common operations:

# Configure npm to use Nexus as proxy

npm config set registry https://nexus.company.com/repository/npm-group/

npm config set //nexus.company.com/repository/npm-group/:_authToken

$NEXUS_TOKEN

# Configure Maven settings.xml for Nexus

cat ~/.m2/settings.xml

# <settings>

# <mirrors>

#  <mirror>

#  <id>nexus</id>                                                a

 rm #
#  <mirrorOf>*</mirrorOf>

   <url>https://nexus.company.com/repository/maven-public/</url>
 e #
 V # </mirrors>
   </mirror>

 d # </settings>
 in # Push Docker image to Nexus
 rv docker tag myapp:latest nexus.company.com:8082/my-app:1.0.0
 A docker push nexus.company.com:8082/my-app:1.0.0
 by # Pull Helm chart from Nexus
 helm repo add company https://nexus.company.com/repository/helm-hosted/

 d helm install my-app company/my-app --version 1.0.0
 pare In a Dockerfile — using Nexus as a PyPI proxy:
 Pre FROM python:3.11-slim

 # Use Nexus as PyPI mirror (faster, cached, scanned for vulnerabilities)

 RUN pip config set global.index-url https://nexus.company.com/repository/pypi-

 group/simple

 RUN pip config set global.trusted-host nexus.company.com

 COPY requirements.txt .

RUN pip install -r requirements.txt

Q49. [Advanced] How do you implement distributed tracing in a

microservices architecture?

Answer:

In a microservices system, a single user request might pass through 10 different services. When
something is slow or failing, distributed tracing tells you exactly which service, which function,
and which database query is the culprit. Without it, debugging is like trying to find a needle in 10
haystacks simultaneously.

The OpenTelemetry standard (the modern approach):

OpenTelemetry (OTel) is the industry-standard for collecting traces, metrics, and logs. You

instrument your application once, and can send data to Jaeger, Zipkin, Tempo, Datadog, or any

compatible backend.                                a

rm Instrumenting a Node.js application:
Ve // tracing.js — must be loaded before anything else
d const { NodeSDK } = require('@opentelemetry/sdk-node');
in const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-
rv instrumentations-node');
A const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-
by http');
const { Resource } = require('@opentelemetry/resources');

ed const { SemanticResourceAttributes } = require('@opentelemetry/semantic-
r conventions');
pa const sdk = new NodeSDK({
 e resource: new Resource({

  Pr [SemanticResourceAttributes.SERVICE_NAME]: 'order-service',

[SemanticResourceAttributes.SERVICE_VERSION]: process.env.APP_VERSION ||

'1.0.0',

[SemanticResourceAttributes.DEPLOYMENT_ENVIRONMENT]: process.env.NODE_ENV,

}),

traceExporter: new OTLPTraceExporter({

url: 'http://otel-collector:4318/v1/traces',

}),

instrumentations: [

getNodeAutoInstrumentations({

     '@opentelemetry/instrumentation-http': { enabled: true },

         '@opentelemetry/instrumentation-express': { enabled: true },
         '@opentelemetry/instrumentation-pg': { enabled: true },
         '@opentelemetry/instrumentation-redis': { enabled: true },
      }),
   ],
});
sdk.start();

OpenTelemetry Collector configuration:

# otel-collector-config.yaml

receivers:                                         a

   otlp:                             by Arvind Verm
      protocols:
         grpc:
             endpoint: 0.0.0.0:4317
         http:
             endpoint: 0.0.0.0:4318

processors:
   batch:
      timeout: 1s

   send_batch_size: 1024

d memory_limiter:
 re check_interval: 1s
 a limit_mib: 512
ep resource:
 Pr attributes:

- key: environment

value: production

action: insert

exporters:

# Send traces to Grafana Tempo

otlp/tempo:

endpoint: tempo:4317

tls:

insecure: true

# Send metrics to Prometheus

   prometheus:
      endpoint: "0.0.0.0:8889"

   # Send logs to Elasticsearch
   elasticsearch:

      endpoints: ["https://elasticsearch:9200"]
      index: "otel-logs"
service:
   pipelines:
      
...
```

<sub>Source: devops interview</sub>

## 593. How do you implement cost optimization in a Kubernetes cluster?

```text
Running Kubernetes in production can be expensive if not managed carefully. Here are the key
cost optimization strategies with concrete implementations:

1. Cluster Autoscaler — right-size your node pool:

# cluster-autoscaler deployment on EKS

apiVersion: apps/v1

kind: Deployment

metadata:

name: cluster-autoscaler

namespace: kube-system

spec:

template:

spec:

       containers:                                                      a

       - name: cluster-autoscaler

        rm image: registry.k8s.io/autoscaling/cluster-autoscaler:v1.28.0
        e command:
         V - ./cluster-autoscaler
         d - --v=4
         in - --stderrthreshold=info
         rv - --cloud-provider=aws
         A - --skip-nodes-with-local-storage=false
         by - --expander=least-waste # Choose node type that wastes least
resources

      d - --node-group-auto-discovery=asg:tag=k8s.io/cluster-
re autoscaler/enabled,k8s.io/cluster-autoscaler/my-cluster

      a - --scale-down-delay-after-add=5m
      ep - --scale-down-unneeded-time=10m # Remove idle nodes after 10
Pr minutes
           - --scale-down-utilization-threshold=0.5 # Node < 50% utilized =

candidate for removal

2. Spot/Preemptible instances for non-critical workloads:

          # Use node affinity to schedule batch jobs on spot instances     Page 25P3aogfe272543 of 274
          spec:

             affinity:
                nodeAffinity:
                    preferredDuringSchedulingIgnoredDuringExecution:

             - weight: 100
                preference:
                   matchExpressions:
                       - key: eks.amazonaws.com/capacityType
                          operator: In
                          values: ["SPOT"]

   tolerations:
      - key: "spot"
         operator: "Equal"
         value: "true"
         effect: "NoSchedule"

                                  a

3. Vertical Pod Autoscaler (VPA) — right-size your Pod requests:

erm apiVersion: autoscaling.k8s.io/v1
V kind: VerticalPodAutoscaler
d metadata:
 in name: my-api-vpa
 rv namespace: production
A spec:
 by targetRef:

      apiVersion: apps/v1

  d kind: Deployment
  re name: my-api
 a updatePolicy:
  ep updateMode: "Off" # Just recommend, don't auto-apply in production
 Pr resourcePolicy:

      containerPolicies:
         - containerName: app
             minAllowed:
                cpu: 100m
                memory: 128Mi
             maxAllowed:
                cpu: 2000m
                memory: 2Gi

# View VPA recommendations
kubectl describe vpa my-api-vpa -n production

# Output:

# Recommendation:

# Container Recommendations:

#  Container Name: app

#  Lower Bound: cpu: 150m, memory: 200Mi

#  Target:                cpu: 280m, memory: 380Mi ← Use these values in your

Deployment

#  Upper Bound: cpu: 800m, memory: 1Gi

4. Kubecost — visibility into per-namespace/per-team costs:

# Install Kubecost                                           a

helm repo add cost-analyzer https://kubecost.github.io/cost-analyzer/

rm helm install kubecost cost-analyzer/cost-analyzer \
 e --namespace kubecost \
 V --create-namespace \
 d --set kubecostToken="your-token" \
 in --set prometheus.enabled=false \
 rv --set prometheus.fqdn=http://prometheus.monitoring.svc.cluster.local:9090
A # Query Kubecost API for namespace costs
by curl
Prepared http://kubecost.company.com/model/allocation?window=7d&aggregate=namespace

FINAL CHAPTER: KEY INTERVIEW TIPS

How to Present Answers Professionally

After all the technical knowledge, how you communicate it matters enormously. Here are
behaviors that separate great candidates from good ones:

Structure your answers using STAR or situation-action-result:

     • "In our last production environment, we had [SITUATION]. I designed [ACTION]. The result

   a was [RESULT — specific numbers where possible]."
Verm Show depth by mentioning tradeoffs:

     • Every tool has weaknesses. Saying "Kubernetes is the best solution for everything" signals

   ind inexperience. Saying "We chose Kubernetes because we needed fine-grained scaling,
   v though we accepted the operational overhead of managing the control plane and initially
   Ar invested in team training" signals maturity.
by Use real numbers whenever possible:
 ed • "We reduced build time from 18 minutes to 4 minutes by implementing build caching
   ar and parallel test execution."
 Prep • "After implementing HPA, we reduced our EC2 costs by 35% during off-peak hours."

Connect tools to business outcomes:

     • Don't just say "we implemented Prometheus." Say "we implemented Prometheus alerting
          which reduced our MTTR (Mean Time to Recovery) from 45 minutes to 8 minutes because
          engineers got alerted before customers noticed."

Key Takeaways — Complete Guide

Jenkins: Orchestrator, not a builder. Pipeline-as-Code in Jenkinsfile. Dynamic Kubernetes agents

          for scale.      Page 25P6aogfe272546 of 274

Docker: Multi-stage builds reduce image size dramatically. Layer cache order matters. Never run
as root.

Git/GitHub/GitLab: Branching strategy should match release cadence. GitLab CI/CD is batteries-
included; Jenkins is more flexible.

AWS DevOps: CodePipeline + CodeBuild + CodeDeploy for native AWS CI/CD. CDK for IaC with
programmatic control. Blue/Green on ECS for zero-downtime.

GitHub Actions: OIDC for AWS authentication eliminates long-lived credentials. Reusable
workflows scale across many repos.

                                  a

Kubernetes: Pods → Deployments → Services → Ingress. Resource requests/limits are non-

Verm negotiable. HPA with stabilization windows prevents yo-yo scaling.

Prometheus & Grafana: Pull model. Use rate() for counters. RED method for dashboards. for:

d 2m prevents flapping alerts.
rvin ELK Stack: Log in JSON from your applications. Filebeat DaemonSet in Kubernetes. ILM for index
by A lifecycle cost management.

Ansible: Idempotent by design. Ansible for config management + Terraform for infra

d provisioning. Vault for encrypted secrets.
are Terraform: Remote state always. Modules for DRY code. Separate plan/apply IAM
Prep roles. prevent_destroy on databases.

Azure DevOps: Multi-stage YAML pipelines. Environment gates for production approvals. Service
connections for cloud authentication.

GitOps (Argo CD): Git is the single source of truth. Auto-sync with self-heal eliminates config
drift. Separate app repo and GitOps repo.

Common Pitfalls Across All Tools

• Not having a rollback plan — every deployment must have a rollback procedure

   documented before deployment starts

• Treating security as an afterthought — SAST, image scanning, and secret management

   must be part of the pipeline, not added later

• Not testing the pipeline itself — pipelines need maintenance; they break when tools

   are upgraded or APIs change

• Alert fatigue — too many low-quality alerts train engineers to ignore all alerts, including

   critical ones

• Manual snowflake servers — any server that was configured by hand and cannot be

   reproduced from code is a liability

a • No resource limits in Kubernetes — a single pod can consume all cluster resources and
          starve everything else

 rm • Committing secrets to Git — even if you immediately remove them, they exist in history
   Ve forever

ind Operational Lessons
 Arv • Start simple, add complexity only when pain justifies it — you don't need Argo CD,
   by Vault, and Istio on day one
   Observability before optimization — you cannot optimize what you cannot measure
•
•  ed The pipeline is production code — treat your Jenkinsfiles, Terraform, and GitHub
   ar Actions workflows with the same engineering rigor as application code
•  ep Documentation is part of the pipeline — auto-generate architecture diagrams,
   Pr runbooks should link to dashboards, every alert should have a runbook URL

• Chaos engineering — regularly test failure scenarios (kill a pod, fail a node, cut network

   between services) to build confidence in your resilience mechanisms; tools like Chaos

   Monkey and Litmus Chaos make this automated

This question bank covers all the major tools and scenarios you'll encounter in DevOps interviews
at all levels — from junior to staff engineer. The answers are designed to show practical
experience, architectural thinking, and awareness of real-world tradeoffs rather than just
theoretical knowledge.

APPENDIX: Common Mistakes to Avoid
           During DevOps Interviews

PART 1: TECHNICAL KNOWLEDGE MISTAKES

1. Skipping Linux & Networking Fundamentals

a • Jumping directly to tools like Kubernetes, Docker, or Terraform without mastering Linux
   basics
•
•  rm Unable to explain file permissions, process management, or how to debug a Linux system
   Ve Not knowing commands like grep, awk, sed, find, netstat, ss, lsof, strace
   Failing to explain how DNS resolution works, what a subnet mask is, or how TCP/IP
•
•  ind handshake works
•  v Cannot explain the difference between hard link and soft link, or what /proc filesystem
   Ar contains
   by Not understanding systemd, journalctl, and service management — basic operational
          knowledge

 ed • Fix: Always start your preparation with Linux. Every DevOps tool runs on Linux. If you
   ar can't troubleshoot a server, you are not ready for DevOps interviews

Prep 2. Tool Name Dropping Without Depth

• Listing 15 tools on a resume but being unable to explain why you chose one tool over

   another

• Saying "I worked with Jenkins" but unable to explain stages, rollback strategies, or parallel

   execution

• Knowing the tool name but not knowing its limitations, failure modes, or alternatives

• Memorizing Kubernetes YAML syntax but being unable to debug

   a CrashLoopBackOff or OOMKilled pod

• Cannot explain the tradeoff between ECS vs EKS, Ansible vs Terraform, Prometheus vs

                    Datadog                                    Page 25P9aogfe272549 of 274

 • Claiming expertise in a tool you've only read about — interviewers probe deeply with
      follow-up questions

 • Saying "I know Terraform" but unable to explain what happens when state drift occurs
 • Fix: For every tool on your resume, prepare: what problem it solves, why you chose it, a

      real example of using it, and what its limitations are

3. Answering "What" Without Answering "Why"

 • Saying "I would use EKS" without explaining why EKS over ECS, Fargate, or a VM-based

   approach

 a • Describing what a tool does but not why your team chose it for your specific context
•  Not connecting technical decisions to business outcomes (cost reduction, reliability
•
   rm improvement, faster delivery)
   Ve Giving textbook definitions instead of explaining real-world usage and trade-offs
     • Fix: For every answer, follow the pattern: "We used X because [problem], which resulted

   ind in [outcome — use numbers]"
rv 4. Weak CI/CD Pipeline Knowledge

 by A • Claiming CI/CD experience but unable to draw a complete pipeline from commit to
   d production

 re • Not knowing how to handle pipeline failures, rollback strategies, or artifact versioning
 a • Cannot explain the difference between Continuous Integration, Continuous Delivery, and

   ep Continuous Deployment
 Pr • Not knowing what happens when a build fails halfway — how do you recover?

 • how do you notify?

 • Unable to explain how you'd implement a canary or blue/green deployment in a pipeline

 • Not understanding branch protection rules, quality gates, or approval workflows

 • Cannot explain how secrets are injected into pipelines without hardcoding

 • Fix: Build at least 2-3 real pipelines from scratch (one with Jenkins, one with GitHub

   Actions). Be able to whiteboard the entire flow end-to-end

5. Shallow Kubernetes Knowledge

• Memorizing Kubernetes terms without understanding the underlying mechanisms

• Confusing Pods, Deployments, ReplicaSets, and StatefulSets — when to use each

• Unable to explain how a Service routes traffic to Po
...
```

<sub>Source: devops interview</sub>

## 594. What is a Pod, Deployment, and Service in Kubernetes?

```text
How do they relate to each other?

Answer:

These three objects are the foundation of almost every Kubernetes application.

Pod: The smallest deployable unit in Kubernetes. A Pod wraps one or more containers that share
network space and storage. Think of a Pod as a "logical host" for your containers.

# pod.yaml — a basic Pod definition

apiVersion: v1

kind: Pod

metadata:

name: my-app-pod

labels:

app: my-app                          a

      version: v1.0

rm spec:
 e containers:
  V - name: app

   d image: myregistry/my-app:1.0.0
   in ports:
    rv - containerPort: 8080
   A resources:
    by requests:
      memory: "128Mi"

  d cpu: "250m"
 re limits:
  a memory: "256Mi"
  ep cpu: "500m"
Pr readinessProbe:
httpGet:

           path: /health

           port: 8080

initialDelaySeconds: 10

periodSeconds: 5

livenessProbe:

httpGet:

           path: /health

           port: 8080

initialDelaySeconds: 30

periodSeconds: 10

In practice, you almost never create Pods directly. If a Pod crashes, it stays dead — there's
nothing to restart it. That's where Deployments come in.

Deployment: A Deployment manages a set of identical Pods (called a ReplicaSet). It ensures the
desired number of Pods is always running, handles rolling updates, and enables rollbacks.

# deployment.yaml

apiVersion: apps/v1

kind: Deployment                                                       a

metadata:                   by Arvind Verm # Always keep 3 Pods running

   name: my-app
   namespace: production
spec:
   replicas: 3
   selector:

      matchLabels:
         app: my-app

   strategy:
      type: RollingUpdate

   rollingUpdate:           # At most 1 Pod unavailable during update
                            # At most 1 extra Pod during update
  ed maxUnavailable: 1
  r maxSurge: 1
pa template:
 e metadata:
  Pr labels:

app: my-app

spec:

containers:

- name: app

           image: myregistry/my-app:1.0.0

           ports:

           - containerPort: 8080

           resources:

           requests:

           memory: "256Mi"

              cpu: "250m"
           limits:

              memory: "512Mi"
              cpu: "500m"

Service: Pods are ephemeral — they get new IP addresses when they restart. A Service provides
a stable network endpoint (DNS name + IP) that always routes to the healthy Pods behind it,
regardless of their individual IP addresses.

# service.yaml

apiVersion: v1                                                  a
kind: Service
rm name: my-app-service
metadata:

e namespace: production
V spec:
ind type: ClusterIP
                          # Internal only — use LoadBalancer or NodePort for
v external
r selector:
A app: my-app
by ports:
                          # Routes to all Pods with this label

ed port: 80
- protocol: TCP

r targetPort: 8080 # Container port
                          # Service port
Prepa How they relate:

Internet Request
         ↓

   LoadBalancer Service (external IP)
         ↓

   ClusterIP Service (my-app-service:80)
         ↓ (routes to one of...)

   Pod 1 (10.0.1.5:8080) ─┐
   Pod 2 (10.0.1.6:8080) ─┤ Managed by Deployment
   Pod 3 (10.0.1.7:8080) ─┘

Useful kubectl commands:

# Apply all three manifests
kubectl apply -f pod.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
# Watch pods start up
kubectl get pods -n production -w
# Check deployment status
kubectl rollout status deployment/my-app -n production
# Update image (triggers rolling update)

a kubectl set image deployment/my-app app=myregistry/my-app:1.1.0 -n production

# Rollback to previous version

rm kubectl rollout undo deployment/my-app -n production
e # Scale up
V kubectl scale deployment/my-app --replicas=5 -n production
d # Describe a pod (great for debugging)
in kubectl describe pod my-app-abc123 -n production
rv # View logs
A kubectl logs -f my-app-abc123 -n production
by # Exec into a running pod for debugging

kubectl exec -it my-app-abc123 -n production -- /bin/sh

red Q25. [Intermediate] What is a ConfigMap and Secret in Kubernetes?
Prepa How do you inject configuration into Pods?

Answer:

ConfigMap stores non-sensitive configuration data as key-value pairs. Secret stores sensitive
data (passwords, tokens, certificates) in base64-encoded form with additional access controls.

          # configmap.yaml     Page 16P9aogfe271649 of 274
          apiVersion: v1
          kind: ConfigMap
          metadata:

             name: app-config

   namespace: production
data:

   APP_ENV: "production"
   LOG_LEVEL: "info"
   MAX_CONNECTIONS: "100"
   # Multi-line config files are also supported
   app.properties: |

      server.port=8080
      server.timeout=30
      feature.new_ui=true
# secret.yaml
apiVersion: v1

a kind: Secret
m metadata:
 er name: app-secrets
 V namespace: production
d type: Opaque
in # Values must be base64-encoded
v # echo -n "mysupersecretpassword" | base64
Ar data:
 y DB_PASSWORD: bXlzdXBlcnNlY3JldHBhc3N3b3Jk
 b API_KEY: c2VjcmV0YXBpa2V5MTIz
red Injecting into a Pod — three methods:
Prepa Method 1: Environment variables

spec:
   containers:
      - name: app
         image: my-app:1.0
         env:
             # From ConfigMap
             - name: APP_ENV
                valueFrom:
                   configMapKeyRef:
                       name: app-config

                       key: APP_ENV
             # From Secret
             - name: DB_PASSWORD

                valueFrom:
                   secretKeyRef:
                       name: app-secrets
                       key: DB_PASSWORD

         # Inject all keys from ConfigMap as env vars
         envFrom:

             - configMapRef:
                   name: app-config

             - secretRef:

      a name: app-secrets
erm Method 2: Volume mount (for config files)
d V spec:
 in volumes:

  rv - name: config-volume
   A configMap:
    by name: app-config

      - name: secrets-volume

   d secret:
    re secretName: app-secrets
    a defaultMode: 0400 # Read-only for owner only
 ep containers:
  Pr - name: app

         image: my-app:1.0
         volumeMounts:

             - name: config-volume
                mountPath: /etc/config
                readOnly: true

             - name: secrets-volume
                mountPath: /etc/secrets
                readOnly: true

         # Files are now at:
         # /etc/config/APP_ENV

# /etc/config/app.properties
# /etc/secrets/DB_PASSWORD

Best Practice — Use External Secrets Operator for production:

Storing plain secrets in Kubernetes is not ideal for production — they're only base64-encoded,
not encrypted. The External Secrets Operator syncs secrets from AWS Secrets Manager or Vault
into Kubernetes Secrets automatically:

# external-secret.yaml

apiVersion: external-secrets.io/v1beta1                         a

kind: ExternalSecret
rm name: app-secrets
metadata:

e namespace: production
V spec:
d refreshInterval: 5m
in secretStoreRef:
                          # Re-sync every 5 minutes
rv name: aws-secrets-manager
A kind: ClusterSecretStore
by target:
ed creationPolicy: Owner
name: app-secrets            # Creates/updates this K8s Secret

r data:
pa - secretKey: DB_PASSWORD
e remoteRef:
Pr key: production/app/db

property: password

- secretKey: API_KEY

remoteRef:

key: production/app/api

property: key
```

<sub>Source: devops interview</sub>

## 595. What is Argo CD, and how does it implement GitOps for Kubernetes deployments?

```text
Argo CD is a declarative GitOps continuous delivery tool for Kubernetes. The core idea
of GitOps is: Git is the single source of truth for both application code and infrastructure
configuration. Argo CD continuously watches a Git repository and ensures that the Kubernetes
cluster state matches what's defined in Git.

Git Repository                          Kubernetes Cluster

(desired state)                  Argo CD (actual state)

───────────────── ←──────────── ─────────────────

deployment.yaml                  syncs  Running pods                    a

service.yaml                            Services
Verm If someone manually changes something in Kubernetes (a rogue kubectl apply), Argo CD
configmap.yaml                          ConfigMaps

d detects the drift and either alerts you or automatically reverts it.
vin Argo CD Application manifest:
Ar # argocd-application.yaml
by apiVersion: argoproj.io/v1alpha1
d kind: Application
re metadata:
 a name: my-api-production
 p namespace: argocd
Pre spec:
project: default

source:

repoURL: https://github.com/myorg/k8s-manifests.git

targetRevision: main

path: services/my-api/production # Folder in the repo

destination:

server: https://kubernetes.default.svc

namespace: production

syncPolicy:

automated:

                    prune: true  # Delete resources removed from Git

selfHeal: true # Auto-revert manual changes

allowEmpty: false

syncOptions:

- CreateNamespace=true

- PrunePropagationPolicy=foreground

- RespectIgnoreDifferences=true

retry:

limit: 3

backoff:

duration: 5s

factor: 2

         maxDuration: 3m

a ignoreDifferences:
 m - group: apps
  er kind: Deployment
  V jsonPointers:

   d - /spec/replicas
rvin The GitOps workflow with Argo CD:
                          # Ignore replica count (managed by HPA)

by A Developer merges PR to main
             ↓

d CI pipeline (GitHub Actions) builds image, pushes to ECR
    re ↓

a CI pipeline updates image tag in k8s-manifests repo:
 ep git commit -m "Update my-api image to sha-abc123"

    Pr ↓

Argo CD detects change in k8s-manifests repo (polls every 3 minutes)

↓

Argo CD applies the change to the cluster

↓

Argo CD reports sync status (Synced/OutOfSync/Degraded) in UI and Slack

Updating image tag automatically in CI:

# In your GitHub Actions CI pipeline, after building and pushing the image:

- name: Update image tag in GitOps repo

run: |

git clone https://x-access-token:${{ secrets.GITOPS_TOKEN

cd k8s-manifests

# Use sed or yq to update the image tag

yq e '.spec.template.spec.containers.image = "myregistry/my-api:${{

github.sha }}"' \

-i services/my-api/production/deployment.yaml

git config user.name "CI Bot"

git add .

      git commit -m "ci: update my-api image to ${{ github.sha }}"

  a git push
erm Argo CD CLI commands:
d V # Login to Argo CD
in argocd login argocd.company.com --username admin --password $ARGOCD_PASSWORD
rv # List all applications
A argocd app list
by # Get application status
argocd app get my-api-production
                                            # 3 = history revision number
d # Manual sync (force reconciliation)
re argocd app sync my-api-production
a # Rollback to previous version
ep argocd app rollback my-api-production 3
Pr # View sync history

argocd app history my-api-production

# Create application from CLI

argocd app create my-api-staging \

--repo https://github.com/myorg/k8s-manifests.git \

--path services/my-api/staging \

--dest-server https://kubernetes.default.svc \

--dest-namespace staging \

--sync-policy automated \

--auto-prune \

--self-heal
```

<sub>Source: devops interview</sub>

## 596. Explain Kubernetes resource requests and limits. What happens when a container exceeds its limits?

```text
Resource management in Kubernetes is one of the most practically important topics — get it
wrong and your cluster either wastes money (over-provisioned) or crashes workloads (under-
provisioned).

Requests vs Limits:

• Request: The amount of CPU/memory Kubernetes guarantees for the container. The

Scheduler uses this to decide which node to place the Pod on

• Limit: The maximum amount of CPU/memory the container can use. If it exceeds this, it

gets throttled (CPU) or killed (memory)                         a

resources:             Verm # Guaranteed 256MB RAM
   requests:           ind # Guaranteed 0.25 CPU cores (250 millicores)
      memory: "256Mi"  rv # Never use more than 512MB RAM
      cpu: "250m"      by A # Never use more than 1 CPU core
   limits:
      memory: "512Mi"
      cpu: "1000m"

ared Resource Behavior when limit exceeded
What happens when limits are exceeded:

Prep CPU
         Container is throttled (slowed down) — not killed

Memory Container is OOMKilled (killed by the OS) and restarted

          # Checking OOMKilled events                              Page 17P3aogfe271743 of 274
          kubectl describe pod my-app-abc123
          # Look for:
          # Last State: Terminated
          # Reason: OOMKilled
          # Exit Code: 137
          # Check resource usage
          kubectl top pods -n production
          kubectl top nodes

Quality of Service (QoS) classes:
Kubernetes assigns a QoS class based on your resource configuration:

Guaranteed (highest priority — never evicted)
   requests == limits (both set and equal)

Burstable (medium priority)
   requests < limits (or only one set)

BestEffort (lowest priority — evicted first)
   no requests or limits set at all

Practical guidance:                                                   a

rm # Production workload — Guaranteed QoS
e resources:
 V requests:

  d memory: "512Mi"
  in cpu: "500m"
 rv limits:
  A memory: "512Mi" # Same as request = Guaranteed
  by cpu: "500m"
# Development/batch workload — Burstable QoS

ed resources:
 r requests:
  pa memory: "128Mi"
  e cpu: "100m"
 Pr limits:

memory: "1Gi"             # Can burst up to 1GB

cpu: "2000m"              # Can burst to 2 cores

Operational Lesson: Never deploy to production without resource requests and limits. Without
requests, the scheduler places Pods blindly. Without limits, one misbehaving container can starve
neighboring Pods. Use kubectl top pods regularly to tune your resource settings based on
actual usage.
```

<sub>Source: devops interview</sub>

## 597. What is etcd and why is it critical?

```text
a Distributed key-value store that holds all Kubernetes cluster state. If etcd is lost without a backup,

the entire cluster configuration is lost. Back up etcd regularly with etcdctl snapshot save.

Verm Q250. What is PodSecurityAdmission (PSA)?
d Replaces PodSecurityPolicy (deprecated). Enforces security profiles at namespace level. Three
in modes: privileged (no restrictions), baseline (minimal restrictions), restricted (hardened).
Arv Q251. What is the Kubernetes downwardAPI?
by Allows Pods to access information about themselves (Pod name, namespace, labels, resource
d requests) via environment variables or volume files — without the app needing to call the
re Kubernetes API.
Prepa Q252. What is a ClusterIP vs NodePort vs LoadBalancer Service?

ClusterIP: internal-only, cluster-accessible. NodePort: exposes on a static port on every node.
LoadBalancer: creates a cloud load balancer — only works on supported cloud providers.
```

<sub>Source: devops interview</sub>

## 598. What is a ServiceAccount?

```text
a An identity for processes running in a Pod. Pods use ServiceAccounts to authenticate with the

Kubernetes API and with external services (via IRSA in EKS).

erm Q210. What is IRSA (IAM Roles for Service Accounts)?
d V An EKS feature that allows Pods to assume IAM roles using Kubernetes ServiceAccounts, via OIDC
in federation. Replaces storing AWS credentials in secrets — fine-grained, pod-level AWS
rv permissions.
by A Q211. What is a Kubernetes Operator?
d A custom controller that extends Kubernetes to manage complex stateful applications using
re custom resources. Encodes operational knowledge into code. Examples: Prometheus Operator,
a Cert-Manager, Strimzi Kafka.
Prep Q212. What is a Custom Resource Definition (CRD)?

Extends Kubernetes API with custom resource types. For
example, ExternalSecret, Rollout, Application (Argo CD). Allows treating custom objects the
same way as built-in Kubernetes objects.
```

<sub>Source: Kubernetes/kubernetsinterview; devops interview</sub>

## 599. What is absent() in PromQL?

```text
Verm Returns a vector if the specified metric doesn't exist. Used to alert when a target stops sending

metrics.

vind absent(up{job="api"}) # Alert if the API is no longer being scraped
by Ar Q292. What is the Prometheus Operator?

A Kubernetes operator that manages Prometheus instances using

ed CRDs: Prometheus, ServiceMonitor, PodMonitor, PrometheusRule, AlertmanagerConfig.
ar Installed via kube-prometheus-stack Helm chart.
Prep Q293. What is a ServiceMonitor?

A CRD used by the Prometheus Operator to define how to scrape a Service. Replaces manually
editing prometheus.yml.

          apiVersion: monitoring.coreos.com/v1  Page 55Poafg2e7545 of 274
          kind: ServiceMonitor
          spec:

             selector:
                matchLabels:
                    app: my-api

             endpoints:

- port: metrics
   interval: 30s
```

<sub>Source: devops interview</sub>

## 600. What is Velero?

```text
a An open-source tool for backup and disaster recovery of Kubernetes cluster resources and

persistent volumes. Backs up to object storage (S3, GCS, Azure Blob).

Verm Q243. What is Rancher?
d An open-source multi-cluster Kubernetes management platform. Provides a UI for managing
in multiple clusters, centralized authentication, and application catalog.
by Arv Q244. What is k9s?

A terminal-based Kubernetes UI for navigating and managing clusters. Faster than kubectl for

d day-to-day operations — navigate pods, view logs, exec into containers, all from the terminal.
are Q245. What is a Kubernetes initContainer?
Prep A container that runs to completion before the main application container starts. Used for

initialization tasks: waiting for a service to be ready, running database migrations, setting up
configuration files.
```

<sub>Source: devops interview</sub>

## 601. What is an Endpoint Slice?

```text
A scalable replacement for Endpoints objects. Instead of one Endpoints object per Service (which

a can be very large), EndpointSlices break them into smaller chunks for better scalability.
m Q264. What is the Kubernetes watch mechanism?
Ver Clients (kubectl, controllers) can watch a resource type. The API server sends real-time updates
d when resources change — much more efficient than polling.
vin Q265. What is kubectl diff?
by Ar Shows what would change if you applied a manifest, without applying it.
d kubectl diff -f deployment.yaml
are Q266. What is a Kubernetes ConfigMap hot reload?
Prep When a ConfigMap is mounted as a volume (not env vars), Kubernetes automatically updates the

mounted files when the ConfigMap changes — without Pod restart. The application must watch
for file changes.
```

<sub>Source: devops interview</sub>

## 602. What is Kubernetes garbage collection?

```text
a Automatically deletes objects owned by deleted objects (cascading deletion). Also cleans up

terminated Pods and completed Jobs based on ttlSecondsAfterFinished.

Verm Q257. What is the kubectl explain command?
d Shows documentation for any Kubernetes resource field from the command line.
rvin kubectl explain deployment.spec.strategy.rollingUpdate
by A Q258. What is Crossplane?
d A CNCF project that extends Kubernetes to provision and manage cloud infrastructure (AWS,
re Azure, GCP resources) using Kubernetes CRDs and controllers. "Terraform for Kubernetes."
Prepa Q259. What is Flux CD?

A GitOps tool (CNCF project) that continuously reconciles Kubernetes cluster state with Git
repository definitions. Alternative to Argo CD — lighter weight but fewer UI features.
```

<sub>Source: devops interview</sub>

## 603. What is Kubernetes resource quotas?

```text
Limits total resource consumption per namespace.

                                                  Verm   a

apiVersion: v1            by Arvind
kind: ResourceQuota
spec:

hard:
   pods: "50"
   requests.cpu: "20"
   requests.memory: 40Gi
   limits.memory: 80Gi

d Q227. What is LimitRange?
are Sets default requests/limits for containers in a namespace that don't specify their own. Prevents
p Pods from being created without resource specifications.
Pre Q228. What is kubectl rollout restart?

Triggers a rolling restart of a Deployment without changing any configuration. Useful for picking
up new ConfigMap values or reloading certificates.

kubectl rollout restart deployment/my-app -n production
```

<sub>Source: devops interview</sub>

## 604. What is kubectl port-forward?

```text
a

rm Forwards a local port to a port on a Pod or Service for debugging. Traffic doesn't go through the
Ve Service — connects directly to the Pod.
ind kubectl port-forward pod/my-pod 8080:8080 -n production
rv Q232. What is kubectl debug?
by A Creates an ephemeral debug container attached to a running Pod — useful for debugging
minimal containers that don't have shell or debugging tools.

ared kubectl debug -it my-pod --image=busybox --target=app
Prep Q233. What is Vertical Pod Autoscaler (VPA)?

Recommends or automatically adjusts CPU/memory requests and limits for containers based on
historical usage. Complements HPA (HPA scales out horizontally; VPA right-sizes vertically).
```

<sub>Source: devops interview</sub>

## 605. What is Linkerd?

```text
erm A lightweight service mesh alternative to Istio. Simpler to operate, lower resource overhead,
V written in Rust. Provides mTLS, observability, and traffic management.
ind Q238. What is Kubernetes Federation?
Arv (Deprecated in favor of GitOps approaches) A system for managing multiple Kubernetes clusters
by from a single control plane. Modern alternatives: Argo CD ApplicationSets, Fleet (Rancher).
d Q239. What is a multi-tenant Kubernetes cluster?
are A cluster shared by multiple teams/applications. Requires proper namespace isolation, RBAC,
p ResourceQuotas, NetworkPolicies, and admission controllers to prevent teams from affecting
Pre each other.
```

<sub>Source: devops interview</sub>

## 606. What is Tekton?

```text
a

m A Kubernetes-native CI/CD framework. Builds pipelines from reusable steps (Task), sequences of
Ver steps (Pipeline), and event triggers (EventListener). No external server — runs entirely in
Kubernetes.

ind Q516. What is Spinnaker?
Arv An open-source multi-cloud continuous delivery platform (Netflix/Google). Specializes in
by deployment strategies (Blue/Green, Canary) across AWS, GCP, Azure, and Kubernetes.
d Q517. What is GitLab's Container Registry?
are A built-in Docker registry in GitLab, automatically integrated with GitLab CI/CD. Every project gets
Prep its own registry namespace: registry.gitlab.com/group/project.
```

<sub>Source: devops interview</sub>

## 607. A pod is in CrashLoopBackOff. How do you debug it?

```text
# Check events and last state reason

d kubectl logs <pod> -c <container> # Specific container logs
kubectl logs <pod> --previous  # Logs from the crashed container
in # Common causes: missing env vars, DB connection failure, OOMKill, bad CMD
by Arv Q553. Terraform plan shows a resource will be destroyed unexpectedly. What do you do?
1.  Read the plan carefully — understand why it's being destroyed. 2) Check if it's a force

    ed replace due to immutable field change. 3) Use terraform state mv if it's a rename. 4)
    ar Check lifecycle.create_before_destroy. 5) Never apply without understanding the
    Prep cause.
```

<sub>Source: Kubernetes/ScenarioBased-K8s; devops interview</sub>

## 608. What is AppArmor in Kubernetes?

```text
A Linux security module enforced at the Pod level via annotations. Restricts what system calls and

file operations containers can perform.                         a

m Q271. What is seccomp in Kubernetes?
Ver System call filtering for containers. Restricts which Linux system calls a container can make,
d reducing the attack surface.
rvin securityContext:
 A seccompProfile:

  by type: RuntimeDefault
d Q272. What is kubectl auth can-i?
are Checks if a user has permission to perform an action.
Prep kubectl auth can-i create pods -n production

kubectl auth can-i --list -n production # List all permissions
```

<sub>Source: devops interview</sub>

## 609. What is Litmus Chaos?

```text
red A CNCF project for chaos engineering on Kubernetes. Provides pre-built chaos experiments: pod
a delete, node drain, network latency, CPU stress, disk fill.
Prep Q511. What is kustomize?

A Kubernetes-native configuration management tool. Allows customizing YAML manifests
without templating — uses patches and overlays.

kustomize build k8s/overlays/production | kubectl apply -f -
```

<sub>Source: devops interview</sub>

## 610. What is Kubernetes Priority Classes?

```text
Assigns priority to Pods for scheduling and eviction. High-priority Pods preempt lower-priority
Pods if the cluster is resource-constrained.

          apiVersion: scheduling.k8s.io/v1  Page 46Poafg2e7446 of 274
          kind: PriorityClass
          value: 1000000
          globalDefault: false

description: "Critical production workloads"
```

<sub>Source: devops interview</sub>

## 611. Your Kubernetes cluster nodes are running at 90% memory. What do you do?

```text
Immediate: 1) kubectl top pods --sort-by=memory — find memory hogs. 2) Check for

OOMKilled pods. 3) Scale up node group. Long-term: 4) Set proper resource requests/limits. 5)

Run VPA to get recommendations. 6) Enable Cluster Autoscaler. 7) Optimize application memory

usage.                                                         a
```

<sub>Source: devops interview</sub>

## 612. What is a service mesh?

```text
An infrastructure layer managing service-to-service communication. Provides: automatic mTLS,
traffic splitting, retries, circuit breaking, distributed tracing, and traffic metrics — all without
application code changes.

                                  a
```

<sub>Source: devops interview; devops over all/1785088617045</sub>

## 613. What is iptables vs ipvs in Kubernetes?

```text
a Both are kube-proxy modes for implementing Service load balancing. iptables (default):

sequential rule matching, slower at scale. ipvs (kernel-level): hash table lookups, O(1)

Verm performance, better for clusters with thousands of services.
```

<sub>Source: devops interview</sub>

## 614. What is the Kubernetes API rate limiting?

```text
The API server limits requests to prevent overload. kubectl uses exponential backoff when rate-
limited. In CI/CD pipelines with many parallel kubectl calls, rate limiting can cause intermittent
failures.
```

<sub>Source: devops interview</sub>

## 615. What is kube-bench?

```text
A Go tool that checks whether Kubernetes is deployed according to the CIS (Center for Internet
Security) Kubernetes Benchmark. Checks API server settings, etcd configuration, kubelet security,
and more.
```

<sub>Source: devops interview</sub>

## 616. What is gitleaks?

```text
An open-source secret scanner for Git repositories. Run as a pre-commit hook or in CI pipelines.

gitleaks detect --source . --verbose
gitleaks protect --staged # Scan staged changes before commit
```

<sub>Source: devops interview</sub>

## 617. What is a Helm values file?

```text
A YAML file containing configuration overrides for a Helm chart. Allows customizing the same
chart for different environments.

helm upgrade myapp ./chart -f values-prod.yaml --set image.tag=v1.2
```

<sub>Source: devops interview</sub>

## 618. What is the Kubernetes Lease object?

```text
Used by control plane components for leader election and node heartbeats. Each node updates
its Lease object every 10 seconds; if a node doesn't update for 40 seconds, it's considered
NotReady.
```

<sub>Source: devops interview</sub>

## 619. What is KEDA (Kubernetes Event-Driven Autoscaling)?

```text
An autoscaler that scales Pods based on external event sources — SQS queue depth, Kafka
consumer lag, HTTP request rate, Redis list length. More flexible than HPA for event-driven
workloads.
```

<sub>Source: devops interview</sub>

## 620. What is Istio?

```text
A service mesh that adds traffic management, mutual TLS (mTLS), observability, and security
policies to microservices without code changes. Uses Envoy proxy sidecars injected into each
Pod.
```

<sub>Source: devops interview</sub>

## 621. What is kubectl rollout history?

```text
Shows the revision history of a Deployment.

kubectl rollout history deployment/my-app -n production
kubectl rollout history deployment/my-app --revision=3 # Show specific
revision details
```

<sub>Source: devops interview</sub>

## 622. What is network segmentation in Kubernetes?

```text
Using NetworkPolicies to isolate workloads — frontend pods can only talk to API pods, API pods
can only talk to database pods, no direct frontend-to-database communication.
```

<sub>Source: devops interview</sub>

## 623. What is pod topology awareness?

```text
Using affinity/anti-affinity rules and topology spread constraints to ensure Pods are distributed
across failure domains (availability zones, racks) for high availability.
```

<sub>Source: devops interview</sub>

## 624. What is kubectl cordon?

```text
Marks a node as unschedulable — no new Pods will be scheduled on it, but existing Pods
continue running. Used before maintenance. kubectl uncordon restores scheduling.
```

<sub>Source: devops interview</sub>

## 625. What are Node Affinity and Pod Affinity?

```text
Node Affinity: attracts Pods to nodes with specific labels. Pod Affinity: co-locates Pods. Pod Anti-
Affinity: spreads Pods across nodes/zones for high availability.
```

<sub>Source: devops interview</sub>

## 626. What is AWS EKS managed node groups?

```text
EC2 instances managed by EKS for running Kubernetes worker nodes. AWS handles provisioning,
updating, and draining nodes. Supports On-Demand and Spot instances.
```

<sub>Source: devops interview</sub>

## 627. What is kubectl top?

```text
Displays CPU and memory usage for nodes or Pods. Requires metrics-server to be installed.

kubectl top nodes
kubectl top pods -n production --sort-by=memory
```

<sub>Source: devops interview</sub>

## 628. How do you configure Jenkins to use dynamic Kubernetes agents?

```text
Install the Kubernetes plugin. Configure the cloud in Manage Jenkins → Clouds. Define pod
templates in the Jenkinsfile using the kubernetes {} agent block.
```

<sub>Source: devops interview</sub>

## 629. What is Kubernetes node pressure eviction?

```text
When a node runs low on resources (memory, disk, PIDs), the kubelet evicts Pods to reclaim
resources, starting with BestEffort QoS class Pods.
```

<sub>Source: devops interview</sub>

## 630. What is pod overhead?

```text
Resources consumed by the Pod sandbox (not the containers). Defined in RuntimeClass for
specific container runtimes like Kata Containers.
```

<sub>Source: devops interview</sub>

## 631. What is a Kubernetes Service of type ExternalName?

```text
Maps a Service to an external DNS name. Acts as a CNAME alias.

spec:
   type: ExternalName
   externalName: my.database.company.com
```

<sub>Source: devops interview</sub>

## 632. What is the difference between kubectl apply and kubectl create?

```text
kubectl create fails if the resource already exists. kubectl apply creates or updates —
idempotent. Always use apply in pipelines.
```

<sub>Source: devops interview</sub>

## 633. What is Kubernetes Pod preemption?

```text
When a high-priority Pod cannot be scheduled due to insufficient resources, the scheduler evicts
lower-priority Pods to make room.
```

<sub>Source: devops interview</sub>

## 634. What is kube-hunter?

```text
A penetration testing tool for Kubernetes. Actively probes the cluster for exploitable
vulnerabilities and misconfigurations.
```

<sub>Source: devops interview</sub>

## 635. What is the Kubernetes watch with --watch-only flag?

```text
kubectl get pods -w starts watching after showing current state. --watch-only skips the initial
list and only shows changes.
```

<sub>Source: devops interview</sub>

## 636. What happens when a Pod crashes?

```text
Kubernetes's kubelet detects the crash and restarts the container based on the Pod's restartPolicy
(Always, OnFailure, Never). If the Pod keeps crashing, it enters CrashLoopBackOff — Kubernetes adds
exponential backoff between restarts (10s, 20s, 40s... up to 5 min). A Deployment controller ensures the
desired number of healthy replicas is maintained — it will create new Pods on other nodes if needed. Use
'kubectl describe pod' and 'kubectl logs --previous' to diagnose.
```

<sub>Source: devops interview1</sub>

## 637. How do you handle rollback in Kubernetes?

```text
o Use kubectl rollout undo to revert to the previous deployment.
```

<sub>Source: devops over all/1785088617045</sub>

## 638. Describe pod: kubectl describe pod <pod> (look for OOMKilled,

```text
CrashLoopBackOff)
 3. Check resource limits (requests/limits) and adjust if needed.
 4. Verify health checks (livenessProbe, readinessProbe).
 5. Check for image pull errors or config errors.

Scenario 2:

You need zero downtime deployment for a microservice on AWS. How would
you achieve this?
Answer:

     Use Blue/Green deployment:
         Deploy new version (green) alongside old (blue).
         Switch ALB target group to green after testing.

     Or use Canary deployment with weighted traffic in ALB or Kubernetes.

Scenario 3:

A Jenkins pipeline fails at the build stage randomly. How do you debug?
Answer:

     Check console logs for specific errors.
     Validate Jenkinsfile syntax.
     Check if node agents have enough resources.
     Run mvn clean package locally (if Maven build).

     If random: suspect network issues or cache problems.

Scenario 4:

Your AWS EC2 instances are getting high CPU usage during traffic spikes. What
is your solution?
Answer:

     Enable Auto Scaling Group with CPU-based scaling policy.
     Attach Application Load Balancer to distribute traffic.
     Optimize app code and enable caching (Redis/CloudFront).

Scenario 5:

How would you migrate an on-prem app to AWS with minimal downtime?
Answer:

     Use AWS Database Migration Service (DMS) for DB migration.
     Sync files using AWS DataSync.
     Deploy app to ECS/EKS or EC2 in parallel.
     Use Route 53 failover routing for final cutover.

Scenario 6:

Your CI pipeline takes 30 minutes to run tests. How can you optimize it?
Answer:

     Use parallel test execution.
     Cache dependencies (Maven, npm).
     Use Docker images with pre-installed dependencies.
     Shift left by running unit tests before integration tests.

Scenario 7:

You find that a secret key is accidentally committed to Git. What do you do?
Answer:

     Immediately revoke the key.
     Rotate credentials in IAM.
     Remove key from Git history using git filter-branch or BFG Repo Cleaner.
     Implement pre-commit hooks and use secret scanning tools (e.g.,
     TruffleHog).

Scenario 8:

One microservice is slow; others are fine. How do you identify the bottleneck?
Answer:

     Enable distributed tracing (AWS X-Ray, Jaeger).
     Check service-level metrics (CPU, memory, response time).
     Analyze database queries or external API latency.

Scenario 9:

You need to deploy an app across multiple AWS regions for disaster recovery.
How?
Answer:

     Deploy in multiple regions with Route 53 latency-based routing.
     Sync data using S3 Cross-Region Replication or RDS Multi-Region.
     Use Global DynamoDB tables for NoSQL.

Scenario 10:

You see a Kubernetes pod stuck in Pending state. What do you check?
Answer:

     Check node capacity: kubectl describe node.
     Check taints and tolerations.
     Check storage class for persistent volumes.
     Check network policies.

Scenario 11:

Your Docker container keeps growing in size after each build. Why?
Answer:

     Layers are not being cleaned up.
     Use docker system prune.
     Optimize Dockerfile (combine RUN commands, use multi-stage builds).

Scenario 12:

Your deployment failed because of a Terraform state file corruption. What
now?
Answer:

     Use remote backend (S3 + DynamoDB lock) for state.
     Restore from backup (Terraform Cloud or versioned S3 bucket).
     If needed, run terraform refresh to rebuild state from infrastructure.

Scenario 13:

You need to roll back a failed deployment in Kubernetes. How?
Answer:

     Use kubectl rollout undo deployment <name>.
     If rollback is disabled, apply the previous manifest.

Scenario 14:

You need to monitor logs for all microservices in Kubernetes. How do you
centralize logging?
Answer:

     Use ELK Stack or Fluentd + Elasticsearch + Kibana.
     Alternative: Loki + Grafana for cost-effective logging.

Scenario 15:

Your team needs secrets management across multiple environments. How do
you handle it?
Answer:

     Use HashiCorp Vault, AWS Secrets Manager, or Kubernetes Secrets (with
     encryption).

Scenario 16:

How do you implement Canary deployment in Kubernetes?
Answer:

     Use two deployments with different labels.
     Service splits traffic using Istio or NGINX Ingress annotations.

Scenario 17:

Your Jenkins master crashed. How do you recover?
Answer:

     Restore from backup of Jenkins home directory.
     Use Jenkins Configuration as Code (JCasC) for reproducibility.
     For HA: run Jenkins on Kubernetes with persistent storage.

Scenario 18:

You find multiple failed login attempts in AWS CloudTrail. What do you do?
Answer:

     Enable MFA for all users.
     Rotate credentials.
     Use AWS GuardDuty to detect suspicious activity.

Scenario 19:

Your build artifacts need to be shared across multiple pipelines. How do you
store them?
Answer:

     Use artifact repository like Nexus, Artifactory, or S3 bucket with lifecycle
     policies.

Scenario 20:

You have 100+ servers to configure. How do you automate this?
Answer:

     Use Ansible playbooks or Terraform + Ansible combo.
     Store configs in Git for version control.

✅ General + Scenarios section complete.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 639. How do you handle cultural change when adopting DevOps?

```text
Promote collaboration across teams.
     Introduce automation gradually.
     Train teams in CI/CD, IaC, Cloud.
     Use metrics to show success.

✅ General DevOps Methodologies section complete.

✅ SECTION 10: Scenario-Based DevOps Questions (20 Scenarios)

     How would you deploy a microservices app on AWS with zero downtime?
     (Answer: Blue/Green or Canary deployment using ALB + ECS/EKS).
     How would you troubleshoot slow response in a Kubernetes app?
     (Check pod logs, resource limits, HPA, network policies).

Scenario 1:

Your production application is running on Kubernetes. Suddenly, some pods
keep restarting. How do you troubleshoot?
Answer:

 1. Check logs: kubectl logs <pod>
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 640. What is Docker Swarm and how does it compare to Kubernetes?

```text
Docker Swarm: Native clustering tool for Docker.
Easier setup than Kubernetes, but less feature-rich.
Kubernetes is the industry standard now.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 641. How does Kubernetes manage networking?

```text
Flat network model: Every pod gets a unique IP.
Uses CNI plugins like Flannel, Calico, Weave for networking.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 642. How do you troubleshoot a failing pod?

```text
Check logs: kubectl logs pod-name.
Describe pod: kubectl describe pod pod-name.
Events: kubectl get events.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 643. Helm Cheat

```text
1. System Administration & Scripting
Linux commands
1. File Management
● ls - List directory contents. ● cd - Change directory. ● pwd - Print working directory. ● cp - Copy files or directories. ● mv - Move or rename files or directories. ● rm - Remove files or directories. ● touch - Create a new empty file. ● mkdir - Create a new directory. ● rmdir - Remove an empty directory. ● cat - Concatenate and display file contents. ● head - Display the first few lines of a file. ● tail - Display the last few lines of a file. ● chmod - Change file permissions. ● chown - Change file ownership. ● find - Search for files in a directory hierarchy. ● locate - Find files by name. ● grep - Search text using patterns. ● diff - Compare two files line by line. ● tar - Archive files. ● zip/unzip - Compress and extract files.

● scp - Securely copy files over SSH.

● ls: List files and directories. ls -l # Long listing with details

● cd: Change directory. cd /home/swapna # Move to /home/swapna directory

● pwd: Show current directory. pwd

● cp: Copy files. cp file1.txt /tmp # Copy file1.txt to /tmp directory

● mv: Move or rename files.

mv oldname.txt newname.txt # Rename file

mv file1.txt /tmp

# Move to /tmp directory

● rm: Remove files or directories.

rm file1.txt

# Remove a file

rm -rf /tmp/old_directory # Remove directory and contents

● mkdir: Create directories. mkdir new_folder # Create a directory called new_folder

● cat: Display file contents.

cat file.txt
2. System Information and Monitoring
● top - Display running processes and system usage. ● htop - Interactive process viewer. ● ps - Display current processes. ● df - Show disk space usage. ● du - Show directory space usage. ● free - Show memory usage. ● uptime - Show system uptime. ● uname - Show system information. ● whoami - Display the current logged-in user. ● lsof - List open files and associated processes. ● vmstat - Report virtual memory statistics. ● iostat - Report I/O statistics. ● netstat - Display network connections and routing tables. ● ifconfig - Display or configure a network interface. ● ping - Check network connectivity. ● traceroute - Track the route packets take to a destination.
● top: View running processes.
top
● df: Show disk usage.
df -h # Human-readable format
● free: Display memory usage.
free -m # Show memory in MB
● uptime: Check system uptime.
uptime

3. Package Management (Ubuntu/Debian)
● apt-get update - Update package lists. ● apt-get upgrade - Upgrade all packages. ● apt-get install - Install packages. ● apt-get remove - Remove packages. ● dpkg - Install, remove, and manage individual Debian packages. ● apt-get: Install, remove, or update packages.
sudo apt-get update # Update package lists
sudo apt-get install nginx # Install NGINX
4. User and Permission Management
● useradd - Add a new user. ● userdel - Delete a user. ● usermod - Modify a user. ● passwd - Change user password. ● groupadd - Create a new group. ● groupdel - Delete a group. ● groups - Show groups of a user. ● su - Switch user. ● sudo - Execute a command as another user, usually root.
● useradd: Add a new user.
sudo useradd -m newuser # Create a new user with a home directory
● chmod: Change file permissions.
chmod 755 script.sh # Set permissions for owner and others
● chown: Change file owner.
sudo chown newuser file.txt # Change ownership to newuser

5. Networking
● curl - Transfer data from or to a server. ● wget - Download files from the internet. ● ssh - Secure shell to a remote server. ● telnet - Connect to a remote machine. ● nslookup - Query DNS records. ● dig - DNS lookup utility. ● iptables - Configure firewall rules. ● firewalld - Firewall management (CentOS/RHEL). ● hostname - Show or set the system hostname. ● ping: Check connectivity to a host.
ping google.com
● curl: Send HTTP requests.
curl https://example.com
● ifconfig: View network interfaces.
ifconfig
6. Process Management
● kill - Send a signal to a process. ● killall - Kill processes by name. ● pkill - Kill processes by pattern matching. ● bg - Move a job to the background. ● fg - Bring a job to the foreground. ● jobs - List background jobs.

● ps: Show running processes.
ps aux | grep nginx # List processes related to nginx
● kill: Terminate a process by PID.
kill 1234 # Kill process with PID 1234
● pkill: Kill processes by name.
pkill nginx # Kill all nginx processes
7. Disk Management
● fdisk - Partition a disk. ● mkfs - Make a filesystem. ● mount - Mount a filesystem. ● umount - Unmount a filesystem. ● lsblk - List block devices. ● blkid - Print block device attributes. ● fdisk: Manage disk partitions.
sudo fdisk -l # List disk partitions
● mount: Mount a filesystem.
sudo mount /dev/sdb1 /mnt # Mount device sdb1 to /mnt
8. Text Processing
● awk - Pattern scanning and processing. ● sed - Stream editor for modifying text. ● sort - Sort lines of text files. ● uniq - Report or omit repeated lines. ● cut - Remove sections from each line of files. ● wc - Word, line, character count. ● tr - Translate or delete characters. ● nl - Number lines of files.

● grep: Search text. grep "error" /var/log/syslog # Search for "error" in syslog
● awk: Process text with patterns. awk '{print $1}' file.txt # Print the first column of each line
● sed: Edit text in streams. sed 's/old/new/g' file.txt # Replace "old" with "new"
9. Logging and Auditing ● dmesg - Print or control kernel ring buffer. ● journalctl - Query the systemd journal. ● logger - Add entries to the system log. ● last - Show listing of last logged-in users. ● history - Show command history. ● tail -f - Monitor logs in real time.
● tail: View end of file in real time. tail -f /var/log/nginx/access.log # Follow NGINX access log
● journalctl: View system logs. sudo journalctl -u nginx # Logs for NGINX service
10. Archiving and Backup

● tar - Archive files. ● rsync - Synchronize files and directories. ● tar: Archive files.

tar -cvf archive.tar /path/to/files # Create an archive

tar -xvf archive.tar

# Extract an archive

● rsync: Sync files and directories.

rsync -avz /source /destination # Sync with compression and archive mode

11. Shell Scripting
● echo - Display message or text. ● read - Read input from the user. ● export - Set environment variables. ● alias - Create shortcuts for commands. ● sh, - Execute shell scripts. ● echo: Display text.
echo "Hello, DevOps!" # Print message
● export: Set environment variables.
export PATH=$PATH:/new/path # Add to PATH variable

12. System Configuration and Management
● crontab - Schedule periodic tasks. ● systemctl - Control the systemd system and service manager. ● service - Start, stop, or restart services. ● timedatectl - Query and change the system clock. ● reboot - Restart the system. ● shutdown - Power off the system.

● crontab: Schedule tasks. crontab -e # Edit the crontab file # Example entry: 0 2 * * * /path/to/backup.sh
● systemctl: Control services. sudo systemctl restart nginx # Restart NGINX
13. Containerization & Virtualization ● docker - Manage Docker containers. ● kubectl - Manage Kubernetes clusters. ● docker: Manage Docker containers. docker ps # List running containers docker run -d -p 8080:80 nginx # Run NGINX container
● kubectl: Manage Kubernetes clusters. kubectl get pods # List all pods kubectl apply -f deployment.yaml # Deploy configuration
14. Git Version Control ● git status - Show the status of changes. ● git add - Add files to staging. ● git commit - Commit changes. ● git push - Push changes to a remote repository. ● git pull - Pull changes from a remote repository. ● git clone - Clone a repository.
 git commit -m "<message>" - Commit changes with a descriptive message.

 git push <remote> <branch> - Push changes to a remote repository.  git pull <remote> <branch> - Pull changes from a remote repository.  git clone <repository> - Clone a repository.  git remote - Manage set of tracked repositories.
● git remote -v - Show URLs of remote repositories. ● git remote add <name> <url> - Add a new remote repository. ● git remote remove <name> - Remove a remote repository by name. ● git remote rename <old-name> <new-name> - Rename a remote repository.
15. Others ● env - Display environment variables. ● date - Show or set the system date and time. ● alias - Create command shortcuts. ● source - Execute commands from a file in the current shell. ● sleep - Pause for a specified amount of time.
16. Network Troubleshooting and Analysis ● traceroute: Track packet route. traceroute google.com # Show hops to google.com ● netstat: View network connections, routing tables, and more. netstat -tuln # Show active listening ports with protocol info ● ss: Display socket statistics (modern alternative to netstat).
ss -tuln # Show active listening ports ● iptables: Manage firewall rules.

sudo iptables -L # List current iptables rules
17. Advanced File Management ● find: Search files by various criteria. find /var -name "*.log" # Find all .log files under /var find /home -type d -name "test" # Find directories named "test" ● locate: Quickly find files by name. locate apache2.conf # Locate apache2 configuration file
18. File Content and Manipulation ● split: Split files into parts. split -l 500 largefile.txt smallfile # Split file into 500-line chunks
● sort: Sort lines in files.sort file.txt # Sort lines alphabetically sort -n numbers.txt # Sort numerically
● uniq: Remove duplicates from sorted files. sort file.txt | uniq # Remove duplicate lines
19. Advanced Shell Operations ● xargs: Build and execute commands from standard input. find . -name "*.txt" | xargs rm # Delete all .txt files

● tee: Read from standard input and write to standard output and files. echo "new data" | tee file.txt # Write output to file and terminal
20. Performance Analysis ● iostat: Display CPU and I/O statistics. iostat -d 2 # Show disk I/O stats every 2 seconds
● vmstat: Report virtual memory stats. vmstat 1 5 # Display 5 samples at 1-second intervals
● sar: Collect and report system activity information. sar -u 5 5 # Report CPU usage every 5 seconds
21. Disk and File System Analysis ● lsblk: List block devices. lsblk -f # Show filesystems and partitions ● blkid: Display block device attributes. sudo blkid # Show UUIDs for devices ● ncdu: Disk usage analyzer with a TUI. ncdu / # Analyze root directory space usage
22. File Compression and Decompression ● gzip: Compress files. gzip largefile.txt # Compress file with .gz extension

● gunzip: Decompress .gz files. gunzip largefile.txt.gz # Decompress file
● bzip2: Compress files with higher compression than gzip. bzip2 largefile.txt # Compress file with .bz2 extension
23. Environment Variables and Shell Management ● env: Display all environment variables. env ● set: Set or display shell options and variables. set | grep PATH # Show the PATH variable ● unset: Remove an environment variable. unset VAR_NAME # Remove a specific environment variable
24. Networking Utilities ● arp: Show or modify the IP-to-MAC address mappings. arp -a # Display all IP-MAC mappings ● nc (netcat): Network tool for debugging and investigation. nc -zv example.com 80 # Test if a specific port is open ● nmap: Network scanner to discover hosts and services. nmap -sP 192.168.1.0/24 # Scan all hosts on a subnet

25. System Security and Permissions ● umask: Set default permissions for new files. umask 022 # Set default permissions to 755 for new files
● chmod: Change file or directory permissions. chmod 700 file.txt # Owner only read, write, execute
● chattr: Change file attributes. sudo chattr +i file.txt # Make file immutable
● lsattr: List file attributes. lsattr file.txt # Show attributes for a file
26. Container and Kubernetes Management ● docker-compose: Manage multi-container Docker applications. docker-compose up -d # Start containers in detached mode
● minikube: Run a local Kubernetes cluster. minikube start # Start minikube cluster
● helm: Kubernetes package manager. helm install myapp ./myapp-chart # Install Helm chart for an app
27. Advanced Git Ope
...
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 644. Storage Cheat Sheet

```text
1. Storage Types in DevOps ✔ Block Storage – Used for databases, VMs, containers (e.g., EBS, Cinder) ✔ File Storage – Used for shared access & persistence (e.g., NFS, EFS) ✔ Object Storage – Used for backups, logs, and media (e.g., S3, MinIO)
2. Linux Storage Commands Disk Management List disks & partitions:  lsblk fdisk -l df -h # Show disk usage

Check disk space usage: du -sh /path/to/directory
Mount & unmount a disk: mount /dev/sdb1 /mnt umount /mnt
Filesystem Operations Format a disk: mkfs.ext4 /dev/sdb1 Check filesystem usage: df -Th Check disk health: smartctl -a /dev/sdb
3. Cloud Storage Commands AWS S3 List buckets: aws s3 ls Upload a file: aws s3 cp file.txt s3://mybucket/ Download a file: aws s3 cp s3://mybucket/file.txt .

Sync directories: aws s3 sync /local/path s3://mybucket/
Azure Blob Storage List storage accounts: az storage account list Upload a file: az storage blob upload --container-name mycontainer --file file.txt --name file.txt Download a file: az storage blob download --container-name mycontainer --name file.txt --file file.txt
Google Cloud Storage (GCS) List buckets: gsutil ls Upload a file: gsutil cp file.txt gs://mybucket/ Download a file: gsutil cp gs://mybucket/file.txt .
4. Persistent Storage for Kubernetes PV & PVC (Persistent Volumes & Claims)

Create a Persistent Volume (PV): yaml  apiVersion: v1 kind: PersistentVolume metadata: name: my-pv spec: capacity:
storage: 10Gi accessModes: - ReadWriteOnce persistentVolumeReclaimPolicy: Retain hostPath: path: "/mnt/data"
Create a Persistent Volume Claim (PVC): yaml  apiVersion: v1 kind: PersistentVolumeClaim metadata: name: my-pvc spec:

accessModes: - ReadWriteOnce resources: requests: storage: 5Gi
Mounting Storage in a Pod yaml apiVersion: v1 kind: Pod metadata: name: storage-pod spec: containers:
- name: app image: nginx volumeMounts: - mountPath: "/usr/share/nginx/html"
name: storage-volume volumes: - name: storage-volume

persistentVolumeClaim: claimName: my-pvc
5. DevOps Storage Automation with Terraform AWS S3 Bucket Creation with Terraform provider "aws" { region = "us-east-1" }
resource "aws_s3_bucket" "devops_bucket" { bucket = "devops-backup-bucket" acl = "private" }
output "bucket_name" { value = aws_s3_bucket.devops_bucket.id }
Azure Storage Account with Terraform provider "azurerm" {

features {} }

resource "azurerm_storage_account" "example" {

name

= "devopsstorageacc"

resource_group_name = "devops-rg"

location

= "East US"

account_tier

= "Standard"

account_replication_type = "LRS"

}

6. Storage Monitoring & Backup
Linux Storage Monitoring
Monitor disk usage in real-time: iotop
Check disk performance: iostat -x 1
Backup Strategies
✔ Full Backup: Copies all data ✔ Incremental Backup: Backs up only changed files ✔ Snapshot Backup: Captures a point-in-time copy
Linux Backup Using rsync

rsync -av --delete /source/ /backup/
AWS S3 Backup aws s3 sync /data s3://backup-bucket/
Azure Blob Storage Backup az storage blob upload-batch --destination mycontainer --source /data
7. CI/CD Storage in DevOps ✔ Artifacts Storage:
● Nexus, Artifactory, Docker Hub, Amazon ECR ● Store and manage binaries, containers, and packages. ✔ Logging Storage: ● Elasticsearch, Loki, Splunk, AWS CloudWatch, Azure Monitor ● Collect and analyze logs for troubleshooting. ✔ State Management in Infrastructure-as-Code: ● Terraform State Files (S3, Azure Blob, GCS) ● Store Terraform state files remotely for collaboration.
8. Best Practices for DevOps Storage ✔ Use object storage (S3, MinIO, GCS) for logs and backups. ✔ Automate storage provisioning using Terraform or Ansible. ✔ Implement encryption (AES-256, KMS, Secrets Manager) for security.

✔ Optimize performance with data compression & caching (Redis, CDN). ✔ Regularly monitor storage with Prometheus, Grafana, CloudWatch.
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 645. DevOps Productivity & Utilities

```text
Small but powerful helpers — aliases, YAML tools, and shortcuts that save
hours in daily work.

Command                              Description

alias k=kubectl                      Shorten kubectl

kubectl get pods -o wide             Wide output

yq e '.spec.template' file.yaml      Parse YAML

jq . file.json                       Parse JSON

watch kubectl get pods               Watch pods live

grep "ERROR" app.log                 Filter logs

find . -name "*.yaml"                Find YAML files

curl -I http://app                   Test endpoint

dig example.com                      DNS lookup

nc -zv host port                     Check TCP connectivity

Quick Reference (One Pager)

Category Command                     Description
                                     List files
Linux           ls -l                Follow logs
                                     Clone repo
                tail -f file         Commit

Git             git clone <url>

                git commit -m "msg"

Category Command               Description

       git push origin main    Push changes

Docker docker run -d -p 8080:80 nginx Run container

       docker ps               Running containers

       docker logs -f <id>     Follow logs

K8s    kubectl get pods        List pods

       kubectl logs -f <pod>   Stream logs

       kubectl apply -f deploy.yaml Deploy YAML

CI/CD  jenkins-cli build job   Trigger Jenkins job

       gh workflow run         Trigger GitHub Actions

Cloud  aws s3 ls               List buckets

       az aks get-credentials  Connect to AKS

       gcloud compute instances list GCP instances

Monitoring kubectl top pod     Pod usage

       docker stats            Container usage

Security trivy image <img>     Scan image

       gitleaks detect         Find secrets

IaC    terraform apply         Apply infra

       ansible-playbook play.yml Run playbook

Conclusion

DevOps brings together code, infrastructure, automation, and monitoring into
a unified practice. This cheat sheet summarized the 100+ most used
commands across Linux, Git, Docker, Kubernetes, CI/CD, Cloud, Monitoring,
Security, and IaC.

The Quick Reference Table helps with daily lookups, while the full guide
provides context and best practices. With these essentials, you can build,
deploy, monitor, and secure applications across any environment.
DevOps is not just about tools — it’s about speed, reliability, and confidence.
Master these commands, and you’ll master the daily workflow of a DevOps
engineer.
```

<sub>Source: devops over all/DevOps Cheat Sheet </sub>

## 646. Kubernetes (Orchestration)

```text
Kubernetes manages containers at scale. These commands are daily bread for
DevOps engineers.

Command                                   Description

kubectl get nodes                         List cluster nodes

kubectl get pods                          List pods

kubectl describe pod <pod>                Pod details

kubectl logs -f <pod>                     Stream pod logs

kubectl exec -it <pod> -- bash            Exec into pod

kubectl apply -f deploy.yaml              Apply manifest

kubectl delete pod <pod>                  Delete pod

kubectl get svc                           List services

kubectl scale deployment web --           Scale app
replicas=3

kubectl rollout undo deployment/web Rollback
```

<sub>Source: devops over all/DevOps Cheat Sheet </sub>

## 647. Helm

```text
1.System Administration & Scripting

  Linux commands

  1. File Management

      ● ls - List directory contents.
      ● cd - Change directory.
      ● pwd - Print working directory.
      ● cp - Copy files or directories.
      ● mv - Move or rename files or directories.
      ● rm - Remove files or directories.
      ● touch - Create a new empty file.
      ● mkdir - Create a new directory.
      ● rmdir - Remove an empty directory.
      ● cat - Concatenate and display file contents.
      ● head - Display the first few lines of a file.
      ● tail - Display the last few lines of a file.
      ● chmod - Change file permissions.
      ● chown - Change file ownership.
      ● find - Search for files in a directory hierarchy.
      ● locate - Find files by name.
      ● grep - Search text using patterns.
      ● diff - Compare two files line by line.
      ● tar - Archive files.
      ● zip/unzip - Compress and extract files.

● scp - Securely copy files over SSH.

● ls: List files and directories.
   ls -l # Long listing with details

● cd: Change directory.
   cd /home/swapna # Move to /home/swapna directory

● pwd: Show current directory.
   pwd

● cp: Copy files.
   cp file1.txt /tmp # Copy file1.txt to /tmp directory

● mv: Move or rename files.

mv oldname.txt newname.txt # Rename file

mv file1.txt /tmp  # Move to /tmp directory

● rm: Remove files or directories.

rm file1.txt       # Remove a file

rm -rf /tmp/old_directory # Remove directory and contents

● mkdir: Create directories.
   mkdir new_folder # Create a directory called new_folder

● cat: Display file contents.

       cat file.txt

2. System Information and Monitoring

   ● top - Display running processes and system usage.
   ● htop - Interactive process viewer.
   ● ps - Display current processes.
   ● df - Show disk space usage.
   ● du - Show directory space usage.
   ● free - Show memory usage.
   ● uptime - Show system uptime.
   ● uname - Show system information.
   ● whoami - Display the current logged-in user.
   ● lsof - List open files and associated processes.
   ● vmstat - Report virtual memory statistics.
   ● iostat - Report I/O statistics.
   ● netstat - Display network connections and routing tables.
   ● ifconfig - Display or configure a network interface.
   ● ping - Check network connectivity.
   ● traceroute - Track the route packets take to a destination.

   ● top: View running processes.

       top

   ● df: Show disk usage.

       df -h # Human-readable format

   ● free: Display memory usage.

       free -m # Show memory in MB

   ● uptime: Check system uptime.

       uptime

3. Package Management (Ubuntu/Debian)

   ● apt-get update - Update package lists.
   ● apt-get upgrade - Upgrade all packages.
   ● apt-get install - Install packages.
   ● apt-get remove - Remove packages.
   ● dpkg - Install, remove, and manage individual Debian packages.
   ● apt-get: Install, remove, or update packages.

       sudo apt-get update # Update package lists

       sudo apt-get install nginx # Install NGINX

4. User and Permission Management

   ● useradd - Add a new user.
   ● userdel - Delete a user.
   ● usermod - Modify a user.
   ● passwd - Change user password.
   ● groupadd - Create a new group.
   ● groupdel - Delete a group.
   ● groups - Show groups of a user.
   ● su - Switch user.
   ● sudo - Execute a command as another user, usually root.

   ● useradd: Add a new user.

       sudo useradd -m newuser # Create a new user with a home directory

   ● chmod: Change file permissions.

       chmod 755 script.sh # Set permissions for owner and others

   ● chown: Change file owner.

       sudo chown newuser file.txt # Change ownership to newuser

5. Networking

   ● curl - Transfer data from or to a server.
   ● wget - Download files from the internet.
   ● ssh - Secure shell to a remote server.
   ● telnet - Connect to a remote machine.
   ● nslookup - Query DNS records.
   ● dig - DNS lookup utility.
   ● iptables - Configure firewall rules.
   ● firewalld - Firewall management (CentOS/RHEL).
   ● hostname - Show or set the system hostname.
   ● ping: Check connectivity to a host.

       ping google.com

   ● curl: Send HTTP requests.

       curl https://example.com

   ● ifconfig: View network interfaces.

       ifconfig

6. Process Management

   ● kill - Send a signal to a process.
   ● killall - Kill processes by name.
   ● pkill - Kill processes by pattern matching.
   ● bg - Move a job to the background.
   ● fg - Bring a job to the foreground.
   ● jobs - List background jobs.

   ● ps: Show running processes.

       ps aux | grep nginx # List processes related to nginx

   ● kill: Terminate a process by PID.

       kill 1234 # Kill process with PID 1234

   ● pkill: Kill processes by name.

       pkill nginx # Kill all nginx processes

7. Disk Management

   ● fdisk - Partition a disk.
   ● mkfs - Make a filesystem.
   ● mount - Mount a filesystem.
   ● umount - Unmount a filesystem.
   ● lsblk - List block devices.
   ● blkid - Print block device attributes.
   ● fdisk: Manage disk partitions.

       sudo fdisk -l # List disk partitions

   ● mount: Mount a filesystem.

       sudo mount /dev/sdb1 /mnt # Mount device sdb1 to /mnt

8. Text Processing

   ● awk - Pattern scanning and processing.
   ● sed - Stream editor for modifying text.
   ● sort - Sort lines of text files.
   ● uniq - Report or omit repeated lines.
   ● cut - Remove sections from each line of files.
   ● wc - Word, line, character count.
   ● tr - Translate or delete characters.
   ● nl - Number lines of files.

   ● grep: Search text.

       grep "error" /var/log/syslog # Search for "error" in syslog

● awk: Process text with patterns.
   awk '{print $1}' file.txt # Print the first column of each line

● sed: Edit text in streams.
   sed 's/old/new/g' file.txt # Replace "old" with "new"

9. Logging and Auditing

   ● dmesg - Print or control kernel ring buffer.
   ● journalctl - Query the systemd journal.
   ● logger - Add entries to the system log.
   ● last - Show listing of last logged-in users.
   ● history - Show command history.
   ● tail -f - Monitor logs in real time.

   ● tail: View end of file in real time.

       tail -f /var/log/nginx/access.log # Follow NGINX access log

   ● journalctl: View system logs.

       sudo journalctl -u nginx # Logs for NGINX service

10. Archiving and Backup

● tar - Archive files.
● rsync - Synchronize files and directories.
● tar: Archive files.

tar -cvf archive.tar /path/to/files # Create an archive

tar -xvf archive.tar      # Extract an archive

● rsync: Sync files and directories.

rsync -avz /source /destination # Sync with compression and archive mode

11. Shell Scripting

   ● echo - Display message or text.
   ● read - Read input from the user.
   ● export - Set environment variables.
   ● alias - Create shortcuts for commands.
   ● sh, - Execute shell scripts.
   ● echo: Display text.

       echo "Hello, DevOps!" # Print message

   ● export: Set environment variables.

       export PATH=$PATH:/new/path # Add to PATH variable

12. System Configuration and Management

   ● crontab - Schedule periodic tasks.
   ● systemctl - Control the systemd system and service manager.
   ● service - Start, stop, or restart services.
   ● timedatectl - Query and change the system clock.
   ● reboot - Restart the system.
   ● shutdown - Power off the system.

   ● crontab: Schedule tasks.

       crontab -e # Edit the crontab file
       # Example entry: 0 2 * * * /path/to/backup.sh

   ● systemctl: Control services.

       sudo systemctl restart nginx # Restart NGINX

13. Containerization & Virtualization

   ● docker - Manage Docker containers.

   ● kubectl - Manage Kubernetes clusters.
   ● docker: Manage Docker containers.

       docker ps # List running containers
       docker run -d -p 8080:80 nginx # Run NGINX container

   ● kubectl: Manage Kubernetes clusters.

       kubectl get pods # List all pods
       kubectl apply -f deployment.yaml # Deploy configuration
```

<sub>Source: 300 aws questions; devops interview; devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 648. Compare with Live

```text
○ Compare the live state of an application with the Git repository.

argocd app diff <app-name>

   2. Manual Sync
           ○ Manually sync the application state.

argocd app sync <app-name> --force

Managing Projects
Create a Project
argocd proj create <project-name> \
 --description "<description>" \
 --dest-namespace <namespace> \
 --dest-server <server-url>

List Projects
argocd proj list

Add a Git Repo to a Project
argocd proj add-repo <project-name> --repo <git-repository-url>

GitOps and Source Repositories
Add a Git Repository
argocd repo add <git-repo-url> --username <username> --password <password>
--type git
List Repositories
argocd repo list
Remove a Git Repository
argocd repo rm <git-repo-url>

Notifications and Alerts
   1. Enable Notifications
           ○ Install Argo CD Notifications to integrate with Slack, email, etc.

kubectl apply -k github.com/argoproj-labs/argocd-notifications/manifests/install

   2. Set Up Notification Settings
           ○ Configure notification settings in the Argo CD UI.

Application Health and Troubleshooting

Check Application Health
argocd app health <app-name>

   1. Check Logs
           ○ View logs for troubleshooting.

kubectl logs <pod-name> -n argocd

   2. App Rollback
           ○ Rollback to a previous revision of an application.

argocd app rollback <app-name> <revision>

Argo CD in CI/CD Pipelines
   ● Integrate with CI/CD
           ○ Add Argo CD commands in Jenkins, GitLab CI, or GitHub Actions
               pipelines to automatically deploy updates to Kubernetes based on
               changes in Git repositories.

Best Practices
   ● Declarative GitOps: Keep all manifests in Git, and let Argo CD
       automatically synchronize and deploy them.
   ● Namespaces and Projects: Use projects to group applications and limit
       resource access across environments.
   ● RBAC: Use Role-Based Access Control (RBAC) to secure Argo CD’s
       access and resource usage.

Flux CD

Introduction

Flux CD is a GitOps tool for Kubernetes that automates deployment, updates, and
rollback of applications using Git as the source of truth.

Installation
Install Flux CLI
curl -s https://fluxcd.io/install.sh | sudo

Verify Installation
flux --version

Bootstrap Flux in a Cluster
flux bootstrap github \
 --owner=<GITHUB_USER_OR_ORG> \
 --repository=<REPO_NAME> \
 --branch=main \
 --path=clusters/my-cluster \
 --personal

Key Flux CD Commands
General Commands

flux check               # Check Flux installation

flux install  # Install Flux components in a cluster

flux bootstrap github ... # Set up Flux in GitHub repository

flux version             # Show Flux CLI version

Managing Deployments     # List Git sources
flux get sources git        # List kustomizations
flux get kustomizations

flux reconcile kustomization <name> # Force sync a kustomization
flux suspend kustomization <name> # Pause updates for a kustomization
flux resume kustomization <name> # Resume updates for a kustomization

Git Repository Management
flux create source git my-app \
 --url=https://github.com/my-org/my-app \
 --branch=main \
 --interval=1m

flux create kustomization my-app \
 --source=my-app \
 --path="./deploy" \
 --prune=true \
 --interval=5m

Helm Chart Management
flux create source helm my-chart \
 --url=https://charts.bitnami.com/bitnami \
 --interval=1h

flux create helmrelease my-app \
 --source=my-chart \
 --chart=nginx \
 --values=./values. \
 --interval=5m

Monitoring and Debugging

flux logs              # View Flux logs

flux get sources helm     # List Helm sources

flux get helmreleases     # List deployed Helm releases

flux trace kustomization <name> # Trace errors in a kustomization

flux suspend source git <name> # Suspend Git syncing
flux resume source git <name> # Resume Git syncing

Uninstall Flux
flux uninstall --silent

3. Infrastructure as Code (IaC)

   ● Terraform
Terraform Installation on Ubuntu/Debian:

   1. Terraform Installation:
           ○ Official Link: Terraform Installation

Commands:
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o
/usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg]
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee
/etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

   2. AWS CLI Installation on Ubuntu:
           ○ Official Link: AWS CLI Installation

Commands:
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o
"awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

   3. Kubectl Installation on Ubuntu:
Commands:
curl -LO "https://dl.k8s.io/release/$(curl -L -s
https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

Step-by-Step Configuration Guide with AWS EC2 Instance
1. Main Terraform Configuration: main.tf:
Terraform Configuration Example:
terraform {
 required_providers {
 aws = {

    source = "hashicorp/aws"
    version = "~> 4.16"
   }
 }
 required_version = ">= 1.2.0"
}

provider "aws" {
 region = "us-west-2"
}

resource "aws_instance" "app_server" {

ami  = "ami-08d70e59c07c61a3a"

instance_type = "t2.micro"

 tags = {
   Name = var.instance_name
 }
}
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 649. Container and Kubernetes Management

```text
● docker-compose: Manage multi-container Docker applications.
    docker-compose up -d # Start containers in detached mode

● minikube: Run a local Kubernetes cluster.
    minikube start # Start minikube cluster

● helm: Kubernetes package manager.
    helm install myapp ./myapp-chart # Install Helm chart for an app
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 650. Managing Kubernetes Resources with kubectl

```text
● Using subprocess to interact with Kubernetes:
    python
    import subprocess
    # Get pods
    subprocess.run(['kubectl', 'get', 'pods'])
    # Apply a configuration
    subprocess.run(['kubectl', 'apply', '-f', 'deployment.yaml'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 651. Kubernetes Pod Scheduling

```text
Process:

      1. API Server receives request
      2. Scheduler checks resource requests and node capacity
      3. Scheduler binds Pod → Kubelet pulls image → starts container

          Tip: Mention kubectl describe pod and events when debugging pending Pods.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 652. Debugging Pods (CrashLoopBackOff / Pending)

```text
• Check logs: kubectl logs <pod> --previous
• Check describe: kubectl describe pod <pod>
• Pending → node constraints, taints, PVC

  Use kubectl get events for reason codes.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 653. ReplicaSet vs Deployment vs StatefulSet

```text
• ReplicaSet: Ensures the desired number of Pods.
• Deployment: Manages rollout and rollback.
• StatefulSet: Maintains identity and storage per Pod.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 654. Service Mesh vs Ingress

```text
• Ingress: Handles external to internal routing.
• Service Mesh: Manages service-to-service traffic (Layer 7, mTLS, telemetry).
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 655. What does the values.yaml file contain in Helm?

```text
The values.yaml file in Helm contains configurable parameters used to
customize Kubernetes deployments, such as image repository and tag,
replica count, service configuration, resource limits (CPU and memory),
and environment variables. It allows the same Helm chart to be used
across different environments like Dev, UAT, and Production without
modifying the Kubernetes manifests.

                                 EXPLANATION

This values.yaml contains:

    ● replicaCount → number of pods
    ● image → container image repository and tag
    ● service → service type and port
    ● resources → CPU and memory limits
    ● env → environment variables for the application.

YAML.VALUES CODE EXAMPLE

replicaCount: 3

image:
 repository: my-app
 tag: v1.0.0
 pullPolicy: Always

service:
 type: ClusterIP
 port: 80

resources:
 requests:
   cpu: "200m"
   memory: "256Mi"
 limits:
   cpu: "500m"
   memory: "512Mi"

env:
 APP_ENV: production
 DB_HOST: mysql-service
```

<sub>Source: devopsquestions</sub>

## 656. How do you handle environment-specific configuration in Helm charts?

```text
In Helm, different environments such as Dev, UAT, and Production are
usually differentiated using separate values files like values-dev.yaml,
values-uat.yaml, and values-prod.yaml. Each file contains
environment-specific configurations such as replica count, resource limits,
and environment variables. During deployment, the CI/CD pipeline selects
the appropriate values file and deploys the application using the Helm
command with that file.
```

<sub>Source: devopsquestions</sub>

## 657. why do you prefer helm charts over Kubernetes YAML manifests?

```text
Helm charts are preferred over plain Kubernetes YAML manifests because
Helm provides templating, reusable charts, environment-specific
configuration through values.yaml, and easier application upgrades and
rollbacks, which simplifies managing deployments across environments like
Dev, UAT, and Production.
```

<sub>Source: devopsquestions</sub>

## 658. One node suddenly fails. What happens?

```text
152.  Entire Availability Zone fails.
153.  etcd database corruption.
154.  Cluster upgrade fails halfway.
155.  Massive traffic spike.
156.  Memory leak in production Pods.
157.  Application latency suddenly doubles.
158.  DNS outages across cluster.
159.  Kubernetes control plane unavailable.
160.  1000 Pods start crashing simultaneously.

SECTION 3: TERRAFORM
```

<sub>Source: docker/Docker</sub>

## 659. How would you harden a cluster?

```text
Troubleshooting

141.  Pod stuck in Pending.
142.  CrashLoopBackOff.
143.  ImagePullBackOff.
144.  OOMKilled.
145.  ContainerCreating forever.
146.  Service not reachable.
147.  DNS not resolving.
148.  Ingress not routing traffic.
149.  Node NotReady.
150.  High API Server latency.
```

<sub>Source: docker/Docker</sub>

## 660. Describe the Pod: Use kubectl describe pod <pod_name> to check the pod's events and identify the reason for the crash.

```text
2. Check Container Logs: Use kubectl logs <pod_name> -c <container_name> to view
     the container's logs and identify any errors or exceptions.

3. Check Resource Limits: Ensure the pod has sufficient resources (CPU, memory)
     allocated. Check the pod's resource requests and limits.

4. Check Health Checks: Verify that the pod's health checks (livenessProbe and
     readinessProbe) are correctly configured and that the application is passing the health
     checks.

5. Check Configuration: Verify that the application's configuration is correct and that it is
     able to connect to any required services (e.g., database).

6. Exec into the Container (if possible): If the container is running (even briefly), use
     kubectl exec -it <pod_name> -c <container_name> -- bash to exec into the container
     and troubleshoot the issue interactively.

7. Examine Application Code: If the issue is not immediately apparent, examine the
     application code for errors or exceptions.

8. Review Kubernetes Events: Use kubectl get events to review events related to the pod
     and identify any issues with the pod's deployment.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 661. How would you implement rolling updates for a Dockerized application in a Kubernetes cluster?

```text
Expected Answer:

    1. Deployment Object: Define a Kubernetes Deployment object for the application.
    2. Image Update: Update the image field in the Deployment object with the new image

         version.

    3. Rolling Update Strategy: Kubernetes will automatically perform a rolling update by
         gradually replacing old pods with new pods, ensuring minimal downtime. The default
         strategy is RollingUpdate.

    4. Health Checks: Kubernetes uses health checks to determine if new pods are healthy
         before routing traffic to them. Configure livenessProbe and readinessProbe in your
         deployment.

    5. Rollback: If a rolling update fails, Kubernetes can automatically roll back to the previous
         version.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 662. How do you troubleshoot a "CrashLoopBackOff" error in a Kubernetes pod running a Docker container?

```text
Expected Answer:
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 663. How do you use Docker with Azure Kubernetes Service (AKS)?

```text
- Push images to Azure Container Registry (ACR)
and deploy them with Kubernetes.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 664. How do you deploy Dockerized applications in Google Kubernetes Engine (GKE)?

```text
- Build and push to Google Container Registry
(GCR) and deploy with Kubernetes.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 665. How do you set environment variables for a container in Kubernetes?

```text
- Define them in a ConfigMap or Secret.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 666. How do you run a one-off command in a running Kubernetes pod?

```text
- kubectl exec -it <pod_name> --
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 667. How do you restart a Kubernetes pod using Docker?

```text
- kubectl delete pod <pod_name>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 668. How do you view Docker logs for a Kubernetes pod?

```text
- kubectl logs <pod_name>
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 669. Explain how an application is deployed and runs inside Kubernetes?

```text
When a deployment is triggered, Kubernetes creates pods based on the
deployment configuration. The scheduler assigns pods to worker nodes
where containers run. Pods get dynamic IPs, so services provide stable
access. The control plane monitors pod health and recreates failed pods
automatically to maintain availability.

                                 EXPLANATION

When a deployment is triggered, for example through Helm or kubectl, Kubernetes
creates a Deployment object which defines the desired number of pods and container
image. The Kubernetes control plane receives this request and the scheduler decides
which worker nodes should run the pods based on available resources.
Once assigned, the worker node pulls the Docker image from the container registry and
creates pods. Each pod gets a dynamic IP address and runs the containerized
application. Since pod IPs can change if pods restart, Kubernetes Services provide a
stable endpoint to access the pods.
For internal communication, ClusterIP services are used. For external access,
LoadBalancer services are used which create a cloud load balancer. The control plane
continuously monitors pod health and if a pod fails, Kubernetes automatically recreates
it to maintain the desired state.
Configurations like environment variables are managed using ConfigMaps, while
sensitive data like passwords are stored in Secrets. This architecture ensures high
availability, scalability, and self-healing of applications.
```

<sub>Source: jenkins/1773685499226</sub>

## 670. Controller Manager

```text
Continuously monitors cluster state.
Example:
Need 3 pods
1 pod crashes → Controller creates new pod.
This is self-healing.

4. etcd
Database of Kubernetes.
Stores:

    ● cluster state
    ● configs
    ● deployments
    ● secrets
Simple idea:
etcd = Kubernetes brain memory

ii) Worker Node (Muscle) : Worker node runs applications.

Components of worker node:

1. Kubelet
Agent running on node.
Job:

    ● Talks to Control Plane
    ● Creates pods
    ● Reports health

2. Container Runtime
Run containers.
Examples:

    ● Containers
    ● Docker (older)
    ● CRI-O

3. Kube Proxy
Handles networking.
Job:
Routes traffic:
Service → Pod

                              Architecture Flow Story (very important)

Deployment request comes:
CI/CD / Helm
→ API Server
→ Scheduler selects node
→ Controller ensures pods exist
→ Kubelet creates pod
→ Container runtime runs container
→ Pod gets IP
→ Service exposes pod
→ Kube-proxy routes traffic

                                           Full picture hierarchy

Cluster

    ● Control Plane
         → API Server
         → Scheduler
         → Controller Manager
         → etcd

    ● Worker Nodes
         → Kubelet
         → Container Runtime
         → Kube Proxy
         → Pods
```

<sub>Source: all devops interview; devops over all/1785088563664; jenkins/1773685499226</sub>

## 671. Explain Liveness probe and Readiness probe in Kubernetes?

```text
Liveness and Readiness probes are health checks used by Kubernetes to
monitor container status. A Liveness probe checks whether a container is
running properly and restarts it if it fails. A Readiness probe checks
whether the application is ready to receive traffic, and if it fails, Kubernetes
removes the pod from service endpoints without restarting it.

                                          Explanation

Liveness Probe
Purpose:
Check if the container is alive.
If it fails:
→ Kubernetes restarts the container
Example use case:
Application stuck or deadlock.

Readiness Probe
Purpose:
Check if the application is ready to serve traffic.
If it fails:
→ Pod removed from Service
→ No traffic sent
Example:
The app is starting slowly.

                    One simple story to remember everything

Deployment says:
"I need 3 pods always."

Service says:
"I will send traffic to healthy pods."

Liveness says:
"If container is dead I restart it."

Readiness says:
"If app not ready I stop traffic."

This is the full Kubernetes reliability model.
```

<sub>Source: jenkins/1773685499226</sub>

## 672. What are the main components of Kubernetes architecture?

```text
Kubernetes architecture consists of a Control Plane and Worker Nodes.
The Control Plane manages the cluster through components like API
server, scheduler, controller manager, and etcd. Worker nodes run
applications using kubelet, container runtime, and kube-proxy. Pods are
scheduled on nodes and services expose them for communication.

                                       EXPLANATION

Kubernetes cluster consists of two main components: Control Plane, which manages
the cluster, and Worker Nodes, which run the applications.

i) Control Plane (Brain): Manages the cluster and decides how applications run.

Control Plane components:

1. API Server
Entry point of Kubernetes.
All requests from:

    ● Kubectl
    ● Helm
    ● CI/CD
come here first.
Example flow: Helm → API Server → Kubernetes
```

<sub>Source: all devops interview; devops over all/1785088563664; jenkins/1773685499226</sub>

## 673. What are Services in Kubernetes?

```text
Explain.
A Service in Kubernetes provides a stable endpoint for accessing pods and
performs load balancing. The main types are ClusterIP for internal
communication, NodePort for node-level access, and LoadBalancer for
external access.

                            EXPLANATION

Why Services are needed
Problem:
Pods:

    ● Get dynamic IP
    ● Can restart anytime
    ● IP changes

Solution:
Service provides:

    ● Stable IP
    ● Stable DNS
    ● Load balancing

                                     Types of Kubernetes Services

1. ClusterIP (default)
Used for internal communication.
Example:
Backend talking to database.
Traffic:
Pod → ClusterIP Service → Pod

2.NodePort
Used to expose application via:
NodeIP + Port
Example:
10.0.1.25:30007
Traffic:
User → NodeIP:Port → Service → Pod
```

<sub>Source: Kubernetes/kubenetts q; devops over all/Ace Your DevOps Interview; jenkins/1773685499226</sub>

## 674. Explain AWS EKS architecture?

```text
Amazon EKS is a managed Kubernetes service where AWS manages the
control plane including API server, scheduler, controller manager, and etcd.
We manage the worker nodes which are EC2 instances where pods run.
When we deploy applications, pods are scheduled on EC2 nodes and
services expose them. For external access, AWS creates load balancers
automatically. EKS integrates with IAM, VPC, and security groups for
security and networking.
```

<sub>Source: jenkins/1773685499226</sub>

## 675. How do you optimize agent utilization in a Kubernetes-based Jenkins setup?

```text
• Pod Templates: Define resource requests/limits for CPU and memory
         in podTemplate.

    • Auto-Scaling: Use Kubernetes Horizontal Pod Autoscaler (HPA) to scale agent pods
         based on load.

    • Ephemeral Agents: Terminate idle agents after a timeout to save resources.
    • Node Affinity: Schedule resource-heavy jobs on nodes with GPU/SSD.
Declarative Pipeline Example:

pipeline {
 agent {
  kubernetes {

   label 'jenkins-agent'
   yaml '''
    spec:

      containers:
      - name: jnlp
       resources:

        requests:
         cpu: "1"
         memory: "2Gi"
   '''
  }
 }
 stages { ... }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 676. How would you deploy to Kubernetes using Jenkins?

```text
• Use the Kubernetes CLI (kubectl) or Kubernetes Plugin.
    • Steps:

             1. Configure Kubernetes credentials in Jenkins.
             2. Apply manifests or Helm charts in the pipeline.
Pipeline Snippet:
stage('Deploy to Kubernetes') {
 steps {

  withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
   sh 'kubectl apply -f k8s/deployment.yaml --kubeconfig $KUBECONFIG'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 677. How would you restrict access to sensitive jobs or credentials using Role-Based Access Control (RBAC)?

```text
Use the Role-Based Authorization Strategy Plugin:
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 678. ArgoCD: Application out of sync

```text
DESCRIPTION  ArgoCD reports an application as OutOfSync because the live cluster state does
ROOT CAUSE   not match the desired Git state.
CAUSE
SOLUTION     ArgoCD compares live Kubernetes resources with manifests in Git; any difference
             is flagged as out of sync.

             Manual changes to cluster resources, image tag updated in Git, or drift from
             kubectl apply.

                 • Review diff: argocd app diff <app>
                 • Sync: argocd app sync <app>
                 • Enable auto-sync: argocd app set <app> --sync-policy automated
                 • Fix manual drift and let ArgoCD manage all changes through Git

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors              2026 Edition

         Section 15: Performance & Observability (141–150)

Diagram: Linux Observability Tooling Map

┌───────────────────────────────────────────────────────────────────┐

│            LINUX PERFORMANCE TOOLS                                     │

└───────────────────────────────────────────────────────────────────┘

Application ──► strace (syscalls) ──► ltrace (lib calls)
                              perf (CPU profile) ──► valgrind (memory)

CPU          ──► top / htop               ──► mpstat / sar

             perf stat                    ──► vmstat (context switches)

Memory       ──► free -h                  ──► /proc/meminfo
                    smem                  ──► valgrind memcheck

Disk I/O     ──► iostat -x                ──► iotop
                    blktrace              ──► smartctl (SMART)

Network      ──► ss / netstat             ──► tcpdump / wireshark
                    iftop / nethogs       ──► nmap / curl -v

Logs         ──► journalctl               ──► /var/log/*
                    dmesg                 ──► audit.log (auditd)
```

<sub>Source: linux_troubleshoot</sub>

## 679. Helm: chart not found in repository

```text
DESCRIPTION  Helm cannot locate the specified chart in the configured chart repository.
ROOT CAUSE
             Helm searches local repository cache for the chart name and version; cache miss
CAUSE        or wrong repo causes failure.
SOLUTION
             Repository not added, cache not updated, or chart name/version typo.

                 • Add repo: helm repo add <name> <url>
                 • Update cache: helm repo update
                 • Search: helm search repo <chart>
                 • Verify chart name and version spelling

DevOps Shack — Internal Documentation                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 680. kubectl: error from server (Forbidden)

```text
DESCRIPTION  A kubectl command fails because the requesting user or service account lacks
ROOT CAUSE   permission.
CAUSE
SOLUTION     Kubernetes RBAC evaluates the request against ClusterRoles/Roles bound to the
             principal; no matching allow rule results in denial.

             Missing RBAC binding, wrong namespace, or cluster-admin rights not granted.

                 • Check permissions: kubectl auth can-i <verb> <resource> --as=<user>
                 • Create binding: kubectl create clusterrolebinding
                 • Review existing bindings: kubectl get rolebinding,clusterrolebinding -A
                 • Apply correct RBAC manifests
```

<sub>Source: linux_troubleshoot</sub>

## 681. Kubernetes: CrashLoopBackOff

```text
DESCRIPTION  A Kubernetes pod repeatedly crashes and is restarted by kubelet in an
ROOT CAUSE   exponential backoff loop.
CAUSE
SOLUTION     The container's main process exits with a non-zero code, causing kubelet to
             restart it with increasing delays.

             Application error, missing environment variable, failed dependency, or OOM kill.

                 • Check logs: kubectl logs <pod> --previous
                 • Describe pod: kubectl describe pod <pod>
                 • Check resource limits: kubectl get pod <pod> -o yaml | grep -A5 resources
                 • Fix application crash or adjust resource limits
```

<sub>Source: linux_troubleshoot</sub>

## 682. Kubernetes: ImagePullBackOff

```text
DESCRIPTION  Kubernetes cannot pull the container image for a pod.
ROOT CAUSE
CAUSE        kubelet failed to pull the image and is in exponential backoff, retrying after
SOLUTION     increasing delays.

             Wrong image name/tag, private registry without credentials, or registry
             unreachable.

                 • Describe pod: kubectl describe pod <pod>
                 • Create registry secret: kubectl create secret docker-registry
                 • Reference in pod: imagePullSecrets
                 • Verify image exists: docker pull <image> from node
                 • Check registry DNS from cluster nodes
```

<sub>Source: linux_troubleshoot</sub>

## 683. IMMEDIATE: Assess blast radius. How many users/services are affected? Is it a full outage or partial?

```text
2. ROLLBACK FIRST: Don't debug in prod. Trigger rollback immediately.
3. COMMUNICATE: Post to incident channel. Update status page. Notify stakeholders.
4. ROOT CAUSE: Once stable, analyze logs, metrics, and changes deployed.
5. FIX FORWARD: Apply fix in staging, test, re-deploy with extra monitoring.
6. POST-MORTEM: Blameless post-mortem within 48 hours. Document timeline, root cause,
and preventive actions.

Rollback commands — Kubernetes:

            # Check rollout history
            kubectl rollout history deployment/myapp -n production
            # Rollback to previous version
            kubectl rollout undo deployment/myapp -n production
            # Monitor rollback
            kubectl rollout status deployment/myapp -n production

Real-Time Example (STAR): S: A payment service deployment to AKS caused 500 errors for
15% of users. T: Minimize downtime and prevent data loss. A: Ran kubectl rollout undo,
confirmed all pods healthy in 3 minutes, notified team via PagerDuty, and opened an incident
channel. Post-incident, found a missing env variable. Added config validation to the pre-deploy
stage. R: Incident lasted 7 minutes total. No data loss. New validation prevented 2 similar issues
in the next quarter.
```

<sub>Source: top20devopsquestions</sub>

## 684. How do you implement auto-scaling in Kubernetes and cloud environments?

```text
Category: Technical — Kubernetes / Scaling
- HPA (Horizontal Pod Autoscaler): Scale pods based on CPU/memory or custom metrics via
Prometheus Adapter.
- VPA (Vertical Pod Autoscaler): Automatically right-size pod resource requests.
- KEDA: Event-driven autoscaling based on external triggers (queue length, Kafka lag, etc.).
- Cluster Autoscaler: Automatically add/remove nodes based on pending pods.

HPA with custom Prometheus metric:

            apiVersion: autoscaling/v2
            kind: HorizontalPodAutoscaler
            spec:

scaleTargetRef:

                   apiVersion: apps/v1
                   kind: Deployment
                   name: order-service

minReplicas: 2
maxReplicas: 20
metrics:
- type: Pods
pods:
metric:

                          name: orders_per_second

target:
type: AverageValue
averageValue: 100

Real-Time Example: For a retail client's peak sale event (Diwali sale), I configured KEDA to
scale order-processing pods based on RabbitMQ queue depth. During the event, pods scaled

from 5 to 87 automatically within minutes, processing 3.2 million orders with zero manual
intervention and p99 latency under 200ms.
```

<sub>Source: top20devopsquestions</sub>

## 685. BEHAVIORAL: Tell me about a time you resolved a major production

```text
incident.

Category: Behavioral — Incident Handling / STAR Format

Situation: A critical API gateway in production went down at 2 AM, causing 100% failure of order
processing for a retail client during a flash sale. Revenue impact was $50,000 per minute.

Task: As the on-call DevOps engineer, I had to diagnose and restore service as quickly as
possible while keeping stakeholders informed.

Action: I joined the incident bridge immediately. Checked Grafana dashboards — saw CPU
spike to 100% on the API gateway pods. Checked Kibana logs — found a memory leak in a
newly deployed version. Immediately rolled back using kubectl rollout undo. While pods were
recovering, I drafted a status update for stakeholders. Service was restored in 11 minutes. Led
a blameless post-mortem, identified the missing load test in staging, and added memory
profiling and load testing as mandatory gates in the CI/CD pipeline.

Result: Service restored in 11 minutes. Total revenue impact contained. Post-mortem actions
eliminated similar incidents for 14+ months. I was recognized with a spot award for the
response.
```

<sub>Source: top20devopsquestions</sub>

## 686. 0.0.0? Unknown state

```text
YES                                    YES

~$ kubectl describe ingress <ingress-name>                                                                     ~$ kubectl describe service <service-name>

                                                                  NO    Fix the ingress
                                                                       serviceName and
                                            Are the                                                                                                                                                    Fix the Service
                                                                           servicePort                                                                                                                selector. It has to
Can you see a list  ?         serviceName and                  ?                                               Can you see a list  ?                   Is the Selector        ?
  of Backends?                                                                                                   of endpoints?                         matching the                                     match the Pod
                         NO                 servicePort                                                                                    NO                                               NO                labels

                                            matching the                                                                                               right Pod label?                               There is an issue
                                                                                                                                                                                                     with the Controller
                                            Service?
                                                                                                                                                                                                            manager
                    YES                                           YES                                                              YES                                      YES

~$ kubectl port-forward <ingress-pod-name> 8080:<ingress-port>                                                                                         Does the Pod

                                                                                                                                                       have an IP             ?             NO
                                                                                                                                                        address

                                                                           The issue is                                                                assigned?
                                                                         specific to the
                                                                       Ingress controller.                                                                                  YES
                                                                        Consult the docs
Can you visit the   ?    NO                                             for your Ingress.
        app?

                    YES                                                                                                                                            There is an issue
                                                                                                                                                                   with the Kubelet

The Ingress is                                                                                                 ~$ kubectl port-forward service/<service-name> 8080:<service-port>
    running
   correctly                                                                                                                                                                                NO       Fix the Service

                                                                                                               Can you visit the   ?       NO          Is the targetPort                             targetPort and the
                                                                                                                       app?
                                                                                                                                                       on the Service                                containerPort
                                                                                                                                                                              ?
                                                                                                                                                       matching the

                              The issue is likely                                                                                  YES                 containerPort in                              The issue could be
                                 to be with the                                                                                                             the Pod?
The app should be
                              infrastructure and                                                                                                                                       YES           with Kube Proxy
                              how the cluster is
working. Can you    ?    NO
 visit it from the                  exposed.

public internet?                                                                                                        The Service is
                                                                                                                            running
                    YES                                                                                                    correctly
```

<sub>Source: troubleshooting kurbennets</sub>

