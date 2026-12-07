# Jenkins & CI-CD Interview Questions

331 unique questions (duplicates across source PDFs removed).

---

## 1. What is GitOps and how does it differ from traditional CI/CD push deployment?

```text
GitOps treats Git as the single source of truth for desired infrastructure/application state; an in-cluster agent
(like ArgoCD) continuously pulls and reconciles the cluster to match Git. Traditional CI/CD pushes changes
out to the cluster from the pipeline — GitOps pulls changes in, giving auditability and easy rollback via Git
history.
```

<sub>Source: 100devopsinterview</sub>

## 2. What is a canary deployment and how do you implement one?

```text
A canary deployment routes a small percentage of live traffic to the new version while most traffic still hits the
stable version, monitoring error rates/latency before gradually increasing traffic. Implemented via service mesh
traffic splitting (Istio), weighted load balancer rules, or Kubernetes with tools like Argo Rollouts.
```

<sub>Source: 100devopsinterview</sub>

## 3. What's the difference between GitHub Actions and Jenkins?

```text
Jenkins is a self-hosted, plugin-driven automation server offering full control but requiring you to manage
infrastructure and updates. GitHub Actions is a managed, YAML-based CI/CD tightly integrated with GitHub
repos with less operational overhead but less flexibility than a fully customized Jenkins setup.
```

<sub>Source: 100devopsinterview</sub>

## 4. What are pipeline stages and how do you structure them for speed?

```text
Typical stages: build → test → security scan → package → deploy. To speed things up: run independent jobs
in parallel, cache dependencies between runs, use matrix builds for multi-environment testing, and fail fast on
cheap checks (lint/unit tests) before expensive ones (integration tests).
```

<sub>Source: 100devopsinterview</sub>

## 5. How do you implement a rollback strategy in your pipeline?

```text
Common approaches: keep the last N versioned artifacts/images and redeploy the previous known-good one,
use blue-green or canary deployments so you can switch traffic back instantly, or trigger an automated rollback
on failed health checks post-deployment.
```

<sub>Source: 100devopsinterview</sub>

## 6. Describe a time you improved a CI/CD pipeline's performance.

```text
A strong answer names a concrete before/after (e.g., 'build went from 12 minutes to 4') and the specific
technique used — dependency caching, parallelizing test suites, using a leaner base image, or splitting a
monolithic pipeline into independent jobs.
```

<sub>Source: 100devopsinterview</sub>

## 7. What is your project architecture?

```text
A clean high-level answer:
     • Microservices in EKS
     • CI/CD via Jenkins/GitHub Actions
     • IaC via Terraform
     • Monitoring via Prometheus & Grafana
     • Images in ECR
     • Logs in CloudWatch
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 8. How will you deploy Jenkins in your organization?

```text
4 common approaches:

     1. EC2 installation (manual setup)

     2. Docker container

     3. Helm chart deployment on EKS

     4. Kubernetes YAML manifests
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 9. Lost Jenkins password — how to restore?

```text
• If using Helm:

kubectl exec -it <pod> -- cat
/var/jenkins_home/secrets/initialAdminPassword

     • Reset via admin account
     • Restore backup (if taken)
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 10. Suppose Jenkins pipeline fails — how will you debug?

```text
• Check Console output
• Check agent availability
• Validate credentials
• Check Docker build errors
• Check Git authentication
• Check Stage-specific errors
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 11. How much time will be taken for a Jenkins job completion?

```text
Depends on pipeline stages, application build time, tests, and infra speed.

Typically ranges from 1 minute to 15+ minutes depending on the
complexity.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 12. What plugins do you use in Jenkins?

```text
Common ones:

     • Git
     • Pipeline
     • Credentials
     • Blue Ocean
     • Docker
     • Kubernetes
     • Slack
     • SonarQube
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 13. Jenkins deployed via Helm — how to update plugins?

```text
Two ways:
     1. Update values.yaml → plugin list
     2. Upgrade chart:

helm upgrade jenkins -f values.yaml jenkins/jenkins
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 14. Deployment strategies used?

```text
• Rolling update
• Blue-Green
• Canary
• Recreate
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 15. How do you store secrets in Jenkins?

```text
Use Jenkins Credentials Store + bind via environment variables.

81) Pipeline fails in shell step

Q: Script works locally but fails in Jenkins.
A: Common issues: different PATH, missing permissions, missing env vars.

   echo $PATH
   whoami
   pwd

82) Jenkins webhook not triggering

Q: Git push doesn’t trigger job.
A: Check webhook delivery logs, Jenkins endpoint, network/firewall.

Section D — Docker (111–145)
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 16. What happens during deployment rolling update?

```text
kubectl rollout status deploy/<name>
   kubectl rollout history deploy/<name>

Section F — Terraform (186–205)
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 17. Jenkins agent is offline. How to troubleshoot?

```text
A (commands on agent):

   systemctl status jenkins-agent
   ping <jenkins-master>
   ss -lntp
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 18. How do you tag a release?

```text
git tag -a v1.0 -m "Release v1.0"
   git push origin v1.0
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 19. What are typical Jenkins pipeline stages?

```text
Checkout → Build → Test → Scan → Package → Deploy
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 20. Jenkins Declarative Pipeline

```text
pipeline {
       agent any

       stages {
              stage('Build') {
                     steps {
                             echo 'Building Application...'
                     }
              }

              stage('Test') {
                     steps {
                             echo 'Running Tests...'
                     }

              }

              stage('Deploy') {
                     steps {
                             echo 'Deploying Application...'
                     }

              }
       }
}
```

<sub>Source: 2/DevOps Interview Scripts</sub>

## 21. Deploy Artifacts on a Tomcat Server

```text
Fig. Deploy Artifacts on a Tomcat Server

Build and Deploy on Container. Setup CI/CD with GitHub, Jenkins, Maven & Docker.
• Setting up the docker Environment. • Write DockerFile. • Create an Image and Container on Docker Host. • Integrate Docker Host with Jenkins. • Create CI/CD Job on Jenkins to build and deploy on container. 2. Deploy Artifacts on a Container
Fig. Deploy Artifacts on a Docker Container Build and Deploy on Container. CI/CD with GitHub, Jenkins, Maven, Ansible & Docker.
• Setting up the Ansible Server
```

<sub>Source: 2/DevOps Project </sub>

## 22. Implementation in DevOps Pipelines

```text
Implementing observability and monitoring into your DevOps CI/CD pipelines
ensures proactive visibility across every stage of your software delivery
lifecycle. From code to deployment, telemetry must be baked into the
workflow. This section explores how to embed monitoring and observability
within DevOps pipelines using practical examples and code snippets.

6.1 Integrating Observability in CI/CD Workflows
To ensure observability is automated and continuous, telemetry hooks must
be included in:

   • Build processes
       Capture metrics like build duration, success/failure status.

   • Deployment stages
       Automatically log deployment metadata, like version, environment, and
       timestamp.

   • Post-deployment monitoring
       Enable health checks, error tracking, and performance tracing
       immediately after release.

✅ GitHub Actions Example: Add Observability to CI/CD
name: CI-CD Pipeline with Observability

on:
 push:
  branches: [main]

jobs:
 build-and-deploy:
  runs-on: ubuntu-latest
  steps:

    - name: Checkout code

     uses: actions/checkout@v3

    - name: Build Application
     run: |
      echo "Starting Build..."
      ./scripts/build.sh
      echo "Build completed"

    - name: Push Deployment Info to Logs
     run: |
      curl -X POST https://logs.example.com/api/deployments \

        -H "Authorization: Bearer ${{ secrets.LOG_API_KEY }}" \
        -H "Content-Type: application/json" \
        -d '{
         "app": "my-app",
         "env": "production",
         "version": "${{ github.sha }}",
         "deployedBy": "${{ github.actor }}"
        }'
•••••• This sends deployment metadata to your observability backend (e.g.,
Datadog, Loki, or ELK).

6.2 Instrumenting Applications for Monitoring and Tracing
Modern apps should be instrumented to export metrics, logs, and traces.
Libraries like OpenTelemetry make this process streamlined.
•••••• Node.js Example: Tracing with OpenTelemetry
const opentelemetry = require('@opentelemetry/api');

const { NodeTracerProvider } = require('@opentelemetry/sdk-trace-node');
const { SimpleSpanProcessor } = require('@opentelemetry/sdk-trace-base');
const { JaegerExporter } = require('@opentelemetry/exporter-jaeger');

const provider = new NodeTracerProvider();
const exporter = new JaegerExporter({
 serviceName: 'my-node-app',
});

provider.addSpanProcessor(new SimpleSpanProcessor(exporter));
provider.register();

const tracer = opentelemetry.trace.getTracer('my-app-tracer');

// Example span
const span = tracer.startSpan('process_request');
doSomething();
span.end();
•••••• This sends trace data to Jaeger, helping you understand how a request
flows through your app.

6.3 Dashboards and Alerting Automation
After telemetry is in place, configure:

   • Dashboards that auto-update based on tags or labels (e.g., service
       name, environment).

   • Alert rules for anomalies post-deployment (e.g., 5xx rate increase,
       latency spikes).

•••••• Prometheus + Alertmanager Example: Alert Rule
groups:
 - name: app-alerts

  rules:
    - alert: HighErrorRate
     expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
     for: 2m
     labels:

      severity: critical
     annotations:
      summary: "High error rate detected"
      description: "More than 5% of HTTP requests failed in the last 5 minutes."
•••••• This triggers an alert when your service starts producing a high rate of 5xx
errors.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 23. Jenkins pipeline takes too long. How can you speed it up?

```text
PAGE 32

Jenkins Pipeline Performance Optimization Checklist

1. Analyze Pipeline Execution

    • ✅ Use pipeline logs and stage view to identify slow stages
    • ✅ Measure duration per step with timestamps
    • ✅ Record recurring bottlenecks for future optimization
2. Optimize Build Environment

    • ✅ Use dedicated agents with sufficient CPU, memory, and disk I/O
    • ✅ Use Docker agents for isolated and consistent build environments
    • ✅ Scale agents horizontally for parallel builds

3. Cache Dependencies

    • ✅ Cache Maven, npm, pip, or other dependencies between builds
    • ✅ Use Jenkins caching plugins or stash/unstash mechanism

NAVEEN R

    • ✅ Store dependencies in artifact repositories (Nexus, Artifactory)
    • ✅ Avoid re-downloading dependencies for every build

4. Parallelize Independent Stages

    • ✅ Split independent stages into parallel execution:

     parallel(
            stage1: { /* steps */ },
            stage2: { /* steps */ }

     )

    • ✅ Reduces total pipeline runtime

5. Optimize Tests

    • ✅ Run unit tests separately from integration or end-to-end tests
    • ✅ Use test impact analysis to run only affected tests
    • ✅ Cache test results to avoid redundant execution

6. Use Incremental Builds

    • ✅ Build only changed modules/components
    • ✅ Use Maven incremental build, Gradle incremental tasks, or npm incremental builds

7. Optimize Docker Builds (if applicable)

    • ✅ Use layer caching, multi-stage builds, and minimal base images
    • ✅ Prebuild base images to reduce build time in CI/CD

8. Optimize Artifact Uploads

    • ✅ Compress artifacts before upload
    • ✅ Use fast storage for artifact repositories
    • ✅ Upload only required artifacts

9. Monitor and Profile Pipelines

    • ✅ Use Jenkins Pipeline Stage View or Blue Ocean for visualization
    • ✅ Track metrics over time to identify recurring bottlenecks
    • ✅ Log pipeline performance data for trend analysis

10. Communicate & Document

    • ✅ Record improvements and bottleneck patterns
    • ✅ Share best practices with the team
    • ✅ Maintain documentation on optimized pipeline patterns

NAVEEN R  PAGE 33

✅ Tip:

    • Start with parallel execution, caching dependencies, and incremental builds for maximum speed
         improvement.

    • Scale Jenkins agents horizontally to handle multiple concurrent pipelines efficiently.

Regularly monitor pipeline performance to prevent regressions
```

<sub>Source: 2/devops-interview-part-04</sub>

## 24. Jenkins is slow. How do you optimize?

```text
PAGE 16

Jenkins Performance Optimization Checklist

1. Check System Resource Utilization

   top
   free -h
   df -h

    • ✅ Ensure CPU and memory are sufficient for running builds
    • ✅ Check disk space for workspaces, logs, and artifacts

2. Analyze Build Queue

    • Go to Jenkins Dashboard → Build Queue
    • ✅ Look for:

             o Many builds waiting → increase executors or add nodes
             o Blocked builds due to locked resources

3. Check Executor Configuration

    • Go to Manage Jenkins → Nodes and Executors
    • ✅ Increase number of executors per node if resources allow
    • ✅ Distribute builds evenly across nodes

4. Inspect Job and Pipeline Configuration

    • ✅ Identify long-running or inefficient builds
    • ✅ Parallelize build steps if possible
    • ✅ Cache dependencies (Maven, npm, pip) to avoid repeated downloads

5. Clean Up Workspace & Builds

    • ✅ Delete old workspaces using Workspace Cleanup Plugin
    • ✅ Remove old builds/artifacts
    • ✅ Configure Build Discarder to automatically prune old builds

6. Review Plugins

    • ✅ Remove or disable unused plugins
    • ✅ Update plugins to latest stable versions
    • ✅ Monitor plugin performance for bottlenecks

7. Use Faster Storage

    • ✅ Prefer SSD disks over HDD
    • ✅ Avoid slow network storage for workspaces and logs

NAVEEN R

8. Enable Distributed Builds

    • ✅ Use master for orchestration only
    • ✅ Delegate builds to agents/slaves
    • ✅ Scale build nodes or use Kubernetes/Cloud agents

9. Monitor Jenkins Logs and JVM

   tail -f /var/log/jenkins/jenkins.log

    • ✅ Look for repeated errors or slow plugin execution
    • ✅ Monitor JVM heap usage; increase JAVA_OPTS memory if needed

10. Optimize Pipeline Design

    • ✅ Use Declarative Pipelines
    • ✅ Avoid unnecessary checkout or build steps
    • ✅ Parallelize independent stages

11. Enable Caching

    • ✅ Dependency caching for Maven, Gradle, npm, pip
    • ✅ Docker image layer caching for containerized builds

12. Consider Jenkins Upgrade

    • ✅ Upgrade to latest stable LTS version
    • ✅ Performance improvements and bug fixes often included in new releases

✅ Tip:

    • Use Monitoring Plugin, Prometheus + Grafana, or Jenkins Performance Plugin to continuously
         track performance metrics.

   Prioritize resource bottlenecks, then optimize pipelines and plugins.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 25. Jenkins job is failing after a pipeline change. How will you troubleshoot?

```text
Here’s a ready-to-use Jenkins Pipeline Troubleshooting Checklist you can follow step by step whenever
a Jenkins job fails. It’s structured for quick reference.

Jenkins Pipeline Troubleshooting Checklist

1. Check Job Console Output

   Go to Job → Build History → Failed Build → Console Output

    • ✅ Look for:
             o Compilation errors
             o Test failures
             o Missing environment variables
             o Pipeline syntax errors

    • ✅ Note the exact error messages for debugging.

2. Review Recent Pipeline Changes

    • Compare the current Jenkinsfile / shared library with the last successful version.
    • Look for:

             o Syntax or indentation errors
             o Stage/step modifications
             o Environment variable or credentials changes

3. Validate Jenkinsfile Syntax

    • Use Jenkins Pipeline Syntax Validator or Jenkinsfile Linter Plugin.
    • Ensure all steps and stages are correctly defined.

4. Check Agent / Node Environment

    • Ensure the build node has all required tools installed:
             o JDK, Maven, Gradle, Node, Docker, etc.

    • Check if the agent has sufficient CPU/memory.
    • For Kubernetes agents:

          kubectl logs <agent-pod>

NAVEEN R  PAGE 3

5. Verify Credentials & Secrets

• Confirm credentials exist in Jenkins and are correctly referenced:
         o Username/password
         o SSH keys
         o API tokens

• Ensure environment variables or secret bindings match the pipeline.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 26. Integrate Secrets with CI/CD

```text
• ✅ Use secret injection into pipelines instead of hardcoding:
         o Jenkins Credentials Plugin
         o GitHub Actions Secrets

• ✅ Ensure secrets are masked in logs
```

<sub>Source: 2/devops-interview-part-04</sub>

## 27. Trigger CI/CD Pipeline

```text
• ✅ Verify the conflict resolution did not break the build
• ✅ Confirm successful completion of tests and deployment stages
```

<sub>Source: 2/devops-interview-part-04</sub>

## 28. Stop the Pipeline (Optional)

```text
• ✅ Prevent further deployments until conflicts are resolved
```

<sub>Source: 2/devops-interview-part-04</sub>

## 29. What is a Deployment Pipeline and what stages should it have?

```text
A deployment pipeline automates the path from code commit to production.
 Essential stages: Source (code checkout, triggers pipeline), Build (compile, unit tests,
 lint, SAST scanning), Test (integration tests, acceptance tests), Staging Deploy (deploy
 to staging, smoke tests), Manual Approval (optional human gate for production),
 Production Deploy (blue/green or canary), Post-Deploy Verification (health checks,
 synthetic monitoring). Each stage should fail fast — never promote artifacts that fail
 earlier stages. The pipeline should complete in under 30 minutes for fast feedback.
```

<sub>Source: 300 aws questions</sub>

## 30. How do you handle secrets in a CI/CD pipeline?

```text
Never hardcode secrets in code or buildspec.yml. Best practices: AWS Secrets

Manager (auto-rotates secrets, fine-grained access) or Parameter Store (SSM) with

SecureString type (encrypted with KMS). In CodeBuild, reference secrets via

environment                               variable   syntax:

{{resolve:secretsmanager:MySecret:SecretString:password}}. For GitHub Actions, use

GitHub Secrets + AWS OIDC to avoid storing AWS keys. Use separate secrets per

environment. Audit secret access via CloudTrail. Implement secret scanning in CI to

catch accidental commits of credentials.
```

<sub>Source: 100devopsinterview; 300 aws questions</sub>

## 31. Explain the concept of artifact management in CI/CD.

```text
Artifact management involves storing, versioning, and distributing build outputs
 (JARs, Docker images, Lambda ZIPs, npm packages). In AWS CI/CD: CodeBuild stores
 artifacts in S3 with versioning; Docker images go to ECR (Elastic Container Registry);
 packages go to CodeArtifact. Best practices: use semantic versioning or commit SHA for
 image tags (never reuse 'latest' in production), enable artifact lifecycle policies to delete
 old versions, sign artifacts for integrity verification, and scan Docker images with ECR
 image scanning or tools like Trivy.
```

<sub>Source: 300 aws questions</sub>

## 32. What is CI/CD and why is it important?

```text
CI/CD stands for Continuous Integration and Continuous Delivery/Deployment.
 CI is the practice of automatically building and testing code whenever developers push
 changes, catching bugs early. CD automates delivery to staging or production
 environments. Benefits: faster release cycles, reduced human error, consistent builds,
 immediate feedback on code quality, and reduced integration conflicts. AWS provides
 CodePipeline (orchestration), CodeBuild (build/test), and CodeDeploy (deployment) as
 native CI/CD services.
```

<sub>Source: 300 aws questions</sub>

## 33. Explain Canary deployments.

```text
Canary deployment gradually shifts a small percentage of traffic to the new
 version, monitors it, then increases traffic if no issues arise. Example: 5% 25% 50%
 100% over defined intervals. AWS CodeDeploy Lambda deployment configurations like
 Canary10Percent5Minutes automate this. Canary releases reduce blast radius — if the
 new version has bugs, only a small fraction of users are affected. CloudWatch alarms
 can automatically trigger rollback if error rates or latency increase during the canary
 phase.
```

<sub>Source: 300 aws questions; 300 devops ; devops over all/1785088617045; devops over all/300+ Devops scenario</sub>

## 34. How do you implement a CI/CD pipeline for a microservices

```text
architecture?

Answer: To implement a CI/CD pipeline for a microservices architecture:

- Set up version control: Use a version control system (e.g., Git) to manage the
codebase for each microservice.

- Create CI/CD pipelines: Define separate CI/CD pipelines for each microservice,
including build, test, and deployment stages.

- Automate builds: Automate the process of building and packaging each
microservice.

- Run tests: Integrate automated tests (unit, integration, functional) into the
pipelines.

- Deploy microservices: Automate the deployment process to different
environments (e.g., staging, production) for each microservice.

- Monitor and rollback: Continuously monitor the performance of each
microservice and implement rollback strategies in case of failures.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 35. Explain the core principles of DevOps.

```text
The core principles of DevOps include:

              o Automation: Automating repetitive tasks to increase efficiency and reduce
                   human errors.

              o Continuous Integration and Continuous Delivery (CI/CD): Ensuring code
                   changes are automatically tested and deployed to production.

              o Collaboration and Communication: Enhancing communication between
                   development and operations teams.

              o Infrastructure as Code (IaC): Managing infrastructure using code and
                   software development techniques.

              o Monitoring and Logging: Continuously monitoring applications and
                   infrastructure to ensure high availability.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 36. How do you implement CI/CD for a monolithic application?

```text
To implement CI/CD for a monolithic application:

- Set up version control: Use a version control system (e.g., Git) to manage
the application's codebase.

- Create a CI/CD pipeline: Define the build, test, and deployment stages in a
CI/CD tool (e.g., Jenkins, GitLab CI).

- Automate builds: Automate the process of compiling and building the
application.

- Run tests: Integrate automated tests (unit, integration, functional) into the
pipeline.

- Deploy application: Automate the deployment process to different
environments (e.g., staging, production).

- Monitor and rollback: Continuously monitor the application's performance
and implement rollback strategies in case of failures.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 37. What is a Jenkins Pipeline, and how do you create one?

```text
A Jenkins Pipeline is a suite of plugins that supports implementing
    and integrating continuous delivery pipelines into Jenkins. To create a Jenkins
    Pipeline:

• Create a Jenkinsfile: Write a Jenkinsfile that defines the stages and steps of the
    pipeline using the Groovy-based DSL.

