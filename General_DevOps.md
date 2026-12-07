# General DevOps Interview Questions

285 unique questions (duplicates across source PDFs removed).

---

## 1. How do you decide what should be automated versus done manually?

```text
Automate anything repetitive, error-prone when done by hand, or time-sensitive (deployments, scaling,
backups). Keep manual gates for high-risk, infrequent, or judgment-requiring actions (production database
schema changes, major architecture shifts) until enough confidence is built to automate safely.
```

<sub>Source: 100devopsinterview</sub>

## 2. How do you keep infrastructure costs under control in a cloud environment?

```text
Right-size resources based on actual utilization data, use auto-scaling instead of static over-provisioning,
leverage spot/reserved instances for predictable or fault-tolerant workloads, set up cost alerts/budgets, and
regularly audit for unused resources (orphaned volumes, idle load balancers).
```

<sub>Source: 100devopsinterview</sub>

## 3. Where do you see the DevOps role evolving over the next few years?

```text
Reasonable talking points: platform engineering absorbing much of traditional DevOps into self-service internal
developer platforms, deeper AI-assisted automation in incident response and code review, and continued
consolidation around GitOps and policy-as-code as the default operating model.
```

<sub>Source: 100devopsinterview</sub>

## 4. How do you approach an on-call incident where you don't immediately know the cause?

```text
Stabilize first (rollback, scale up, or failover) before diagnosing. Check recent changes (deployments, config
changes) as the most likely cause, review dashboards for anomalies at the time of impact, and escalate early
rather than debugging alone under pressure if the impact is severe.
```

<sub>Source: 100devopsinterview</sub>

## 5. How do you manage environment-specific configuration across dev/staging/prod?

```text
Externalize config from code using environment variables, config maps, or a parameter store (AWS SSM,
Azure App Configuration). Keep environment-specific values out of the repo, use templating (Helm values
files, Terraform workspaces) to inject the right values per environment.
```

<sub>Source: 100devopsinterview</sub>

## 6. How do you stay current with the fast-moving DevOps/cloud landscape?

```text
A credible answer names specific habits — following release notes for tools you use daily (Kubernetes,
Terraform providers), hands-on labs for new certifications, and applying new patterns in side projects before
adopting them in production — rather than a vague 'I read a lot.'
```

<sub>Source: 100devopsinterview</sub>

## 7. A production deployment just broke the site. What are your first three steps?

```text
First, roll back immediately to the last known-good version to restore service (don't debug in production while
users are affected). Second, communicate status to stakeholders. Third, once stable, investigate root cause using
logs/metrics from the failed deployment window.
```

<sub>Source: 100devopsinterview</sub>

## 8. What was the most difficult production outage you've handled, and what did you learn?

```text
A strong answer names the specific failure, the diagnostic steps taken under pressure, the fix, and — most
importantly — a concrete process or tooling change made afterward (better alerting, a new runbook, added
redundancy) so the same failure mode couldn't recur silently.
```

<sub>Source: 100devopsinterview</sub>

## 9. How do you safely destroy or recreate a specific resource without affecting others?

```text
Use `terraform destroy -target=resource.name` for destruction or `terraform taint resource.name` (or `-replace`
  in newer versions) to force recreation on the next apply, scoping the blast radius to just that resource instead of
  the whole state.

7. Cloud (AWS & Azure)
```

<sub>Source: 100devopsinterview</sub>

## 10. What's your approach to writing documentation for infrastructure you build?

```text
Document the 'why' not just the 'what' — architecture decisions and trade-offs, not just command lists. Keep it
close to the code (README in the repo, comments in Terraform modules) so it stays in sync, and include a
runbook for common failure scenarios.
```

<sub>Source: 100devopsinterview</sub>

## 11. What's the difference between CMD and ENTRYPOINT?

```text
ENTRYPOINT defines the fixed command that always runs when the container starts; CMD provides default
arguments that can be overridden at runtime. Combining both (ENTRYPOINT for the binary, CMD for default
flags) is a common pattern.
```

<sub>Source: 100devopsinterview</sub>

## 12. How did you reduce deployment cost by 40%?

```text
Sample answer:
     • Migrated workloads to EKS with auto-scaling
     • Used Spot instances
     • Implemented CI/CD to reduce idle compute
     • Optimized Docker images
     • Reduced unused infrastructure with Terraform cleanup
     • Used S3 lifecycle policies
    •
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 13. What rollback strategies do you follow?

```text
• Helm rollback
• Kubernetes deployment revision
• EC2 AMI rollback
• Terraform rollback (manual state revert)
• Git revert
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 14. Difference between CMD and ENTRYPOINT?

```text
CMD: Default command (can be overridden).
ENTRYPOINT: Always executed and cannot be overridden (unless using
--entrypoint).
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 15. Who manages the infrastructure in your organization?

```text
Infrastructure is usually managed by the DevOps Team using IaC tools
like Terraform, CloudFormation, and Ansible.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 16. How do you receive tickets?

```text
Through:
     • JIRA
     • ServiceNow
     • Azure DevOps Boards
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 17. How many DevOps engineers are in your team?

```text
Typical answer:
4–6 DevOps engineers, depending on project size.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 18. How to delete log files >50MB and older than 30 days?

```text
find /var/log -type f -size +50M -mtime +30 -delete
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 19. How to locate the path of a file?

```text
find / -name filename
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 20. How do you check established connections to your server?

```text
A (commands):

   sudo ss -tan state established
   sudo ss -tan state established | wc -l
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 21. How do you find a file by name?

```text
A (commands):

   find / -name "nginx.conf" 2>/dev/null
   locate nginx.conf
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 22. Difference between SG and NACL?

```text
• SG: stateful, instance-level
        • NACL: stateless, subnet-level
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 23. How do you identify who modified a line in code?

```text
git blame <file>

Section C — CI/CD with Jenkins (76–110)
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 24. How do you check uptime and last reboot events?

```text
A (commands):

   uptime
   who -b
   last reboot | head
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 25. How to find files modified in last 24 hours?

```text
A (commands):

   find /var/log -type f -mtime -1
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3; linux/inux interview q</sub>

## 26. How to check user groups and IDs?

```text
A (commands):

   id <user>
   groups <user>
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 27. Review and Update DR Plan

```text
• ✅ Update DR plan whenever infrastructure or application changes occur
    • ✅ Review at least annually or after an incident
    • ✅ Keep team informed of updates and procedures

✅ Tip:

    • Focus first on critical services and data, then extend DR procedures to less critical components.

Combine backups, high availability, monitoring, automation, and testing for a robust disaster recovery
strategy
```

<sub>Source: 2/devops-interview-part-04</sub>

## 28. Educate the Team

```text
• ✅ Train developers and ops on secure secret handling
    • ✅ Enforce policies for secret creation, rotation, and usage

✅ Tip:

    • Combine RBAC + Secret Management + CI/CD integration to reduce human errors

Consider vault sidecar patterns or Kubernetes External Secrets to inject secrets at runtime without
storing them in code
```

<sub>Source: 2/devops-interview-part-04</sub>

## 29. Document & Repeat

```text
• ✅ Note the root cause and solution for future reference
    • ✅ Keep versioned state backups and use remote backends (S3, GCS, Terraform Cloud)
✅ Tip: Always plan first, then apply. Use remote backend and locking for team safety.

NAVEEN R                                                                                 PAGE 8
```

<sub>Source: 2/devops-interview-part-04</sub>

## 30. Check Rollback / Recovery

```text
• If pipeline modifies deployments or production systems:
         o Verify rollback steps or staging tests
         o Ensure previous state can be restored if needed

NAVEEN R                                                                      PAGE 4
```

<sub>Source: 2/devops-interview-part-04</sub>

## 31. Check Remote State Versions

```text
• ✅ Retrieve previous working versions from backend:
         o S3: Use versioning to restore older state
         o Terraform Cloud: Use State Versions tab
         o GCS / Azure Storage: Retrieve previous version from storage
```

<sub>Source: 2/devops-interview-part-04</sub>

## 32. Common Quick Fixes

```text
• Update image tag or fix broken image
    • Correct environment variables
    • Mount missing Secrets / ConfigMaps

NAVEEN R

    • Increase CPU / memory limits
    • Fix permissions or file paths inside container
```

<sub>Source: 2/devops-interview-part-04</sub>

## 33. Create Disaster Recovery Runbooks

```text
• ✅ Document step-by-step recovery procedures:
         o Infrastructure restoration
         o Database restoration
         o Application redeployment

• ✅ Include contact info for responsible team members
```

<sub>Source: 2/devops-interview-part-04</sub>

## 34. Enable Debugging

```text
• Add debug flags in the pipeline:

sh 'set -x'              // for shell commands
sh 'env'                 // print environment variables

• This helps trace command execution and environment issues.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 35. Test in Debug Mode (Optional)

```text
kubectl run -it --rm debug-pod --image=<image-name> -- /bin/sh

 • ✅ Test:
          o File paths
          o Environment variables
          o Connectivity to other services
          o Dependencies
```

<sub>Source: 2/devops-interview-part-04</sub>

## 36. Implement High Availability

```text
• ✅ Deploy services across multiple availability zones/regions
• ✅ Use load balancers, auto-scaling groups, and multi-region replication
• ✅ Ensure databases support replication and failover
```

<sub>Source: 2/devops-interview-part-04</sub>

## 37. Define Recovery Objectives

```text
• ✅ Establish Recovery Point Objective (RPO) – max tolerable data loss
• ✅ Establish Recovery Time Objective (RTO) – max acceptable downtime
• ✅ Prioritize critical systems and applications
```

<sub>Source: 2/devops-interview-part-04</sub>

## 38. Compare With a Working Build

```text
• Identify differences between the failing and last successful build:
         o Workspace files
         o Environment variables
         o Pipeline syntax / shared library versions
```

<sub>Source: 2/devops-interview-part-04</sub>

## 39. Resolve Conflicts

```text
• ✅ Open files and manually resolve conflicts
• ✅ Keep desired changes or combine logic correctly
• ✅ Remove conflict markers (<<<<<<<, =======, >>>>>>>)
```

<sub>Source: 2/devops-interview-part-04</sub>

## 40. Test Stages Locally

```text
• Run individual commands outside Jenkins:
         o Shell scripts, build commands, test suites

• Helps identify issues not caused by Jenkins itself.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 41. Test Recovery Procedures

```text
• ✅ Conduct DR drills in non-production environments
• ✅ Test both partial service failures and full region outages
• ✅ Validate RPO and RTO targets
```

<sub>Source: 2/devops-interview-part-04</sub>

## 42. Identify the Issue

```text
• ✅ Terraform commands fail with errors like Failed to load state: corrupted state file
• ✅ Confirm whether the corrupted state is local or remote
```

<sub>Source: 2/devops-interview-part-04</sub>

## 43. Define Access Control

```text
• ✅ Use role-based access control (RBAC) to limit access to only those who need it
• ✅ Define least privilege policies for applications and users
```

<sub>Source: 2/devops-interview-part-04</sub>

## 44. Apply Changes Carefully

```text
terraform apply

• ✅ Apply changes incrementally using -target=<resource> if necessary
• ✅ Monitor plan output to prevent unintended destruction
```

<sub>Source: 2/devops-interview-part-04</sub>

## 45. Use Dynamic Secrets (Optional)

```text
• ✅ For databases, cloud APIs, or ephemeral resources, use dynamic secrets that:
         o Auto-rotate
         o Expire after a defined time