• Configure the pipeline job: Create a new pipeline job in Jenkins and point it to the
    repository containing the Jenkinsfile.

• Run the pipeline: Trigger the pipeline manually or set up automatic triggers (e.g., on
    code commits) to execute the defined stages and steps.

• Monitor pipeline: Use the Jenkins dashboard to monitor the pipeline execution and
    view logs and results.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 38. How do you ensure the security of your CI/CD pipeline?

```text
Ensuring the security of a CI/CD pipeline involves several practices:

    • Access Control: Implement strict access controls to limit who can access and modify
         the pipeline.

    • Code Signing: Use code signing to verify the integrity and authenticity of code and
         artifacts.

    • Secrets Management: Securely manage and store sensitive information, such as API
         keys and credentials.

    • Automated Security Testing: Integrate automated security testing tools to detect
         vulnerabilities in code and dependencies.

    • Monitoring and Auditing: Continuously monitor and audit the pipeline for any
         suspicious activities or anomalies.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 39. What is a monorepo, and what are its advantages and disadvantages in a CI/CD context?

```text
A monorepo is a single repository that contains the code for multiple
         projects or components. Advantages include:

    • Simplified dependency management: All dependencies are in one place.
    • Easier code sharing: Shared code can be easily reused across projects.
    • Improved collaboration: Developers can work on multiple projects within the same

         repository. Disadvantages include:
    • Increased complexity: Managing a large repository can be challenging.
    • Longer build times: Building the entire repository can take more time.
    • Potential for conflicts: More developers working in the same repository can lead to

         more conflicts.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 40. How do you handle database migrations in a CI/CD pipeline?

```text
Handling database migrations in a CI/CD pipeline involves:

    • Versioning Migrations: Using a version control system to track and manage
         database migration scripts.

    • Automating Migrations: Integrating migration tools (e.g., Flyway, Liquibase) into the
         CI/CD pipeline to automate the execution of migration scripts.

    • Testing Migrations: Running migration scripts in staging or testing environments
         before applying them to production to ensure they work as expected.

    • Rollback Strategies: Implementing rollback strategies for database changes to revert
         to the previous state in case of failures.
```

<sub>Source: 100devopsinterview; 300 devops ; devops over all/300+ Devops scenario; jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 41. How do you use Jenkins for multi-branch pipelines?

```text
To use Jenkins for multi-branch pipelines:

- Create a multi-branch pipeline job: Configure a multi-branch pipeline job
in Jenkins to automatically detect and create jobs for each branch in a
repository.

- Define Jenkinsfile: Add a Jenkinsfile to each branch to define the pipeline
stages and steps.

- Scan repository: Jenkins scans the repository for branches and creates
pipeline jobs for each branch with a Jenkinsfile.

- Run pipelines: Each branch pipeline runs independently, allowing for
parallel development and testing.

- Monitor pipelines: Use the Jenkins dashboard to monitor the status and
results of each branch pipeline.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 42. How do you use Jenkins for blue-green deployments?

```text
To use Jenkins for blue-green deployments:

- Create pipeline: Define a Jenkins pipeline with stages for deploying to blue
and green environments.

- Deploy to green environment: Deploy the new version of the application
to the green environment while the blue environment remains live.

- Run tests: Execute tests to validate the deployment in the green
environment.

- Switch traffic: Update the load balancer or DNS settings to route traffic to
the green environment.

- Monitor and rollback: Monitor the green environment and use Jenkins to
rollback to the blue environment if issues are detected.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 43. How do you implement GitOps for continuous delivery?

```text
To implement GitOps for continuous delivery:

- Define infrastructure as code: Use Git to version control infrastructure and
application configurations.

- Set up a GitOps tool: Use tools like ArgoCD or Flux to automate the
synchronization of Git repositories with the Kubernetes cluster.

- Commit changes: Make changes to the configurations in the Git repository.
- Automate deployment: The GitOps tool automatically applies the changes to the
Kubernetes cluster.

- Monitor and manage: Use the GitOps tool to monitor the state of the cluster and
ensure it matches the desired state defined in Git.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 44. How do you use Jenkins for continuous deployment?

```text
To use Jenkins for continuous deployment:

- Create a pipeline: Define the pipeline stages and steps in a Jenkinsfile.
- Configure jobs: Set up Jenkins jobs to trigger builds and deployments
based on code commits or pull requests.

- Run the pipeline: Execute the pipeline to automate the build, test, and
deployment process.

- Deploy application: Use deployment plugins or scripts to deploy the
application to different environments (e.g., staging, production).

- Monitor and rollback: Continuously monitor the deployment status and
implement rollback strategies in case of failures.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 45. How do you implement smoke tests in a CI/CD pipeline?

```text
Smoke tests are a subset of tests that check the basic functionality of an
         application to ensure it is stable enough for further testing. To implement smoke
         tests in a CI/CD pipeline:

    • Create a suite of smoke tests: Identify and automate critical test cases.
    • Integrate smoke tests into the

pipeline: Add a stage in the CI/CD pipeline to run smoke tests after the build stage.

    • Use results to gate further stages: If smoke tests pass, proceed to more extensive
         testing and deployment stages; if they fail, stop the pipeline and fix issues.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 46. What is a rollback strategy, and how do you implement it in a CI/CD pipeline?

```text
A rollback strategy is a plan for reverting to a previous stable version of an
         application in case a deployment fails or causes issues. Implementing a rollback
         strategy in a CI/CD pipeline involves:

    • Version Control: Maintaining a history of application versions in the artifact
         repository.

    • Automated Rollbacks: Automating the rollback process to quickly revert to a
         previous version.

    • Monitoring: Continuously monitoring the application and infrastructure to detect
         issues early and trigger rollbacks if necessary.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 47. How do you use Jenkins Shared Libraries for reusable

```text
pipeline code?

Answer: Jenkins Shared Libraries allow you to create reusable code that can
be shared across multiple Jenkins pipelines. To use Shared Libraries:

- Create a library: Define the library code and structure in a separate
repository or within the Jenkinsfile repository.

- Configure Jenkins: Add the library repository in the Jenkins global
configuration.

- Import library: Import the library in the Jenkinsfile using
the @Library annotation.

- Use library functions: Call the shared functions and classes within the
Jenkinsfile to reuse common pipeline code.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 48. How do you use Google Cloud Build for CI/CD?

```text
To use Google Cloud Build for CI/CD:

- Create a build configuration: Define the build steps in
a cloudbuild.yaml file.

- Set up triggers: Configure build triggers to automatically start builds based
on events (e.g., code commits, pull requests).

- Run builds: Use Google Cloud Build to execute the build steps and create
artifacts.

- Deploy artifacts: Integrate with other Google Cloud services (e.g., GKE,
Cloud Run) to deploy the built artifacts.

- Monitor builds: Use the Google Cloud Console to monitor build status, view
logs, and manage build artifacts.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 49. How do you use Jenkins for canary deployments?

```text
To use Jenkins for canary deployments:

- Create pipeline: Define a Jenkins pipeline with stages for deploying the
canary release.

- Deploy canary: Deploy the new version of the application to a subset of
instances or users (canary group).

- Monitor performance: Monitor the performance and behavior of the
canary release.

- Gradually increase traffic: Incrementally route more traffic to the canary
release based on performance metrics.

- Complete deployment: If the canary release is successful, deploy the new
version to the remaining instances or users.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 50. How do you perform continuous integration with GitLab CI?

```text
To perform continuous integration with GitLab CI:

        - Create a .gitlab-ci.yml file: Define the stages and jobs for the CI pipeline.
        - Configure runners: Set up GitLab runners to execute the CI jobs.

        - Commit code: Push code changes to the GitLab repository.

        - Run the pipeline: GitLab CI will automatically trigger the pipeline based on
        the configuration in the .gitlab-ci.yml file.

        - Monitor pipeline: Use the GitLab CI/CD dashboard to monitor pipeline
        status, view logs, and manage artifacts.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 51. How do you use Spinnaker for continuous delivery?

```text
To use Spinnaker for continuous delivery:

- Set up Spinnaker: Install Spinnaker and configure necessary integrations (e.g.,
cloud providers, CI tools).

- Create pipelines: Define delivery pipelines with stages for deploying,

testing, and promoting applications.

- Trigger pipelines: Set up triggers based on code commits, Jenkins jobs, or manual
interventions.

- Deploy applications: Use Spinnaker to deploy applications to different
environments.

- Monitor and manage: Use the Spinnaker UI to monitor pipeline executions and
manage deployments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 52. How do you use GitLab CI/CD for continuous integration

```text
and delivery?

Answer: To use GitLab CI/CD for continuous integration and delivery:

- Create a .gitlab-ci.yml file: Define the stages and jobs for the CI/CD
pipeline.

- Configure runners: Set up GitLab runners to execute the CI/CD jobs.
- Commit code: Push code changes to the GitLab repository.

- Run the pipeline: GitLab CI/CD will automatically trigger the pipeline based
on the configuration in the .gitlab-ci.yml file.

- Monitor pipeline: Use the GitLab CI/CD dashboard to monitor pipeline
status, view logs, and manage artifacts.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 53. What is a trunk-based development, and how does it benefit CI/CD?

```text
Trunk-based development is a software development practice where all
         developers work on a single branch (the trunk or main branch) and integrate their
         changes frequently. Benefits for CI/CD include:

    • Reducing merge conflicts: Frequent integration reduces the likelihood of conflicts.
    • Ensuring code stability: Regular integration and testing help maintain a stable

         codebase.
    • Enabling continuous delivery: A single branch simplifies the process of deploying

         code to production.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 54. How do you implement CI/CD for a serverless application?

```text
To implement CI/CD for a serverless application:

- Define infrastructure as code: Use tools like AWS SAM, Serverless
Framework, or Terraform to define serverless resources.

- Set up a CI/CD pipeline: Use CI/CD tools like Jenkins, GitLab CI, or AWS
CodePipeline to automate the build, test, and deployment process.

- Deploy functions: Automate the deployment of serverless functions and
their dependencies.

• Monitor and test: Continuously monitor the application and run automated tests to
    ensure functionality.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 55. How do you implement real-time monitoring in a CI/CD pipeline?

```text
To implement real-time monitoring in a CI/CD pipeline:

    • Instrument the application: Add monitoring agents or libraries to collect metrics and
         logs.

    • Set up monitoring tools: Use tools like Prometheus, Grafana, Datadog to collect and
         visualize real-time data.

    • Integrate with CI/CD pipeline: Ensure the pipeline includes stages to deploy
         monitoring agents and configure monitoring settings.

    • Define alerts: Set up alerting rules to notify teams of issues in real-time.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 56. How do you integrate security testing into a CI/CD pipeline?

```text
To integrate security testing into a CI/CD pipeline:

    • Static Application Security Testing (SAST): Analyze source code for vulnerabilities.
    • Dynamic Application Security Testing (DAST): Test the running application for security

         issues.
    • Software Composition Analysis (SCA): Scan dependencies for known vulnerabilities.
    • Automated security checks: Integrate tools like SonarQube, OWASP ZAP, Trivy, and

         Snyk to run security tests automatically at different stages of the pipeline.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 57. How do you use Jenkins for declarative pipelines?

```text
To use Jenkins for declarative pipelines:

- Create a Jenkinsfile: Define the pipeline stages and steps using the
declarative syntax in a Jenkinsfile.

- Configure pipeline job: Create a pipeline job in Jenkins and point it to the
repository containing the Jenkinsfile.

- Run the pipeline: Execute the pipeline to automate the build, test, and
deployment process.

- Monitor pipeline: Use the Jenkins dashboard to monitor pipeline execution,
view logs, and manage build artifacts.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 58. What is a deployment pipeline, and how does it differ from a CI/CD pipeline?

```text
A deployment pipeline is a specific type of CI/CD pipeline focused on
         deploying applications to different environments (e.g., staging, production). It
         includes steps such as building, testing, and deploying the application. While a
         CI/CD pipeline encompasses the entire process of integrating and delivering
         code, a deployment pipeline specifically addresses the steps needed to release
         the application to end users.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 59. Describe a typical CI/CD pipeline.

```text
A typical CI/CD pipeline includes the following stages:

              o Source Stage: Code is committed to the version control system.
              o Build Stage: Code is compiled and built.
              o Test Stage: Automated tests are executed.
              o Deploy Stage: Application is deployed to staging or production

                   environments.
              o Monitor Stage: Application and infrastructure are monitored.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 60. What is the difference between blue-green and canary

```text
deployments?

Answer: Blue-green deployments involve maintaining two identical
environments (blue and green) and switching traffic between them, while
canary deployments gradually roll out the new version to a small subset of
users before deploying it to the entire user base. Blue-green provides a quick
rollback option, while canary allows for incremental validation.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 61. What is a build pipeline, and how does it differ from a

```text
release pipeline?

Answer: A build pipeline automates the process of compiling, building, and
testing code, while a release pipeline automates the process of deploying built
artifacts to different environments (e.g., staging, production). The build
pipeline focuses on code integration and quality, while the release pipeline
focuses on deployment and delivery.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 62. What is the purpose of a staging environment in a CI/CD pipeline?

```text
A staging environment is a pre-production environment that mimics
         the production environment as closely as possible. It is used to test the
         application in a production-like setting to identify and resolve any issues
         before deploying to the live environment, ensuring that the deployment will
         be smooth and error-free.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 63. What is the purpose of a build artifact repository?

```text
A build artifact repository is a storage system for binary artifacts
generated during the build process, such as compiled code, libraries, and
dependencies. It provides versioning, storage, and retrieval capabilities,
ensuring that the correct versions of artifacts are used in deployments.
Examples include JFrog Artifactory and Nexus Repository.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 64. Explain the concept of artifact repository in CI/CD.

```text
An artifact repository is a storage location for binary artifacts
         generated during the build process, such as compiled code, libraries, and
         dependencies. It allows for efficient storage, versioning, and retrieval of
         artifacts, ensuring that the correct versions of dependencies are used in
         deployments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 65. What is the difference between continuous integration and continuous deployment?

```text
Continuous Integration (CI) involves automatically integrating code
         changes into a shared repository and running tests to detect issues early.
         Continuous Deployment (CD) extends CI by automatically deploying the
         tested changes to production, ensuring a continuous flow of updates to end-
         users.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 66. Explain canary releases.

```text
A canary release is a deployment strategy where a new version of an
         application is gradually rolled out to a small subset of users before being
         deployed to the entire user base. This allows for monitoring and validating the
         new version in a real-world environment while minimizing risk.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 67. What is the role of a CI/CD tool in automation?

```text
A CI/CD tool automates the process of integrating code changes,
         running tests, and deploying applications, enabling continuous integration
         and delivery, reducing manual intervention, and ensuring faster and more
         reliable releases.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 68. What is the purpose of a build server in CI/CD?

```text
A build server is used to automate the process of building, testing,
         and deploying code. It ensures that every code change is built and tested in a
         consistent environment, reducing the risk of integration issues.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 69. What is Continuous Integration?

```text
Continuous Integration (CI) is the practice of merging all developer
         working copies to a shared mainline several times a day. This helps detect and
         locate errors quickly and improve software quality.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario; devops over all/DevOps Cheat Sheet-3</sub>

## 70. What is Continuous Delivery?

```text
Continuous Delivery (CD) is the practice of keeping the codebase in a
         deployable state, enabling frequent and automated deployment to production
         or staging environments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 71. What is a security pipeline?

```text
A security pipeline is a CI/CD pipeline that includes security checks
         and tests at various stages, ensuring that code is secure before it is deployed
         to production.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 72. What are some popular CI/CD tools?

```text
Popular CI/CD tools include Jenkins, GitLab CI, CircleCI, Travis CI,
         Bamboo, and TeamCity.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 73. Name some common automation tools used in DevOps.

```text
Common automation tools include Jenkins, GitLab CI, CircleCI, and
         Travis CI.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 74. Your Jenkins pipeline has been green for weeks, but today the build passed and the deployed app is broken in production. What went wrong and how do you prevent it?

```text
Most likely the pipeline only validated the build/unit-test stage and skipped a real smoke
test or deployed a cached/older image tag (e.g. using 'latest' instead of an immutable
tag). Fix it by pinning image tags to the commit SHA, adding a post-deploy health check
/ smoke test stage, and gating promotion to production behind that check rather than
just 'build succeeded'.
```

<sub>Source: 50 real time production</sub>

## 75. How do you design a CI/CD pipeline so a bad deploy affects only 5% of users instead of everyone?

```text
Use a canary or blue-green deployment strategy: route a small percentage of traffic (via
a service mesh, ALB weighted target groups, or Argo Rollouts) to the new version,
watch error rate/latency dashboards for a defined bake time, then progressively
increase traffic or auto-rollback on breached thresholds.
```

<sub>Source: 50 real time production</sub>

## 76. Your pipeline takes 40 minutes and developers are complaining. How do you speed it up without cutting corners on quality?

```text
Parallelize independent stages (lint, unit tests, security scan) instead of running them
sequentially, cache dependencies (npm/pip/Maven caches, Docker layer caching), split
large test suites across parallel runners, and only rebuild what changed using
path-based triggers or incremental builds.
```

<sub>Source: 50 real time production</sub>

## 77. A pipeline deployment failed. How would you investigate and x it quickly?

```text
First, I check the pipeline logs to identify exactly where the failure happened—build, test,
or deployment stage.
The logs usually give error messages or stack traces that hint at the root cause. If it’s a
build failure, I look into code errors, dependency issues, or environment mismatches.
For deployment failures, I verify resource permissions, con gurations, and infrastructure
readiness.
Next, I replicate the failure locally or in a staging environment to reproduce and debug.
If the problem relates to credentials or access, I check service connections or secret
management.
Finally, I x the issue whether it’s code, con guration, or pipeline de nition—and rerun the
pipeline to validate the x.

if if if if if if
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 78. Walk me through a CI/CD pipeline you’ve implemented using Azure

```text
DevOps or GitHub Actions.

CI/CD Example – Azure DevOps for deploying a .NET app to App Service:

  1. CI Pipeline:
         ◦ Triggered on code push.
         ◦ Steps:
                 ▪ Checkout repo
                 ▪ Restore packages
                 ▪ Build
                 ▪ Run unit tests

if if if if if if if if

                 ▪ Publish artifacts
  2. CD Pipeline:

         ◦ Triggered post successful CI.
         ◦ Uses Azure Key Vault for secrets.
         ◦ Deploys via AzureWebApp task to App Service.
         ◦ Includes slot swapping for zero-downtime deploy.

Tools: Azure DevOps Pipelines, Key Vault, App Service, Azure CLI task.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 79. What’s the difference between Build Pipeline and Release Pipeline in Azure DevOps?

```text
Feature               Build Pipeline                             Release Pipeline
           Compile code, run tests, and create
Purpose    artifacts                             Deploy artifacts to environments like dev/prod
           Automatically on code push
Trigger    Build artifacts (binaries, packages)  Manual or post-build trigger
Output                                           Deployed application or infrastructure
Example    MSBuild, dotnet build, npm            ARM/Bicep/Terraform, Azure CLI, Azure App
Tools                                            Service

Build = make code ready, Release = get it running in the environment.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 80. How do you manage secrets securely in CI/CD pipelines?

```text
• Use Azure Key Vault:
           ◦ Grant pipeline identity access.
           ◦ Retrieve secrets at runtime.

 • In Azure DevOps:
           ◦ Use variable groups linked with Key Vault.
          ◦ Mask secrets in logs (isSecret: true).

 • In GitHub Actions:
           ◦ Use GitHub Secrets (encrypted at rest).
           ◦ Avoid echoing secrets in logs.
          ◦ Use azure/login + keyvault actions to fetch secrets.

Golden Rule: Never store secrets in repo or hardcoded in pipeline YAMLs.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 81. How do you implement Infrastructure-as-Code deployment in your pipelines?

```text
1. Store IaC code (Bicep, Terraform) in your Git repository.
  2. Build pipeline validates syntax (e.g., terraform validate, bicep build).
  3. Release pipeline or CD stage:

         ◦ Authenticate with Azure using Service Principal or Managed Identity.
         ◦ Run terraform plan or az deployment for preview.
         ◦ Apply using terraform apply or az deployment create.

Bonus: Use approvals, versioning, and secret integration for production deployments.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 82. EngiDock uses Jenkins for CI/CD alongside Azure DevOps. Explain how you would set up a Declarative Jenkinsfile pipeline to build, test, and deploy the Flask app to Azure.

```text
A Declarative Jenkinsfile is a structured pipeline-as-code file stored in the Git repo. Think of it
     as a flight checklist: each stage is a checkbox, and the plane (deployment) only takes off if all
     boxes are checked. If any stage fails, Jenkins stops and sends a notification.

      // Jenkinsfile — EngiDock Flask Deployment Pipeline
      pipeline {

             agent any
             environment {

                    ACR_NAME = 'engidock.azurecr.io'
                    IMAGE_NAME = 'engidock-app'
                    AZURE_CREDENTIALS = credentials('azure-service-principal')
             }
             stages {
                    stage('Checkout') {

                          steps {
                                 git branch: 'main',

         credentialsId: 'github-token',
         url: 'https://github.com/engidock/platform'

      }
}

stage('Unit Tests') {
      steps {
             sh '''
                   pip install -r requirements.txt
                   pytest tests/ --junitxml=results.xml
             '''
      }
      post {
             always {
                   junit 'results.xml'
             }
      }

}

stage('Build & Push Docker Image') {
      steps {
             sh """
                   az acr login --name engidock
                   docker build -t ${ACR_NAME}/${IMAGE_NAME}:${BUILD_NUMBER} .
                   docker push ${ACR_NAME}/${IMAGE_NAME}:${BUILD_NUMBER}
             """
      }

}

      stage('Deploy to AKS') {
             when {
                   branch 'main'
             }
             steps {
                   sh """
                          az aks get-credentials --resource-group engidock-rg \
                                 --name engidock-aks
                          kubectl set image deployment/engidock-api \
                                 flask-api=${ACR_NAME}/${IMAGE_NAME}:${BUILD_NUMBER}
                          kubectl rollout status deployment/engidock-api
                   """
             }

      }
}

post {
      failure {
                   subject: "Build Failed: ${JOB_NAME} #${BUILD_NUMBER}",
                   body: "Check Jenkins: ${BUILD_URL}"
      }
      success {
             slackSend channel: '#deployments',

                message: "✅ EngiDock deployed build #${BUILD_NUMBER}"

             }
      }
}

•••••• Memory Tip — Pre-flight Checklist: Each stage = one checklist item (fuel check, engine check,

door check). when { branch 'main' } = "only fly from the main terminal." post { failure } =
emergency contact list if something goes wrong.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 83. How do you handle Jenkins credentials securely?

```text
EngiDock has Azure SP credentials, GitHub tokens, and DB passwords that Jenkins needs.
         ANSWER

     Jenkins has a built-in Credentials Manager (Manage Jenkins → Credentials). Store secrets
     there — never hardcode them in Jenkinsfiles. Use withCredentials block or
     credentials() helper to bind secrets to environment variables. Jenkins masks these values
     in build logs automatically.

     For enterprise setups, integrate Jenkins with HashiCorp Vault or Azure Key Vault Plugin so
     secrets aren't stored in Jenkins' file system at all.

      // Using multiple credential types in Jenkinsfile
      stage('Deploy') {

             steps {
                   withCredentials([
                          azureServicePrincipal(
                                 credentialsId: 'azure-sp',
                                 clientIdVariable: 'AZURE_CLIENT_ID',
                                 clientSecretVariable: 'AZURE_CLIENT_SECRET',
                                 tenantIdVariable: 'AZURE_TENANT_ID'
                          ),
                          string(
                                 credentialsId: 'db-password',
                                 variable: 'DB_PASS'
                          ),
                          usernamePassword(
                                 credentialsId: 'github-creds',
                                 usernameVariable: 'GH_USER',
                                 passwordVariable: 'GH_TOKEN'
                          )
                   ]) {

                          sh """
                                 az login --service-principal \
                                       -u $AZURE_CLIENT_ID \
                                       -p $AZURE_CLIENT_SECRET \
                                       --tenant $AZURE_TENANT_ID
                                 # DB_PASS is available but masked in logs

                          """
                   }
             }
      }

   •••••• Memory Tip — Hotel Key Cards: Jenkins Credential Manager = the hotel's key card system.

    Housekeeping (Jenkins job) doesn't carry the master key permanently — it checks out a key card
    (withCredentials), does its job, returns the card. Key never stays in the room.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 84. EngiDock needs to run the same pipeline to deploy to 3 different environments (dev, staging, prod) with different variable values. How do you avoid code duplication in the YAML?

```text
I use Templates and Matrix Strategy. A pipeline template is like a reusable function —
     define it once, call it multiple times with different parameters. Create a file deploy-
     template.yml and reference it from the main pipeline with different variable values per
     environment.

      # deploy-template.yml — reusable deployment template
      parameters:

         - name: environment
         - name: appServiceName

      steps:
         - task: AzureWebApp@1
             displayName: 'Deploy to ${{ parameters.environment }}'
             inputs:

                azureSubscription: 'EngiDock-ServiceConnection'
                appName: '${{ parameters.appServiceName }}'

      ## ── In azure-pipelines.yml ──
      stages:

          - stage: DeployDev
             jobs:
                - job: Deploy
                    steps:
                       - template: deploy-template.yml
                          parameters:
                              environment: 'dev'
                              appServiceName: 'engidock-dev'

          - stage: DeployProd
             jobs:
                - job: Deploy
                    steps:
                       - template: deploy-template.yml
                          parameters:
                              environment: 'prod'
                              appServiceName: 'engidock-prod'

   •••••• Memory Tip — Cookie Cutter: The template is a cookie cutter. dev, staging, prod are just different

    flavors of dough (parameters). Same shape, different ingredients.

•••••• Section 2: Azure App Services
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 85. EngiDock's Jenkins master keeps crashing under load because all build jobs run on it. How do you fix this using Jenkins agents?

```text
The Jenkins Master should be the coordinator, not the worker. Offload all build jobs to
     Jenkins Agents (also called nodes/workers). Use Azure VM Agents Plugin to spin up Azure
     VMs dynamically as agents and terminate them after the build completes — this is cost-
     efficient and scales automatically.
     Configure: Manage Jenkins → Nodes → Configure clouds → Azure VM Agents. Specify the
     VM image, size, credentials, and max agent count. Each pipeline build gets a fresh VM agent,
     runs the job, and the VM is terminated.

      Jenkins Master-Agent Architecture for EngiDock:
          Jenkins Master (coordinator):
              - Schedules jobs
              - Manages queue
              - Stores artifacts
              - Does NOT run builds
          Azure VM Agent 1 ← auto-provisioned for Build #101
              [runs tests, builds Docker, pushes to ACR]
              → terminates after build
          Azure VM Agent 2 ← auto-provisioned for Build #102
              [runs tests, builds Docker, pushes to ACR]
              → terminates after build
          Azure Container Agent (AKS pod) ← for lightweight jobs
              [runs linting, static analysis]
              → pod deleted after completion
          BENEFIT: Master stays healthy, costs scale with demand

   •••••• Memory Tip — Manager vs Worker: Jenkins Master = the manager who assigns tasks. Agents =

    temporary contract workers hired for one project and released. The manager doesn't do the construction
    work — they delegate.

•••••• Section 8: GitHub & Git Strategy
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 86. How do you set up GitHub Actions to trigger a Jenkins pipeline when a PR is created against main in EngiDock's repo?

```text
Use GitHub Actions workflow to call Jenkins' Remote Build Trigger URL via HTTP when a PR
     event occurs. Jenkins must have Build Triggers → Trigger builds remotely enabled with an
     authentication token.

      # .github/workflows/trigger-jenkins.yml
      name: Trigger Jenkins on PR

      on:
          pull_request:
             types: [opened, synchronize]
             branches:
                - main

      jobs:
          trigger-jenkins:
             runs-on: ubuntu-latest
             steps:
                - name: Trigger Jenkins Build
                    run: |
                       curl -X POST \
                          "${{ secrets.JENKINS_URL }}/job/engidock-pr-build/buildWithParameters"

      \
                          --user "${{ secrets.JENKINS_USER }}:${{ secrets.JENKINS_TOKEN }}" \
                          --data-urlencode "PR_BRANCH=${{ github.head_ref }}" \
                          --data-urlencode "PR_NUMBER=${{ github.event.pull_request.number }}"

   •••••• Memory Tip — Relay Race: GitHub Actions is the first runner (detects the PR event). Jenkins is the

    second runner. GitHub Actions hands the baton (HTTP request) to Jenkins, who then runs the actual build
    pipeline. Two systems, one seamless flow.

•••••• Section 9: Python & PowerShell Automation
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 87. What is Jenkins Shared Library and why would EngiDock use it?

```text
A Shared Library is reusable Groovy code stored in a separate Git repo that multiple
  Jenkinsfiles can import. Instead of copying the same Docker build logic across 10 service
  pipelines, define it once in the shared library and call it with one line. Think of it as an internal
  npm package for your pipelines.
  EngiDock has multiple microservices (courses, users, payments). Each service's Jenkinsfile
  imports @Library('engidock-shared')_ and calls deployToAKS(service: 'courses',
  env: 'prod'). The actual logic is centralized and versioned.

•••••• Memory Tip — Standard Operating Procedure: Shared Library = company SOP manual. Every team

 follows the same procedure (deploy steps), but you write the SOP once in the manual — not 10 times
 across 10 team desks.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 88. CI/CD Tools and Commands

```text
Jenkins
• jenkins – Continuous integration tool o java -jar jenkins.war – Start Jenkins from a WAR file o Access Jenkins through http://localhost:8080 by default
GitLab CI
• .gitlab-ci.yml – Configuration file for GitLab CI/CD pipelines (typically resides in your repository) o gitlab-runner register – Register a new runner with GitLab o gitlab-runner run – Run the GitLab Runner to process jobs
GitHub Actions
• GitHub Actions uses YAML configuration files (typically located in .github/workflows/) o actions/checkout@v2 – Checkout the repository code in your CI pipeline o actions/setup-node@v2 – Setup Node.js for use in a pipeline o docker/setup-buildx-action@v1 – Set up Docker Buildx for building multi-platform images
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 89. Explain the diﬀerent phases in DevOps methodology.

```text
DevOps mainly has 6 phases and they are:
Planning:
This is the first phase of a DevOps lifecycle that involves a thorough understanding of
the project to ultimately develop the best product. When done properly, this phase
gives various inputs required for the development and operations phases. This phase
also helps the organization to gain clarity regarding the project development and
management process.
Tools like Google Apps, Asana, Microso teams, etc are used for this purpose.
Development:
The planning phase is followed by the Development phase where the project is built
by developing system infrastructure, developing features by writing codes, and then
defining test cases and the automation process. Developers store their codes in a
code manager called remote repository which aids in team collaboration by allowing
view, modification, and versioning of the code.
Tools like git, IDEs like the eclipse, IntelliJ, and technological stacks like Node, Java,
etc are used.
Continuous Integration (CI):

                                                                                                 DevOps Interview Questions

This phase allows for automation of code validation, build, and testing. This ensures
that the changes are made properly without development environment errors and
also allows the identification of errors at an initial stage.
Tools like Jenkins, circleCI, etc are used here.
Deployment:
DevOps aids in the deployment automation process by making use of tools and
scripts which has the final goal of automating the process by means of feature
activation. Here, cloud services can be used as a force that assists in upgrade from
finite infrastructure management to cost-optimized management with the potential
to infinite resources.
Tools like Microso Azure, Amazon Web Services, Heroku, etc are used.
Operations:
This phase usually occurs throughout the lifecycle of the product/so ware due to the
dynamic infrastructural changes. This provides the team with opportunities for
increasing the availability, scalability, and eﬀective transformation of the product.
Tools like Loggly, BlueJeans, Appdynamics, etc are used commonly in this phase.
Monitoring:
Monitoring is a permanent phase of DevOps methodology. This phase is used for
monitoring and analyzing information to know the status of so ware applications.
Tools like Nagios, Splunk, etc are commonly used.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 90. What is Continuous Integration (CI)?

```text
Continuous Integration (CI) is a so ware development practice that makes sure
developers integrate their code into a shared repository as and when they are done
working on the feature. Each integration is verified by means of an automated build
process that allows teams to detect problems in their code at a very early stage
rather than finding them a er the deployment.

                                    Continuous Integration (CI)
Based on the above flow, we can have a brief overview of the CI process.

                                                                                                 DevOps Interview Questions

      Developers regularly check out code into their local workspaces and work on the
      features assigned to them.
      Once they are done working on it, the code is committed and pushed to the
      remote shared repository which is handled by making use of eﬀective version
      control tools like git.
      The CI server keeps track of the changes done to the shared repository and it
      pulls the changes as soon as it detects them.
      The CI server then triggers the build of the code and runs unit and integration
      test cases if set up.
      The team is informed of the build results. In case of the build failure, the team
      has to work on fixing the issue as early as possible, and then the process repeats.
```

<sub>Source: Important DevOps Interview Questions; devops interview1; devops over all/1785088617045</sub>

## 91. Why DevOps has become famous?

```text
DevOps Interview Questions

These days, the market window of products has reduced drastically. We see new
products almost daily. This provides a myriad of choices to consumers but it comes at
a cost of heavy competition in the market. Organizations cant aﬀord to release big
features a er a gap. They tend to ship oﬀ small features as releases to the customers
at regular intervals so that their products don't get lost in this sea of competition.

Customer satisfaction is now a motto to the organizations which has also become
the goal of any product for its success. In order to achieve this, companies need to do
the below things:

      Frequent feature deployments
      Reduce time between bug fixes
      Reduce failure rate of releases
      Quicker recovery time in case of release failures.
      In order to achieve the above points and thereby achieving seamless product
      delivery, DevOps culture acts as a very useful tool. Due to these advantages,
      multi-national companies like Amazon and Google have adopted the
      methodology which has resulted in their increased performance.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 92. What is Blue/Green Deployment Pattern?

```text
A blue-green pattern is a type of continuous deployment, application release pattern
which focuses on gradually transferring the user traﬀic from a previously working
version of the so ware or service to an almost identical new release - both versions
running on production.

The blue environment would indicate the old version of the application whereas the
green environment would be the new version.

                                                                                                 DevOps Interview Questions

The production traﬀic would be moved gradually from blue to green environment
and once it is fully transferred, the blue environment is kept on hold just in case of
rollback necessity.

In this pattern, the team has to ensure two identical prod environments but only one
of them would be LIVE at a given point of time. Since the blue environment is more
steady, the LIVE one is usually the blue environment.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 93. What can be a preparatory approach for developing a project using the DevOps methodology?

```text
The project can be developed by following the below stages by making use of
DevOps:

                                                                                                 DevOps Interview Questions

      Stage 1: Plan: Plan and come up with a roadmap for implementation by
      performing a thorough assessment of the already existing processes to identify
      the areas of improvement and the blindspots.
      Stage 2: PoC: Come up with a proof of concept (PoC) just to get an idea
      regarding the complexities involved. Once the PoC is approved, the actual
      implementation work of the project would start.
      Stage 3: Follow DevOps: Once the project is ready for implementation, actual
      DevOps culture could be followed by making use of its phases like version
      control, continuous integration, continuous testing, continuous deployment,
      continuous delivery, and continuous monitoring.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 94. Can you say something about the DevOps pipeline?

```text
A pipeline, in general, is a set of automated tasks/processes defined and followed by
the so ware engineering team. DevOps pipeline is a pipeline which allows the
DevOps engineers and the so ware developers to eﬀiciently and reliably compile,
build and deploy the so ware code to the production environments in a hassle free
manner.

Following image shows an example of an eﬀective DevOps pipeline for deployment.

         DevOps Interview Questions

The flow is as follows:

      Developer works on completing a functionality.
      Developer deploys his code to the test environment.
      Testers work on validating the feature. Business team can intervene and provide
      feedback too.
      Developers work on the test and business feedback in continuous collaboration
      manner.
      The code is then released to the production and validated again.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 95. Diﬀerentiate between Continuous Deployment and Continuous Delivery?

```text
The main diﬀerence between Continuous Deployment and Continuous Delivery are
given below:

                                   DevOps Interview Questions

         Continuous Deployment     Continuous Delivery

         The deployment to the     In this process, some amount of
         production environment    manual intervention with the
         is fully automated and    manager’s approval is needed
         does not require manual/  for deployment to a production
         human intervention.       environment.

         Here, the application is  Here, the working of the
         run by following the      application depends on the
         automated set of          decision of the team.
         instructions, and no
         approvals are needed.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 96. Can you explain the architecture of Jenkins?

```text
DevOps Interview Questions

Jenkins follows the master-slave architecture. The master pulls the latest code from
the GitHub repository whenever there is a commitment made to the code. The
master requests slaves to perform operations like build, test and run and produce
test case reports. This workload is distributed to all the slaves in a uniform manner.
Jenkins also uses multiple slaves because there might be chances that require
diﬀerent test case suites to be run for diﬀerent environments once the code commits
are done.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 97. Who is a DevOps engineer?

```text
A DevOps engineer is a person who works with both so ware developers and the IT
staﬀ to ensure smooth code releases. They are generally developers who develop an
interest in the deployment and operations domain or the system admins who
develop a passion for coding to move towards the development side.
In short, a DevOps engineer is someone who has an understanding of SDLC (So ware
Development Lifecycle) and of automation tools for developing CI/CD pipelines.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 98. Why is Continuous Integration needed?

```text
By incorporating Continuous Integration for both development and testing, it has
been found that the so ware quality has improved and the time taken for delivering
the features of the so ware has drastically reduced.

This also allows the development team to detect and fix errors at the initial stage as
each and every commit to the shared repository is built automatically and run
against the unit and integration test cases.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 99. CI/CD Pipeline Failures

```text
• Why it happens: Bad build artifacts, missing rollback, wrong pipeline logic.
• How to fix: Add rollback strategy, test pipeline in staging, use artifact versioning.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 100. How do you update, delete and rollback in a Deployment strategy?

```text
Update: Through this feature, user could be able to update the existing deployment during
runtime and before its completion. Through update, the ongoing deployment will end and a fresh
deployment will be created.

Delete: Through this feature, the user could be able to cancel or pause the ongoing deployment
by deleting the deployment before its completion. Creating similar deployment will resume the
deployment.

Rollback: User can restore a database or program to a previously defined state. This process is
called as Rollback. User could be able to rollback the ongoing deployment through this feature.

þÿQ59) What do you mean by Recreate and Rolling Update in
Deployment strategy?

With the aid of Deployment strategies, user could be able to replace the existing replication
controller to a new replication controller. Recreate is used to kill all the running (existing)
replication controllers and creates newer replication controllers. Recreate helps the user in faster
þÿdeployment whereas it increases the downtime, if in case the new pods haven t replace the down
old pods.

Rolling update also helps the user to replace the existing replica controller to newer ones. But,
the deployment time is slow and in fact, we could say, there is no deployment at all. Here, some
old pods and some new pods were readily available to the user to process any time.
```

<sub>Source: Kubernetes/kubenetts q</sub>

## 101. Explain a complete CI/CD pipeline using GitHub Actions, including its architecture.

```text
Architecture: - A workflow is a YAML file in .github/workflows/ triggered by events
(push, pull_request, schedule, workflow_dispatch, tag creation, etc.). - A workflow
contains one or more jobs, which by default run in parallel on separate runners (GitHub-
hosted VMs, or self-hosted runners for private/custom environments). - Each job runs a
sequence of steps — either a shell command (run:) or a reusable Action (uses:) pulled from
the GitHub Marketplace or a custom repo. - Jobs can declare needs: dependencies to enforce
ordering (e.g., deploy needs build and test to succeed first). - Secrets (API tokens, cloud
credentials, registry passwords) are stored encrypted at the repo/org/environment level and
injected as environment variables — never committed to code. - Environments (e.g.,
staging, production) can require manual approval gates and scope secrets per
environment. - Artifacts (build outputs, test reports, container images) can be
uploaded/downloaded between jobs, or pushed to external registries.
A typical complete pipeline: 1. Trigger: PR opened/updated, or push to main. 2. Lint/Static
analysis: run linters, tfsec/checkov for IaC, SAST scanning. 3. Build: compile code / build
the container image. 4. Test: unit tests, then integration tests (often spinning up ephemeral
dependencies via service containers or docker compose). 5. Security scan: image
vulnerability scanning (Trivy/Grype/Clair), dependency scanning (Dependabot/Snyk). 6. Push
artifact: push the built container image to a registry (ECR, ACR, Quay, GHCR), tagged with the
commit SHA (and latest/semver on release). 7. Deploy to staging: apply Kubernetes
manifests (via kubectl apply, Helm, or triggering an Argo CD sync — GitOps-style, this step
may just be “update the image tag in a manifests repo” and let Argo CD reconcile it)
automatically on merge to main. 8. Automated smoke/E2E tests against staging. 9. Manual
approval gate (GitHub Environments protection rule) before production. 10. Deploy to
production: same deployment mechanism, often with a progressive delivery strategy
(canary/blue-green via Argo Rollouts). 11. Post-deploy verification: health checks, synthetic
monitoring, automatic rollback on failed health checks/SLO burn alerts. 12. Notifications:
Slack/Teams/email notification of pipeline status.

This gives full traceability from commit → build → test → scan → deploy → verify, with every
step defined as code and reviewable via pull request, which is the core CI/CD principle
regardless of the specific tool.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 102. What are the best practices of Continuous Integration (CI)?

```text
Some of the best practices of Continuous Integration (CI) are as follows:

         I. Build Automation : In CI, we create such a build environment that even with one command build can be
               triggered. This automation is done all the way up to deployment to Production environment.

        II. Main Code Repository : In CI, we maintain a main branch in code repository that stores all the Production
               ready code. This is the branch that we can deploy to Production any time.

       III. Self-testing build : Every build in CI should be self-tested. It means with every build there is a set of tests that
               runs to ensure that changes are of high quality.

       IV. Every day commits to baseline : Developers will commit all of theirs changes to baseline everyday. This
               ensures that there is no big pileup of code waiting for integration with the main repository for a long time.

        V. Build every commit to baseline : WithAutomated Continuous Integration, every time a commit is made into
               baseline, a build is triggered. This helps in confirming that every change integrates correctly.

       VI. Fast Build Process : One of the requirements of CI is to keep the build process fast so that we can quickly
               identify any problem.

       VII. Production like environment testing : In CI, we maintain a production like environment also known as pre-
               production or staging environment, which is very close to Production environment. We perform testing in this
               environment to check for any integration issues.

      VIII. Publish Build Results : We publish build results on a common site so that everyone can see these and take
               corrective actions.

       IX. Deployment Automation : The deployment process is automated to the extent that in a build process we can
               add the step of deploying the code to a test environment. On this test environment all the stakeholders can
               access and test the latest delivery.
```

<sub>Source: adavance interview questions; quetions </sub>

## 103. What are the main benefits of DevOps?

```text
DevOps is a very popular trend in Software Development. Some of the main benefits of DevOps are as follows:

         I. Release Velocity : DevOps practices help in increasing the release velocity. We can release code to
               production more often and with more confidence.

        II. Development Cycle : With DevOps, the complete Development cycle from initial design to production
               deployment becomes shorter.

       III. Deployment Rollback : In DevOps, we plan for any failure in deployment rollback due to a bug in code or
               issue in production. This gives confidence in releasing feature without worrying about downtime for rollback.

       IV. Defect Detection : With DevOps approach, we can catch defects much earlier than releasing to production.
               It improves the quality of the software.

        V. Recovery from Failure : In case of a failure, we can recover very fast with DevOps process.

       VI. Collaboration : With DevOps, collaboration between development and operations professionals increases.

       VII. Performance-oriented : With DevOps, organization follows performance-oriented culture in which teams
               become more productive and more innovative.
```

<sub>Source: 300 devops ; adavance interview questions; devops over all/1785088617045; devops over all/300+ Devops scenario; quetions </sub>

## 104. What are the benefits of Continuous Integration (CI)?