```

<sub>Source: 2/devops-interview-part-04</sub>

## 46. Check Plugin Versions

```text
• Some failures are caused by incompatible or updated plugins.
• Verify required plugins are installed and compatible with Jenkins version.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 47. Avoid Common Mistakes

```text
• ❌ Never commit secrets to Git or code repositories
• ❌ Avoid plaintext storage in config files
• ❌ Avoid sharing secrets via chat/email
```

<sub>Source: 2/devops-interview-part-04</sub>

## 48. Clean Workspace & Retry

```text
• Stale files can cause failures:

     Job → Workspace → Delete Workspace → Re-run Pipeline

• Retry the build after cleaning.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 49. Check Events Chronologically

```text
kubectl get events --sort-by=.metadata.creationTimestamp

• ✅ Look for failures or warnings around pod creation time.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 50. Enable Secret Rotation

```text
• ✅ Rotate secrets periodically or automatically
• ✅ Use tools that support automatic key rotation to reduce exposure
```

<sub>Source: 2/devops-interview-part-04</sub>

## 51. Verify Rollout Status

```text
kubectl rollout status deployment/<deployment-name>

• ✅ Ensure deployment has successfully rolled out all replicas.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 52. Automate Recovery Where Possible

```text
• ✅ Use scripts or IaC to quickly recreate environments
• ✅ Integrate recovery automation with CI/CD pipelines
```

<sub>Source: 2/devops-interview-part-04</sub>

## 53. Identify the Conflict

```text
• ✅ Check pipeline logs or Git status:

      git status

• ✅ Note the files causing conflicts
```

<sub>Source: 2/devops-interview-part-04</sub>

## 54. Test Changes Locally

```text
• ✅ Build the project
• ✅ Run all tests to ensure nothing is broken after resolving conflicts
```

<sub>Source: 2/devops-interview-part-04</sub>

## 55. How would you handle disaster recovery for your infrastructure?

```text
Disaster Recovery Checklist for Infrastructure
```

<sub>Source: 2/devops-interview-part-04</sub>

## 56. How do you implement disaster recovery in a cloud environment?

```text
Implementing disaster recovery in a cloud environment involves:

    • Data Backup: Regularly backing up data to different geographic locations.
    • Replication: Replicating data and applications across multiple regions to ensure

         availability.
    • Automated Failover: Setting up automated failover mechanisms to switch to a

         secondary site in case of a failure.
    • Testing: Regularly testing disaster recovery plans to ensure they work as expected.
    • Documentation: Documenting recovery procedures and ensuring all team members

         are aware of them.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 57. How do you use Consul for service discovery and

```text
configuration?

Answer: To use Consul for service discovery and configuration:

- Install Consul: Set up Consul agents on nodes.

- Register services: Register services with Consul by defining service
definitions.

- Discover services: Use Consul's DNS or HTTP API to discover services.
- Store configurations: Use Consul KV store to manage configuration data.
- Integrate with applications: Use Consul clients or libraries to retrieve
configurations and perform service discovery.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 58. What is the difference between synchronous and

```text
asynchronous communication in microservices?

Answer: In synchronous communication, the client sends a request and waits
for a response from the service (e.g., HTTP REST). In asynchronous
communication, the client sends a request and continues processing without
waiting for a response (e.g., message queues, event streams). Asynchronous
communication improves scalability and decoupling in microservices
architectures.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 59. What is a cloud-native application?

```text
A cloud-native application is designed to take full advantage of
         cloud computing features and services. These applications are typically built
         using microservices architecture, containerization, and managed services. They
         are designed for scalability, resilience, and continuous delivery, allowing them
         to be easily deployed and managed in cloud environments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 60. Explain the difference between public, private, and hybrid clouds.

```text
o Public Cloud: Cloud services offered over the public internet and shared
     across multiple organizations (e.g., AWS, Azure, Google Cloud).

o Private Cloud: Cloud services operated exclusively for a single organization,
     offering more control and security.

o Hybrid Cloud: A combination of public and private clouds, allowing data and
     applications to be shared between them.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 61. What is the purpose of a circuit breaker pattern in

```text
microservices?

Answer: The circuit breaker pattern is used to detect failures and prevent
them from constantly reoccurring during maintenance, temporary external
system failure, or unexpected system difficulties. It acts as a proxy and can
open (stop requests), close (allow requests), or half-open (test if requests can
pass) based on the current state of the external service.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 62. What is the difference between horizontal and vertical

```text
scaling?

Answer: Horizontal scaling (scaling out) involves adding more instances of a
service or application to distribute the load, while vertical scaling (scaling up)
involves adding more resources (CPU, memory) to an existing instance.
Horizontal scaling improves fault tolerance and availability, while vertical
scaling can be limited by hardware constraints.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 63. Explain the concept of continuous testing.

```text
Continuous testing involves integrating automated testing into the
CI/CD pipeline to ensure code quality at every stage of the software
development lifecycle. It includes unit tests, integration tests, functional tests,
performance tests, and security tests. Continuous testing helps identify and fix
issues early, reducing the risk of defects in production.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 64. Explain the concept of infrastructure immutability.

```text
Infrastructure immutability refers to the practice of never modifying
deployed infrastructure. Instead of updating or patching existing servers, new
instances are created with the desired changes, and the old instances are
terminated. This approach ensures consistency, reduces configuration drift,
and simplifies rollback procedures.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 65. How does A/B testing work in a DevOps environment?

```text
A/B testing involves deploying two versions of an application (A and
         B) to different user segments to compare their performance. Metrics such as
         user engagement, conversion rates, and performance are analyzed to
         determine which version performs better.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 66. Explain the concept of serverless computing.

```text
Serverless computing is a cloud-computing execution model where the
         cloud provider dynamically manages the allocation of machine resources. Users write
         code that is executed in response to events, without provisioning or managing
         servers.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 67. What is DevOps?

```text
DevOps is a set of practices that combines software development
         (Dev) and IT operations (Ops) to shorten the systems development life cycle
         and provide continuous delivery with high software quality.
```

<sub>Source: 300 devops ; devops over all/1785088617045; devops over all/300+ Devops scenario</sub>

## 68. Why is automation important in DevOps?

```text
Automation is essential in DevOps to increase efficiency, reduce
         human errors, ensure consistency, and speed up processes such as code
         deployment, testing, and infrastructure provisioning.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 69. A deployment to production just broke checkout for users. Walk through your rollback strategy.

```text
First stop the bleeding: roll back to the last known-good image/tag using the deployment
tool (kubectl rollout undo, or redeploy previous ECS task definition/Helm revision).
Confirm rollback via health checks and key business metrics, then root-cause offline
using logs and the diff between the two releases. Only after RCA do you re-attempt the
fix, ideally behind a feature flag or canary.
```

<sub>Source: 50 real time production</sub>

## 70. A third-party API your production service depends on goes down. How do you prevent it from taking your whole system down?

```text
Add circuit breakers and sane timeouts so a hanging dependency doesn't exhaust your
thread/connection pool, implement retries with backoff for transient failures, and design
graceful degradation (cached/fallback responses) so the core app stays usable even if
that one feature is degraded.

     Infrastructure as Code (Terraform)
```

<sub>Source: 50 real time production</sub>

## 71. It's 2 AM, production is down, and you're the only one online. What's the first thing you do?

```text
Acknowledge the alert and communicate status immediately (status page/Slack) so
stakeholders know it's being worked on, then triage: check recent deploys/changes first
since most incidents follow a change, look at dashboards for the affected service, and
mitigate (rollback/restart/scale) before chasing the exact root cause.
```

<sub>Source: 50 real time production</sub>

## 72. A customer reports intermittent 502 errors that you can't reproduce. How do you track it down?

```text
Correlate the exact timestamps from the customer with load balancer/ALB access logs
and backend error logs, check for upstream timeouts, unhealthy target deregistration, or
connection pool exhaustion happening only under specific load patterns that don't show
up in casual testing.
```

<sub>Source: 50 real time production</sub>

## 73. How do you write a blameless postmortem after a major production outage?

```text
Document a factual timeline, the impact (duration, users affected, revenue), the root
cause(s) with contributing factors (not just 'who pushed the bad code'), what went
well/badly in the response, and concrete action items with owners and deadlines to
prevent recurrence.
```

<sub>Source: 50 real time production</sub>

## 74. 50 Production-Level DevOps Scenario Q&A | Muhammad Tayyab | linkedin.com/in/mtayyabsattar Disk space on a production server hit 100% and the app crashed. How do you both fix it now and prevent recurrence?

```text
Immediately clear safe-to-delete space (old logs, rotated files, docker prune) to restore
service, then set up log rotation and retention policies, add disk-usage alerting well
before 100%, and move logs to centralized storage instead of accumulating locally.
```

<sub>Source: 50 real time production</sub>

## 75. During an incident, two engineers are making changes at the same time and it's making things worse. How do you handle this as the responder?

```text
Establish a single incident commander who owns decision-making and coordinates who
changes what, use a shared incident channel to log every action taken with a
timestamp, and require changes to be called out before applying them so nothing
conflicts silently.
```

<sub>Source: 50 real time production</sub>

## 76. Can you explain the “Shi le to reduce failure” concept in DevOps?

```text
In order to understand what this means, we first need to know how the traditional
SDLC cycle works. In the traditional cycle, there are 2 main sides -

      The le side of the cycle consists of the planning, design, and development
      phase
      The right side of the cycle includes stress testing, production staging, and user
      acceptance.
In DevOps, shi ing le simply means taking up as many tasks that usually take place
at the end of the application development process as possible into the earlier stages
of application development. From the below graph, we can see that if the shi le
operations are followed, the chances of errors faced during the later stages of
application development would greatly reduce as it would have been identified and
solved in the earlier stages itself.

                                                                                                 DevOps Interview Questions

                                    Shi Le To Reduce Failure
The most popular ways of accomplishing shi le in DevOps is to:

                                                                                                 DevOps Interview Questions

      Work side by side with the development team while creating the deployment
      and test case automation. This is the first and the obvious step in achieving shi
      le . This is done because of the well-known fact that the failures that get notices
      in the production environment are not seen earlier quite o en. These failures
      can be linked directly to:

            Diﬀerent deployment procedures used by the development team while
            developing their features.
            Production deployment procedures sometimes tend to be way diﬀerent
            than the development procedure. There can be diﬀerences in tooling and
            sometimes the process might also be manual.
      Both the dev team and the operations teams are expected to take ownership to
      develop and maintain standard procedures for deployment by making use of the
      cloud and the pattern capabilities. This aids in giving the confidence that the
      production deployments would be successful.
      Usage of pattern capabilities to avoid configurational level inconsistencies in the
      diﬀerent environments being used. This would require the dev team and the
      operation team to come together and work in developing a standard process
      that guides developers to test their application in the development environment
      in the same way as they test in the production environment.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 77. What is Continuous Testing (CT)?

```text
Continuous Testing (CT) is that phase of DevOps which involves the process of
running the automated test cases as part of an automated so ware delivery pipeline
with the sole aim of getting immediate feedback regarding the quality and validation
of business risks associated with the automated build of code developed by the
developers.

Using this phase will help the team to test each build continuously (as soon as the
code developed is pushed) thereby giving the dev teams a chance to get instant
feedback on their work and ensuring that these problems don’t arrive in the later
stages of SDLC cycle.

                                                                                                 DevOps Interview Questions

Doing this would drastically speed up the workflow followed by the developer to
develop the project due to the lack of manual intervention steps to rebuild the
project and run the automated test cases every time the changes are made.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 78. What can you say about antipatterns of DevOps?

```text
DevOps Interview Questions