```text
The benefits of Continuous Integration (CI) are as follows:
         I. CI makes the current build constantly available for testing, demo and release purpose.
        II. With CI, developers write modular code that works well with frequent code check-ins.

       III. In case of a unittest failure or bug, developer can easily revert back to the bug-free state of the code.
       IV. There is drastic reduction in chaos on release day with CI practices.
        V. With CI, we can detect Integration issues much earlier in the process.
       VI. Automated testing is one very useful side effect of implementing CI.
       VII. All the stakeholders including business partners can see the small changes deployed into pre-production

               environment. This provides early feedback on the changes to software.
      VIII. Automated CI and testing generates metrics like code-coverage, code complexity that help in improving the

               development process.
```

<sub>Source: adavance interview questions; quetions </sub>

## 105. What are the main principles of DevOps?

```text
DevOps is different from Technical Operations. It has following main principles:
         I. Incremental : In DevOps we aim to incrementally release software to production. We do releases to
               production more often than Waterfall approach of one large release.
        II. Automated : To enable use to make releases more often, we automate the operations from Code Check in to
               deployment in Production.

       III. Collaborative : DevOps is not only responsibility of Operations team. It is a collaborative effort of Dev, QA,
               Release and DevOps teams.

       IV. Iterative : DevOps is based on Iterative principle of using a process that is repeatable. But with each iteration
               we aim to make the process more efficient and better.

        V. Self-Service : In DevOps, we automate things and give self-service options to other teams so that they are

               empowered to deliver the work in their domain.
```

<sub>Source: adavance interview questions; all devops interview; devops over all/1785088563664; devops over all/1785088617045; devops over all/Ace Your DevOps Interview; quetions </sub>

## 106. What is the typical DevOps workflow you use in your organization?

```text
The typical DevOps workflow in our organization is as follows:

         I. We use Atlassian Jira for writing requirements and tracking tasks.
        II. Based on the Jira tasks, developers checkin code into GIT version control system.
       III. The code checked into GIT is built by using Apache Maven.
       IV. The build process is automated with Jenkins.
        V. During the build process, automated tests run to validate the code checked in by developer.
       VI. Code built on Jenkins is sent to organization’s Artifactory.
       VII. Jenkins automatically picks the libraries from Artifactory and deploys it to Production.
      VIII. During Production deployment Docker images are used to deploy same code on multiple hosts.
       IX. Once code is deployed to Production, we use Nagios to monitor the health of production servers.
        X. Splunk based alerts inform us of any issues or exceptions in production.
```

<sub>Source: adavance interview questions; quetions </sub>

## 107. What is CICD in DevOps?

```text
CICD stands for Continuous Integration and Continuous Delivery. These are two different concepts that are complementary to
each other.

Continuous Integration (CI) : In CI all the developer work is merged to main branch several times a day. This helps in
reducing integration problems.

In CI we try to minimize the duration for which a branch remains checked out. A developer gets early feedback on the new
code added to main repository by using CI.

Continuous Delivery (CD) : In CD, a software team plans to deliver software in short cycles. They perform development,
testing and release in such a short time that incremental changes can be easily delivered to production.

In CD, as a DevOps we create a repeatable deployment process that can help achieve the objective of Continuous Delivery.
```

<sub>Source: adavance interview questions; quetions </sub>

## 108. What is a Deployment Pipeline?

```text
A Deployment Pipeline is an important concept in Continuous Delivery. In Deployment Pipeline we break the build process
into distinct stages. In each stage we get the feedback to move onto the next stage.

It is a collaborative effort between various groups involved in delivering software development.
Often the first stage in Deployment Pipeline is compiling the code and converting into binaries.

After that we run the automated tests. Depending on the scenario, there are stages like performance testing, security check,
usability testing etc in a Deployment Pipeline.

In DevOps, our aim is to automate all the stages of Deployment Pipeline. With a smooth running Deployment Pipeline, we can
achieve the goal of Continuous Delivery.
```

<sub>Source: adavance interview questions; quetions </sub>

## 109. What is Self-testing Code?

```text
Self-testing Code is an important feature of DevOps culture. In DevOps culture, development team members are expected to
write self-testing code. It means we have to write code along with the tests that can test this code. Once the test passes, we
feel confident to release the code.

If we get an issue in production, we first write an automation test to validate that the issue happens in current release. Once the
issue in release code is fixed, we run the same test to validate that the defect is not there. With each release we keep running
these tests so that the issue does not appear anymore.

One of the techniques of writing Self-testing code is Test Driven Development (TDD).
```

<sub>Source: adavance interview questions; quetions </sub>

## 110. What are the options for security in Jenkins?

```text
In Jenkins, it is very important to make the system secure by setting user authentication and authorization. To do this we have
to do following:

         I. First we have to set up the Security Realm. We can integrate Jenkins with LDAP server to create user
               authentication.

        II. Second part is to set the authorization for users. This determines which user has access to what resources.

In Jenkins some of the options to setup security are as follows:

         I. We can use Jenkins’ own User Database.
        II. We can use LDAP plugin to integrate Jenkins with LDAP server.
       III. We can also setup Matrix based security on Jenkins.
```

<sub>Source: adavance interview questions; quetions </sub>

## 111. How do you perform Test Automation in DevOps?

```text
We use Jenkins to create automated flows to run Automation tests. The first part of test automation is to develop test strategy
and test cases. Once automation test cases are ready for an application, we have to plug these into each Build run.
In each Build we run Unit tests, Integration tests and Functional tests.
With a Jenkins job, we can automate all these tasks. Once all the automated tests pass, we consider the build as green. This
helps in deployment and release processes to build confidence on the application software.
```

<sub>Source: adavance interview questions; quetions </sub>

## 112. How do you configure Nexus Repository Manager?

```text
Install Nexus, access the web interface, create the repositories needed -- hosted, proxy, or group -- configure
security roles and permissions, set up proxy repository remote URLs and caching if needed, and point build tools like
Maven or npm at the Nexus repository for dependency resolution.

                 What is the difference between a hosted, a proxy, and a group repository in
       Q277 Nexus?

A hosted repository stores your own uploaded artifacts, typically for internal projects. A proxy repository caches
artifacts from a remote source like Maven Central, speeding up builds and reducing internet dependency. A group
repository aggregates multiple hosted and proxy repositories behind a single URL, simplifying dependency resolution
for consumers.

          KEY POINTS TO MENTION
          • Hosted: your own artifacts
          • Proxy: cached external dependencies
          • Group: aggregates repos behind one endpoint
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 113. Development)?

```text
Git Flow uses several long-lived branches -- main for production, develop for ongoing work, feature branches for new
work, release branches cut from develop, and hotfix branches from main for urgent fixes -- which suits teams with
scheduled releases. Trunk-based development has developers committing small, frequent changes directly to a
shared trunk with short-lived feature branches, which fits CI/CD-heavy teams shipping continuously. GitHub Flow
and feature branching are lighter-weight variants in between, emphasizing short-lived branches and pull requests.

          KEY POINTS TO MENTION
          • Git Flow: main/develop/feature/release/hotfix — scheduled releases
          • Trunk-based: frequent small commits to trunk — continuous deployment
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 114. How do you handle rollbacks in the case of a failed deployment?

```text
With blue-green or canary deployments, rollback is just redirecting traffic back to the previous version without
downtime. Since artifacts are versioned, I can also redeploy the last known-good version directly from the artifact
repository. Automated health checks post-deployment can trigger this rollback automatically, and for
infrastructure-level failures, Terraform lets me revert to a previous infrastructure state as well.

          KEY POINTS TO MENTION
          • Canary/Blue-Green: redirect traffic back
          • Versioned artifacts enable redeploying last known-good build
          • Automated health-check-triggered rollback
          • Terraform for infrastructure-level reverts

   1 CONTAINERIZATION: DOCKER & KUBERNETES
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 115. How would you design a CI/CD pipeline for a project?

```text
Code commit triggers the pipeline: build with the right tool for the stack -- Maven, npm, pip -- automated testing
including unit and integration tests, static code analysis with something like SonarQube or ESLint, packaging into an
artifact like a JAR or Docker image, storing that artifact in a repository like Nexus or Docker Hub, deploying to staging
for further testing, an approval gate before production, deployment to production, and post-deployment monitoring
with Grafana and Prometheus to confirm the release is stable.

          KEY POINTS TO MENTION
          • Commit → build → test → static analysis → package → store artifact → staging → approval → prod → monitor
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 116. What challenges have you faced implementing DevOps in previous projects?

```text
Cultural resistance is usually the biggest one -- dev and ops teams that are used to working in silos don't
automatically start collaborating just because you introduce a pipeline. Tool integration is another, especially with
legacy systems that weren't built with automation in mind; skill gaps on tools like Jenkins, Docker, or Kubernetes can
slow early adoption; managing infrastructure through IaC requires a mindset shift for teams used to manual
provisioning; and folding security checks into CI/CD, real DevSecOps, adds real complexity when deployments are
frequent and compliance still needs to be satisfied.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 117. What tools have you used for CI/CD, and why did you choose them?

```text
Jenkins for its flexibility and huge plugin ecosystem across almost any tech stack; GitHub Actions for smaller projects
or where deep GitHub integration matters; GitLab CI when the codebase is already hosted on GitLab, for the
seamless built-in integration; ArgoCD specifically for GitOps-based delivery into Kubernetes; Docker for consistent
packaging across environments; and Terraform for automating the infrastructure the pipeline deploys into.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 118. How do you integrate GitHub with CI/CD tools?

```text
GitHub can fire webhooks to tools like Jenkins or GitLab CI on events like a commit or pull request, or use its native
GitHub Actions for built-in automation. For third-party tools, I authenticate using a personal access token or a GitHub
App, and I use Docker images pulled from Docker Hub within pipelines to keep build environments consistent, with
CI results reported back as PR status checks before a merge is allowed.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 119. How can you integrate Selenium tests into a CI/CD pipeline?

```text
Choose a testing framework like TestNG or JUnit, write automated test scripts with Selenium WebDriver, configure
the CI/CD tool to run those tests after the application is built and deployed to a test environment, and use Selenium
Grid or Docker containers to run tests in parallel, isolated environments.

                 What challenges might you face when running Selenium tests in a CI/CD
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 120. Can you explain the different stages of a CI/CD pipeline?

```text
Source stage where code is committed to version control; build stage where source compiles into an executable or
package; test stage running unit, integration, and performance tests; artifact stage where the build becomes a
deployable unit stored in a repository; deployment stage pushing to staging and then production after approval; and
post-deployment monitoring to confirm stability.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 121. What are artifacts, and how do you manage them in a pipeline?

```text
Artifacts are the actual build outputs -- JAR/WAR files, Docker images, zip packages, binaries. I manage them by
storing them in a repository like Nexus, Artifactory, or Docker Hub, versioning and tagging each one based on the
release or build number for traceability and rollback, and applying retention policies so old, unused artifacts don't
accumulate indefinitely.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 122. What is the difference between GitOps and traditional CD pipelines?

```text
Traditional CD pushes changes out to environments, meaning the pipeline itself needs write credentials to
production. GitOps, as ArgoCD implements it, pulls changes instead -- an in-cluster agent continuously reconciles
against Git -- which gives better visibility, tighter security since no external system needs direct write access, and
automatic drift correction.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 123. What are the key features of SonarQube?

```text
Code quality management tracking bugs, vulnerabilities, and code smells; security hotspot detection for risks like
SQL injection or XSS; technical debt management estimating the time to fix detected issues; CI/CD integration with
Jenkins, GitHub Actions, GitLab CI; custom quality profiles for project-specific rules; and support for over 25
programming languages.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 124. What are YAML Pipelines, and how do they differ from Classic Pipelines?

```text
YAML Pipelines are defined in a file checked into the source repo, giving version control and easier collaboration,
while Classic Pipelines use a visual designer in the portal. YAML Pipelines are more flexible, reusable, and versioned
alongside the application, which is why I default to them for anything beyond a quick proof of concept.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 125. What are some best practices when using SonarQube in a CI/CD pipeline?

```text
Automate quality gate checks so the pipeline actually fails when the gate isn't met, aim for solid test coverage to
catch untested code paths, analyze frequently -- ideally every commit or pull request -- customize quality profiles to
the team's actual standards, and prioritize fixing bugs and vulnerabilities over code smells.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 126. What is a code smell in SonarQube?

```text
A code smell is a maintainability issue that doesn't necessarily cause bugs or vulnerabilities but makes code harder
to read, maintain, or extend -- long methods, too many parameters, poor variable naming are typical examples.

                 What is the difference between bugs, vulnerabilities, and code smells in
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 127. How can you use Python in Jenkins pipelines?

```text
I call Python scripts directly within a pipeline stage using the sh step -- for example sh 'python3 script.py' inside a
stage block -- to automate testing, packaging, or deployment steps as part of the overall Jenkins pipeline.

                 How would you manage environment variables in Python for a DevOps
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 128. How can you handle failed builds in Jenkins?

```text
Configure automatic retries a specified number of times after a failure, set up post-build actions like notifications or
triggering other jobs on failure, and use conditional logic in pipelines -- like try-catch blocks -- to handle failures
gracefully instead of letting the whole pipeline crash unhelpfully.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 129. What is SonarQube, and why is it used?

```text
SonarQube is an open-source platform that continuously inspects code quality, detecting bugs, vulnerabilities, and
code smells across many languages, integrating tightly with CI/CD pipelines so teams improve code quality through
consistent static analysis rather than relying on manual review alone.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 130. What are Jenkins agents? How do they work?

```text
Agents, also called nodes or slaves, are machines configured to execute jobs on behalf of the Jenkins
controller/master. The controller delegates work to agents, which can run on different platforms, distributing build
load across multiple machines instead of everything running on the controller.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; all devops interview; devops over all/1785088563664; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 131. How do you configure SonarQube in Jenkins?

```text
Install the SonarQube Scanner plugin, configure the SonarQube server connection under "Manage Jenkins" →
"Configure System", add a SonarQube analysis stage to the pipeline using the sonar-scanner command or plugin,
and configure the pipeline to check and act on the quality gate result.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 132. How does SonarQube work in a CI/CD pipeline?

```text
The SonarQube Scanner runs during the build phase, analyzing source code and sending results back to the
SonarQube server, which generates a report of issues. The pipeline can be configured to fail if the defined quality
gate isn't met, blocking poor-quality code from being released.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 133. How do you implement CI/CD using Azure Pipelines?

```text
Define a pipeline using YAML or the visual designer, connect it to the source repository, define build steps for
compiling and testing, set up release pipelines to deploy to various environments, and configure triggers so builds
kick off automatically on commits or pull requests.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 134. What are the two types of Jenkins pipelines?

```text
Declarative Pipeline, a newer, simpler syntax defined within a pipeline block, and Scripted Pipeline, written in full
Groovy syntax for more flexibility at the cost of added complexity.

                 What is the difference between a freestyle project and a pipeline project in
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 135. What are the steps to secure Jenkins?

```text
Enable Matrix-based or Role-based access control, run Jenkins behind a secure network with HTTPS, use SSH keys
for secure communication, install security-relevant plugins like OWASP Dependency-Check, and keep Jenkins and
all its plugins up to date to avoid known vulnerabilities.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 136. What are SonarQube Quality Gates?

```text
A Quality Gate is a set of conditions -- around bugs, vulnerabilities, coverage, duplication -- that a project must meet
to be considered acceptable. Configuring the pipeline to fail when the gate isn't met is what actually enforces the
standard rather than just reporting on it.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 137. How does Jenkins achieve Continuous Integration?

```text
Jenkins integrates with version control systems like Git, automatically triggering builds and tests whenever changes
are committed -- running unit tests, static analysis, and deploying if everything passes, with notifications sent to the
team about build status along the way.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 138. How do you integrate Nexus Repository Manager with Jenkins?

```text
Install the Nexus Artifact Uploader plugin, configure Nexus repository settings within the Jenkins job, publish artifacts
to Nexus via post-build actions after a successful build, and update build tools like Maven in Jenkins to resolve
dependencies from the Nexus repository.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 139. What is Selenium, and how is it used in DevOps?

```text
Selenium is an open-source framework for automating web application testing. In DevOps I integrate it into CI/CD
pipelines to automatically verify that new code changes don't break existing functionality, maintaining software quality
while still enabling frequent releases.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 140. How do you handle environment variables in Azure DevOps Pipelines?

```text
Pipeline variables at the pipeline or stage level, Variable Groups for values reused across multiple pipelines, the env
keyword for setting variables directly within a YAML job, and Azure Key Vault references for anything sensitive that
needs to be securely pulled in.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 141. What is the SonarQube Scanner, and how is it used?

```text
The SonarQube Scanner analyzes source code and sends results to the SonarQube server, run either manually via
the sonar-scanner command or as part of a CI/CD pipeline, configured through a sonar-project.properties file with the
relevant project and server details.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 142. What is CI/CD, and how does Azure DevOps support it?

```text
CI automatically integrates and tests code changes, while CD automates releasing that code to production. Azure
Pipelines implements both, letting me build workflows that compile, test, and deploy applications across
environments with minimal manual intervention.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 143. What is a Release Gate in Azure DevOps?

```text
A Release Gate is a condition that must be satisfied before a release proceeds to the next stage -- querying an
external system, waiting for manual approval, checking a prior deployment's status -- ensuring releases meet specific
criteria before continuing.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 144. What is Nexus Repository Manager?

```text
Nexus Repository Manager is a repository management tool for storing and sharing software artifacts, supporting
formats like Maven, npm, NuGet, and Docker. It centralizes binary management, improving dependency
management and CI/CD integration across teams.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 145. What is SonarLint, and how does it relate to SonarQube?

```text
SonarLint is an IDE plugin providing real-time code analysis as developers write code, letting issues get caught and
fixed locally before a commit even happens -- complementing SonarQube by giving instant feedback rather than
waiting for a CI-stage scan.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 146. What are GitLab CI/CD pipelines?

```text
Pipelines are the automated processes defined in .gitlab-ci.yml that build, test, and deploy code -- made up of stages
that run sequentially, each containing jobs that run concurrently, ensuring consistent delivery and automating
repetitive tasks.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 147. Jenkins?

```text
A Freestyle Project is the basic Jenkins job type for simple tasks like running a shell script or a build step. A Pipeline
Project defines complex job sequences, orchestrating multiple builds, tests, and deployments across environments
as code.
```

<sub>Source: all devops interview; devops interview; devops over all/1785088563664</sub>

## 148. How does Jenkins handle parallel execution in pipelines?

```text
The parallel directive lets multiple stages run simultaneously -- for example running unit tests and integration tests
concurrently instead of sequentially -- which reduces overall build time when those stages don't depend on each
other.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 149. How can you monitor Jenkins logs and troubleshoot issues?

```text
Jenkins logs are visible through the UI's "Manage Jenkins" → "System Log" section, individual job-specific logs are in
each job's build history, and for deeper detail I check the actual server log files on the machine hosting Jenkins.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 150. How does GitLab CI/CD work?

```text
The pipeline is defined in a .gitlab-ci.yml file at the repo root, specifying stages, jobs, and scripts. GitLab Runner
picks up that configuration and executes the jobs on the configured runner -- shared, group, or project-specific.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 151. What are SonarQube issues, and how are they categorized?

```text
Issues are categorized by severity -- Blocker for issues that can cause the program to fail, Critical for significant
problems likely to cause unexpected behavior, and Minor for less severe style or best-practice concerns.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 152. What is a build artifact in Azure DevOps?

```text
A build artifact is a file or set of files produced by a build -- compiled binaries, packages, resources needed for
deployment -- that Azure DevOps lets you publish and share across pipeline stages or between pipelines.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 153. What is Blue Ocean in Jenkins?

```text
Blue Ocean is a modern, more user-friendly Jenkins interface offering a simplified, visual view of CI/CD pipelines,
making it easier to understand pipeline flow and troubleshoot failures than the classic Jenkins UI.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 154. How does SonarQube help manage technical debt?

```text
It calculates technical debt as the estimated time needed to fix all detected quality issues, which helps teams
prioritize what to refactor versus what to defer, balancing that against ongoing feature development.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 155. How can you integrate Jenkins with other tools like Git, Maven, or Docker?

```text
Through plugins -- the Git plugin to pull code from a repository, the Maven plugin for building Java projects, and the
Docker plugin for building and deploying containers, all configured within a job or pipeline.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 156. How can you integrate Trivy into a CI/CD pipeline?

```text
Add it as a pipeline stage -- in a Jenkins declarative pipeline, a Scan stage running trivy image my-image right after
the Build stage and before Deploy, failing the build if critical vulnerabilities are found.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 157. What is the purpose of a .gitlab-ci.yml file?

```text
It defines the CI/CD pipeline configuration for a project -- stages, jobs, scripts, and the conditions under which jobs
run -- and is essential for automating build, test, and deployment in GitLab CI/CD.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 158. What are the different ways to trigger a build in Jenkins?

```text
Manual trigger via "Build Now", triggering through source code changes via Git hooks, a cron schedule for periodic
builds, webhooks or API calls, and triggering a build after another build completes.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 159. What is a Jenkinsfile?

```text
A Jenkinsfile is a text file defining a Jenkins pipeline, versioned alongside the code it builds, used to automate build,
test, and deployment -- written as either a declarative or scripted pipeline.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 160. What are the different types of pipelines in Azure DevOps?

```text
Build Pipelines automate compiling code, running tests, and producing artifacts, while Release Pipelines manage
deploying those artifacts to environments like staging or production.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 161. How do you configure a Jenkins job to be triggered periodically?

```text
Enable the "Build periodically" option in the job configuration and define the schedule using cron syntax -- something
like H/5 * * * * to run every 5 minutes.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 162. How do you implement feature flags in a CI/CD pipeline?

```text
Use a feature flag service (LaunchDarkly, Unleash, or custom Redis-backed). In the pipeline: 1)
Merge incomplete features behind a false flag. 2) Deploy to production — feature is inactive. 3)
Enable flag for internal users (dogfooding). 4) Gradually roll out by user percentage. 5) Full
rollout. 6) Remove flag and code once stable. This separates deployment from release.