A pattern is something that is most commonly followed by large masses of entities. If
a pattern is adopted by an organization just because it is being followed by others
without gauging the requirements of the organization, then it becomes an anti-
pattern. Similarly, there are multiple myths surrounding DevOps which can
contribute to antipatterns, they are:

      DevOps is a process and not a culture.
      DevOps is nothing but Agile.
      There should be a separate DevOps group.
      DevOps solves every problem.
      DevOps equates to developers running a production environment.
      DevOps follows Development-driven management
      DevOps does not focus much on development.
      As we are a unique organization, we don’t follow the masses and hence we won’t
      implement DevOps.
      We don’t have the right set of people, hence we cant implement DevOps culture.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 79. How is DevOps diﬀerent than the Agile Methodology?

```text
DevOps is a practice or a culture that allows the collaboration of the development
team and the operations team to come together for successful product
development. This involves making use of practices like continuous development,
integration, testing, deployment, and monitoring of the SDLC cycle.
DevOps tries to reduce the gap between the developers and the operations team for
the eﬀective launch of the product.

                                                                                                 DevOps Interview Questions

Agile is nothing but a so ware development methodology that focuses on
incremental, iterative, and rapid releases of so ware features by involving the
customer by means of feedback. This methodology removes the gap between the
requirement understanding of the clients and the developers.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 80. What is Dogpile eﬀect? How can it be prevented?

```text
It is also referred to as cache stampede which can occur when huge parallel
computing systems employing caching strategies are subjected to very high load. It is
referred to as that event that occurs when the cache expires (or invalidated) and
multiple requests are hit to the website at the same time. The most common way of
preventing dogpiling is by implementing semaphore locks in the cache. When the
cache expires in this system, the first process to acquire the lock would generate the
new value to the cache.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 81. Can you list down certain KPIs which are used for gauging the success of DevOps?

```text
KPIs stands for Key Performance Indicators. Some of the popular KPIs used for
gauging the success of DevOps are:

      Application usage, performance, and traﬀic
      Automated Test Case Pass Percentage.
      Application Availability
      Change volume requests
      Customer tickets
      Successful deployment frequency and time
      Error/Failure rates
      Failed deployments
      Meantime to detection (MTTD)
      Meantime to recovery (MTTR)
```

<sub>Source: Important DevOps Interview Questions</sub>

## 82. What is ‘Pair Programming’?

```text
Pair programming is an engineering practice where two programmers work on the
same system, same design, and same code. They follow the rules of “Extreme
Programming”. Here, one programmer is termed as “driver” while the other acts as
“observer” which continuously monitors the project progress to identify any further
problems.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 83. Do you know about post mortem meetings in DevOps?

```text
Post Mortem meetings are those that are arranged to discuss if certain things go
wrong while implementing the DevOps methodology. When this meeting is
conducted, it is expected that the team has to arrive at steps that need to be taken in
order to avoid the failure(s) in the future.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 84. What is CBD in DevOps?

```text
CBD stands for Component-Based Development. It is a unique way for approaching
product development. Here, developers keep looking for existing well-defined,
tested, and verified components of code and relieve the developer of developing
from scratch.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 85. What are the three important DevOps KPIs?

```text
Few KPIs of DevOps are given below:

      Reduce the average time taken to recover from a failure.
      Increase Deployment frequency in which the deployment occurs.
      Reduced Percentage of failed deployments.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 86. What is Resilience Testing?

```text
Resilience Testing is a so ware process that tests the application for its behavior
under uncontrolled and chaotic scenarios. It also ensures that the data and
functionality are not lost a er encountering a failure.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 87. What does CAMS stand for in DevOps?

```text
CAMS stands for Culture, Automation, Measurement, and Sharing. It represents the
core deeds of DevOps.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 88. What are the benefits of Cloud Computing?

```text
There are ten main benefits of Cloud Computing:

         I. Flexibility : The businesses that have fluctuating bandwidth demands need the flexibility of Cloud Computing. If you need high
              bandwidth, you can scale up your cloud capacity. When you do not need high bandwidth, you can just scale down. There is no
              need to be tied into an inflexible fixed capacity infrastructure.

        II. Disaster Recovery : Cloud Computing provides robust backup and recovery solutions that are hosted in cloud. Due to this there
              is no need to spend extra resources on homegrown disaster recovery. It also saves time in setting up disaster recovery.

       III. Automatic Software Updates : Most of the Cloud providers give automatic software updates. This reduces the extra task of
              installing new software version and always catching up with the latest software installs.

       IV. LowCapital Expenditure : In Cloud computing the model is Pay as you Go. This means there is very less upfront capital
              expenditure. There is a variable payment that is based on the usage.

        V. Collaboration: In a cloud environment, applications can be shared between teams. This increases collaboration and
              communication among team members.

       VI. Remote Work: Cloud solutions provide flexibility of working remotely. There is no on site work. One can just connect from
              anywhere and start working.

      VII. Security: Cloud computing solutions are more secure than regular onsite work. Data stored in local servers and computers is
              prone to security attacks. In Cloud Computing, there are very few loose ends. Cloud providers give a secure working environment
              to its users.

       VIII. Document Control: Once the documents are stored in a common repository, it increases the visibility and transparency among
                companies and their clients. Since there is one shared copy, there are fewer chances of discrepancies.

       IX. Competitive Pricing: In Cloud computing there are multiple players, so they keep competing among themselves and provide very
              good pricing. This comes out much cheaper compared to other options.

        X. Environment Friendly: Cloud computing saves precious environmental resources also. By not blocking the resources and
              bandwidth.
```

<sub>Source: adavance interview questions; quetions </sub>

## 89. What are the reasons of popularity of Cloud Computing architecture?

```text
These days Cloud Computing is one of the most favorite architecture among organizations for their systems. Following are some of the reasons for
popularity of Cloud Computing architecture:

         I. IoT : With the Internet of Things, there are many types of machines joining the Internet and creating various types of interactions. In
              such a scenario, Cloud Computing serves well to provide scalable interfaces to communicate between the machines in IoT.

        II. Big Data : Another major trend in today’s computing is Big Data. With Big Data there is very large amount of user / machine data
              that is generated. Using in-house solution to handle Big Data is very costly and capital intensive. In Cloud Computing we can
              handle Big Data very easily since we do not have to worry about capital costs.

       III. Mobile Devices : A large number of users are going to Mobile computing. With a mobile device users can access a service from
              any location. To handle wide-variety of mobile devices, standard interfaces of Cloud Computing are very useful.

       IV. Viral Content : With growth of Social Media, content and media is getting viral i.e. It takes very short time to increase the traffic
              exponentially on a server. In such a scenario Auto-scaling of Cloud Computing architecture can handle such spikes very easily.
```

<sub>Source: adavance interview questions; quetions </sub>

## 90. What is the difference between Scalability and Elasticity?

```text
Scalability is the ability of a system to handle the increased load on its current hardware and software resources. In a highly scalable system it is
possible to increase the workload without increasing the resource capacity. Scalability supports any sudden surge in the demand/traffic with
current set of resources.

Elasticity is the ability of a system to increase the workload by increasing the hardware/software resources dynamically. Highly elastic systems can

handle the increased demand and traffic by dynamically commission and decommission resources. Elasticity is an important characteristic of Cloud
Computing applications. Elasticity means how well your architecture is adaptable to workload in real time.

E.g. If in a system, one server can handle 100 users, 2 servers can handle 200 users and 10 servers can handle 1000 users. But in case for adding
every X users, if you need 2X the amount of servers, then it is not a scalable design.

Let say, you have just one user login every hour on your site. Your one server can handle this load. But, if suddenly, 1000 users login at once, can
your system quickly start new web servers on the fly to handle this load? Your design is elastic if it can handle such sudden increase in traffic so
quickly.
```

<sub>Source: adavance interview questions; quetions </sub>

## 91. What are the Machine Learning options from Google Cloud?

```text
Google provides a very rich library of Machine Learning options in Google Cloud. Some of these API are:

         I. Google Cloud ML : This is a general purpose Machine Learning API in cloud. We can use pre-trained models or generate new
              models for machine learning with this option.

        II. Google Cloud Jobs API : It is an API to link Job Seekers with Opportunities. It is mainly for job search based on skills, demand
              and location.

       III. Google Natural Language API : This API can do text analysis of natural language content. We can use it for analyzing the
              content of blogs, websites, books etc.

       IV. Google Cloud Speech API : It is a Speech Recognition API fromGoogle to handle spoken text. It can recognize more than 80
              languages and their related variants. It can even transcribe the user speech into written text.

        V. Google Cloud Translate API : This API can translate content from one language to another language in cloud.

       VI. Google Cloud Vision API : It is a powerful API for Image analysis. It can recognize faces and objects in an image. It can even
              categorize images in multiple relevant categories with a simple REST API call.
```

<sub>Source: adavance interview questions; quetions </sub>

## 92. What are the main characteristics of Cloud Computing architecture?

```text
Main characteristics of Cloud Computing architecture are as follows:

         I. Elasticity : In Cloud Computing system is highly elastic in the sense that it can easily adapt itself to increase or decrease in load.
              There is no need to take urgent actions when there is surge in traffic requests.

        II. Self-service provisioning : In Cloud environment users can provision new resources on their own by just calling some APIs.
              There is no need to fill forms and order actual hardware from vendors.

       III. Automated de-provisioning : In case demand/load decreases, extra resources can be automatically shut down in Cloud
              computing environment.

       IV. Standard Interface : There are standard interfaces to start, stop, suspend or remove an instance in Cloud environment. Most of
              the services are accessible via public and standard APIs in Cloud computing.

        V. Usage based Billing : In a Cloud environment, users are charged for their usage of resources. They can forecast their bill and
              costs based on the growth they are expecting in their load.
```

<sub>Source: adavance interview questions; quetions </sub>

## 93. What are the different types of Datacenters in Cloud computing?

```text
Cloud computing consists of different types of Datacenters linked in a grid structure. The main types of Datacenters in Cloud computing are:

         I. Containerized Datacenter
         As the name suggests, containerized datacenter provides high level of customization for an organization. These are traditional kind of
         datacenters. We can choose the different types of servers, memory, network and other infrastructure resources in this datacenter. Also
         we have to plan temperature control, network management and power management in this kind of datacenter.

        II. Low-Density Datacenters
         In a Low-density datacenter, we get high level of performance. In such a datacenter if we increase the density of servers, the issue with
         power comes. With high density of servers, the area gets heated. In such a scenario, effective heat and power management is done. To
         reach high level of performance, we have to optimize the number of servers’ in the datacenter.
```

<sub>Source: adavance interview questions; quetions </sub>

## 94. Explain the various modes of Software as a Service (SaaS) cloud environment?

```text
Software as a Service (SaaS) is used to offer different kinds of software applications in a Cloud environment. Generally these are offered on
subscription basis. Different modes of SaaS are:

         I. Simple multi-tenancy : In this setup, each client gets its own resources. These resources are not shared with other clients. It is
              more secure option, since there is no sharing of resources. But it an inefficient option, since for each client more money is needed to
              scale it with the rising demands. Also it takes time to scale up the application in this mode.

        II. Fine grain multi-tenancy : In this mode, the feature provided to each client is same. The resources are shared among multiple
              clients. It is an efficient mode of cloud service, in which data is kept private among different clients but computing resources are
              shared. Also it is easier and quicker to scale up the SaaS implementation for different clients.
```

<sub>Source: adavance interview questions; quetions </sub>

## 95. What are the different types of Hypervisor in Cloud Computing?