Pro Tip for Interviews: Don't just memorize answers — understand the why behind each tool.
The best interviews are conversations, not recitations. When you say "we chose X over Y because
of Z constraint," you demonstrate real-world judgment that no amount of memorization can
fake.

                          ADVANCE

                          SECTION:

                          HAVING

        HANDS-ON                    Verma
        QUESTIONS

CHAPTER 1: JENKINS

Introduction to Jenkins

Jenkins is the grandfather of CI/CD automation. Released in 2011 as a fork of Hudson, it has
become the most widely deployed open-source automation server in the world. When someone
says "we have a pipeline," there's a good chance Jenkins is somewhere in that picture.
Understanding Jenkins deeply — not just its UI, but its architecture, security model, and pipeline

a syntax — is what separates a DevOps engineer from someone who just presses buttons.
m Q1. [Beginner] What is Jenkins, and why is it used in DevOps?
Ver Answer:
ind Jenkins is an open-source automation server written in Java. Its primary job is to automate the
rv repetitive parts of software development — specifically building, testing, and deploying code. In
A the context of DevOps, Jenkins sits at the heart of the CI/CD pipeline (Continuous Integration /
by Continuous Delivery).
d Here's how to think about it: Every time a developer pushes code to a repository like GitHub,
re Jenkins can automatically:

 epa 1. Pull that code
 Pr 2. Compile or build it

     3. Run automated tests
     4. Package it into a deployable artifact (like a Docker image or JAR file)
     5. Deploy it to a staging or production environment

Why this matters: Before CI/CD tools like Jenkins, teams would "integrate" code once a week or
once a sprint. By then, hundreds of conflicting changes had piled up, causing what developers
call "integration hell." Jenkins solves this by integrating continuously — every commit, every day.

In an interview, say something like this:

"Jenkins is an automation server that enables Continuous Integration and Continuous Delivery. We
use it to automate the software delivery pipeline — from code commit to production deployment. In
practice, it reduces human error, speeds up release cycles, and gives teams fast feedback when
something breaks."

Pro Tip: Jenkins itself doesn't do CI/CD. Jenkins is the orchestrator. The actual work is done by
tools it calls — Maven, Docker, kubectl, etc. Always make this distinction clear in an interview.

Q2. [Beginner] What is the difference between Continuous Integration,

Continuous Delivery, and Continuous Deployment?

a Answer:
erm These three terms are often confused, even by experienced engineers. Here's the clearest way to
V explain them:
ind Continuous Integration (CI): The practice of automatically building and testing code every time
rv a developer pushes a change. The goal is to detect bugs early, when they are cheap to fix.

 by A • Trigger: Code push to repository

     • Actions: Build → Unit Test → Code Quality Scan

 d • Output: Pass/Fail signal within minutes
are Continuous Delivery (CD - Delivery): Extends CI by automatically preparing the code for release
ep to production. The key word here is prepared — the deployment to production may still require a
Pr human to press a button.

• Trigger: Successful CI build
• Actions: Integration Tests → Staging Deploy → Smoke Tests
• Output: A release-ready artifact that can go to production anytime

Continuous Deployment (CD - Deployment): The most aggressive form. Every change that
passes all automated tests goes automatically to production without any human intervention.

               • Trigger: Successful staging tests                                Page 10P9aogfe271049 of 274
               • Actions: Production Deploy → Health Checks → Rollback if needed

• Output: Code in production within minutes of commit

A practical analogy: Think of a car assembly line.

• CI = Quality checks at each station
• Continuous Delivery = Car is finished and parked, ready to ship
• Continuous Deployment = Car drives itself to the customer's driveway

Common Pitfall: Many teams say they do "Continuous Deployment" but actually do "Continuous
Delivery." The distinction matters in interviews — be precise.

a Q3. [Beginner] What is a Jenkinsfile, and why should it be stored in version
control?                                               Verm

Answer:
ind A Jenkinsfile is a text file that contains the definition of a Jenkins pipeline. Instead of configuring
v your pipeline through the Jenkins web UI (which is fragile, hard to audit, and doesn't survive
r server crashes), you define your entire pipeline as code in a file called Jenkinsfile and commit it
by A to your repository.
d Basic Jenkinsfile example (Declarative syntax):
are pipeline {

  ep agent any
  Pr environment {
   APP_NAME = 'my-web-app'

   DOCKER_IMAGE = "myregistry/${APP_NAME}:${BUILD_NUMBER}"

}

stages {

   stage('Checkout') {

          steps {

             git branch: 'main', url: 'https://github.com/myorg/my-web-

app.git'

          }

   }

                       stage('Build') {                                 Page 11P0aogfe271140 of 274

        steps {

           sh 'mvn clean package -DskipTests'

        }

   }

   stage('Test') {

        steps {

           sh 'mvn test'

        }

        post {

           always {

                          junit 'target/surefire-reports/*.xml'

                          }

      a }
    m }
    er stage('Docker Build & Push') {

      V steps {
        d script {
          in docker.build(DOCKER_IMAGE)
          v docker.withRegistry('https://myregistry', 'docker-

Ar credentials') {
             y docker.image(DOCKER_IMAGE).push()

          b }
        d }
      re }
    a }
    p stage('Deploy to Staging') {
      Pre steps {

                          sh "kubectl set image deployment/my-web-app

app=${DOCKER_IMAGE} -n staging"

        }

   }

}

post {

   failure {

              subject: "Pipeline Failed: ${currentBuild.fullDisplayName}",

              body: "Check Jenkins: ${env.BUILD_URL}"

                       }                                         Page 11P1aogfe271141 of 274

      }
}

Why store it in version control?

     • Auditability: You can see exactly when and why the pipeline changed
     • Disaster recovery: If Jenkins crashes, your pipeline definition isn't lost
     • Code review: Pipeline changes go through the same PR process as application code
     • Branch-specific pipelines: Different branches can have different pipeline behaviors

Operational Lesson: Teams that configure pipelines through the UI almost always regret it. One

a server migration or accidental click and the pipeline is gone. Pipeline-as-Code is non-negotiable

in mature DevOps teams.

Verm Q4. [Intermediate] Explain the difference between Declarative and Scripted
d pipelines in Jenkins.
rvin Answer:
by A Jenkins supports two syntaxes for writing pipelines, and understanding when to use each is a sign

of real-world experience.

red Declarative Pipeline: Introduced in Jenkins 2.x, this is the recommended approach for most
a teams. It has a rigid, opinionated structure that enforces best practices and is easier to read.
Prep pipeline {

      agent any
      stages {

             stage('Build') {
                   steps {
                          sh 'make build'
                   }

             }
      }
}

Key characteristics:

• Must start with the pipeline block
• Has predefined sections: agent, stages, steps, post
• Built-in validation — Jenkins will tell you if the structure is wrong
• Supports when conditions, parallel stages, input steps natively
• Easier for beginners

Scripted Pipeline: The older format, based on Apache Groovy. It gives you full programmatic
control but at the cost of complexity.

a node {

      stage('Build') {

    rm sh 'make build'
  e }
  V stage('Test') {

    ind try {
      v sh 'make test'

    r } catch (e) {
      A currentBuild.result = 'FAILURE'
      by throw e

             }

  ed }
ar }
Prep Key characteristics:

     • Starts with node block
     • Full Groovy programming — loops, conditionals, functions, classes
     • No structural validation — errors only appear at runtime
     • More flexible but harder to maintain
     • Useful for very complex, dynamic pipeline logic

When to use which:

           Scenario       Recommendation

Standard build/test/deploy pipeline     Declarative
Dynamic stage generation based on file  Scripted
system
New team, mixed experience levels       Declarative
Complex conditional branching logic     Scripted or Declarative with script
                                        {} block
Shared library development              Scripted

Pro Tip: In modern Jenkins, you can embed Scripted logic inside a Declarative pipeline using

the script {} block. This gives you the best of both worlds — structured outer pipeline with

programmatic inner logic where needed.                               a

rm Q5. [Intermediate] What are Jenkins Agents/Nodes, and how do they work
Ve in a distributed build environment?
ind Answer:
rv By default, Jenkins runs on a single server called the Master (now called the Controller in newer
A Jenkins terminology). For small teams, this is fine. But in production environments, you almost
by always need multiple agents for:

 ed • Running builds in parallel
 ar • Using different operating systems (Linux agent for building, Windows agent for .NET)
 ep • Isolating sensitive workloads
 Pr • Scaling build capacity

How it works:

The Jenkins Controller manages the overall orchestration — it reads the Jenkinsfile, schedules
jobs, and records results. The actual build work happens on Agents (also called Nodes or
Workers). Agents connect to the controller via JNLP (Java Web Start) or SSH.

          Jenkins Controller                                            Page 11P4aogfe271144 of 274
                     |
                     |--- Agent 1 (Linux, 8 CPU) — runs Java builds

|--- Agent 2 (Linux, 16 CPU) — runs Docker builds
|--- Agent 3 (Windows) — runs .NET builds
|--- Agent 4 (macOS) — runs iOS builds

In your Jenkinsfile, you target specific agents using labels:

pipeline {

agent none // No global agent - each stage defines its own

stages {

stage('Build Java') {

            agent { label 'java-builder' }

            steps {                                            a

             sh 'mvn clean package'

  rm }
e }
V stage('Build Docker Image') {

  d agent { label 'docker-builder' }
  in steps {

    rv sh 'docker build -t myapp:latest .'
  A }
by }
      }

d }
pare Dynamic agents with Kubernetes: Modern Jenkins deployments use the Kubernetes plugin to
Pre spin up agents as pods on-demand and destroy them after the build. This is far more efficient
than maintaining static VMs.

          pipeline {                                              Page 11P5aogfe271145 of 274
                agent {
                       kubernetes {
                              yaml """

          apiVersion: v1
          kind: Pod
          spec:

             containers:
             - name: maven

     image: maven:3.8-openjdk-11

     command: ['cat']

     tty: true

   - name: docker

     image: docker:20-dind

     securityContext:

        privileged: true

"""

         }

     }

     stages {

     }   stage('Build') {

}          a steps {
             m container('maven') {
               er sh 'mvn clean package'
             V }

           d }
         
...
```

<sub>Source: 300 devops ; devops interview; devops over all/300+ Devops scenario</sub>

## 163. What is k6?

```text
An open-source load testing tool by Grafana Labs. Tests are written in JavaScript.

k6 run --vus 100 --duration 60s script.js

# 100 virtual users for 60 seconds         a

rm Q502. What is Locust?
Ve A Python-based load testing tool. Define user behavior in Python, then simulate thousands of
ind concurrent users. Easy to write complex test scenarios.
rv Q503. What is Pact (contract testing)?
by A A framework for consumer-driven contract testing between microservices. The consumer defines
what it expects from the provider; the provider verifies it can meet those expectations without a

ed running environment.
par Q504. What is Nexus Repository Manager?
Pre An artifact repository manager supporting Docker, Maven, npm, PyPI, NuGet, Helm, and more.

Acts as a proxy for external registries and as a private registry for internal artifacts.
```

<sub>Source: devops interview</sub>

## 164. What is a Jenkins Pipeline?

```text
A suite of plugins that supports implementing and integrating CI/CD pipelines as code using
                                                                            a
a Jenkinsfile.
Verm Q18. What is the difference between Declarative and Scripted pipelines?
Declarative has a rigid predefined structure (pipeline {} block), easier to read and validate.

ind Scripted uses Groovy's node {} block with full programming flexibility but no structural
v validation.
by Ar Q19. What is a Jenkinsfile?
A text file defining the Jenkins pipeline stored in the project's source code repository. Enables

ed pipeline-as-code.
par Q20. What is a Jenkins agent?
Pre A machine (physical, VM, or container) that executes build jobs delegated by the Jenkins

controller. Agents allow distributed, parallel builds.
```

<sub>Source: all devops interview; devops interview; devops over all/1785088563664; devops over all/1785088617045</sub>

## 165. What is SLSA (Supply-chain Levels for Software Artifacts)?

```text
Verm A security framework with four levels of increasing supply chain security. Level 1: build process

documented. Level 2: version-controlled, auditable. Level 3: hardened build platform. Level 4:

d two-party review of all changes.
rvin Q479. What is trufflehog?
by A A secret detection tool that scans Git history deeply, including commit diffs, for sensitive data like

API keys, passwords, and private keys.

red Q480. What is semgrep?
pa A static analysis tool for finding bugs and security issues using pattern-based rules. Faster and
Pre more customizable than traditional SAST tools. Rules can be written in YAML without knowing

the language internals.

    SECTION 14: MONITORING,
OBSERVABILITY & SRE (20 Questions)
```

<sub>Source: devops interview</sub>

## 166. What is hashFiles() function?

```text
Verm Generates a hash of specified files — commonly used in cache keys.
d key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
rvin Q450. What is a GitHub App vs Personal Access Token for CI/CD?
by A GitHub Apps have fine-grained permissions per repo, short-lived tokens, and an audit trail. PATs

have broad user permissions, long-lived, and tied to an individual account. Always use GitHub

ed Apps for production CI/CD.
par Q451. What is workflow_run trigger?
Pre Triggers a workflow when another workflow completes.

on:
   workflow_run:
      workflows: ["CI Pipeline"]
      types: [completed]
      branches: [main]
```

<sub>Source: devops interview</sub>

## 167. What Jenkins plugins are essential for DevOps?

```text
Verm Git, Docker Pipeline, Kubernetes, Blue Ocean, SonarQube Scanner, Credentials Binding, Slack

Notification, Pipeline: Stage View, JUnit, HTML Publisher.

ind Q48. How do you implement a Canary deployment in Jenkins?
Arv Use the input step with metrics check between stages: deploy to 10% of servers, check error
by rates via curl to monitoring API, if OK proceed with full rollout, otherwise rollback.
d Q49. What is the Jenkinsfile agent none directive?
are Sets no global agent — each stage must define its own agent. Allows different stages to run on
Prep different nodes.
```

<sub>Source: devops interview</sub>

## 168. What is continue-on-error in GitHub Actions?

```text
Allows subsequent steps/jobs to run even if this step fails.           a

- name: Optional lint check                                        Verm
   run: npm run lint

   continue-on-error: true

vind Q444. What is the strategy.fail-fast option?
Ar When true (default), cancels all in-progress matrix jobs if any job fails. Set to false to let all
by matrix jobs complete regardless.
ed Q445. What is fromJSON() in GitHub Actions expressions?
par Parses a JSON string into an object in expressions.
Pre ${{ fromJSON(steps.build.outputs.matrix) }}
```

<sub>Source: devops interview</sub>

## 169. What is a shared library in Jenkins?

```text
erm Reusable Groovy code stored in a separate Git repository that can be imported into any
V Jenkinsfile. Eliminates duplication across pipelines.
ind Q25. What is the Blue Ocean plugin?
Arv A redesigned UI for Jenkins that provides a visual representation of pipelines, making it easier to
by visualize stages, steps, and failures.
d Q26. How do you archive artifacts in Jenkins?
pare post {

  e success {
    Pr archiveArtifacts artifacts: 'target/*.jar', fingerprint: true

      }
}
```

<sub>Source: devops interview; devops over all/Ace Your DevOps Interview</sub>

## 170. What is Jenkins X?

```text
a rm A cloud-native CI/CD platform built on top of Kubernetes using Jenkins as the underlying engine.
Ve Automates CI/CD for microservices with built-in GitOps.
d Q30. How do you manage Jenkins credentials securely?
rvin Use Jenkins Credentials Store (Manage Jenkins → Credentials). Reference in pipeline
by A via withCredentials([]) or credentials() binding. Never hardcode secrets in Jenkinsfile.
```

<sub>Source: devops interview</sub>

## 171. How do you back up Jenkins?

```text
Back up the $JENKINS_HOME directory — contains all jobs, configurations, and credentials. Use the

d ThinBackup or Backup plugins to automate this. Critical
vin subdirectories: jobs/, credentials.xml, config.xml.
by Ar Q42. What is the retry step in Jenkins?
retry(3) {

  ed sh 'flaky-command.sh'
ar }
Prep Retries the block up to 3 times if it fails. Useful for flaky network-dependent steps.
```

<sub>Source: devops interview</sub>

## 172. What is Jenkins Configuration as Code (JCasC)?

```text
A plugin that allows the entire Jenkins configuration (credentials, plugins, agents, job definitions)

a to be defined in YAML and stored in version control. Enables reproducible Jenkins setups.
m Q55. How do you clean a workspace in Jenkins?
Ver post {

  d always {
    in cleanWs() // Requires workspace cleanup plugin

  rv }
by A }

        Prepared

SECTION 3: DOCKER (50 Questions)
```

<sub>Source: devops interview</sub>

## 173. How do you set build timeouts in Jenkins?

```text
options {

   timeout(time: 30, unit: 'MINUTES')                   a

      buildDiscarder(logRotator(numToKeepStr: '10'))

m }
Ver Q36. What is Jenkins Groovy sandbox?
ind A security mechanism that restricts the Groovy code in pipelines from executing dangerous
rv operations. Scripts needing privileged access must be approved by an administrator in "Script
by A Approval."
```

<sub>Source: devops interview</sub>

## 174. Your CI pipeline is flaky — tests pass locally but fail in CI 30% of the time. What are

```text
the causes?

1. Tests depend on external services (network, time). 2) Parallel test interference (shared
     database state). 3) Resource constraints (OOM in CI). 4) Timezone differences. 5) Non-
     deterministic test order. Fix: mock externals, isolate test databases, use --runInBand, set
     timeouts.
```

<sub>Source: devops interview</sub>

## 175. How do you parameterize a Jenkins job?

```text
parameters {
      string(name: 'DEPLOY_ENV', defaultValue: 'staging', description: 'Target

environment')
      booleanParam(name: 'SKIP_TESTS', defaultValue: false)
      choice(name: 'REGION', choices: ['us-east-1', 'ap-south-1'])

}

                                  a
```

<sub>Source: devops interview</sub>

## 176. What is a pipeline template in Azure DevOps?

```text
A reusable YAML component referenced by other pipelines. Supports parameters for
customization.

- template: templates/docker-build.yml@templates-repo
   parameters:
      imageName: my-api
      dockerfile: Dockerfile
```

<sub>Source: devops interview</sub>

## 177. What is a pipeline artifact in Azure DevOps?

```text
Files produced by a pipeline stage that are published for download or use in subsequent
stages/pipelines.

- publish: $(Build.ArtifactStagingDirectory)
   artifact: drop

- download: current
   artifact: drop
```

<sub>Source: devops interview</sub>

## 178. What is Logstash pipeline throughput tuning?

```text
Key settings: pipeline.workers (parallel filter threads, set to CPU
count), pipeline.batch.size (events per batch, higher = more throughput, more
memory), pipeline.batch.delay (wait time for batch to fill).
```

<sub>Source: devops interview</sub>

## 179. What is GitHub Actions timeout-minutes?

```text
Sets a maximum runtime for a job or step. Prevents hung workflows from consuming runner

          minutes indefinitely.                Page 83Poafg2e7843 of 274

jobs:
   test:
      timeout-minutes: 30
```

<sub>Source: devops interview</sub>

## 180. What is GitHub Actions' cache action?

```text
- uses: actions/cache@v4
   with:
      path: ~/.npm
      key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}

Caches dependencies between workflow runs, dramatically speeding up builds.
```

<sub>Source: devops interview</sub>

## 181. What is git worktree useful for in CI/CD?

```text
Allows CI systems to check out multiple branches simultaneously in a single clone, enabling
parallel builds without multiple clones. Saves disk space and time.

SECTION 5: AWS DEVOPS (50 Questions)
```

<sub>Source: devops interview</sub>

## 182. What is JFrog Artifactory?

```text
An enterprise-grade artifact management platform. Supports more formats than Nexus, stronger
HA capabilities, and deep integration with JFrog's security tools (Xray for vulnerability scanning).
```

<sub>Source: devops interview</sub>

## 183. What is the script {} block in Declarative pipelines?

```text
Allows embedding Scripted pipeline Groovy code inside a Declarative pipeline for complex logic
like loops, conditionals, and dynamic stage creation.

                                  a
```

<sub>Source: devops interview</sub>

## 184. What is the purpose of post {} in a Declarative pipeline?

```text
Defines actions to run after all stages complete, regardless of the result — e.g., send notifications,
clean workspace, archive artifacts. Supports always, success, failure, unstable.
```

<sub>Source: devops interview</sub>

## 185. How do you configure Jenkins for high availability?

```text
Use Jenkins in Active/Standby mode with shared NFS storage for $JENKINS_HOME. Alternatively,
use CloudBees Jenkins with HA support or migrate to cloud-native alternatives like Tekton.
```

<sub>Source: devops interview</sub>

## 186. How do you mark a build as unstable vs failed in Jenkins?

```text
currentBuild.result = 'UNSTABLE' marks the build yellow (tests failed but build
succeeded). currentBuild.result = 'FAILURE' marks it red. Use error('message') to
immediately fail.
```

<sub>Source: devops interview</sub>

## 187. What is the Jenkins Master/Agent architecture?

```text
The Master (Controller) manages job scheduling, configuration, and results. Agents execute the
a actual build steps. The controller should never run builds itself in production.
```

<sub>Source: devops interview</sub>

## 188. How do you integrate SonarQube into Jenkins?

```text
Install SonarQube Scanner plugin. Configure the SonarQube server in Manage Jenkins →
Configure System. Use withSonarQubeEnv('server-name') wrapper
and waitForQualityGate() step.
```

<sub>Source: devops interview</sub>

## 189. How do you run parallel stages in Jenkins?

```text
stage('Parallel Tests') {

parallel {

   stage('Unit Tests') { steps { sh 'mvn test' } }

   stage('Integration Tests') { steps { sh 'mvn integration-test' } }

}

}
```

<sub>Source: devops interview</sub>

## 190. What is a Jenkins build trigger pollSCM?

```text
Polls the version control system at a scheduled interval and triggers a build if changes are
detected.

triggers { pollSCM('H/5 * * * *') } // Check every 5 minutes
```

<sub>Source: devops interview</sub>

## 191. What is actions/upload-artifact and actions/download-artifact?

```text
Upload: saves files from a job to GitHub's artifact store. Download: retrieves those files in another
job or workflow. Artifacts expire after 90 days by default.
```

<sub>Source: devops interview</sub>

## 192. What is a multi-branch pipeline?

```text
A Jenkins project type that automatically creates a pipeline for each branch in a repository. Useful
for feature branch CI where each branch gets its own build.
```

<sub>Source: devops interview</sub>

## 193. How do you configure build throttling in Jenkins?

```text
Use the "Throttle Concurrent Builds" plugin to limit how many builds run simultaneously —
useful when builds consume shared resources like a staging database.
```

<sub>Source: devops interview</sub>

## 194. What are build artifacts in Jenkins?

```text
Files produced during a build (JARs, Docker image digests, test reports) that Jenkins archives and
makes available for download or passing to downstream jobs.
```

<sub>Source: devops interview</sub>

## 195. How do you add a manual approval gate in Jenkins?

```text
stage('Deploy to Production') {
      steps {
             input message: 'Deploy to production?', ok: 'Deploy'
             sh './deploy-prod.sh'
      }

}
```

<sub>Source: devops interview</sub>

## 196. What is SonarCloud?

```text
The cloud-hosted version of SonarQube. Integrates directly with GitHub, GitLab, and Azure
DevOps without self-hosting. Free for public repositories.
```

<sub>Source: devops interview</sub>

## 197. What is the role of the when directive in a Declarative pipeline?

```text
red Conditionally executes a stage based on criteria:
epa when {

  Pr branch 'main'

   environment name: 'DEPLOY_TO', value: 'production'

}
```

<sub>Source: devops interview</sub>

## 198. How do you send email notifications from Jenkins?

```text
ared post {
  p failure {
        Psubject: "FAILED: ${env.JOB_NAME}",

           body: "Build URL: ${env.BUILD_URL}")

   }

}
```

<sub>Source: devops interview</sub>

## 199. How do you use environment variables in Jenkins?

```text
environment {
      APP_NAME = 'my-app'
      BUILD_TAG = "${env.BUILD_NUMBER}-${env.GIT_COMMIT[0..7]}"

}
```

<sub>Source: devops interview</sub>

## 200. What is the GitHub Actions runner.os context?

```text
Returns the operating system of the runner (Linux, Windows, macOS). Used in cross-platform
workflows.
```

<sub>Source: devops interview</sub>

## 201. Can you explain a CI/CD pipeline you have worked on?

```text
A typical pipeline: (1) Source — developer pushes to GitHub, triggers the pipeline. (2) Build —
Maven/npm builds the application. (3) Test — unit tests, integration tests, code coverage checks. (4) Security
Scan — SAST tools like SonarQube or Snyk scan for vulnerabilities. (5) Docker Build — containerise the app
and push to ECR/DockerHub. (6) Deploy to Staging — automated deployment. (7) Smoke Tests — validate
staging. (8) Deploy to Production — with approval gate or automated.
```

<sub>Source: devops interview1</sub>

## 202. How would you roll back a failed deployment?

```text
Strategies: (1) Re-deploy the previous Docker image tag from the container registry. (2) In
Kubernetes: 'kubectl rollout undo deployment/' to roll back to the previous ReplicaSet. (3) In CI/CD pipelines
(Jenkins/GitHub Actions): re-trigger the last successful pipeline run. (4) For infrastructure: use 'terraform apply'
with the previous state. Always store the last 3 working artifact versions. Set up automated rollback triggered
by health-check failures.
```

<sub>Source: devops interview1</sub>

## 203. What is the difference between Continuous Delivery and Continuous Deployment?

```text
Continuous Delivery (CD): every code change that passes automated tests is automatically prepared
and ready to deploy to production — but a human must manually approve and trigger the release. Continuous
Deployment: goes one step further — every passing change is automatically deployed to production with no
human intervention. Continuous Deployment requires very high test coverage and confidence in automation.
```

<sub>Source: 100devopsinterview; devops interview1; devops over all/Ace Your DevOps Interview</sub>

## 204. What are GitHub Actions and their advantages?

```text
o A CI/CD automation tool integrated with GitHub.
               o Advantages: Easy setup, built-in marketplace, YAML-based workflows.
4. Configuration Management (Ansible, Puppet, Chef)
```

<sub>Source: devops over all/1785088617045</sub>

## 205. How do you secure Jenkins?

```text
o Use Role-Based Access Control (RBAC).
o Encrypt secrets using Jenkins credentials.
o Use HTTPS and limit plugin vulnerabilities.
```

<sub>Source: devops over all/1785088617045</sub>

## 206. What is a Rolling Update?

```text
o Gradual replacement of old instances with new ones without downtime.
```

<sub>Source: devops over all/1785088617045</sub>

## 207. How do you handle secrets in CI/CD pipelines?

```text
o Use environment variables, HashiCorp Vault, or AWS Secrets Manager.
```

<sub>Source: devops over all/1785088617045</sub>

## 208. What is Continuous Deployment (CD)?

```text
CD automates software delivery from testing to production.
```

<sub>Source: devops over all/1785088617045</sub>

## 209. How do you optimize CI/CD pipeline performance?

```text
o Use parallel builds, caching, and selective testing.
```

<sub>Source: devops over all/1785088617045</sub>

## 210. What is CI/CD and why is it important in DevOps?

```text
CI (Continuous Integration) is the practice of frequently integrating code
     into a shared repository and running automated tests to detect issues early.
     CD (Continuous Delivery/Deployment) ensures that the application is
     automatically deployed to staging or production environments after passing
     tests.
     Importance:

         Reduces integration problems.
         Speeds up release cycles.
         Improves quality via automated testing.

Extra Tip: Mention tools like Jenkins, GitHub Actions, GitLab CI/CD, AWS
CodePipeline and say which you’ve used in projects.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 211. How does Jenkins work internally?

```text
Jenkins is a Java-based automation server that runs on a servlet container
     like Apache Tomcat.
     It uses a master-agent architecture:

         Master (Controller): Manages configuration, schedules jobs, monitors
         agents.
         Agents (Nodes): Execute build jobs.
     Jobs can be configured via UI or Jenkinsfile (Pipeline as Code).
     Supports plugins for integration with tools like Git, Docker, Kubernetes, AWS.
Extra Tip: If asked about scaling Jenkins, talk about Kubernetes-based Jenkins
Agents for elasticity.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 212. Difference between Declarative and Scripted Jenkins Pipelines?

```text
Declarative Pipeline:
         Uses a structured, predefined syntax.
         Easier to read, more opinionated.

Scripted Pipeline:
     Written in Groovy, highly flexible.
     Good for complex logic.

Extra Tip: Mention you prefer Declarative for maintainability and Scripted for
complex logic.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 213. How do you troubleshoot a failing Jenkins pipeline?

```text
Check console output logs.
     Validate syntax in Jenkinsfile with lint.
     Enable Pipeline Replay for debugging.
     Check agent connectivity and plugin versions.

✅ That’s the CI/CD section done with 15 detailed Q&A.

✅ Section 2: Docker (Containerization)
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 214. What is the difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?

```text
CI: Frequent merging and automated testing.
CD (Delivery): Code is always ready for production (manual approval).
CD (Deployment): Fully automated to production after tests pass.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 215. How do you scale Jenkins for high availability?

```text
Use Jenkins master + multiple agents.
Run agents as Kubernetes pods using Jenkins Kubernetes Plugin.
Use Jenkins Operations Center for distributed masters.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 216. What is a GitLab CI/CD pipeline and how does it differ from Jenkins?

```text
GitLab CI/CD uses .gitlab-ci.yml in the repo.
Native to GitLab, integrated with repo & issues.
Jenkins is external and integrates with multiple SCMs.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 217. Explain how you would set up a multi-branch pipeline in Jenkins.

```text
Install Multibranch Pipeline Plugin.
Configure Jenkins job to scan branches for Jenkinsfile.
Each branch gets its own pipeline run automatically.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 218. Explain Rolling Update vs Recreate Strategy.

```text
RollingUpdate (default): Updates pods incrementally without downtime.
Recreate: Deletes all old pods, then creates new ones (downtime possible).
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 219. Difference between Jenkins and GitHub Actions?

```text
Jenkins: Self-hosted, plugin-rich, more customizable.
GitHub Actions: Cloud-based, built into GitHub, YAML workflows, auto-
scaling runners.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 220. What metrics do you track in a DevOps pipeline?

```text
Deployment frequency.
Lead time for changes.
Change failure rate.
Mean time to recovery (MTTR).
Pipeline success rate.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 221. How do you secure a CI/CD pipeline?

```text
Use role-based access control, secrets vaults, scan for vulnerabilities.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 222. How do you secure sensitive credentials in Jenkins?

```text
Use Jenkins Credentials Store.
Inject via withCredentials in pipeline:
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 223. How do you create a Jenkins pipeline for a microservices app?

```text
Create Jenkinsfile in repo:
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 224. Setting Up Continuous Integration with GitHub Actions

```text
● Sample workflow file (.github/workflows/ci.yml):
yaml
name: CI
on: [push]
jobs: build: runs-on: ubuntu-latest
steps: - uses: actions/checkout@v2 - name: Set up Python uses: actions/setup-python@v2 with:
python-version: '3.8' - name: Install dependencies run: |
pip install -r requirements.txt - name: Run tests run: |
pytest
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 225. Integrating with CI/CD Tools

```text
● Using the requests library to trigger a Jenkins job: python import requests url = 'http://your-jenkins-url/job/your-job-name/build' response = requests.post(url, auth=('user', 'token')) print(response.status_code)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 226. CI/CD Pipelines (Jenkins/GitHub Actions)

```text
CI/CD automates builds, tests, and deployments. These commands define and
control pipelines.

Command                     Description

jenkins-cli.jar -s <url> list-jobs List Jenkins jobs

jenkins-cli.jar -s <url> build job Trigger job

.github/workflows/ci.yml    GitHub Actions config

gh workflow run <workflow> Run workflow manually

git push origin main        Trigger pipeline

docker build .              Build in pipeline

docker push repo/app        Push in pipeline

kubectl apply -f k8s/       Deploy in pipeline

sonar-scanner               Run code quality scan