```text
Hypervisors come in two main types:

         I. Type-1, native or bare-metal hypervisors : Type 1 hypervisor runs directly on the hardware of host machine. It controls the
              guest operating system from host machine. It is also called bare metal hypervisor or native hypervisor.
                   Examples of Type-1 are: Xen, Oracle VM Server for SPARC, Oracle VM Server for x86, the Citrix XenServer, Microsoft
                   Hyper-V and VMware ESX/ESXi.

        II. Type-2, hosted hypervisors: Type 2 hypervisor runs like a regular computer programon an operating system. The guest
              operating system runs like a process on the host machine. It creates an abstract guest operating system different from the host
              operating system.
                   Examples of Type-2 are: VMware Workstation, VMware Player, VirtualBox, Parallels Desktop for Mac and QEMU are
                   examples of type-2 hypervisors.
```

<sub>Source: adavance interview questions; quetions </sub>

## 96. What is the use of more command with cat command?

```text
We generally use cat command to display the contents of a file.

If a file is very big then the contents of the file will not fit in screen, therefore screen will scroll forward and in the end we just see the last page of
information from a file.

With more command we can pause the scrolling of data from a file in display. If we use cat command with more then we just see the first page of a
file first. On pressing enter button, more command will keep changing the page. In this way it is easier to view information in a file.

When using the cat command to display file contents, large data that does not fit on the screen would scroll off without pausing, therefore making it
difficult to view. On the other hand, using the more command is more appropriate in such case because it will display file contents one screen page
at a time.
```

<sub>Source: adavance interview questions; quetions </sub>

## 97. What are the main cost factors of cloud based data center?

```text
Costs in a Cloud based data center are different from a traditional data center. Main cost factors of cloud based data center are as follows:

         I. Labor cost : We need skilled staff that can work with the cloud-based datacenter that we have selected for our operation. Since
              cloud is not a very old technology, it may get difficult to get the right skill people for handling cloud based datacenter.

        II. Power cost : In some cloud operations, power costs are borne by the client. Since it is a variable cost, it can increase with the
              increase in scale and usage.

       III. Computing cost : The biggest cost in Cloud environment is the cost that we pay to Cloud provider for giving us computing
              resources. This cost is much higher compared to the labor or power costs.
```

<sub>Source: adavance interview questions; quetions </sub>

## 98. What are the benefits of Utility Computing model?

```text
Utility computing is a cloud service model in which provider gives computing resources to users for using on need basis.
Some of the main benefits of Utility computing are:

         I. Pay per use : Since a user pays for only usage, the cost of Utility computing is pay per use. We pay for the number of servers of
              instances that we use in cloud.

        II. Easy to Scale : It is easier to scale up the operations in Utility computing. There is no need to plan for time consuming and costly
              hardware purchase.

       III. Maintenance : In Utility computing maintenance of servers is done by cloud provider. So a user can focus on its core business. It
              need not spend time and resources on maintenance of servers in cloud.

Utility computing is also known as On-demand computing.
```

<sub>Source: adavance interview questions; quetions </sub>

## 99. What is On-demand computing in Cloud Computing?

```text
On-demand Computing is the latest model in enterprise systems. It is related to Cloud computing. It means IT resources can be provided on
demand by a Cloud provider.

In an enterprise system demand for computing resources varies from time to time. In such a scenario, On-demand computing makes sure that
servers and IT resources are provisioned to handle the increase/decrease in demand.

A cloud provider maintains a poll of resources. The pool of resources contains networks, servers, storage, applications and services. This pool can

serve the varying demand of resources and computing by various enterprise clients.

There are many concepts like- grid computing, utility computing, autonomic computing etc. that are similar to on-demand computing.

This is the most popular trend in computing model as of now.
```

<sub>Source: adavance interview questions; quetions </sub>

## 100. How a traditional datacenter is different from a cloud environment?

```text
In a traditional datacenter the cost of increasing the scale of computing environment is much higher than a Cloud computing environment. Also in a
traditional data center, there are not much benefits of scaling down the operation when demand decreases. Since most of the expenditure is in
capital spent of buying servers etc., scaling down just saves power cost, which is very less compared to other fixed costs.

Also in a Cloud environment there is no need to higher a large number of operations staff to maintain the datacenter. Cloud provider takes care of
maintaining and upgrading the resources in Cloud environment.

With a traditional datacenter, people cost is very high since we have to hire a large number of technical operation people for in-house datacenter.
```

<sub>Source: adavance interview questions; quetions </sub>

## 101. Why companies now prefer Cloud Computing architecture over Client Server Architecture?

```text
In Client Server architecture there is one to one communication between client and server. Server is often at in-house datacenter and client can
access same server from anywhere. If client is at a remote location, the communication can have high latency.

In Cloud Computing there can be multiple servers in the cloud. There will be a Cloud controller that directs the requests to right server node. In
such a scenario clients can access cloud-based service from any location and they can be directed to the one nearest to them.

Another reason for Cloud computing architecture is high availability. Since there are multiple servers behind the cloud, even if one server is down,
another server can serve the clients seamlessly.
```

<sub>Source: adavance interview questions; quetions </sub>

## 102. What is a REST service?

```text
REST is also known as Representational State Transfer. A REST service is a simple software functionality that is available
over HTTP protocol. It is a lightweight service that is widely available due to the popularity of HTTP protocol.

Sine REST is lightweight; it has very good performance in a software system. It is also one of the foundations for creating
highly scalable systems that provide a service to large number of clients.

Another key feature of a REST service is that as long as the interface is kept same, we can change the underlying
implementation. E.g. Clients of REST service can keep calling the same service while we change the implementation from php
to Java.
```

<sub>Source: adavance interview questions; quetions </sub>

## 103. Are you more Dev or more Ops?

```text
This is a tricky question. DevOps is a new concept and in any organization the maturity of DevOps varies from highly
Operations oriented to highly DevOps oriented. In some projects teams are very mature and practice DevOps in it true form.
In some projects, teams rely more on Operations team.

As a DevOps person I give first priority to the needs of an organization and project. At some times I may have to perform a lot
of operations work. But with each iteration, I aim to bring DevOps changes incrementally to an organization.

Over time, organization/project starts seeing results of DevOps practices and embraces it fully.
```

<sub>Source: adavance interview questions; quetions </sub>

## 104. How will you remove all files in current directory?

```text
Including the files that are two levels down in a sub-directory.

In Unix we have rm command to remove files and sub-directories. With rm command we have –r option that stands for recursive. The –r option
can delete all files in a directory recursively.

It means if we our current directory structure is as follows:

My_dir
->Level_1_dir
-> Level_1_dir ->Level_2_dir
-> Level_1_dir ->Level_2_dir->a.txt

With rm –r * command we can delete the file a.txt as well as sub-directories Level_1_dir and Level_2_dir.
Command:
rm – r *
The asterisk (*) is a wild card character that stands for all the files with any name.
```

<sub>Source: adavance interview questions; quetions </sub>

## 105. What is virtualization in cloud computing?

```text
Virtualization is the core of cloud computing platform. In cloud we can create a virtual version of hardware, storage and operating system that can
be used to deploy the application.

A cloud provider gives options to create virtual machines in cloud that can be used by its clients. These virtual machines are much cheaper than
buying a few high end computing machines.

In cloud we can use multiple cheap virtual machines to implement a resilient software system that can be scaled very easily in quick time. Where as

buying an actual high-end machine to scale the system is very costly and time taking.
```

<sub>Source: adavance interview questions; quetions </sub>

## 106. Why automation of deployment is very important in Cloud architecture?

```text
One of the main reasons for selecting Cloud architecture is scalability of the system. In case of heavy load, we have to scale up the system so that
there is no performance degradation.

While scaling up the system we have to start new instances. To provision new instances we have to deploy our application on them.

In such a scenario, if we want to save time, it makes sense to automate the deployment process. Another term for this is Auto-scaling.

With a fully automated deployment process we can start new instances based on automated triggers that are raised by load reaching a threshold.
```

<sub>Source: adavance interview questions; quetions </sub>

## 107. What is Eucalyptus in a cloud environment?

```text
Eucalyptus is an open source software to build private and hybrid cloud in Amazon Web Services (AWS).

It stands for Elastic Utility Computing Architecture for Linking Your Programs To Useful Systems.

We can create our own datacenter in a private cloud by using Eucalyptus. It makes use of pooling the computing and storage resources to scale up
the operations.

In Eucalyptus, we create images of software applications. These images are deployed to create instances. These instances are used for computing
needs.

A Eucalyptus instance can have both public and private ip addresses.
```

<sub>Source: adavance interview questions; quetions </sub>

## 108. How will you optimize availability of your application in a Cloud environment?

```text
In a Cloud environment, it is important to optimize the availability of an application by implementing disaster recovery strategy. For disaster
recovery we create a backup application in another location of cloud environment. In case of complete failure at a data center we use the disaster
recovery site to run the application.

Another aspect of cloud environment is that servers often fail or go down. In such a scenario it is important to implement the application in such a
way that we just kill the slow server and restart another server to handle the traffic seamlessly.
```

<sub>Source: adavance interview questions; quetions </sub>

## 109. What is Software as a Service?

```text
Software as Service is a category of cloud computing in which Software is centrally hosted and it is licensed on a subscription basis. It is also
known as On-demand software. Generally, clients access the software by using a thin-client like a web browser.

Many applications like Google docs, Microsoft office etc. provide SaaS model for their software.

The benefit of SaaS is that a client can add more users on the fly based on its current needs. And client does not need to install or maintain any
software on its premises to use this software.
```

<sub>Source: adavance interview questions; quetions </sub>

## 110. How can we measure the cloud-based services?

```text
In a cloud-computing environment we pay for the services that we use. So main criteria to measure a cloud based service its usage.

For computing resource we measure by usage in terms of time and the power of computing resource.

For a storage resource we measure by usage in terms of bytes (giga bytes) and bandwidth used in data transfer.

Another important aspect of measuring a cloud service is its availability. A cloud provider has to specify the service level agreement (SLA) for the
time for which service will be available in cloud.
```

<sub>Source: adavance interview questions; quetions </sub>

## 111. What is a System integrator in Cloud computing?

```text
Often an organization does not know all the options available in a Cloud computing environment. Here comes the role of a System Integrator (SI)
who specializes in implementing Cloud computing environment.

SI creates the strategy of cloud setup. It designs the cloud platform for the use of its client. It creates the cloud architecture for the business need of
client.

SI oversees the overall implementation of cloud strategy and plan. It also guides the client while choosing the right options in cloud computing
platform.
```

<sub>Source: adavance interview questions; quetions </sub>

## 112. What is Serverless architecture?

```text
Serverless Architecture is a term that refers to following:
         I. An Application that depends on a third-party service.
        II. An Application in which Code is run on ephemeral containers.

In AWS, Lambda is a popular service to implement Serverless architecture.
Another concept in Serverless Architecture is to treat code as a service or Function as a Service (FAAS). We just write code
that can be run on any environment or server without the need of specifying which server should be used to run this code.
```

<sub>Source: 300 devops ; adavance interview questions; devops over all/1785088617045; devops over all/300+ Devops scenario; quetions </sub>

## 113. How is Cloud computing different from computing for mobile devices?

```text
Since Mobile devices are getting connected to the Internet in large numbers, we often use Cloud computing for Mobile devices.

In mobile applications, there can be sudden increase in traffic as well as usage. Even some applications become viral very soon. This leads to very
high load on application.

In such a scenario, it makes sense to use Cloud Computing for mobile devices.

Also mobile devices keep changing over time, it requires standard interfaces of cloud computing for handling multiple mobile devices.
```