trivy image app:latest      Container security scan
```

<sub>Source: devops over all/DevOps Cheat Sheet </sub>

## 227. Using pytest for CI/CD Testing

```text
● Integrate tests in your CI/CD pipeline:
    python
    # test_example.py
    def test_addition():

       assert 1 + 1 == 2

    # Run pytest in your CI/CD pipeline
    subprocess.run(['pytest'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 228. CI/CD – End-to-End Flow

```text
Concept: Code → Build → Test → Deploy → Monitor
Example:

        • Developer pushes code → Jenkins triggers build
        • Docker image built and pushed to ECR
        • Helm deploys new version to Kubernetes
        • Prometheus and Grafana monitor metrics → alerts sent on Slack

          Understand: Each stage, failure point, and rollback trigger
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 229. Blue-Green vs Canary Deployments

```text
• Blue-Green: Two environments for instant switch. Best for risk-free rollbacks.
• Canary: Gradual rollout to small traffic percentage, monitor, then full rollout if healthy.

  Use Canary for user-impact testing, Blue-Green for fast rollback.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A; devops over all/Devops Blueprint</sub>

## 230. Explain CI/CD Pipeline Flow (from your project)?

```text
Developers push code and raise a pull request. After manual code review
and approval, the code is merged into the main branch which triggers the
CI/CD pipeline. The pipeline runs security scans, builds a Docker image,
and pushes it to the container registry. The application is first deployed to
the Dev environment using Helm. After QA testing and approval, it is
promoted to the UAT environment for further validation. Finally, after
manual approval, the application is deployed to the Production
environment. If deployment fails, Helm rollback restores the previous stable
version.

                                 EXPLANATION

Flow chat :

Developer
  │
  │ Code Push
 ▼

Git Repository (Feature Branch)
  │
 ▼

Pull Request (PR)
  │
 ▼

Manual Code Review & Approval
  │
 ▼

Merge to Main / Develop Branch
  │
 ▼

CI/CD Pipeline Trigger
  │
 ▼

SAST / Security Scan
  │
  ├── If Failed → Pipeline Stops

  │
 ▼
Docker Image Build
  │
 ▼
Push Image to Container Registry
  │
 ▼
Deploy to DEV Environment
(Helm + values-dev.yaml)
  │
 ▼
QA Testing
  │
 ▼
Manual Approval
  │
 ▼
Deploy to UAT Environment
(Helm + values-uat.yaml)
  │
 ▼
User Acceptance Testing
  │
 ▼
Manual Approval
  │
 ▼
Deploy to PRODUCTION
(Helm + values-prod.yaml)
  │
 ▼
Deployment Verification
(kubectl rollout status)
  │
  ├── If Failure → Helm Rollback
  │
 ▼
```

<sub>Source: devopsquestions</sub>

## 231. Describe the process of setting up a CI/CD pipeline for Docker images using a tool like Jenkins or GitLab CI.

```text
Expected Answer:

    1. Code Repository: Store application code in a Git repository (e.g., GitHub, GitLab).
    2. Dockerfile: Create a Dockerfile to build the Docker image.
    3. CI/CD Configuration: Configure a CI/CD pipeline in Jenkins, GitLab CI, or similar tool.

         The pipeline should include the following stages:
              ○ Build: Build the Docker image from the Dockerfile.
              ○ Test: Run unit tests and integration tests on the built image.
              ○ Scan: Scan the image for vulnerabilities using tools like docker scan, Clair, or
                   Trivy.
              ○ Push: Push the image to a Docker registry (e.g., Docker Hub, private registry) if
                   the build and tests are successful.
              ○ Deploy: Deploy the new image to the target environment (e.g., Kubernetes
                   cluster).

    4.
    5. Triggers: Configure triggers to automatically start the pipeline when code is pushed to

         the repository.
    6. Notifications: Set up notifications to alert developers of build failures or successful

         deployments.
    7. Versioning: Tag Docker images with meaningful versions (e.g., semantic versioning) to

         track changes and facilitate rollbacks.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 232. How do you use Docker in a CI/CD pipeline?

```text
Docker is used in CI/CD pipelines to automate the testing, building, and deployment of applications.
A typical flow:

    • Build: A Docker image is built from source code.
    • Test: The image is tested within a container.
    • Deploy: The image is deployed to production.
Example using Jenkins:
groovy

pipeline {
  agent any

  stages {
     stage('Build') {
        steps {
          script {
             docker.build('myimage')
          }
        }
     }
     stage('Deploy') {
        steps {
          script {
             docker.image('myimage').push()
          }
        }
     }

  }
}
```

<sub>Source: docker/Docker_Interview_Questions_Combined; docker/Docker_Interview_Questions_Scenarios_DevOps_SRE</sub>

## 233. How do you deploy a Dockerized app using GitLab CI/CD?

```text
○ Define a .gitlab-ci.yml pipeline with Docker
    build & push stages.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 234. How do you store Docker secrets in a CI/CD pipeline?

```text
- Use environment variables or a secrets
management tool like Vault.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 235. Scheduler

```text
Decides:
Which node should run the pod
It checks:

    ● CPU available
    ● Memory available
    ● Node health
```

<sub>Source: jenkins/1773685499226</sub>

## 236. Scenario: High Jenkins Master Load Causing Timeouts

```text
Problem: Master node CPU usage is consistently at 90%+.
Answer:

    • Offload Builds: Run all jobs on agents; keep the master idle.
    • Optimize GC: Tune JVM flags (e.g., -XX:+UseG1GC -Xmx4g).
    • Scale Horizontally: Use a Jenkins setup with multiple masters (active/passive).

G. Scenario: CI/CD Pipeline for a Monorepo with 50+ Microservices
Problem: Building all services on every commit is inefficient.
Answer:

    • Incremental Builds: Use git diff to detect changed services.
    • Dependency Graph: Build services in order based on dependencies.
    • Fan-Out Pipeline: Trigger sub-pipelines for each changed service.
Pipeline Snippet:
stage('Detect Changes') {
 steps {
  script {
   def changes = sh(script: 'git diff --name-only HEAD~1', returnStdout: true)
   def services = changes.tokenize('\n').findAll { it.startsWith('services/') }
   services.each { service ->
    build job: "deploy-${service}", wait: false
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 237. How do you use the Job DSL plugin to automate job creation?

```text
1. Seed Job: Create a pipeline job that runs a DSL script.
    2. Generate Jobs:
folder('CI') {
 displayName('Continuous Integration Jobs')
}
pipelineJob('CI/build-job') {
 definition {
  cps {
   script(readFileFromWorkspace('pipelines/build.Jenkinsfile'))
  }
 }
}

G. How would you customize Jenkins agents using plugins?
Answer:

    • Kubernetes Plugin: Define custom pod templates with tools pre-installed.
    • NodeLabel Parameter Plugin: Let users choose agents by label.
    • SSH Agent Plugin: Dynamically provision agents over SSH.
Example Pod Template:
podTemplate(
 containers: [containerTemplate(name: 'maven', image: 'maven:3.8.4')],
 volumes: [hostPathVolume(hostPath: '/var/run/docker.sock', mountPath:
'/var/run/docker.sock')]
){
 node(POD_LABEL) {
  container('maven') {
  sh 'mvn clean install'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 238. What strategies ensure high availability (HA) for Jenkins?

```text
• Master HA: Use active/passive setup with shared storage (e.g., EFS, NFS)
         for JENKINS_HOME.

    • Backup s Restore: Regularly back up configurations using ThinBackup Plugin.
    • Disaster Recovery: Replicate Jenkins to a secondary region with tools like Jenkins

         Configuration as Code (JCasC).
    • Stateless Agents: Ensure agents are ephemeral and auto-recoverable.

G. How do you manage secrets at scale across hundreds of pipelines?
Answer:

    • Centralized Secrets Management: Use HashiCorp Vault or AWS Secrets
         Manager with Jenkins plugins.

    • Role-Based Access: Restrict credential usage via RBAC.
    • Templated Pipelines: Use shared libraries to inject secrets uniformly.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 239. How do you ensure high availability for Jenkins?

```text
• Master HA: Use active/passive setup with shared storage (e.g., EFS, NFS)
         for JENKINS_HOME.

    • Stateless Agents: Use dynamic agents (Kubernetes/EC2) to auto-recover from
         failures.

    • Disaster Recovery: Regularly test restoring from backups in a secondary region.

G. What logging and monitoring practices do you follow?
Answer:

    • Centralized Logs: Ship logs to ELK or Splunk using the Logstash Plugin.
    • Metrics: Export Jenkins metrics to Prometheus for dashboards.
    • Alerts: Set up thresholds for disk usage, queue length, or failed builds.
Example:
post {
 always {
  archiveArtifacts artifacts: '**/target/*.log'
  splunkSend logFile: 'build.log'
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 240. How would you design a canary release pipeline in Jenkins?

```text
Gradually roll out changes to a subset of users while monitoring metrics (e.g., error rates,
latency):

    1. Deploy to 5% of nodes.
    2. Run integration tests.
    3. Use monitoring tools (Prometheus, New Relic) to validate metrics.
    4. Automate full rollout if metrics are within thresholds.
Pipeline Snippet:

stage('Canary Deploy') {
 steps {
  sh 'kubectl set image deployment/app app=myapp:v2 --replicas=5%'
  sleep(time: 10, unit: 'MINUTES') // Monitor metrics
  script {

   def errorRate = sh(script: 'query-prometheus --metric error_rate', returnStdout:
true).trim()

   if (errorRate.toFloat() > 0.1) {
    error "Canary failed: error rate ${errorRate}%"
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 241. How do you reduce build times for large monorepo projects?

```text
• Incremental Builds: Use tools like git diff to identify changed modules and build
         only those.

    • Caching: Cache dependencies (e.g., Maven, npm) using Artifactory or Nexus.
    • Parallel Stages: Split tests and builds across parallel agents.
    • Distributed File Systems: Use shared storage (e.g., NFS, S3) for large artifacts.
Pipeline Snippet:
stage('Build Changed Modules') {
 steps {
  script {
   def changedModules = sh(script: 'git diff --name-only HEAD~1 | grep "src/"',
returnStdout: true).trim()
   parallel changedModules.collectEntries { module ->
    ["Build ${module}": {

      sh "mvn clean install -pl ${module}"
    }]

   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 242. How would you design a Jenkins pipeline for a microservices architecture with 50+ services?

```text
• Shared Libraries: Reuse common logic (e.g., build, test, deploy) across services.

    • Fan-Out/Fan-In: Trigger parallel builds for each service, then aggregate results.
    • Dependency Management: Use a dependency graph to build services in the

         correct order.
    • Dynamic Pipelines: Generate pipelines programmatically using Groovy scripts.
Example:
def services = ['service-a', 'service-b', 'service-c']
stage('Build Microservices') {
 steps {
  script {
   parallel services.collectEntries { service ->
    ["Build ${service}": {

      build job: "${service}-pipeline", parameters: [string(name: 'BRANCH', value: 'main')]
    }]
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 243. What steps would you take to harden a Jenkins instance?

```text
1. Enable HTTPS for the Jenkins dashboard.
    2. Disable legacy protocols (JNLP3) and use JNLP4.
    3. Limit plugin installations to trusted sources.
    4. Regularly update Jenkins and plugins.
    5. Use the Matrix Authorization Strategy Plugin to fine-tune permissions.
    6. Set up CSRF protection in "Configure Global Security".

G. How do you handle secrets for distributed builds across multiple agents?
Answer:

    • Store secrets centrally (e.g., Jenkins credentials store, Vault).
    • Use the Credentials Binding Plugin to inject secrets into agent environments.
    • Ensure agents run in secure networks (e.g., VPN, private subnets).
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 244. How would you implement a blue-green deployment strategy using Jenkins?

```text
Use Jenkins to orchestrate traffic switching between two identical environments (blue =
current, green = new). Example workflow:

    1. Deploy the new version to the green environment.
    2. Run smoke/regression tests.
    3. Redirect traffic from blue to green using a load balancer (e.g., AWS ALB, Kubernetes

         Ingress).
Pipeline Snippet:
stage('Deploy Green') {
 steps {

  sh 'kubectl apply -f green-deployment.yaml'
  sh './run-smoke-tests.sh green'
 }
}
stage('Switch Traffic') {
 steps {
  sh 'kubectl patch ingress/app -p
\'{"spec":{"rules":[{"host":"myapp.com","http":{"paths":[{"backend":{"serviceName":"green-
svc"}}]}]}}\''
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 245. How do you integrate Jenkins with Terraform for infrastructure provisioning?

```text
• Use the Terraform Plugin or execute Terraform CLI commands.
    • Pipeline Snippet:
stage('Provision Infrastructure') {
steps {
  dir('terraform') {
   sh 'terraform init'
   sh 'terraform apply -auto-approve'
  }
 }
}

G. How would you integrate Jenkins with Jira for ticket updates?
Answer: Use the Jira Plugin to transition issues or add comments:
stage('Update Jira') {
 steps {

  jiraIssue id: 'PROJ-123', action: 'Transition', transitionId: '31' // Move to "Done"

  jiraComment id: 'PROJ-123', comment: "Build ${env.BUILD_NUMBER} deployed to
production."
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 246. How would you monitor and optimize disk usage on the Jenkins master?

```text
• Metrics: Track jenkins_disk_usage via Prometheus.
    • Cleanup Policies: Use the Workspace Cleanup Plugin or cron jobs to delete old

         builds.
    • Artifact Management: Offload artifacts to S3 or Nexus instead of storing them

         locally.
Example Cleanup Script:
pipeline {
 post {
 always {

   cleanWs() // Clean workspace after build
   script {
    currentBuild.rawBuild.getParent().getBuilds().each { build ->

      if (build.number < currentBuild.number - 50) { // Keep last 50 builds
       build.delete()
      }
    }
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 247. How do you enforce code quality and compliance in pipelines?

```text
• Quality Gates: Integrate SonarQube to block builds with critical issues.
    • Static Analysis: Use Checkstyle, ESLint, or Bandit in linting stages.
    • Approval Workflows: Require manual input for production deployments.
    • Audit Trails: Use the Audit Trail Plugin to log pipeline activities.
Example:
stage('Quality Gate') {

 steps {
  withSonarQubeEnv('sonar-server') {
   sh 'sonar-scanner'
  }
  timeout(time: 10, unit: 'MINUTES') {
   waitForQualityGate abortPipeline: true // Fail if quality checks fail
  }
 }
}

G. Real-World Scenarios
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 248. How would you monitor Jenkins performance and resource usage?

```text
• Metrics Plugins: Use the Prometheus Metrics Plugin to expose Jenkins metrics
         (e.g., queue length, executor usage, build times) for scraping by Prometheus.

    • Dashboards: Visualize metrics in Grafana or the Monitoring Plugin for real-time
         insights.

    • JVM Health: Monitor heap usage and garbage collection via JMX or tools like
         VisualVM.

Example Prometheus Config:
# prometheus.yml
scrape_configs:
 - job_name: 'jenkins'

  metrics_path: '/prometheus'
  static_configs:
   - targets: ['jenkins.example.com:8080']
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 249. How do you integrate Jenkins with Docker for building and publishing images?

```text
• Use the Docker Pipeline Plugin or shell commands with the Docker CLI.
    • Best Practices:
             o Use a Docker-in-Docker (DinD) sidecar container for isolated builds.
             o Scan images for vulnerabilities with Trivy or Clair before pushing.

Pipeline Snippet:
stage('Build C Push Image') {
 steps {

  script {
   docker.withRegistry('https://registry.example.com', 'docker-creds') {
    def image = docker.build("myapp:${env.BUILD_NUMBER}", "./Dockerfile")
    image.push()
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 250. How do you optimize resource usage in Jenkins?

```text
• Lightweight Agents: Run builds in ephemeral containers (Docker/Kubernetes).
    • Parallelization: Split tests/stages across agents using parallel.
    • Caching: Cache dependencies (e.g., Maven, npm) using Artifactory or Nexus.
    • Agent Labels: Assign jobs to agents with specific resources (e.g., gpu-node).
Example:
stage('Parallel Tests') {
 parallel {
  stage('Unit Tests') { steps { sh './run-unit-tests.sh' } }
  stage('Integration Tests') { steps { sh './run-integration-tests.sh' } }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 251. Jenkins master is slow/unresponsive. How do you diagnose the issue?

```text
1. JVM Health:
         o Check JVM heap usage in Manage Jenkins > System Information (e.g., -
              Xmx settings).
         o Generate a heap dump with jmap -dump:format=b,file=heapdump.hprof
              <pid>.

2. Disk I/O: Monitor disk usage with df -h (clean up old workspaces with Workspace
     Cleanup Plugin).

3. Plugins: Disable resource-heavy plugins (e.g., Ant Plugin) temporarily.
4. Garbage Collection: Add GC flags to JAVA_OPTS (e.g., -XX:+UseG1GC -

     XX:+PrintGCDetails).
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 252. How would you scale Jenkins to handle 500+ concurrent jobs?

```text
• Horizontal Scaling: Use distributed builds with multiple agents (static or
     dynamic).
• Dynamic Agents: Leverage cloud resources (e.g., Kubernetes pods, AWS EC2 Spot
     Instances) with plugins like Kubernetes Plugin or EC2 Fleet Plugin.
• Master Node Optimization:
         o Keep the Jenkins master lightweight (avoid running builds on it).
         o Use Jenkins Configuration as Code (JCasC) for efficient setup.
         o Increase JVM heap size and enable garbage collection tuning.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 253. A pipeline is stuck indefinitely. What steps would you take?

```text
• Thread Dump: Navigate to Manage Jenkins > System Log > Thread Dump to identify
         deadlocks.

    • Check Input Steps: Look for input steps waiting for user approval.
    • Kill Stuck Builds: Use the Script Console to abort the build:
Jenkins.instance.getItemByFullName("job-name/PR-123")
 .getBuildByNumber(42)
 .finish(hudson.model.Result.ABORTED, new java.io.IOException("Manually aborted"))
    • Agent Timeouts: Ensure timeout blocks are configured for long-running steps.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 254. How would you diagnose a slow-running pipeline using logs?

```text
1. Console Output: Check timestamps in the build’s console log to identify slow
         stages.

    2. Thread Dumps: Generate thread dumps via Manage Jenkins > System Log > Thread
         Dump to spot deadlocks.

    3. Pipeline Timings: Use the Pipeline: Stage View Plugin to visualize stage durations.
Example Log Analysis:
stage('Build') {
 steps {

  sh 'date +%s > start_time.txt' // Log start time
  sh 'mvn clean install'
  sh 'date +%s > end_time.txt' // Log end time
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 255. How do you securely manage secrets (e.g., API keys) in a Jenkinsfile?

```text
• Use Jenkins Credentials Binding Plugin with withCredentials.
    • Avoid hardcoding secrets by referencing credential IDs.
    • For cloud-native secrets, integrate with HashiCorp Vault using the Vault Plugin.
Example:
stage('Deploy') {
 environment {
  AWS_ACCESS_KEY = credentials('aws-access-key-id')
 }
 steps {
  withCredentials([string(credentialsId: 'prod-db-password', variable: 'DB_PASS')]) {

   sh 'docker login -u $USER -p $DB_PASS registry.example.com'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 256. How do you securely inject credentials into a Jenkins Pipeline?

```text
Use the withCredentials block to bind secrets to environment variables:

pipeline {
 agent any
 stages {
  stage('Deploy') {

   steps {
    withCredentials([usernamePassword(
      credentialsId: 'aws-credentials',
      usernameVariable: 'AWS_ACCESS_KEY',
      passwordVariable: 'AWS_SECRET_KEY'
    )]) {
      sh 'aws configure set aws_access_key_id $AWS_ACCESS_KEY'
      sh 'aws configure set aws_secret_access_key $AWS_SECRET_KEY'
    }
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 257. How would you optimize a slow pipeline with 100+ test suites?

```text
• Parallelize Tests: Split suites across multiple agents.
    • Use Caching: Cache dependencies (e.g., Maven .m2, npm node_modules).
    • Distributed Builds: Use Kubernetes pods or EC2 dynamic agents.
Pipeline Snippet:
stage('Parallel Tests') {
parallel {
  stage('Test Group 1') {
   agent { label 'linux' }
   steps { sh './run-tests.sh group1' }
  }
  stage('Test Group 2') {
   agent { label 'windows' }
   steps { sh './run-tests.sh group2' }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 258. A plugin update broke Jenkins. How would you recover?

```text
1. Disable the Plugin: Rename its .jpi file in $JENKINS_HOME/plugins/ to .jpi.disabled.
    2. Rollback: Restore the previous plugin version from backup (e.g., ThinBackup

         Plugin).
    3. Script Console: If Jenkins won’t start, use the Jenkins CLI or Docker to disable

         plugins:
java -jar jenkins-cli.jar -s http://localhost:8080/ disable-plugin faulty-plugin

    4. Compatibility: Check plugin versions against the Jenkins core version.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 259. How do you parameterize a Jenkins Pipeline to accept user inputs?

```text
Use the parameters block to define inputs, which can be accessed via params:
pipeline {

  agent any
  parameters {

    string(name: 'DEPLOY_ENV', defaultValue: 'dev', description: 'Environment to deploy
to')

    choice(name: 'REGION', choices: ['us-east-1', 'eu-west-1'], description: 'AWS region')
  }
  stages {

    stage('Deploy') {
       steps {
         sh "echo Deploying to ${params.DEPLOY_ENV} in ${params.REGION}"
       }

    }
  }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 260. How would you trigger a Jenkins Pipeline on a Git commit using webhooks?

```text
• GitHub/GitLab Integration: Use the GitHub Plugin or GitLab Plugin.
    • Configure a webhook in the repository to send a POST request to Jenkins

         on push events.
    • In the Jenkins job, enable the GitHub hook trigger for GITScm polling option.
Example Webhook URL:
https://<JENKINS_URL>/github-webhook/
Pipeline Snippet:
pipeline {
 triggers {
  GitHubPushTrigger() // Requires GitHub Plugin
 }
 stages { ... }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 261. Why is "Pipeline as Code" considered a best practice, and how do you implement it?

```text
• Benefits: Version control, reproducibility, auditability, and collaboration.
    • Implementation:

             o Store Jenkinsfile in SCM (e.g., Git) alongside application code.
             o Use Declarative Pipelines for readability and structure.
             o Example:
// Jenkinsfile
pipeline {
agent any
stages {
  stage('Build') { steps { sh 'mvn clean install' } }
  stage('Test') { steps { sh 'mvn test' } }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 262. Jenkins agents are going offline intermittently. How would you troubleshoot?

```text
1. Check Agent Logs: Review agent.log for connectivity errors
     (e.g., java.net.ConnectException).

2. Network Diagnostics:
         o Verify firewall rules allow JNLP4 ports (default: TCP 50000).
         o Test connectivity with telnet <master-ip> 50000.

3. Resource Issues: Check agent CPU/memory usage (e.g., htop, docker stats).
4. Reconnect Script: Use a cron job to restart the agent service if it disconnects.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 263. How do you centralize Jenkins logs for analysis?

```text
• ELK Stack: Use the Logstash Plugin to ship logs to Elasticsearch.
    • Splunk: Forward logs via the Splunk Plugin or HTTP Event Collector (HEC).
    • Cloud Solutions: Stream logs to AWS CloudWatch or GCP Stackdriver.
Pipeline Snippet for Log Archiving:
post {
 always {
  archiveArtifacts artifacts: '**/target/*.log' // Archive build logs
  script {
   splunkSend logFile: 'build.log' // Send logs to Splunk
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 264. How would you structure a Declarative Pipeline to enforce a clean workspace before every build?

```text
Use the cleanWs step (from the Workspace Cleanup Plugin) or
the deleteDir() command in the post or options section:
pipeline {
  agent any
  options {

    skipDefaultCheckout(true) // Skip default SCM checkout
  }
  stages {

    stage('Clean Workspace') {
       steps {
         cleanWs() // Cleans workspace before proceeding
       }

    }
    stage('Build') {

       steps { sh 'mvn clean install' }
    }
  }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 265. What are some essential Jenkins plugins, and how have you used them?

```text
• Blue Ocean: Modern UI for visualizing pipelines.
    • Pipeline Utility Steps: File operations, JSON/YAML parsing.
    • Credentials Binding: Securely inject secrets into pipelines.
    • Docker Pipeline: Build, run, and manage containers.
    • Job DSL: Programmatically create jobs via code.
Example:

// Job DSL to create a freestyle job
job('example-job') {
 steps {

  shell('echo "Hello from Job DSL!"')
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 266. Explain the difference between Declarative and Scripted Pipelines.

```text
• Declarative Pipeline: Structured, opinionated syntax using pipeline {} blocks. Ideal
         for simplicity and readability. Example:

pipeline {
 agent any
 stages {
  stage('Build') { steps { sh 'mvn package' } }
 }
}

    • Scripted Pipeline: Flexible, Groovy-based syntax using node {} blocks. Allows
         complex logic (e.g., loops, conditionals). Example:

node {
 stage('Build') { sh 'mvn package' }
}
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3; jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 267. How would you handle dynamic environment variables across stages?

```text
Use environment {} blocks at the pipeline or stage level and leverage script blocks
for dynamic values:
pipeline {

  agent any
  environment {

    BUILD_VERSION = '1.0.0' // Static value
    TIMESTAMP = sh(script: 'date +%Y%m%d', returnStdout: true).trim() // Dynamic value
  }
  stages {
    stage('Build') {

       steps {
         sh "echo Building version ${BUILD_VERSION}-${TIMESTAMP}"

       }
    }
  }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 268. How would you rotate credentials programmatically in Jenkins?

```text
• Use the Credentials API with scripts (Groovy/Python) to update credentials.
    • Example Groovy script for the Script Console:
import com.cloudbees.plugins.credentials.impl.UsernamePasswordCredentialsImpl

def creds = new UsernamePasswordCredentialsImpl(
 CredentialsScope.GLOBAL,
 'aws-credentials',
 'Updated AWS creds',
 'new-access-key',
 'new-secret-key'
)
systemStore.addCredentials(Domain.global(), creds)
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 269. Scalability s Performance Q: How do you optimize Jenkins for large-scale deployments?

```text
• Use Jenkins Agents (distribute builds across worker nodes).
    • Implement Parallel Stages:
stage('Tests') {
 parallel {
  stage('Unit Tests') { steps { sh 'mvn test' } }
  stage('Integration Tests') { steps { sh 'mvn verify' } }
 }
}
    • Leverage Pipeline Shared Libraries to reuse code across projects.
    • Configure Jenkins Configuration as Code (JCasC) for scalable, version-controlled

         setups.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 270. Scenario: A Pipeline Takes 2 Hours Due to Sequential Stages Problem: Slow feedback loop. How would you optimize?

```text
• Parallelization: Split tests/builds using parallel.
    • Distributed Builds: Use multiple agents for independent stages.
    • Caching: Cache dependencies (e.g., npm, Maven).
Pipeline Snippet:
stage('Build C Test') {
parallel {
  stage('Frontend') {
   agent { label 'frontend' }
   steps { sh 'npm run build' }
  }
  stage('Backend') {
   agent { label 'backend' }
   steps { sh 'mvn clean install' }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 271. Scenario: A Critical Production Deployment Failed. Rollback Needed Problem: A deployment caused downtime. How would you automate rollback?

```text
• Immutable Artifacts: Always deploy versioned artifacts (e.g., Docker tags).
    • Pipeline Logic: Use the post section to trigger rollback on failure.
Pipeline Snippet:
post {
 failure {
 script {
   if (params.ENVIRONMENT == 'prod') {
    sh 'kubectl rollout undo deployment/myapp' // Revert to previous version
    slackSend channel: '#alerts', message: "Rollback triggered: ${env.BUILD_URL}"
   }
  }

 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 272. How do you monitor Jenkins performance and identify bottlenecks?

```text
• Metrics Plugins: Use Prometheus Metrics Plugin to export Jenkins metrics (queue
     time, executor usage).

• Log Analysis: Monitor logs with Elasticsearch or Splunk for errors or slow
     operations.

• APM Tools: Integrate with New Relic or Datadog to track JVM health and plugin
     performance.

• Jenkins Health Advisor: Use built-in checks for disk space, memory, and plugin
     conflicts.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 273. A credential is not being injected into a pipeline. What could be wrong?

```text
• Incorrect Credential ID: Verify the ID matches the stored credential in Manage
     Jenkins > Credentials.

• Scope Issues: Ensure the credential has Global scope (not restricted to a folder).
• Masking: Check logs for [ERROR] and ensure secrets aren’t accidentally printed

     (use withCredentials).
• Agent Permissions: Confirm the agent has access to the credential (RBAC

     restrictions).
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 274. How do you monitor Jenkins agent health and connectivity?

```text
• Agent Metrics: Track agent status (online/offline), load, and disk usage via
         Prometheus.

    • Heartbeat Checks: Run periodic ping or curl checks from agents to the master.
    • Log Monitoring: Parse agent logs (agent.log) for errors

         like java.net.ConnectException.
Example Prometheus Query:
jenkins_agent_online_value{agent="linux-agent"} == 0 // Alert if agent goes offline
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 275. How do you enforce compliance (e.g., audits, approvals) in a pipeline?

```text
• Use Input steps for manual approvals.
    • Integrate with SonarQube for quality gates.
    • Log all pipeline activities to an audit system (e.g., Splunk).
Pipeline Snippet:
stage('Deploy to Prod') {
 steps {
  input message: 'Approve deployment?', ok: 'Deploy'
  sh './deploy-to-prod.sh'
 }
}
post {
 always {
  archiveArtifacts 'logs/**/*.log'
  splunkSend logFile: 'pipeline_audit.log'
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 276. How would you implement a rollback strategy for a failed deployment?

```text
• Immutable Artifacts: Roll back by redeploying the previous version.
    • Infrastructure as Code: Use Terraform/CloudFormation to revert changes.
    • Pipeline Logic:
post {
 failure {
  script {
   if (env.DEPLOY_ENV == 'prod') {

    sh './rollback.sh v1.2.3' // Revert to last stable version
    slackSend channel: '#alerts', message: "Rollback triggered for ${env.BUILD_URL}"
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 277. What is the purpose of the post section, and how would you use it for notifications?

```text
The post section defines actions based on build status
(e.g., success, failure, always). Example:
post {

  success {
    slackSend channel: '#builds', message: "Build succeeded: ${env.JOB_NAME} -

${env.BUILD_NUMBER}"
  }

  failure {
    emailext subject: 'Build Failed', body: 'Check ${env.BUILD_URL}', to:

  }
  cleanup {
    deleteDir() // Clean up workspace after build
  }

}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 278. Security s Credentials Q: How do you securely manage secrets in Jenkins?

```text
• Use Jenkins Credentials Plugin (stores secrets encrypted).

    • For advanced use cases, integrate HashiCorp Vault using the Vault Plugin:
withVault(configuration: [vaultUrl: 'https://vault.example.com'], vaultSecrets: [[path:
'secret/data/jenkins', secretValues: [[vaultKey: 'api-key']]]]) {
 sh 'echo ${API_KEY} | deploy.sh'
}

    • Avoid hardcoding secrets in Jenkinsfiles.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 279. A build is failing with a vague error. How would you debug it?

```text
• Check Console Output: Start with the build’s Console Output for detailed logs.
• Verbose Logging: Add sh 'set -x' (Bash) or bat 'echo on' (Windows) to scripts for

     step-by-step logging.
• Reproduce Locally: Run the failing command locally in the same environment (e.g.,

     Docker container).
• Isolate Stages: Temporarily comment out stages to identify the root cause.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 280. Scenario: Secrets Exposed in Console Logs Problem: Credentials appear in Jenkins logs. How would you fix this?

```text
• Masking: Use withCredentials to bind secrets and auto-mask them.
    • Log Filtering: Install the Mask Passwords Plugin.
    • Audit: Review pipeline steps for accidental echo or print of secrets.
Pipeline Snippet:
withCredentials([string(credentialsId: 'db-password', variable: 'DB_PASS')]) {
 sh 'echo "Connecting to DB..."' // $DB_PASS is masked in logs
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 281. How does Jenkins store credentials securely, and what are the risks of mishandling them?

```text
• Jenkins encrypts credentials using AES and stores them in the credentials.xml file
     (or a secrets directory).

• Risks: Hardcoding secrets in plain text, logging credentials accidentally, or granting
     excessive permissions.

• Best Practice: Use the Credentials Binding Plugin or withCredentials in pipelines
     to avoid exposing secrets in logs.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 282. How would you audit user activity and pipeline executions?

```text
• Audit Trail Plugin: Log user actions (job creation, deletions, config changes).
    • Splunk Integration: Forward audit logs to Splunk for compliance reporting.
    • Custom Scripts: Use the Jenkins API to track build history and user activity.
Example API Call:
curl -s "http://jenkins.example.com/audit/events" | jq '.events[] | select(.userId=="alice")'
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 283. How do you manage Jenkins configuration at scale?

```text
• Jenkins Configuration as Code (JCasC): Define Jenkins settings in YAML for
         consistency.

# jenkins.yaml
jenkins:
 securityRealm:

  ldap:
   configurations:
    - server: "ldap.example.com"
    • Backup: Use the ThinBackup Plugin for scheduled backups.
    • Infrastructure as Code (IaC): Deploy Jenkins masters/agents via Terraform/Ansible.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 284. Advanced CI/CD Scenarios Q: How would you implement a rollback strategy in a Jenkins pipeline?

```text
• Use versioned artifacts (e.g., Docker images tagged with commit-SHA).
    • Integrate with Infrastructure as Code (Terraform/CloudFormation) to redeploy

         previous versions.
    • Example pipeline stage:
stage('Rollback') {
 when { expression { currentBuild.result == 'FAILURE' } }
 steps {
  sh 'kubectl rollout undo deployment/my-app'
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 285. Scenario: Flaky Tests Causing Random Build Failures Problem: A pipeline intermittently fails due to unstable tests. How would you resolve this?

```text
• Retry Mechanism: Use the retry step for flaky test stages.
    • Test Isolation: Run flaky tests in parallel with parallel to isolate failures.
    • Test Reporting: Integrate the JUnit Plugin to track flaky tests over time.
Pipeline Snippet:
stage('Flaky Tests') {
steps {
  retry(3) { // Retry up to 3 times
   sh './run-flaky-tests.sh'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 286. Scenario: Unauthorized Access to Sensitive Jobs

```text
Problem: Developers can trigger production deployments.
Answer:

    • RBAC: Use the Role-Based Plugin to restrict access.
    • Approval Workflows: Require manual input for production stages.
Pipeline Snippet:
stage('Deploy to Prod') {
steps {

  input message: 'QA Lead, approve deployment?', submitter: 'qa-lead'
  sh './deploy-to-prod.sh'
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 287. How would you prevent resource contention between Jenkins agents?

```text
• Label-Based Allocation: Assign jobs to agents with specific labels (e.g., linux-
     large, windows-gpu).

• Limit Executors: Restrict the number of executors per agent to avoid overloading.
• Resource Allocation Plugins: Use the Yet Another Docker Plugin or Kubernetes

     Plugin to dynamically provision agents based on resource requests.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 288. Scenario: Jenkins Agents Run Out of Disk Space Frequently Problem: Agents crash due to full disks. How would you prevent this?

```text
• Workspace Cleanup: Use the Workspace Cleanup Plugin to delete old files post-
         build.

    • Ephemeral Agents: Run agents in Docker/Kubernetes with emptyDir volumes.
    • Monitoring: Set up alerts for disk usage with Prometheus and Grafana.
Pipeline Snippet:
post {
 always {
  cleanWs() // Clean workspace after every build
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 289. How would you reduce disk I/O on the Jenkins master?

```text
• Externalize Workspaces: Store workspaces on fast, external storage (e.g., SSD,
     network-attached storage).

• Cleanup Policies: Use Workspace Cleanup Plugin to delete old workspaces.
• Log Rotation: Compress and archive logs periodically.
• Avoid Archiving Large Artifacts: Use artifact repositories (e.g., Nexus, S3) instead.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 290. How do you parallelize stages in a Jenkins Pipeline?

```text
Provide an example.
Answer: Use the parallel block within a stage to run tasks concurrently, improving build
efficiency:
stage('Test') {

  steps {
    parallel(
       "Unit Tests": {
         sh 'mvn test -Dgroups="unit"'
       },
       "Integration Tests": {
         sh 'mvn test -Dgroups="integration"'
       }
    )

  }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 291. How would you resolve a plugin dependency conflict?

```text
1. Diagnose: Check Manage Jenkins > System
     Log for NoSuchMethodError or ClassNotFoundException.

2. Isolate: Use mvn dependency:tree in custom plugins to identify conflicting libraries.
3. Fix:

         o Exclude transitive dependencies in pom.xml.
         o Downgrade the conflicting plugin to a compatible version.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 292. How would you handle a long build queue causing delays?

```text
• Priority Sorter Plugin: Prioritize critical jobs.
• Scale Agents Dynamically: Use cloud providers to spin up agents during peak

     times.
• Optimize Pipeline Efficiency:

         o Reduce unnecessary stages.
         o Use lightweight containers for builds.

         o Pre-warm agents with frequently used tools.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 293. How do you ensure Jenkins pipelines are maintainable across teams?

```text
• Shared Libraries: Centralize reusable code (e.g., logging, notifications).
• Modularization: Break pipelines into smaller stages or functions.
• Documentation: Add comments in Jenkinsfile and use a README for pipeline

     usage.
• Standardization: Enforce naming conventions (e.g., branch names, job prefixes).
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 294. How do you handle environment-specific configurations (e.g., dev vs. prod)?

```text
• Parameterized Pipelines: Use parameters to accept environment names.
    • Configuration Files: Store environment variables in version-controlled files

         (e.g., env-config.yaml).
    • Conditional Logic:
stage('Deploy') {

 when { expression { params.ENV == 'prod' } }
 steps { sh './deploy-prod.sh' }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 295. How do you extend Jenkins functionality using plugins?

```text
Give an example.
A:

    • Example: Integrate SonarQube for code quality:
             1. Install the SonarQube Scanner Plugin.
             2. Configure SonarQube server in Jenkins global settings.

stage('SonarQube Analysis') {
 steps {
  withSonarQubeEnv('sonar-server') {

   sh 'mvn sonar:sonar'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 296. Best Practices Q: What are Jenkins pipeline best practices for a production environment?

```text
• Use Declarative Pipelines for readability.
    • Version-control Jenkinsfiles in Git.
    • Limit script approvals in "In-process Script Approval" for security.
    • Use timeouts and retries:
stage('Deploy') {
 steps {
  retry(3) {
   timeout(time: 10, unit: 'MINUTES') {
    sh './deploy.sh'
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 297. How do you track build trends (e.g., pass/fail rates, duration) over time?

```text
• Jenkins API: Extract build data using curl or Groovy scripts:
curl -s "http://jenkins.example.com/job/my-job/api/json" | jq '.builds[].result'

    • Custom Dashboards: Use the Jenkins Job DSL Plugin to generate reports.
    • Third-Party Tools: Integrate with Datadog or New Relic for historical analysis.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 298. How would you resolve a "No such file or directory" error in a pipeline?

```text
• Workspace Check: Use sh 'pwd CC ls -la' to verify the file exists in the workspace.
• SCM Checkout: Ensure the checkout scm step succeeded.
• Path Case Sensitivity: Check for case-sensitive paths (e.g., src/ vs Src/ on Linux).
• Agent File Systems: Verify shared volumes (e.g., NFS) are mounted correctly.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 299. How do you secure Jenkins agents to prevent unauthorized access?

```text
• Use SSH keys for agent communication instead of passwords.
• Restrict agent nodes to specific jobs using labels and RBAC.
• Run agents in isolated environments (e.g., Docker, Kubernetes) with minimal

     privileges.
• Enable encryption for agent-to-controller communication (JNLP4 protocol).
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 300. What security best practices do you follow for Jenkins instances?

```text
• RBAC: Use Role-Based Authorization Strategy Plugin to restrict permissions.
• Credential Management: Never hardcode secrets; use withCredentials or integrate

     with HashiCorp Vault.
• HTTPS: Secure Jenkins UI with SSL/TLS.
• Plugin Audits: Remove unused plugins and keep others updated.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 301. How can you customize the Jenkins UI (e.g., themes, branding)?

```text
• Simple Theme Plugin: Override CSS/JS for logos, colors, and fonts.
    • Custom CSS Injection: Use the User CSS Plugin for per-user styling.
    • Branding Hook: Modify jenkins.model.JenkinsLocationConfiguration via Groovy:
Jenkins.instance.setSystemMessage('Welcome to My Jenkins!')
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 302. How would you send Slack notifications for build status?

```text
Use the Slack Notification Plugin:
post {
 success {

  slackSend channel: '#builds', message: "SUCCESS: ${env.JOB_NAME}
(${env.BUILD_NUMBER})", color: 'good'
 }
 failure {

  slackSend channel: '#builds', message: "FAILED: ${env.JOB_NAME}
(${env.BUILD_NUMBER})", color: 'danger'
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 303. What strategies ensure fast feedback in CI pipelines?

```text
• Fail Fast: Run quick unit tests before slower integration tests.
• Incremental Builds: Only rebuild changed modules (e.g., using git diff).
• Preview Environments: Spin up ephemeral environments for PR validation.
• Notifications: Alert teams immediately via Slack/email on failure.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 304. How do you safely upgrade Jenkins plugins without breaking existing jobs?

```text
• Test in Staging: Mirror production in a staging environment first.
• Check Compatibility: Use the Jenkins Plugin Compatibility Tool.
• Rollback Plan: Backup $JENKINS_HOME/plugins with the ThinBackup Plugin.
• Incremental Upgrades: Avoid bulk updates; upgrade one plugin at a time.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 305. How do you integrate Jenkins with Artifactory for artifact storage?

```text
Use the Artifactory Plugin to publish and resolve artifacts:
stage('Publish Artifact') {
 steps {

  rtUpload(
   serverId: 'artifactory-server',
   spec: '''
    {

      "files": [{
       "pattern": "target/*.jar",
       "target": "myapp-repo/"
      }]
    }
   '''
  )
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 306. Scenario: A Plugin Update Broke All Pipelines Problem: Jobs fail after a plugin upgrade. How would you recover?

```text
• Rollback: Use the ThinBackup Plugin to restore the previous plugin version.
    • Diagnose: Check $JENKINS_HOME/logs/error.log for compatibility errors.
    • Isolation: Disable the faulty plugin via the Jenkins CLI:

java -jar jenkins-cli.jar disable-plugin faulty-plugin
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 307. How would you trigger a Jenkins job from a GitHub PR?

```text
• Use the GitHub Pull Request Plugin or GitHub Webhooks:
             1. Configure a webhook in GitHub pointing to JENKINS_URL/github-webhook/.
             2. Use a pipeline job with a triggers block:

pipeline {
 triggers {
  GitHubPullRequestTrigger()
 }
 // stages...
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 308. Define a library in Jenkins Global Settings (vars/exampleLib.groovy):

```text
def call(String message) {

  echo "Shared Library Message: ${message}"
}

    2. Use it in a Jenkinsfile:
@Library('my-shared-lib') _
pipeline {

  agent any
  stages {

    stage('Demo') {
       steps { exampleLib('Hello from shared lib!') }

    }
  }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 309. How do you integrate Jenkins with SonarQube for code quality checks?

```text
1. Install the SonarQube Scanner Plugin.
    2. Configure SonarQube server details in Jenkins.
    3. Add a pipeline step:
stage('SonarQube Analysis') {
steps {
  withSonarQubeEnv('sonar-server') {
   sh 'sonar-scanner -Dsonar.projectKey=myapp'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 310. How would you enforce code quality gates using plugins in a pipeline?

```text
Integrate SonarQube Scanner and Warnings Next Generation plugins:

stage('Quality Gate') {
 steps {
  withSonarQubeEnv('sonar-server') {

   sh 'sonar-scanner'
  }
  timeout(time: 10, unit: 'MINUTES') {
   waitForQualityGate abortPipeline: true
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 311. How would you audit credential usage in Jenkins?

```text
• Use the Audit Trail Plugin to log credential access and job executions.
• Review credentials.xml change history in version control (if Jenkins config is stored
     as code).
• Integrate with SIEM tools (e.g., Splunk, ELK) for centralized monitoring.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 312. Troubleshooting Q: A Jenkins build is failing with “No space left on device.” How do you resolve it?

```text
• Clean up workspace and old builds using the Workspace Cleanup Plugin.
    • Add a post-build cleanup step:
post {
 always {
  cleanWs()
 }
}
    • Monitor disk space with Prometheus/Grafana using the Metrics Plugin.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 313. Define global roles (e.g., admin, developer).

```text
2. Create item/agent roles to restrict access to specific jobs or folders.
3. Assign users/groups to roles.

     Example: Restrict access to a "Prod-Deploy" job to only users in the prod-
     admins group.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 314. How do you customize email notifications using the Email-ext Plugin?

```text
post {
 always {

  emailext(
   subject: '${PROJECT_NAME} - Build #${BUILD_NUMBER} - ${BUILD_STATUS}',
   body: readFileFromWorkspace('email-template.html'),

   attachLog: true
  )
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 315. How would you prevent secrets from being exposed in Jenkins console logs?

```text
• Use withCredentials or credentials() to mask secrets in logs automatically.
• Avoid using echo or sh with secret variables.
• Enable Mask Passwords Plugin to redact sensitive text.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 316. How do you enforce a timeout for a long-running stage?

```text
Use the timeout block to limit execution time:
stage('Long Process') {

  steps {
    timeout(time: 15, unit: 'MINUTES') {
       sh './run-long-process.sh'
    }

  }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 317. How would you handle a flaky test by retrying it up to 3 times before failing the build?

```text
Use the retry step within a script block:
stage('Flaky Test') {

  steps {
    script {
       retry(3) {
         sh './run-flaky-test.sh'
       }
    }

  }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 318. Define Extension: Extend hudson.Extension and implement logic (e.g., a new build step).

```text
3. UI Binding: Use @DataBoundConstructor for Jenkins UI forms.
4. Build s Deploy: Package with mvn package and copy the .hpi file

     to $JENKINS_HOME/plugins.
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 319. Implement Logic:

```text
def call(String message) {
 echo "Custom Step: ${message}"
}
    3. Use in Pipeline:
myStep('Hello from custom step!')
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 320. How would you create a custom Jenkins plugin?

```text
1. Setup: Use the Maven archetype:
mvn archetype:generate -Dfilter=io.jenkins.archetypes:
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 321. What is a shared library, and how would you use it to avoid code duplication?

```text
Shared libraries allow reusable pipeline code across projects. Example:
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 322. Which directory has all the commands we use, e.g., ls, cd, etc.?

```text
● /usr/bin or /bin.
```

<sub>Source: linux/linux commands</sub>

## 323. Cassandra: WriteTimeoutException

```text
DESCRIPTION  A Cassandra write operation timed out because not enough replicas
ROOT CAUSE   acknowledged the write within the timeout.
CAUSE
SOLUTION     Cassandra requires a configurable number of replica acknowledgments
             (consistency level); if replicas are slow or down, the write times out.

             Node down, GC pause, overloaded cluster, or consistency level too strict.

                 • Check: nodetool status to see node health
                 • Lower consistency level temporarily: CONSISTENCY ONE
                 • Check GC: nodetool gcstats
                 • Review write latency: nodetool tpstats
                 • Scale cluster or tune compaction

DevOps Shack — Internal Documentation                                                      Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors                       2026 Edition

Section 14: CI/CD & Automation Errors (131–140)

Diagram: CI/CD Pipeline Flow & Failure Points

Developer ──► git push ──► Source Repository (GitHub/GitLab)

                                               │

                                       Webhook trigger

                                               │

                                       ┌────────▼────────┐

                                       │ CI Server      │◄── No runner available

                                       │ (Jenkins/GL CI) │

                                       └────────┬────────┘

             ┌─────────────┬─────────┴──────────────┐

             ▼  ▼                                              ▼

Build/Test Static Analysis                             Docker Build

(unit tests) (SonarQube QG)                            (Dockerfile)

             │  │                                              │

             └─────────────┴─────────────────────────┘

                                       │

                ┌────────▼────────┐

                │ Artifact Store │

                │ (ECR/Nexus)                       │

                └────────┬─────────┘

                                       │

                ┌──────────▼────────────┐

                │ CD / Deploy                               │◄── Helm/ArgoCD errors

                │ (Kubernetes/EC2)                          │

                └────────────────────────┘
```

<sub>Source: linux_troubleshoot</sub>

## 324. GitLab CI: Runner not available

```text
DESCRIPTION     A GitLab CI pipeline job is stuck because no registered runner matches the job
                requirements.

DevOps Shack — Internal Documentation                                                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

ROOT CAUSE   GitLab CI dispatches jobs to runners matching the job's tags and executor type;
             no available match leaves the job pending.
CAUSE
SOLUTION     All runners busy, runner offline, or job tags not matching any runner.

                 • Check runner status: Settings > CI/CD > Runners
                 • Register new runner: gitlab-runner register
                 • Ensure runner tags match job tags or use untagged runner
                 • Restart runner: gitlab-runner restart
```

<sub>Source: linux_troubleshoot</sub>

## 325. SonarQube: Quality Gate failed

```text
DESCRIPTION  A CI/CD pipeline build fails because SonarQube analysis found issues exceeding
ROOT CAUSE   the Quality Gate thresholds.
CAUSE
SOLUTION     SonarQube Quality Gates define conditions (coverage, bugs, code smells) that
             must pass; failing conditions block the build.

             New code introduces bugs/vulnerabilities, coverage dropped, or duplications
             increased.

                 • Review SonarQube project dashboard for specific failures
                 • Fix reported issues in code
                 • Adjust Quality Gate conditions if overly strict
                 • Use sonar.qualitygate.wait=true to block appropriately
                 • Add exclusions for test/generated code
```

<sub>Source: linux_troubleshoot</sub>

## 326. GitHub Actions: Secret not found

```text
DESCRIPTION  A workflow step fails because a referenced secret is not defined in the repository
ROOT CAUSE   or organization secrets.
CAUSE
SOLUTION     GitHub Actions injects secrets as environment variables only if they are defined at
             the appropriate scope; undefined secrets result in empty values.

             Secret not added in Settings > Secrets, wrong name, or environment not
             configured.

                 • Add secret: Settings > Secrets and variables > Actions
                 • Verify secret name matches workflow reference exactly (case-sensitive)
                 • Check environment secrets if using environments
                 • Use ${{ secrets.SECRET_NAME }} syntax correctly
```

<sub>Source: linux_troubleshoot</sub>

## 327. Jenkins: Build failed: executor not available

```text
DESCRIPTION     A Jenkins build cannot start because no executor is available to run it.
ROOT CAUSE
CAUSE           Jenkins queues jobs when all executors on matching agents are occupied; jobs
SOLUTION        remain pending indefinitely if no agent becomes free.

                All agents busy, agent offline, or label mismatch between job and available
                agents.

                    • Check agent status in Jenkins UI > Manage Nodes
                    • Restart offline agents
                    • Add more agents or increase executor count
                    • Review job label requirements
                    • Use cloud agents (EC2, Kubernetes) for elastic scaling
```

<sub>Source: linux_troubleshoot</sub>

## 328. CI/CD (Jenkins)

```text
Pipeline commands for reliable, auditable releases

java -jar jenkins-cli.jar build <job>   BASIC
jenkins-cli.jar console <job>
                                       Trigger a Jenkins job from the CLI
                                       Stream console output of a running build

                                       INTERMEDIATE

retry(3) { sh 'deploy.sh' }            Auto-retry a flaky pipeline stage (Jenkinsfile syntax)

curl -X POST $JENKINS_URL/job/app/bui  Trigger a parametrized build remotely
ldWithParameters?ENV=prod

                                       EXPERT

kubectl rollout undo deployment/<name> Instant rollback triggered from a failed pipeline stage

Shared library security-scan stage     Reusable pipeline stage enforcing scans before any prod deploy

trivy image app:v1 --exit-code 1       Fail the pipeline on high-severity vulnerabilities before pushing
--severity HIGH,CRITICAL               to ECR

Muhammad Tayyab · DevOps                                                                                  Page 6

REAL-TIME DEVOPS COMMANDS                                                  PRODUCTION REFERENCE
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario; real time devops commands</sub>

## 329. Walk me through a GitHub Actions CI/CD pipeline you built end-to-end.

```text
Category: Technical — CI/CD / GitHub Actions
I designed a multi-stage GitHub Actions pipeline for a microservices application deployed to
AKS. The pipeline covered build, test, security scan, and deploy stages with environment-
specific approvals.

Sample workflow snippet:

            name: Deploy to AKS
            on:

push:
branches: [main]

            jobs:

build:
runs-on: ubuntu-latest

                   steps:

- uses: actions/checkout@v3
- name: Build Docker Image

                       run: docker build -t myapp:GITHUB_SHA .

- name: Trivy Security Scan

                       uses: aquasecurity/trivy-action@master

- name: Push to ACR

                       run: az acr login && docker push myregistry.azurecr.io/myapp:GITHUB_SHA

deploy:
needs: build
environment: production # requires manual approval

                   steps:

- name: Deploy to AKS

                       run: |
                          az aks get-credentials --name myaks --resource-group myRG
                          helm upgrade --install myapp ./charts/myapp --set image.tag=GITHUB_SHA

Real-Time Example: Built this exact pipeline for an e-commerce platform. Reduced deployment
time from 45 minutes (manual Jenkins) to 8 minutes. Added environment protection rules so
production deploys require 2 approvals, cutting incidents by 40%.
```

<sub>Source: 100devopsinterview; top20devopsquestions</sub>

## 330. How do you design a Kubernetes deployment strategy for zero-downtime releases?

```text
Category: Technical — Kubernetes / Docker
I use a combination of Rolling Updates, Blue-Green, and Canary deployments depending on
risk tolerance:

- Rolling Update (default): Gradual pod replacement — suitable for most microservices.
- Blue-Green: Two identical environments; switch traffic via ingress/service selector. Full
rollback in seconds.
- Canary: Route a percentage of traffic to new version. I use Argo Rollouts or Istio for this.

Rolling update config with readiness probes:

            strategy:

type: RollingUpdate
rollingUpdate:
maxSurge: 1
maxUnavailable: 0 # Zero downtime guaranteed
readinessProbe:
httpGet:
path: /health

port: 8080
initialDelaySeconds: 10
periodSeconds: 5

Real-Time Example: For a supply chain order management service on AKS, I implemented
canary deployments using Argo Rollouts. We initially rolled out to 10% traffic, monitored error
rate on Grafana, and auto-promoted after 30 minutes if error rate stayed below 0.1%. This
prevented 3 bad releases from reaching production in one quarter.
```

<sub>Source: top20devopsquestions</sub>

## 331. How do you manage secrets and credentials in a cloud DevOps pipeline?

```text
Category: Technical — Security / IAM
I follow a zero-hardcoded-secrets policy. My approach:

- AWS: Use AWS Secrets Manager or SSM Parameter Store. Reference via IAM roles on
EC2/Lambda — no static credentials.
- Azure: Use Azure Key Vault with Managed Identities. Pods in AKS access secrets via
Workload Identity.
- GitHub Actions: Store sensitive values as encrypted GitHub Secrets. Use OIDC federation to
avoid long-lived credentials.

Example — OIDC-based AWS auth in GitHub Actions:
- name: Configure AWS Credentials

               uses: aws-actions/configure-aws-credentials@v2
               with:

role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
aws-region: us-east-1

Real-Time Example: At a fintech client, I replaced static AWS access keys in Jenkins jobs with
OIDC-federated GitHub Actions. This eliminated 120+ static credentials and helped the team
pass a SOC 2 audit with zero findings on credential management.
```

<sub>Source: top20devopsquestions</sub>