<sub>Source: adavance interview questions; quetions </sub>

## 114. Do you think Cloud Computing is a software application or a hardware service?

```text
Cloud Computing is neither a software application nor a hardware service. Cloud computing is a system architecture that can be used to implement
software as well as hardware strategy of an organization.

Cloud Computing is a highly scalable, highly available and cost effective solution for software and hardware needs of an application.

Cloud Computing provides great ease of use in running the software in cloud environment. It is also very fast to implement compared with any
other traditional strategy.
```

<sub>Source: adavance interview questions; quetions </sub>

## 115. How will you secure the application data for transport in a cloud environment?

```text
With ease of use in Cloud environment comes the important aspect of keeping data secure. Many organizations have data that is transferred from
their traditional datacenter to Cloud datacenter.

During the transit of data it is important to keep it secure. Once of the best way to secure data is by using HTTPS protocol over Secure Socket
Layer (SSL).

Another important point is to keep the data always encrypted. This protects data from being accessed by any unauthorized user during transit.
```

<sub>Source: adavance interview questions; quetions </sub>

## 116. Why do we use API in cloud computing environment?

```text
Application Programming Interfaces (API) is used in cloud computing environment for accessing many services. APIs are very easy to use. They
provide a quick option to create different set of applications in cloud environment.
An API provides a simple interface that can be used in multiple scenarios.

There are different types of clients for cloud computing APIs. It is easier to serve different needs of multiple clients with APIs in cloud computing
environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 117. What is the first character of the output in ls –l command ?

```text
We use ls -l command to list the files and directories in a directory. With -l option we get long listing format.

In this format the first character identifies the entry type. The entry type can be one of the following:

       b Block special file
       c Character special file
       d Directory
       l Symbolic link
       s Socket link
       p FIFO
       - Regular file

In general we see d for directory and - for a regular file.
```

<sub>Source: adavance interview questions; quetions </sub>

## 118. What are the main advantages of PaaS?

```text
The advantages of PaaS are:

         I. It allows development work on higher level programming with very less complexity.
        II. Teams can focus on just the development of the application that makes the application very effective.
       III. Maintenance and enhancement of the application is much easier.
       IV. It is suitable for situations in which multiple developers work on a single project but are not co-located.
```

<sub>Source: adavance interview questions; quetions </sub>

## 119. What resources are provided by Infrastructure as a Service (IAAS) provider?

```text
An IAAS provider can give physical, virtual or both kinds of resources. These resources are used to build cloud.

IAAS provider handles the complexity of maintaining and deploying these services.

IAAS provider also handles security and backup recovery for these services. The main resources in IAAS are servers, storage, routers, switches
and other related hardware etc.
```

<sub>Source: adavance interview questions; quetions </sub>

## 120. What is CaaS?

```text
CaaS is also known as Communication as a Service. It is available in Telecom domain. One of the examples for CaaS is Voice Over IP (VoIP).

CaaS offers business features like desktop call control, unified messaging, and fax via desktop.

CaaS also provides services for Call Center automation like- IVR, ACD, call recording, multimedia routing and screen sharing.
```

<sub>Source: adavance interview questions; quetions </sub>

## 121. What is Chaos Monkey in DevOps?

```text
Chaos Monkey is a concept made popular by Netflix. In Chaos Monkey, we intentionally try to shut down the services or
create failures. By failing one or more services, we test the reliability and recovery mechanism of the Production architecture.
It checks whether our applications and deployment have survival strategy built into it or not.
```

<sub>Source: adavance interview questions; quetions </sub>

## 122. What is the benefit of Platform as a Service?

```text
Platform as a service (PaaS) is a kind of cloud computing service. A PaaS provider offers a platform on which clients can develop, run and
manage applications without the need of building the infrastructure.

In PAAS clients save time by not creating and managing infrastructure environment associated with the app that they want to develop.
```

<sub>Source: adavance interview questions; quetions </sub>

## 123. Why Type-1 Hypervisor has better performance than Type-2 Hypervisor?

```text
Type-1 Hypervisor has better performance than Type-2 hypervisor because Type-1 hypervisor skips the host operating system and it runs directly
on host hardware. So it can utilize all the resources of host machine.

In cloud computing Type-1 hypervisors are more popular since Cloud servers may need to run multiple operating system images.
```

<sub>Source: adavance interview questions; quetions </sub>

## 124. Why Automated Testing is a must requirement for DevOps?

```text
In DevOps approach we release software with high frequency to production. We have to run tests to gain confidence on the
quality of software deliverables.
Running tests manually is a time taking process. Therefore, we first prepare automation tests and then deliver software. This
ensures that we catch any defects early in our process.
```

<sub>Source: adavance interview questions; quetions </sub>

## 125. What is the scenario in which public cloud is preferred over private cloud?

```text
In a startup mode often we want to test our idea. In such a scenario it makes sense to setup application in public cloud. It is much faster and
cheaper to use public cloud over private cloud.

Remember security is a major concern in public cloud. But with time and changes in technology, even public cloud is very secure.
```

<sub>Source: adavance interview questions; quetions </sub>

## 126. What is the main disadvantage of PaaS?

```text
Biggest disadvantage of PaaS is that a developer can only use the tools that PaaS provider makes available. A developer cannot use the full range
of conventional tools.

Some PaaS providers lock in the clients in their platform. This also decreases the flexibility of clients using PaaS.
```

<sub>Source: adavance interview questions; quetions </sub>

## 127. What is the difference between Multi-tasking and Multi-user environment?

```text
In a Multi-tasking environment, same user can submit more than one tasks and operating system will execute them at the same time.

In a Multi-user environment, more than one user can interact with the operating system at the same time.
```

<sub>Source: adavance interview questions; quetions </sub>

## 128. Can you explain the differences between Agile and DevOps?

```text
Agile is focused on the development process itself -- breaking work into sprints and delivering working software
iteratively, with feedback coming mainly from stakeholders after each sprint. DevOps extends that same iterative
philosophy across the entire lifecycle, including deployment and operations, requiring collaboration between dev,
ops, and QA, and leaning heavily on automation for build, test, and deployment rather than the more manual testing
Agile alone implies. DevOps also closes the feedback loop continuously from production itself -- performance
monitoring, real user behavior -- not just from a sprint review.

          KEY POINTS TO MENTION
          • Agile: iterative development, sprint-based, stakeholder feedback
          • DevOps: full lifecycle, dev+ops+QA collaboration, heavy automation, continuous production feedback
```

<sub>Source: 300 devops ; all devops interview; devops over all/1785088563664; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 129. environment?

```text
IaC manages and provisions infrastructure through machine-readable configuration files instead of manual,
interactive setup. It gives consistency across environments, efficiency through automation instead of manual
intervention, easy scalability by replicating components, version control and audit trails for infrastructure just like
application code, and a shared language for collaboration between teams.

          KEY POINTS TO MENTION
          • Consistency, efficiency, scalability, version control, collaboration
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 130. How do you troubleshoot an application using logs?

```text
Centralize all logs in one place first, then search specifically for errors or exceptions in the relevant time window,
trace a request through multiple services by correlating request or user IDs, examine the context leading up to the
error -- resource constraints, failed dependencies -- filter by severity to focus on what matters, and rely on consistent
structured log formats so parsing and searching stays easy.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 131. What is DevOps, and why is it important?

```text
DevOps is a set of practices that bridges development and operations by automating and integrating the processes
between them, so collaboration improves and software ships faster without sacrificing reliability. It matters because it
shortens development cycles, improves release efficiency through CI/CD and monitoring, and builds a culture where
teams own quality end to end instead of throwing code over a wall.
```

<sub>Source: all devops interview; devops over all/1785088563664; devops over all/Ace Your DevOps Interview</sub>

## 132. What are Sticky Sessions and how are they used in DevOps?

```text
Sticky sessions configure a load balancer to consistently route a given user's requests to the same backend
instance, which matters for stateful applications that store session data locally rather than in a shared external store.
I generally prefer designing stateless services that don't need sticky sessions at all, since they scale and fail over
more cleanly.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 133. How does a DMZ (Demilitarized Zone) apply in DevOps?

```text
A DMZ isolates public-facing services in their own network segment, acting as a buffer between the internet and
internal, more sensitive networks. I've used this pattern for production environments where the public-facing load
balancer or API gateway sits in the DMZ while backend services stay fully isolated from direct internet exposure.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 134. What are the different components of Selenium?

```text
Selenium WebDriver provides the programming interface for writing and executing test scripts; Selenium IDE is a
browser extension for recording and playing back tests; Selenium Grid enables parallel test execution across
machines and browsers; and Selenium RC is the older, largely deprecated component WebDriver has replaced.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 135. 255.255.255.128?

```text
255.255.255.0, a /24, allows 256 addresses with 254 usable hosts and is typical for a moderately sized network.
255.255.255.128, a /25, splits that same original /24 space into two subnets of 128 addresses each, 126 usable
hosts, which I'd use when I want two smaller isolated segments instead of one larger flat one.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 136. What is the role of Selenium in the testing pyramid?

```text
Selenium sits in the UI testing layer, handling end-to-end validation of user interactions, and should complement --
not replace -- unit tests at the base and integration tests in the middle. Using it wisely within that pyramid, rather than
over-relying on it, optimizes both coverage and test-suite speed.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 137. How does Split-Horizon work in DevOps?

```text
Split-horizon DNS resolves the same domain name differently depending on whether the query comes from inside or
outside the network, which I've used to let internal services reach each other via internal IPs while external users are
routed through a public-facing endpoint for the same hostname.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 138. How do you handle exceptions in Selenium?

```text
Try-catch blocks around test code to catch exceptions like NoSuchElementException or TimeoutException, logging
frameworks to capture error messages and stack traces, and capturing screenshots on failure with TakesScreenshot
for visual evidence of what the app looked like at the time of failure.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 139. Can you explain how you would use Selenium Grid for testing?

```text
Start the Selenium Grid Hub as the central control point, register multiple nodes specifying available browsers and
versions, point test scripts at the Grid Hub instead of a local driver, and run the tests -- the hub distributes them
across nodes based on requested browser and capabilities.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 140. How do you ensure the maintainability of Selenium test scripts?

```text
The Page Object Model separates locators and page interactions from test logic, so a UI change only requires
updating one page object. I also modularize tests into reusable methods, use consistent naming conventions, and
keep everything in version control to track changes and collaborate.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 141. How do you handle synchronization issues in Selenium tests?

```text
Implicit waits set a default wait time for elements, explicit waits (WebDriverWait) wait for a specific condition before
proceeding -- more flexible than implicit waits -- and fluent waits let me define polling frequency and which exceptions
to ignore during the wait period.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 142. What is an Access Control List (ACL) in DevOps?

```text
An ACL restricts access to specific resources based on rules, and I commonly define these as part of
infrastructure-as-code configurations -- like a Network ACL in a VPC -- to enforce secure access at the subnet level
as code rather than a manually managed console setting.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 143. What is Load Balancing?

```text
Load balancing distributes incoming traffic across multiple servers so no single instance is overwhelmed, and it's also
what gives me automatic health-check-based failover -- an unhealthy instance simply stops receiving traffic without
anyone manually intervening.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 144. What is Packet Filtering in DevOps?

```text
Packet filtering inspects individual packets against a rule set and allows or blocks them accordingly -- it's the
fundamental mechanism behind both traditional firewalls and cloud security groups, enforcing which traffic is allowed
to reach an application.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 145. What is the role of a Hub in DevOps?

```text
A hub is a basic networking device that broadcasts everything it receives to all connected ports -- I've only really
seen these in small test environments or legacy office networks, since switches are strictly better for anything beyond
the simplest setup.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 146. How is Multicast used in DevOps?

```text
Multicast efficiently delivers the same data to multiple receivers simultaneously without duplicating traffic for each
one, which is useful in environments like Kubernetes clusters where certain real-time state updates need to reach
many nodes at once.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 147. How are Broadcast Domains relevant to DevOps?

```text
A broadcast domain is the set of devices that receive broadcast traffic from each other, and keeping these
appropriately scoped in network design minimizes unnecessary traffic and avoids performance issues that come
from an overly large flat network.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 148. How can you run Selenium tests in headless mode?

```text
Configure the browser driver's options for headless execution -- for Chrome, adding the --headless argument to
ChromeOptions before initializing the driver -- so tests run without a GUI, which is exactly what's needed in a CI/CD
environment.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 149. project?

```text
The os module reads environment variables directly -- os.getenv("DATABASE_URL", "default_value") -- and for
more structured or sensitive management I'd use something like python-dotenv locally or Docker secrets in
containerized deployments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 150. What is the function of the Cloud Controller Manager?

```text
It manages cloud-provider-specific logic -- provisioning load balancers, managing node instances, handling
persistent storage integration -- keeping that vendor-specific logic decoupled from the core Kubernetes components.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 151. What is an Egress-Only Internet Gateway?

```text
It's specifically for IPv6 traffic -- it allows outbound connectivity from a VPC while blocking any unsolicited inbound
traffic, functioning as the IPv6 equivalent of what a NAT Gateway does for IPv4.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 152. How would you find all files modified in the last 7 days in a directory?

```text
find /path/to/directory -mtime -7 uses the -mtime option to filter by modification time within the last 7 days.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 153. Install Node.js

```text
curl -sL
https://deb.nodesource.com/setup_14.x | bash
-
apt-get install -y nodejs
```

<sub>Source: cloud_computing/comands</sub>

## 154. Run a Command on Multiple Servers

```text
parallel-ssh -h hosts.txt -l username -i
"command"
```

<sub>Source: cloud_computing/comands</sub>

## 155. Create a RAM Disk

```text
mount -t tmpfs -o size=512M tmpfs
/mnt/ramdisk
```

<sub>Source: cloud_computing/comands</sub>

## 156. Check Failed Login Attempts

```text
cat /var/log/auth.log | grep "Failed
password"
```

<sub>Source: cloud_computing/comands</sub>

## 157. Disk Usage

```text
apt-get update
apt-get install package_name
```

<sub>Source: cloud_computing/comands</sub>

## 158. Archive and Compress

```text
tar -czvf archive.tar.gz /path/to/directory
```

<sub>Source: cloud_computing/comands</sub>

## 159. Find and Replace in Files

```text
sed -i 's/old_text/new_text/g' filename
```

<sub>Source: cloud_computing/comands</sub>

## 160. Text Search

```text
grep -r "pattern" /path/to/search
```

<sub>Source: cloud_computing/comands</sub>

## 161. Limit CPU Usage

```text
cpulimit -e process_name -l 50
```

<sub>Source: cloud_computing/comands</sub>

## 162. Check Service Status

```text
systemctl status service_name
```

<sub>Source: cloud_computing/comands</sub>

## 163. Find Large Files

```text
find / -type f -size +100M
```

<sub>Source: cloud_computing/comands</sub>

## 164. Check OpenVPN Status

```text
systemctl status openvpn
```

<sub>Source: cloud_computing/comands</sub>

## 165. System Logs

```text
tail -f /var/log/syslog
```

<sub>Source: cloud_computing/comands</sub>

## 166. Generate Random Password

```text
openssl rand -base64 12
```

<sub>Source: cloud_computing/comands</sub>

## 167. Install Nginx

```text
apt-get install nginx
```

<sub>Source: cloud_computing/comands</sub>

## 168. Run a Command at Regular Intervals

```text
watch -n 1 command
```

<sub>Source: cloud_computing/comands</sub>

## 169. List Open Files by User:

```text
lsof -u username
```

<sub>Source: cloud_computing/comands</sub>

## 170. Check RAID Status

```text
cat /proc/mdstat
```

<sub>Source: cloud_computing/comands</sub>

## 171. System Upgrades

```text
apt-get upgrade
```

<sub>Source: cloud_computing/comands</sub>

## 172. What is dorny/paths-filter action?

```text
A popular community action that detects which paths changed, enabling conditional job

execution in monorepos.                         a

- uses: dorny/paths-filter@v3     by Arvind Verm
   id: changes
   with:
      filters: |
         api:
             - 'services/api/**'
         web:
             - 'services/web/**'

d Q455. What is GitHub Actions OpenID Connect (OIDC)?
are Allows workflows to authenticate to cloud providers (AWS, Azure, GCP) without storing long-lived
Prep credentials. The workflow exchanges a short-lived JWT token for cloud credentials.

SECTION 13: SECURITY IN DEVOPS /
        DEVSECOPS (25 Questions)
```

<sub>Source: devops interview</sub>

## 173. What is image signing and verification?

```text
a

Cryptographically signing Docker images to verify they haven't been tampered with. Tools: cosign

rm (Sigstore), Notary. Kubernetes can enforce that only signed images are allowed via admission
Ve controllers.
d Q465. What is Cosign?
rvin A tool for signing, verifying, and storing signatures for container images and other artifacts. Part
by A of the Sigstore project — enables keyless signing using OIDC identity.
```

<sub>Source: devops interview</sub>

## 174. What is a composite action?

```text
a

m A reusable action made of multiple steps defined in an action.yml file. Shareable across
Ver workflows and repositories.
d Q433. What is the jobs.<job_id>.outputs feature?
vin Passes data from one job to another in the same workflow.
by Ar jobs:
build:

 d outputs:
  re image-tag: ${{ steps.build.outputs.tag }}
a deploy:
 ep needs: build
 Pr steps:
- run: echo "Deploying ${{ needs.build.outputs.image-tag }}"
```

<sub>Source: devops interview</sub>

## 175. What is the lineinfile module?

```text
ind Ensures a specific line is present or absent in a file. Uses regex to find the line.
Arv - lineinfile:

  by path: /etc/ssh/sshd_config
      regexp: '^#MaxAuthTries'

  ed line: 'MaxAuthTries 3'
par Q344. What is with_items vs loop in Ansible?
Pre Both iterate over a list. loop is the modern replacement for with_items (Ansible

2.5+). with_items flattens nested lists; loop doesn't by default.
```

<sub>Source: devops interview</sub>

## 176. What is an ECR lifecycle policy?

```text
Automatically removes old Docker images based on rules.

          {                         Page 32Poafg2e7342 of 274
             "rules": [{
                "rulePriority": 1,
                "selection": {

         "tagStatus": "untagged",
         "countType": "sinceImagePushed",
         "countUnit": "days",
         "countNumber": 7
      },
      "action": { "type": "expire" }
   }]
}
```

<sub>Source: devops interview</sub>

## 177. What is the template module?

```text
Renders a Jinja2 template file and copies it to the target host. Variables from Ansible are available
in the template.

          - template:                               Page 65Poafg2e7645 of 274
                src: nginx.conf.j2
                dest: /etc/nginx/nginx.conf
                mode: '0644'

validate: nginx -t -c %s
```

<sub>Source: devops interview</sub>

## 178. How do you migrate a monolith application to microservices with zero downtime?

```text
Use the Strangler Fig pattern: 1) Put a proxy/API gateway in front of the monolith. 2) Extract one
service at a time — start with the least coupled. 3) Route traffic for the extracted feature to the
new service via the proxy. 4) Verify with feature flags. 5) Repeat until monolith is empty. Never do
a big-bang rewrite.
```

<sub>Source: devops interview</sub>

## 179. What is the CAP theorem?

```text
A distributed system can only guarantee two of three: Consistency (all nodes see the same
data), Availability (every request gets a response), Partition tolerance (system works despite
network failures). In practice, partition tolerance is required, so systems choose CP (Zookeeper,
etcd) or AP (Cassandra, DynamoDB).
```

<sub>Source: devops interview</sub>

## 180. What is the assert module?

```text
d Validates conditions and fails with a custom message if they're not met. Used for input validation
in at the start of playbooks.
Arv - assert:

  by that:
   - app_version is defined

 d - app_version | length > 0
Prepare fail_msg: "app_version must be provided"

SECTION 10: TERRAFORM (40 Questions)
```

<sub>Source: devops interview</sub>

## 181. What is a TopologySpreadConstraint?

```text
Distributes Pods evenly across nodes, zones, or regions.

topologySpreadConstraints:
   - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
         matchLabels:
             app: my-api
```

<sub>Source: devops interview</sub>

## 182. What is predict_linear() in PromQL?

```text
Predicts the future value of a metric using linear regression.

predict_linear(node_filesystem_free_bytes[6h], 24 * 3600) # Predict disk
space in 24 hours

Used in alerts: "disk will be full in less than 4 hours."

                                  a
```

<sub>Source: devops interview</sub>

## 183. What is Terratest?

```text
A Go library for writing automated tests for Terraform modules. Deploys real infrastructure, runs
assertions, then destroys it. The gold standard for infrastructure testing.

SECTION 11: AZURE DEVOPS (25
                 Questions)
```

<sub>Source: devops interview</sub>

## 184. What is include_tasks vs import_tasks?

```text
import_tasks: static inclusion — tasks are loaded at parse time. Tags and conditions apply to
individual tasks. include_tasks: dynamic inclusion — evaluated at runtime. Allows conditionally
including different task files.
```

<sub>Source: devops interview</sub>

## 185. What is an error budget?

```text
The allowed amount of unreliability in a service. Error Budget = 1 - SLO. If SLO = 99.9%, error
budget = 0.1% = 43.8 minutes/month of allowed downtime. When the error budget is exhausted,
new feature deployments pause.
```

<sub>Source: devops interview; devops over all/1785088617045</sub>

## 186. What is the push.paths trigger filter?

```text
Triggers the workflow only when specific file paths are changed.

on:
   push:
      paths:
         - 'src/**'
         - 'package.json'
      paths-ignore:
         - 'docs/**'

                                  a
```

<sub>Source: devops interview</sub>

## 187. What is Kyverno?

```text
A policy engine for Kubernetes written in Go, with policies expressed as Kubernetes resources (no

          Rego needed). Supports validation, mutation, and generation of resources.     Page 42Poafg2e7442 of 274
```

<sub>Source: devops interview</sub>

## 188. What is a distroless image?

```text
A minimal container image that contains only the application and its runtime dependencies — no
shell, no package manager, no OS utilities. Reduces attack surface significantly.
Example: gcr.io/distroless/java.
```

<sub>Source: devops interview</sub>

## 189. What is OPA Gatekeeper?

```text
An admission controller that enforces custom policies written in Rego. Example policies: all
images must come from approved registries, all containers must have resource limits, no
privileged containers.
```

<sub>Source: devops interview</sub>

## 190. What is telepresence?

```text
Allows running a single service locally while connected to a remote Kubernetes cluster. Your local
service intercepts traffic meant for the remote service — debug with real traffic and
dependencies.
```

<sub>Source: devops interview</sub>

## 191. What is irate() vs rate() in PromQL?

```text
rate() calculates the per-second average over the time window — more stable. irate() uses
only the last two data points — more responsive to spikes. Use rate() for alerting, irate() for
dashboards.
```

<sub>Source: devops interview</sub>

## 192. What is the principle of immutable infrastructure?

```text
Never modifying running servers — replace them with new ones instead. Eliminates configuration
drift and makes deployments reproducible. Containers and auto-scaling groups make this
practical.
```

<sub>Source: devops interview</sub>

## 193. What is Fluent Bit?

```text
An ultra-lightweight log processor and forwarder written in C. ~1MB memory footprint — ideal
as a DaemonSet in Kubernetes. Often used as the shipper with Fluentd or Loki as the aggregator.
```

<sub>Source: devops interview</sub>

## 194. What is Tilt?

```text
A local Kubernetes development environment tool. Watches source code, rebuilds/syncs changes
to running containers without full rebuilds. Faster iteration than Skaffold for some workflows.
```

<sub>Source: devops interview</sub>

## 195. How do you check CPU and memory usage in real time?

```text
top       # Basic, built-in                           a
htop      # Better UI
vmstat 1  by Arvind Verm # Per-second CPU/memory stats

          Prepared

SECTION 2: JENKINS (50 Questions)
```

<sub>Source: devops interview</sub>

## 196. What is KubeVirt?

```text
A Kubernetes extension for running virtual machines alongside containers on the same cluster.
Useful for migrating VM-based workloads to Kubernetes without full containerization.
```

<sub>Source: devops interview</sub>

## 197. What is VictoriaMetrics?

```text
A high-performance, cost-effective time-series database compatible with Prometheus remote
write. Uses 7-10x less storage than Prometheus and handles much higher ingestion rates.
```

<sub>Source: devops interview</sub>

## 198. What is Knative?

```text
A Kubernetes-based platform for serverless workloads. Provides auto-scaling to zero, event-
driven invocation, and traffic splitting. Used by Google Cloud Run under the hood.
```

<sub>Source: devops interview</sub>

## 199. What is Skaffold?

```text
A command-line tool that automates the build-push-deploy cycle during local Kubernetes

development. Detects file changes, rebuilds images, and redeploys automatically.
```

<sub>Source: devops interview</sub>

## 200. What is LogQL?

```text
Loki's query language, similar to PromQL. Used to query, filter, and aggregate log streams.

{namespace="production", app="api"} |= "ERROR" | json | latency > 2000
```

<sub>Source: devops interview</sub>

## 201. What is Molecule?

```text
A testing framework for Ansible roles. Creates temporary instances (Docker, Vagrant, cloud VMs),

runs the role, verifies the result, then destroys the instances.
```

<sub>Source: devops interview</sub>

## 202. What is MTTR (Mean Time To Recovery)?

```text
Average time to restore service after a failure. A key SRE metric. Reduced by better alerting,
automated rollbacks, runbooks, and practiced incident response.
```

<sub>Source: devops interview</sub>

## 203. What is conventional versioning (SemVer)?

```text
MAJOR.MINOR.PATCH — 2.4.1. MAJOR: breaking change. MINOR: new feature, backward-
compatible. PATCH: bug fix, backward-compatible. Pre-release: 1.0.0-alpha.1.
```

<sub>Source: devops interview</sub>

## 204. What is a self-hosted runner group?

```text
A collection of self-hosted runners assigned to specific organizations or repositories. Used for
access control — only certain repos can use certain runners.
```

<sub>Source: devops interview</sub>

## 205. What is Portainer?

```text
A lightweight management UI for Docker and Kubernetes. Provides a web interface for managing
containers, images, volumes, and networks without using the CLI.
```

<sub>Source: devops interview</sub>

## 206. What does 2>&1 mean in shell?

```text
a

Redirects stderr (file descriptor 2) to wherever stdout (file descriptor 1) is currently pointing. Used

Verm to capture both stdout and stderr together.
```

<sub>Source: devops interview</sub>

## 207. What is act?

```text
A tool that runs GitHub Actions workflows locally using Docker. Test your workflows without
pushing to GitHub.

act -j build # Run the 'build' job locally
```

<sub>Source: devops interview</sub>

## 208. What is lifecycle { create_before_destroy = true }?

```text
Creates the replacement resource before destroying the old one. Required for resources that
can't have a brief downtime (security groups, certificates).
```

<sub>Source: devops interview</sub>

## 209. What is /etc/passwd and what does it contain?

```text
A file containing user account information: username, UID, GID, home directory, and default shell.
Passwords are stored as x (pointing to /etc/shadow).
```

<sub>Source: devops interview</sub>

## 210. What is lifecycle { prevent_destroy = true }?

```text
Prevents terraform destroy from deleting the resource. Throws an error if you try. Use on
databases, S3 buckets, and other critical resources.
```

<sub>Source: devops interview</sub>

## 211. What does increase() do in PromQL?

```text
Returns the increase in a counter over a time range.

increase(http_requests_total[1h]) # Total new requests in the last hour
```

<sub>Source: devops interview</sub>

## 212. How do you check available disk space?

```text
Page 6 oPfa2g7e46 of 274

df -h     # Human-readable disk usage

du -sh /var/* # Size of each subdirectory
```

<sub>Source: devops interview</sub>

## 213. What is a workflow_dispatch trigger?

```text
Allows manually triggering a workflow from the GitHub UI or API, optionally with input
parameters.
```

<sub>Source: devops interview</sub>

## 214. What is the difference between sh and bat steps?

```text
sh runs shell commands on Unix/Linux agents. bat runs batch commands on Windows agents.
```

<sub>Source: devops interview</sub>

## 215. How do you run a command in the background and keep it running after logout?

```text
nohup ./my-script.sh &
# or better:
screen -S mysession ./my-script.sh
```

<sub>Source: devops interview</sub>

## 216. What is RTO and RPO in disaster recovery?

```text
o RTO: Recovery Time Objective (time to restore services).

o RPO: Recovery Point Objective (maximum acceptable data loss).
```

<sub>Source: devops over all/1785088617045</sub>

## 217. How do you prevent deployment failures?

```text
o Implement automated testing, rollback strategies, and feature flags.

11. GitOps & Infrastructure Automation
```

<sub>Source: devops over all/1785088617045</sub>

## 218. What is an API Gateway in cloud environments?

```text
o A managed service for routing, securing, and monitoring API requests.

16. Advanced Networking & Security
```

<sub>Source: devops over all/1785088617045</sub>

## 219. How do you reduce cloud costs in a DevOps environment?

```text
o Use auto-scaling, spot instances, and cost monitoring tools.

19. Incident Management & Disaster Recovery
```

<sub>Source: devops over all/1785088617045</sub>

## 220. What is a sidecar pattern in microservices?

```text
o Deploying an auxiliary container alongside the main service for logging, monitoring, or
    security.
```

<sub>Source: devops over all/1785088617045</sub>

## 221. What are emerging trends in DevOps for 2025?

```text
- AI-driven automation, GitOps adoption, enhanced Kubernetes security, and observability

improvements.
```

<sub>Source: devops over all/1785088617045</sub>

## 222. How do you protect against DDoS attacks?

```text
o Use CDNs, rate limiting, and AWS Shield/Cloudflare protections.

17. DevOps Culture & Processes
```

<sub>Source: devops over all/1785088617045</sub>

## 223. What are feature flags?

```text
o A mechanism for toggling features on/off in production.

18. Performance Optimization
```

<sub>Source: devops over all/1785088617045</sub>

## 224. What are blameless postmortems?

```text
Incident reviews focused on learning rather than blaming.
10. Advanced CI/CD Concepts
```

<sub>Source: devops over all/1785088617045</sub>

## 225. What are service-level objectives (SLOs)?

```text
Targets for system performance and availability.

8. Security in DevOps (DevSecOps)
```

<sub>Source: devops over all/1785088617045</sub>

## 226. How do you test disaster recovery in DevOps?

```text
o Conduct failover tests and simulate outages.

20. Miscellaneous & Future Trends
```

<sub>Source: devops over all/1785088617045</sub>

## 227. How do you handle failures in a DevOps environment?

```text
o Implement rollback strategies, blameless postmortems, and chaos engineering.
```

<sub>Source: devops over all/1785088617045</sub>

## 228. What is Policy-as-Code?

```text
o Defining security and compliance policies in code (e.g., OPA, AWS SCPs).
```

<sub>Source: devops over all/1785088617045</sub>

## 229. What are key DevOps KPIs?

```text
o Deployment frequency, mean time to recover (MTTR), change failure rate.
```

<sub>Source: devops over all/1785088617045</sub>

## 230. What is AIOps?

```text
o AI-driven operations that automate incident detection and resolution.
```

<sub>Source: devops over all/1785088617045</sub>

## 231. How do you implement DevOps in a large enterprise?

```text
o Start with CI/CD adoption, IaC, monitoring, and DevSecOps practices.
```

<sub>Source: devops over all/1785088617045</sub>

## 232. What are the benefits of serverless computing?

```text
o Auto-scaling, cost efficiency, and reduced operational overhead.
```

<sub>Source: devops over all/1785088617045</sub>

## 233. How do you secure microservices communication?

```text
o Use TLS encryption, API gateways, and mutual TLS authentication.
```

<sub>Source: devops over all/1785088617045</sub>

## 234. What is a postmortem in DevOps?

```text
o A retrospective analysis of an incident to prevent recurrence.
```

<sub>Source: devops over all/1785088617045</sub>

## 235. What is a CDN, and why is it used?

```text
o A Content Delivery Network caches content to reduce latency.
```

<sub>Source: devops over all/1785088617045</sub>

## 236. What is a runbook in DevOps?

```text
o A predefined set of procedures for handling incidents.
```

<sub>Source: devops over all/1785088617045</sub>

## 237. What is FinOps in cloud computing?

```text
o Financial operations to optimize cloud spending.
```

<sub>Source: devops over all/1785088617045</sub>

## 238. What is the difference between “pets vs cattle” analogy in infrastructure?

```text
Pets: Individually maintained servers (traditional approach).
Cattle: Disposable, identical servers (cloud-native approach). If one fails,
replace it.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 239. Explain the DevOps lifecycle.

```text
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
Continuous feedback loops feed improvements back to the planning phase.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 240. What is the difference between NodePort and LoadBalancer?

```text
NodePort: Exposes service on all nodes at a fixed port (manual LB).
LoadBalancer: Uses cloud LB for automatic external access.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 241. What is shift-left testing in DevOps?

```text
Testing early in the development cycle to catch defects sooner.
Implemented using unit tests, automated tests in CI.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 242. How do you implement zero trust in DevOps?

```text
No implicit trust; verify every user, device, and request.

SECTION 9: General DevOps Methodologies
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 243. What is a WAF?

```text
Web Application Firewall that blocks attacks like SQL injection, XSS.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 244. Using requests for Rate-Limited APIs

```text
● Handle rate limiting in API requests: python import requests import time url = 'https://api.example.com/data' while True: response = requests.get(url) if response.status_code == 200: print(response.json()) break elif response.status_code == 429: # Too Many Requests time.sleep(60) # Wait a minute before retrying else: print('Error:', response.status_code) break
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 245. Creating a Simple API with FastAPI

```text
● Using FastAPI for high-performance APIs: python from fastapi import FastAPI app = FastAPI() @app.get('/items/{item_id}') async def read_item(item_id: int): return {'item_id': item_id} if __name__ == '__main__': import uvicorn uvicorn.run(app, host='0.0.0.0', port=8000)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 246. Using pyngrok for Tunneling

```text
● Create a tunnel to expose a local server: python from pyngrok import ngrok # Start the tunnel public_url = ngrok.connect(5000) print('Public URL:', public_url) # Keep the tunnel open input('Press Enter to exit...')
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 247. Using Fabric for Remote Execution

```text
● Running commands on a remote server: python from fabric import Connection conn = Connection(host='user@hostname', connect_kwargs={'password': 'your_password'}) conn.run('uname -s')
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 248. Using Jinja2 for Configuration Templates

```text
● Render configuration files with Jinja2: python

from jinja2 import Template template = Template('Hello, {{ name }}!') rendered = template.render(name='DevOps') print(rendered)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 249. Variable Management: variable "region" { default = "us-west-2" }

```text
provider "aws" { region = var.region }
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 250. Creating a Simple Message Queue with RabbitMQ

```text
● Send and receive messages using pika:
    python

    import pika

    # Sending messages
    connection =
    pika.BlockingConnection(pika.ConnectionParameters('localhost'))
    channel = connection.channel()
    channel.queue_declare(queue='hello')

    channel.basic_publish(exchange='', routing_key='hello', body='Hello
    World!')
    connection.close()

    # Receiving messages
    def callback(ch, method, properties, body):

       print("Received:", body)

    connection =
    pika.BlockingConnection(pika.ConnectionParameters('localhost'))
    channel = connection.channel()
    channel.queue_declare(queue='hello')

    channel.basic_consume(queue='hello', on_message_callback=callback,
    auto_ack=True)
    channel.start_consuming()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 251. Using argparse for Command-Line Arguments

```text
● Parse command-line arguments:

    python

    import argparse

    parser = argparse.ArgumentParser(description='Process some integers.')
    parser.add_argument('integers', metavar='N', type=int, nargs='+',

                   help='an integer for the accumulator')
    parser.add_argument('--sum', dest='accumulate', action='store_const',

                   const=sum, default=max,
                   help='sum the integers (default: find the max)')

    args = parser.parse_args()
    print(args.accumulate(args.integers))
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 252. Creating a Simple CLI Tool with argparse

```text
● Build a command-line interface:
    python

    import argparse

    parser = argparse.ArgumentParser(description='Process some integers.')
    parser.add_argument('integers', metavar='N', type=int, nargs='+', help='an
    integer to be processed')
    parser.add_argument('--sum', dest='accumulate', action='store_const',
    const=sum, default=max, help='sum the integers (default: find the max)')

    args = parser.parse_args()
    print(args.accumulate(args.integers))
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 253. Angular (Frontend)

```text
dockerfile
# Build stage
FROM node:16 AS build
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build --prod
# Production stage using nginx
FROM nginx:alpine
# Copy build artifacts from the build stage
COPY --from=build /app/dist/ /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

Best Practices:
   ● Multi-stage build: separate build and serving phases.
   ● Use nginx:alpine for a minimal serving environment.
   ● Copy only production build files.
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 254. Creating and Sending Emails with smtplib

```text
● Send an email using Python:
    python

    import smtplib
    from email.mime.text import MIMEText

    msg = MIMEText('This is a test email.')
    msg['Subject'] = 'Test Email'
    msg['From'] = sender
    msg['To'] = recipient

    with smtplib.SMTP('smtp.example.com') as server:
       server.login('username', 'password')
       server.send_message(msg)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 255. Handling Configuration Files with configparser

```text
● Reading and writing to INI configuration files:

    python
    import configparser
    config = configparser.ConfigParser()
    config.read('config.ini')
    print(config['DEFAULT']['SomeSetting'])
    config['DEFAULT']['NewSetting'] = 'Value'
    with open('config.ini', 'w') as configfile:

       config.write(configfile)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 256. Using openpyxl for Excel File Manipulation

```text
● Read and write Excel files:

    python

    from openpyxl import Workbook, load_workbook

    # Create a new workbook
    wb = Workbook()
    ws = wb.active
    ws['A1'] = 'Hello'
    wb.save('sample.xlsx')

    # Load an existing workbook
    wb = load_workbook('sample.xlsx')
    ws = wb.active
    print(ws['A1'].value)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 257. File Content and Manipulation

```text
● split: Split files into parts.

    split -l 500 largefile.txt smallfile # Split file into 500-line chunks
● sort: Sort lines in files.sort file.txt # Sort lines alphabetically

    sort -n numbers.txt # Sort numerically
● uniq: Remove duplicates from sorted files.

    sort file.txt | uniq # Remove duplicate lines
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 258. File Transfer

```text
● rsync: Sync files between local and remote systems.
    rsync -avz /local/dir user@remote:/remote/dir
● scp: Securely copy files between hosts.
    scp file.txt user@remote:/path/to/destination # Copy to remote
● ftp: Transfer files using FTP protocol.
    ftp example.com # Connect to FTP server example.com
```

<sub>Source: cloud_computing/comands; devops over all/DevOps Cheat Sheet-3</sub>

## 259. Performance Analysis

```text
● iostat: Display CPU and I/O statistics.
    iostat -d 2 # Show disk I/O stats every 2 seconds
● vmstat: Report virtual memory stats.
    vmstat 1 5 # Display 5 samples at 1-second intervals
● sar: Collect and report system activity information.
    sar -u 5 5 # Report CPU usage every 5 seconds
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 260. WebSocket Client Example

```text
● Creating a WebSocket client with websocket-client:
    python
    import websocket
    def on_message(ws, message):
       print("Received message:", message)
    ws = websocket.WebSocketApp("ws://echo.websocket.org",
                         on_message=on_message)
    ws.run_forever()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 261. File Compression and Decompression

```text
● gzip: Compress files.
    gzip largefile.txt # Compress file with .gz extension
● gunzip: Decompress .gz files.
    gunzip largefile.txt.gz # Decompress file
● bzip2: Compress files with higher compression than gzip.
    bzip2 largefile.txt # Compress file with .bz2 extension
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 262. Using PyYAML for YAML Configuration Files

```text
● Load and dump YAML files:
    python
    import yaml
    # Load YAML file
    with open('config.yaml', 'r') as file:
       config = yaml.safe_load(file)
       print(config)
    # Dump to YAML file
    with open('output.yaml', 'w') as file:
       yaml.dump(config, file)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 263. Advanced File Management

```text
● find: Search files by various criteria.
    find /var -name "*.log" # Find all .log files under /var
    find /home -type d -name "test" # Find directories named "test"
● locate: Quickly find files by name.
    locate apache2.conf # Locate apache2 configuration file
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 264. Advanced Shell Operations

```text
● xargs: Build and execute commands from standard input.
    find . -name "*.txt" | xargs rm # Delete all .txt files

● tee: Read from standard input and write to standard output and files.
    echo "new data" | tee file.txt # Write output to file and terminal
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 265. Automated Code Linting and Formatting (ESLint and Prettier)

```text
Introduction: This script runs ESLint and Prettier to check and automatically
format JavaScript code before deployment. It ensures code quality and consistency.

#!/bin/bash

# Run ESLint
npx eslint . --fix

# Run Prettier
npx prettier --write "**/*.js"
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 266. Environment Variables and Shell Management

```text
● env: Display all environment variables.
    env
● set: Set or display shell options and variables.
    set | grep PATH # Show the PATH variable
● unset: Remove an environment variable.

    unset VAR_NAME # Remove a specific environment variable
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 267. Output Values: outputs.tf

```text
Example:
hcl

output "instance_id" {
 description = "ID of the EC2 instance"
 value = aws_instance.app_server.id

}

output "instance_public_ip" {
 description = "Public IP address of the EC2 instance"
 value = aws_instance.app_server.public_ip
}
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 268. Using schedule for Task Scheduling

```text
● Schedule tasks at regular intervals:

    python

    import schedule
    import time

    def job():
       print("Job is running...")

    schedule.every(10).minutes.do(job)

    while True:
       schedule.run_pending()
       time.sleep(1)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 269. Using matplotlib for Data Visualization

```text
● Plotting a simple graph:

    python

    import matplotlib.pyplot as plt

    x = [1, 2, 3, 4, 5]
    y = [2, 3, 5, 7, 11]

    plt.plot(x, y)
    plt.xlabel('X-axis')
    plt.ylabel('Y-axis')
    plt.title('Simple Plot')
    plt.show()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 270. Others

```text
● env - Display environment variables.
● date - Show or set the system date and time.
● alias - Create command shortcuts.
● source - Execute commands from a file in the current shell.

● sleep - Pause for a specified amount of time.
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 271. Automated Backup with shutil

```text
● Backup files to a specific directory:
    python
    import shutil
    import os
    source_dir = '/path/to/source'
    backup_dir = '/path/to/backup'
    shutil.copytree(source_dir, backup_dir)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 272. Using numpy for Data Analysis

```text
● Performing basic numerical operations:
    python
    import numpy as np
    data = np.array([1, 2, 3, 4, 5])
    mean_value = np.mean(data)
    print("Mean Value:", mean_value)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 273. Input Variables: variables.tf

```text
Example:
hcl

variable "instance_name" {
 description = "Value of the Name tag for the EC2 instance"
 type = string
 default = "ExampleAppServerInstance"
}
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 274. Creating a Virtual Environment with venv

```text
● Programmatically create a virtual environment:
    python
    import venv
    venv.create('myenv', with_pip=True)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 275. Using pytest to Run Tests in Parallel

```text
● Run tests concurrently:
    bash
    pytest -n 4 # Run tests in parallel with 4 workers
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 276. System Administration & Scripting

```text
• Linux commands
• Shell scripting
• Python
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 277. Troubleshooting at 2AM

```text
1. Check metrics (CPU, memory, pods).
      2. Review logs, events, and health probes.
      3. Rollback if degraded.

          Stay calm, restore service, then analyze root cause.

Summary:

Interviewers want reasoning, not recall.
Don’t just say what → explain why and how it behaves in production.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 278. Handling Secrets Securely

```text
• Kubernetes: Sealed Secrets, HashiCorp Vault, KMS.
• Terraform: Use vault provider , never plain text variables.

  Avoid committing .tfstate or secrets to Git.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 279. Mutable vs Immutable Infrastructure

```text
• Mutable: Manual changes (pets).
• Immutable: Rebuild from images (cattle).

  Use image-based deployments for safer, consistent environments.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 280. GitOps

```text
• Declarative and pull-based (ArgoCD, Flux)
• Infrastructure always matches Git.

  GitOps = Git to cluster sync (not CI pushing to cluster).
```

<sub>Source: devops over all/1785088617045; devops over all/Devops Blueprint</sub>

## 281. Scaling

```text
• Horizontal: Add more Pods or instances.
• Vertical: Increase CPU/RAM per node.

  Mention HPA and Cluster Autoscaler.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 282. Recovery Strategy

```text
• Helm rollback or kubectl rollout undo
• Automated rollback using health probes or Jenkins pipeline logic.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 283. what does values.yaml contain?

```text
values.yaml contains configurable parameters for a Helm chart such as
image details (repository and tag), replica count, resource limits
(CPU/memory), service configuration, and environment variables. These
values allow us to customize deployments for different environments like
Dev, UAT, and Production without modifying the Kubernetes manifests.
```

<sub>Source: devopsquestions</sub>

## 284. SCENARIO: Cloud costs suddenly spike 200% overnight. How do you investigate?

```text
Category: Scenario-Based — Cloud Cost / Troubleshooting
My systematic investigation:

1. Check AWS Cost Explorer / Azure Cost Analysis — filter by service, region, and time to find
the spike source.
```

<sub>Source: top20devopsquestions</sub>

## 285. SCENARIO: Production deployment fails mid-rollout. What do you do?

```text
Category: Scenario-Based — Incident Response
Step-by-step incident response:
```

<sub>Source: top20devopsquestions</sub>

