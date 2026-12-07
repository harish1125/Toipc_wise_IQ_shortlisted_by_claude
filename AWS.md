# AWS Interview Questions

840 unique questions (duplicates across source PDFs removed).

---

## 1. How do you manage secrets rotation in production systems?

```text
Use a secrets manager (Vault, AWS Secrets Manager, Azure Key Vault) that supports automated rotation,
  configure applications to fetch secrets dynamically rather than baking them into images/config, and ensure
  rotation doesn't cause downtime by supporting overlapping validity windows for old/new credentials.

11. Networking & Config Management
```

<sub>Source: 100devopsinterview</sub>

## 2. What is the difference between an S3 bucket policy and an IAM policy?

```text
An IAM policy is attached to a user/role/group and defines what that identity can do across AWS. A bucket
  policy is attached directly to the S3 bucket and defines who (which principals) can access it — useful for cross-
  account access or public access control, evaluated together with IAM policies.

8. GitOps & ArgoCD
```

<sub>Source: 100devopsinterview</sub>

## 3. What is IAM least privilege and how do you enforce it practically?

```text
Least privilege means granting only the exact permissions needed to perform a task, nothing more. In practice:
use scoped IAM policies instead of wildcard actions/resources, prefer roles over long-lived access keys,
regularly audit with IAM Access Analyzer, and use permission boundaries for delegated admin.
```

<sub>Source: 100devopsinterview</sub>

## 4. Explain how Auto Scaling Groups work in AWS.

```text
An ASG maintains a desired number of EC2 instances based on scaling policies tied to CloudWatch metrics
(CPU, request count) or schedules. It automatically launches new instances from a launch template when
scaling out, and terminates instances (respecting termination policies) when scaling in.
```

<sub>Source: 100devopsinterview</sub>

## 5. How would you design a highly available, multi-AZ architecture on AWS?

```text
Deploy across at least two/three Availability Zones with an ALB distributing traffic, an Auto Scaling Group
spanning those AZs, a Multi-AZ RDS instance (or read replicas) for the database layer, and S3/CloudFront for
static assets — eliminating single points of failure at each tier.
```

<sub>Source: 100devopsinterview</sub>

## 6. EC2 instance type used to deploy apps? Is it sufficient?

```text
Example answer:
t3.medium / t3.large
Choose based on:

     • CPU
     • Memory
     • Auto-scaling
     • Application load
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 7. Where do you deploy the microservices?

```text
Usually deployed in:

     • Kubernetes (EKS)
     • Docker containers
     • ECS
     • EC2
     • Fargate
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 8. How do you detect drift?

```text
terraform plan
   terraform refresh

Section G — AWS + Cloud Basics (206–240)

206) EC2 high CPU troubleshooting

Q: EC2 instance is slow due to CPU high.
A (commands):

   top
   ps -eo pid,comm,%cpu --sort=-%cpu | head
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 9. Why enable versioning in S3?

```text
Protect from accidental deletion and rollback objects.

Section H — Real-World Troubleshooting (241–220+)
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 10. Why use IAM role for EC2 instead of user keys?

```text
Roles provide temporary credentials and reduce secret exposure.
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 11. Why use remote backend (S3 + DynamoDB)?

```text
Team collaboration, locking, disaster recovery.
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 12. Terraform - EC2 Instance

```text
provider "aws" {
   region = "us-east-1"

}

resource "aws_instance" "demo" {

ami  = "ami-0c55b159cbfafe1f0"

instance_type = "t2.micro"

   tags = {
       Name = "Interview-Instance"

   }
}
```

<sub>Source: 2/DevOps Interview Scripts</sub>

## 13. What are EC2 instance types?

```text
EC2 instance types are categories designed for different workloads. The major families include:

      • General Purpose (t2/t3/m5) – balanced CPU and memory for web servers, dev environments.
      • Compute Optimized (c5/c6g) – high performance CPU for gaming, analytics, CI/CD runners.
      • Memory Optimized (r5/x1e) – RAM-heavy workloads like databases, analytics.
      • Storage Optimized (i3/d2/h1) – high disk throughput for OLTP systems, warehouses.
      • Accelerated Computing (p3/g4/f1) – GPU-based workloads like ML, AI, big data.

          Choosing the right type depends on workload characteristics.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; devops over all/Ace Your DevOps Interview</sub>

## 14. What are EC2 purchase options?

```text
EC2 supports multiple pricing models:

      • On-Demand – Pay per hour/second, best for temporary or unpredictable workloads.
      • Reserved Instances – 1 or 3-year commitment with up to 75% discount. Ideal for long-

          running workloads.
      • Spot Instances – Up to 90% discount but can be terminated anytime; used for CI/CD, big

          data, ML training.

      • Savings Plans – Flexible pricing based on CPU usage commitment rather than instance type.

      • Dedicated Hosts – Physical servers for compliance and software licensing requirements.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 15. What is Amazon EC2?

```text
Amazon EC2 (Elastic Compute Cloud) is a web service that provides virtual servers (called
instances) in the AWS cloud. Instead of buying physical servers, EC2 allows you to launch,
manage, scale, and terminate compute resources on demand. You can choose OS (Linux/Windows),
CPU, RAM, storage type, networking type, and security. EC2 billing is based on factors such as
type of instance, OS, storage, region, and time used. It provides complete control like a
physical server, including SSH/RDP access.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 16. What is a Key Pair in EC2?

```text
EC2 uses key pairs (public + private key) for secure authentication.

      • Linux instances use private key (.pem) for SSH login.

      • Windows instances use private key to decrypt Administrator password.
          The public key stays in AWS, private key stays with the user. If lost, the instance cannot
          be accessed unless a recovery method (mount root volume to another instance and modify SSH
          config) is performed.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 17. What are EC2 Security Groups?

```text
Security Groups are virtual firewalls attached to EC2 instances that control inbound and
outbound traffic. They operate at the instance level (not subnet level). Rules allow traffic
only; they never deny. For example, inbound rule allowing port 22 for SSH enables secure access.
A security group is stateful: when inbound traffic is allowed, the response automatically flows
out without explicit outbound rule.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 18. What is S3 Storage Class?

```text
Storage classes optimize cost based on access frequency:

      • S3 Standard – frequent access

      • S3 Intelligent-Tiering – auto-moves between tiers based on access

      • S3 Standard-IA & One-Zone-IA – infrequent access

      • S3 Glacier – archival storage

      • S3 Glacier Deep Archive – lowest cost, retrieval in hours
          Choosing correct class reduces storage cost significantly.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 19. What is EBS in EC2?

```text
Elastic Block Store (EBS) provides persistent storage for EC2 instances. It’s like attaching a
hard disk. Types include:

      • gp3/gp2 – general purpose SSD

      • io2/io1 – high IOPS SSD for enterprise databases

      • st1/sc1 – HDD for big throughput workloads
          EBS volumes can be resized, snapshotted, backed up, and attached/detached across instances
          (within the same AZ).
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 20. What are IAM Users, Groups, and Roles?

```text
• Users – Individuals requiring access (human users).
• Groups – Collections of users with shared permissions.
• Roles – Temporary access identities assumed by applications, EC2, Lambda, SSO users, or
    external accounts.
    Roles are preferred over IAM users for workloads because they use temporary credentials
    and are more secure.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 21. What is Amazon S3?

```text
Amazon S3 (Simple Storage Service) is an object storage system designed for storing and
retrieving any amount of data from anywhere. It supports 99.999999999% durability (11 nines)
using multi-AZ replication. Ideal for files, backups, logs, media, static websites, big data
storage, ML datasets.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 22. How does EC2 integrate with DevOps pipelines?

```text
EC2 is commonly used to run CI/CD agents (Jenkins, GitLab runners), deploy containerized and
non-container apps, host microservices, run test automation, serve production workloads, and
trigger auto scaling for rolling or blue-green deployments.

•••••• IAM (Identity and Access Management)
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 23. What is IAM?

```text
IAM manages access to AWS services and resources securely. It controls who (user/role) can
access what (service/resource) and how (permission policy). IAM manages Users, Groups, Roles,
and Policies. It supports MFA, cross-account access, least-privilege principle, and audit
logging.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 24. What is S3 Encryption?

```text
S3 supports encryption in-transit (HTTPS/TLS) and at-rest (AES). Methods include:

      • SSE-S3 – managed by AWS

      • SSE-KMS – uses KMS CMK keys

      • SSE-C – customer provided keys

      • Client-side encryption – encrypted before upload
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 25. What is IAM Role for EC2?

```text
IAM roles allow EC2 instances to communicate securely with other AWS services without storing
sensitive credentials in code. Example: an EC2 role with S3-read permissions allows an app on
EC2 to fetch objects without access keys.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 26. What is S3 Lifecycle Policy?

```text
Lifecycle rules automate object transitions between storage classes and manage expiration.
Example:

      • After 30 days → move to Standard-IA

      • After 90 days → move to Glacier

      • After 365 days → delete object
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 27. What is Access Key in IAM?

```text
An Access Key (Access Key ID + Secret Access Key) is used for CLI/SDK authentication without
console login. It must never be shared, embedded in code, or uploaded to GitHub. Rotate keys
frequently using IAM best practices.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 28. What is S3 Access Control?

```text
You can control access using:

      • IAM Policies

      • Bucket Policies

      • ACLs (legacy)

      • Block Public Access
          Best practice is to block public access unless you're hosting a public website.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 29. Why is root user considered risky?

```text
Root user has unrestricted permissions across AWS. It must be used only once—to set up the
account—and secured using MFA. Day-to-day operations must be performed using individual IAM
users/roles with least privilege.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 30. What is CloudWatch Events / EventBridge?

```text
EventBridge triggers automation when AWS resources generate events. Example:

      • EC2 stopped → Trigger Lambda to send email

      • GitHub push → Trigger AWS pipeline

      • S3 upload → Trigger Lambda
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 31. How does CloudWatch help DevOps?

```text
CloudWatch provides continuous monitoring, automated scaling, incident alerts, log insights,
system debugging, and cost optimization. It is integrated into CI/CD pipelines to detect
deployment failures.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 32. What are CloudWatch Logs?

```text
CloudWatch Logs collect raw log files from EC2, Lambda, applications, containers, and on-prem
systems. Logs can be queried using Logs Insights, exported to S3, or forwarded to
Elasticsearch/OpenSearch.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 33. What is STS?

```text
Security Token Service generates temporary security credentials used for cross-account access,
single sign-on, and federated access. It ensures sessions expire automatically for better
security.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 34. What is S3 Versioning?

```text
Versioning stores multiple copies of an object whenever it is modified or deleted. It protects
against accidental deletion/overwrites. Once enabled, versioning cannot be disabled—only
suspended.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 35. What are Buckets and Objects in S3?

```text
A bucket is a container for storing objects.
An object is stored data + metadata + unique key. Each object can be up to 5TB in size. Bucket
names are globally unique and mapped to AWS regions.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 36. How does S3 integrate in DevOps pipelines?

```text
S3 is widely used for storing:

      • Terraform state files

      • CI/CD artifacts (JAR/ZIP/Images)

      • Logs and monitoring data

      • Software build storage

      •

•••••• VPC
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 37. What is Custom Metric in CloudWatch?

```text
Custom Metrics are user-defined data points pushed from apps or on-prem systems—for example:

      • Number of logins per minute

      • Payment API failures

      • Jenkins job duration
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 38. Difference between CloudWatch and CloudTrail?

```text
• CloudWatch monitors performance metrics and logs.

• CloudTrail tracks API-level activity (who did what and when).
    Together, they provide full observability and audit capabilities.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 39. What are CloudWatch Metrics?

```text
Metrics are numeric measurements like CPUUtilization, NetworkIn/Out, DiskReadOps. EC2 and other
services send metrics automatically; custom metrics can also be pushed via API.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 40. How does VPC benefit DevOps?

```text
VPC isolates environments like Dev, QA, Stage, Prod, enforces network security, supports private
deployments, and enables zero-trust architecture.

•••••• CloudWatch
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 41. Can S3 host static websites?

```text
Yes. S3 supports hosting static websites (HTML, CSS, JS) with Route 53 DNS and CloudFront CDN.
It does not support backend code like PHP or Node.js.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 42. What is VPC Endpoint?

```text
VPC Endpoint allows private communication to AWS services (like S3, DynamoDB) via AWS network
instead of internet. Useful for security and cost.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 43. What are Route Tables?

```text
Route tables control how network traffic is forwarded. Example:

      • 0.0.0.0/0 → IGW (public)

      • 0.0.0.0/0 → NAT (private)
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 44. What is S3 Transfer Acceleration?

```text
It speeds up file upload/download by routing traffic via AWS Edge Locations instead of public
internet. Ideal for global uploads.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 45. What is Internet Gateway?

```text
An IGW enables inbound/outbound Internet communication for public subnets. Without it, instances
cannot connect to the internet.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 46. What is Log Retention Policy?

```text
Retention settings delete old logs automatically to control cost. Options include 1 day, 3
months, 1 year, or never expire.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery</sub>

## 47. Your EC2 instances is not accessible via SSH. What do you do?

```text
PAGE 5

EC2 SSH Troubleshooting Checklist

1. Verify Basic Connectivity

   ping <EC2-public-IP>

    • ✅ Ensure the instance responds (if ICMP is allowed).
    • ✅ If ping fails:

             o Check instance public IP
             o Check network routing (VPC, subnet, route table)

2. Check Security Group Rules

    • Go to AWS Console → EC2 → Security Groups → Inbound Rules
    • ✅ Ensure port 22 is allowed
    • ✅ Source IP matches your client’s IP (or 0.0.0.0/0 for testing)
    • ✅ Outbound rules allow responses

3. Verify Network ACLs

    • Go to VPC → Subnets → Network ACLs
    • ✅ Ensure inbound/outbound rules allow port 22
    • ✅ No deny rules blocking SSH

4. Confirm EC2 Instance State

    • Go to EC2 → Instances
    • ✅ Instance is running
    • ✅ System and Instance status checks passed
    • ❌ Failed checks indicate OS, boot, or hardware issues

5. Check Key Pair and Username

   ssh -i <key.pem> ec2-user@<EC2-public-IP>

    • ✅ Ensure correct private key is used
    • ✅ Use correct username based on AMI:

             o Amazon Linux → ec2-user

NAVEEN R

             o Ubuntu → ubuntu
             o RHEL → ec2-user or root

6. Verify Public IP / Network Routing

    • ✅ Public instance has a public IP or Elastic IP
    • ✅ Private instance requires bastion host or VPN
    • ✅ Route table has Internet Gateway for public subnets

7. Check System Logs via AWS Console

    • Go to EC2 → Instance → Actions → Get System Log
    • Look for:

             o Boot errors
             o SSH daemon (sshd) errors
             o Disk full or permission issues

8. Test from Another Network

    • ✅ Try connecting from a different machine or network to rule out local firewall/ISP issues

9. Use EC2 Serial Console (if supported)

    • ✅ Reset SSH config /etc/ssh/sshd_config
    • ✅ Check firewall (iptables/firewalld)
    • ✅ Restart SSH daemon

10. Recover via Temporary Instance

    1. Stop the instance
    2. Detach root volume
    3. Attach volume to another working instance
    4. Fix SSH configuration, permissions, or firewall
    5. Reattach volume and start instance

11. Enable Alternative Access for Future

    • ✅ Enable AWS SSM Session Manager for SSH-free access
    • ✅ Backup key pairs and note instance usernames

✅ Tip: Always document changes to security groups, firewall, and key pairs to simplify future troubleshooting.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 48. What is Platform Engineering?

```text
Akhilesh Chaudhari  Page 49  TechShiksha

 Ans: Platform Engineering builds Internal Developer Platforms (IDPs) — self-service
 infrastructure and tooling that enables product teams to deploy and operate
 applications without deep infrastructure expertise. The platform team provides: golden
 paths (opinionated, pre-approved ways to deploy), developer portals (Backstage),
 self-service CI/CD templates (CodePipeline/GitHub Actions workflows), infrastructure
 blueprints (CloudFormation/CDK constructs), observability tooling, and developer
 environments. AWS tools: Control Tower (account vending), Service Catalog
 (self-service infrastructure), Proton (environment templates). Platform engineering
 reduces cognitive load on developers while maintaining organizational standards for
 security and compliance.
```

<sub>Source: 300 aws questions</sub>

## 49. What is a microservices architecture?

```text
Microservices decompose applications into small, independently deployable
 services — each owns its data and communicates via APIs. Principles: single
 responsibility (each service does one thing well), loose coupling (services don't share
 databases), high cohesion, independently deployable. AWS microservices stack: API
 Gateway (ingress), ECS/EKS (container orchestration), ALB (service routing), App Mesh
 (service-to-service communication), SQS/EventBridge (async communication),
 DynamoDB/Aurora (separate databases per service), X-Ray (distributed tracing).
 Challenges: distributed transactions, network latency, operational complexity, service
 discovery. Use microservices for teams that can own independent services end-to-end.
```

<sub>Source: 300 aws questions</sub>

## 50. What is the principle of least privilege and how do you implement it?

```text
Akhilesh Chaudhari  Page 50  TechShiksha

 Ans: Least privilege means granting only the minimum permissions required for a task
 — nothing more. Implementation: start with AWS-managed policies for known use
 cases, scope resource ARNs specifically (not wildcards), use IAM conditions
 (aws:RequestedRegion, aws:PrincipalTag, aws:SourceVpc), use permission boundaries
 to limit developer IAM permissions, regularly review with IAM Access Analyzer's unused
 access feature, use SCPs to prevent privilege escalation at the org level. For
 applications: EC2 instance profiles and ECS/EKS task roles with specific DynamoDB
 table ARNs rather than full DynamoDB access. Audit quarterly and remove permissions
 that haven't been used in 90 days.
```

<sub>Source: 300 aws questions</sub>

## 51. What is AWS PrivateLink?

```text
Akhilesh Chaudhari  Page 37  TechShiksha

 Ans: PrivateLink provides private connectivity to AWS services, third-party services,
 and your own services across VPCs — without using internet gateways, NAT, or VPN.
 How it works: service providers create VPC Endpoint Services (backed by NLB);
 consumers create Interface Endpoints (ENIs in their VPC) that receive private IPs.
 Traffic flows entirely within the AWS network via the Endpoint. Use cases: access SaaS
 products (Datadog, Snowflake) privately, expose your microservices to other VPCs
 without full VPC peering, access AWS services (S3, DynamoDB, ECR) without internet.
 Gateway Endpoints for S3 and DynamoDB are free; Interface Endpoints have hourly
 and data transfer fees.
```

<sub>Source: 300 aws questions; all devops interview; devops over all/1785088563664</sub>

## 52. What is the Strangler Fig pattern?

```text
Akhilesh Chaudhari  Page 48  TechShiksha

 Ans: The Strangler Fig pattern is a migration strategy for gradually replacing a monolith
 with microservices. Named after the strangler fig tree that grows around a host tree
 until it replaces it. How it works: deploy new microservice alongside monolith route a
 subset of requests to the new service (using API Gateway or feature flags) gradually
 increase traffic eventually retire the monolith function. AWS implementation: API
 Gateway in front of monolith routes /new-feature to Lambda/ECS while /legacy
 routes to existing EC2. Benefits: incremental migration (reduces risk), continuous
 delivery during migration, no big-bang rewrite. The monolith 'strangles' over months or
 years.
```

<sub>Source: 300 aws questions</sub>

## 53. What is the difference between S3 and EFS?

```text
Akhilesh Chaudhari  Page 45  TechShiksha

 Ans: S3 is object storage — accessed via HTTP API (GetObject, PutObject), ideal for
 large files stored and retrieved occasionally, supports any file size, globally accessible,
 and highly cost-effective. EFS is a file system — mounted via NFS protocol, accessed
 like a traditional filesystem with file paths, directories, and POSIX permissions. EFS
 supports concurrent access from multiple EC2 instances simultaneously — S3 doesn't
 support real-time concurrent writes. S3 has millisecond latency for HTTP; EFS has
 sub-millisecond latency for NFS. Use S3 for data lakes and static assets; use EFS for
 shared configuration files, content management, and machine learning training data.
```

<sub>Source: 300 aws questions</sub>

## 54. What is AWS CDK?

```text
Akhilesh Chaudhari     Page 20                                            TechShiksha

 Ans: AWS CDK (Cloud Development Kit) lets you define AWS infrastructure using
 familiar programming languages — TypeScript, Python, Java, C#, Go. You write classes
 and functions; CDK synthesizes them into CloudFormation templates. Benefits: IDE
 autocomplete, type safety, loops and conditions (unlike YAML), reusable constructs
 (similar to Terraform modules), and unit testing with jest or pytest. CDK Constructs
 library provides high-level abstractions (e.g., ApplicationLoadBalancedFargateService
 creates ALB + ECS in one line). CDK is the modern way to write CloudFormation,
 recommended for teams already using programming languages.
```

<sub>Source: 300 aws questions</sub>

## 55. What is DynamoDB Accelerator (DAX)?

```text
Akhilesh Chaudhari          Page 43                                         TechShiksha

 Ans: DAX is an in-memory cache for DynamoDB — fully compatible with DynamoDB
 APIs, providing microsecond read latency vs millisecond for DynamoDB. DAX is a
 write-through cache: writes go to DAX and DynamoDB simultaneously, reads return
 from cache if available. DAX clusters are multi-AZ (3–11 nodes). Use DAX for: high-read
 workloads (product catalogs, gaming leaderboards, social feeds), applications with
 repeated reads of the same items, and cost reduction by reducing DynamoDB read
 capacity units. DAX is NOT suitable for strongly consistent reads, write-heavy
 workloads, or applications that rarely read the same item twice.
```

<sub>Source: 300 aws questions</sub>

## 56. What is AWS AppSync?

```text
Akhilesh Chaudhari  Page 41  TechShiksha

 Ans: AppSync is a managed GraphQL service for building APIs with real-time and offline
 capabilities. Define a GraphQL schema; AppSync auto-generates resolvers connecting
 to DynamoDB, Lambda, OpenSearch, Aurora Serverless, HTTP APIs, or custom data
 sources. Real-time subscriptions push data updates to clients over WebSockets. Offline
 sync with Amplify DataStore handles conflict resolution when mobile clients reconnect.
 Authorization modes: API Key (development), IAM, Cognito User Pools, OIDC, Lambda
 authorizer. Use AppSync when you need flexible queries (request exactly the data you
 need), aggregating multiple backends in one API, or real-time collaborative features.
```

<sub>Source: 300 aws questions</sub>

## 57. What is AWS Step Functions?

```text
Akhilesh Chaudhari  Page 40  TechShiksha

 Ans: Step Functions is a serverless workflow orchestration service. You define state
 machines in Amazon States Language (JSON) with states: Task (invoke Lambda, ECS,
 DynamoDB, SQS, etc.), Choice (conditional branching), Parallel (execute branches
 concurrently), Map (iterate over array), Wait (pause execution), Succeed/Fail. Express
 Workflows (high throughput, event-driven — 100,000 executions/second, up to 5
 minutes) vs Standard Workflows (long-running, exactly-once semantics — up to 1 year).
 Use cases: order processing pipelines, ML model training, ETL workflows, microservice
 orchestration. SDK Integration allows calling 200+ AWS services directly without
 Lambda.
```

<sub>Source: 300 aws questions</sub>

## 58. What is feature flag management?

```text
Feature flags (feature toggles) enable/disable features at runtime without code
 deployment — decoupling deployment from release. Types: Release flags (dark launch
 new features), Experiment flags (A/B testing), Ops flags (kill switches for broken
 features), Permission flags (gradual rollout to specific users). AWS implementation:
 AppConfig (part of SSM) provides dynamic configuration with validation, deployment
 strategies, and rollback. Third-party tools: LaunchDarkly, Split.io, Unleash. Best
 practices: clean up old flags (flag debt), use structured naming conventions, audit who
 can change flags, and monitor flag state in dashboards. Feature flags enable continuous
 delivery without risking full exposure.
```

<sub>Source: 300 aws questions</sub>

## 59. What is the Lambda execution environment lifecycle?

```text
Lambda execution lifecycle: Init phase (downloads function code and layers,
 initializes runtime, runs initialization code outside handler — runs once per cold start),
 Invoke phase (executes handler function), Shutdown phase (runtime gracefully shuts
 down after period of inactivity). Cold Start: first invocation or after inactivity — Init
 phase adds latency (100ms–several seconds). Warm start: Lambda reuses existing
 execution environment — no Init phase, much faster. Mitigation: Provisioned
 Concurrency (pre-initializes N environments, eliminates cold starts, extra cost),
 function warming (schedule EventBridge to invoke function every few minutes), and
 SnapStart (for Java — pre-initialized snapshots).
```

<sub>Source: 300 aws questions</sub>

## 60. What is AWS CloudWatch Synthetics?

```text
Akhilesh Chaudhari  Page 28  TechShiksha

 Ans: CloudWatch Synthetics allows you to create Canaries — synthetic monitoring
 scripts that simulate user interactions with your application. Canaries run on a
 schedule (every minute, hourly) and verify that your endpoints work correctly,
 independently of actual user traffic. Use cases: test login flows, API endpoints, broken
 links, SSL certificate expiration, and page load performance. If a Canary fails, it alerts
 CloudWatch Alarms and captures screenshots and HAR files for debugging. Visual
 monitoring Canaries compare screenshots against baselines to detect UI regressions.
 Synthetics run from multiple AWS regions for global availability monitoring.
```

<sub>Source: 300 aws questions</sub>

## 61. What is Chaos Engineering?

```text
Chaos Engineering deliberately injects failures into systems to test resilience and
 identify weaknesses before they cause real outages — 'breaking things on purpose to
 learn'. Principles: define steady state, form a hypothesis, run experiments in production
 (or staging), minimize blast radius, automate experiments. AWS tools: AWS Fault
 Injection Simulator (FIS) — terminates EC2 instances, throttles DynamoDB, injects
 network latency, simulates AZ failures. Community tools: Chaos Monkey (terminates
 random EC2), Gremlin (comprehensive SaaS platform). Game Days: scheduled chaos
 events where teams run experiments and practice incident response. Start small,
 increase complexity as confidence grows.
```

<sub>Source: 300 aws questions; 300 devops ; devops over all/1785088617045; devops over all/300+ Devops scenario</sub>

## 62. What is Lambda@Edge?

```text
Akhilesh Chaudhari  Page 42  TechShiksha

Ans: Lambda@Edge runs Lambda functions at CloudFront edge locations globally,
triggered by CloudFront events: Viewer Request (before CloudFront checks cache),
Origin Request (on cache miss, before request to origin), Origin Response (after origin
response, before caching), Viewer Response (before sending to viewer). Use cases: URL
rewriting/redirecting, A/B testing (modify request to different origins based on
cookie), authentication (verify JWT at edge), image resizing (resize images at edge
based on device), header manipulation, and geo-based content serving. Limitations:
max 5 seconds (viewer), 30 seconds (origin), Node.js/Python only, 128MB–10GB
memory.
```

<sub>Source: 300 aws questions</sub>

## 63. What is a post-mortem and how do you run one?

```text
A post-mortem (or incident review) is a structured analysis of an incident to
 understand what happened and prevent recurrence. Blameless culture: focus on
 system failures, not human error. Structure: Incident Summary (date, duration, impact,
 severity), Timeline (chronological events — what happened and when), Root Cause
 Analysis (5 Whys, fishbone diagram), Impact Assessment (users affected, revenue
 impact, SLO breach), What Went Well (detection speed, communication), Areas for
 Improvement, Action Items (specific, assigned, time-bound). AWS tools: CloudTrail
 (audit trail), CloudWatch Logs (application events), X-Ray (distributed trace). Share
 post-mortems broadly for organizational learning.
```

<sub>Source: 300 aws questions</sub>

## 64. What is Site Reliability Engineering (SRE)?

```text
Akhilesh Chaudhari  Page 46  TechShiksha

 Ans: SRE applies software engineering principles to operations problems. Key concepts:
 SLIs/SLOs/SLAs (measuring reliability), Error Budgets (acceptable downtime per
 quarter — if budget exhausted, freeze feature work and focus on reliability), Toil
 Elimination (automating repetitive operational work), Blameless Post-Mortems (learn
 from incidents without blame), On-Call Rotations (equitable sharing of on-call burden).
 On AWS: implement SRE practices with CloudWatch (SLI measurement), dashboards
 (error budget tracking), runbooks in OpsCenter or Confluence, PagerDuty/OpsGenie
 for on-call management, and automated remediation via EventBridge + Lambda.
```

<sub>Source: 300 aws questions; devops over all/1785088617045</sub>

## 65. What is AWS Well-Architected Tool?

```text
The Well-Architected Tool guides architecture reviews against AWS best
 practices. You create a workload (name, environment, AWS regions), answer questions
 across the six pillars (Operational Excellence, Security, Reliability, Performance
 Efficiency, Cost Optimization, Sustainability), and it identifies High/Medium/Low risk
 issues and generates an improvement plan. Custom lenses support industry-specific
 (Financial Services, Healthcare, SaaS) or organizational standards. Milestone snapshots
 track progress over time. Use it: before launching new workloads, during quarterly
 architecture reviews, for regulatory compliance evidence, and onboarding new teams
 to AWS best practices. Free to use.
```

<sub>Source: 300 aws questions</sub>

## 66. What are EC2 Spot Instances?

```text
Akhilesh Chaudhari  Page 34  TechShiksha

 Ans: Spot Instances use spare EC2 capacity at discounts up to 90% off On-Demand.
 Trade-off: AWS can reclaim Spot Instances with a 2-minute interruption notice when
 capacity is needed. Best use cases: batch processing, big data analytics, CI/CD build
 servers, stateless web servers, and machine learning training. Mitigation strategies:
 Spot Instance diversification (request multiple instance types/AZs), use Spot
 Interruption Notices to gracefully drain work, design fault-tolerant applications with
 checkpointing, use EC2 Fleet or Auto Scaling with On-Demand base capacity + Spot
 surge capacity. EKS Karpenter handles Spot interruptions automatically.
```

<sub>Source: 300 aws questions</sub>

## 67. How do you implement SLIs, SLOs, and SLAs on AWS?

```text
SLIs (Service Level Indicators) are metrics measuring service quality — availability
 (% successful requests), latency (p99), error rate, throughput. SLOs (Service Level
 Objectives) are targets for SLIs — e.g., 99.9% availability, p99 latency < 200ms. SLAs
 (Service Level Agreements) are contractual commitments with penalties. AWS
 implementation: create CloudWatch metrics for SLIs, set Alarms when SLO thresholds
 approach (alert at 50%, 75%, 90% of error budget consumed), create CloudWatch
 Dashboard with error budget burn rate, and use CloudWatch Synthetics for external
 availability monitoring. Error budget tracking enables data-driven decisions about
 feature work vs reliability work.
```

<sub>Source: 300 aws questions</sub>

## 68. What are the 12-Factor App principles?

```text
The 12 Factors are best practices for building cloud-native, scalable applications: 1)
 Codebase (one codebase in VCS), 2) Dependencies (explicitly declare all dependencies),
 3) Config (store in environment variables, not code), 4) Backing services (treat as
 attached resources), 5) Build/Release/Run (strict separation), 6) Processes (stateless,
 share-nothing), 7) Port binding (self-contained, export via port), 8) Concurrency (scale
 via process model), 9) Disposability (fast startup, graceful shutdown), 10) Dev/prod
 parity (keep environments similar), 11) Logs (treat as event streams), 12) Admin
 processes (run as one-off processes). AWS Lambda and ECS enforce many of these
 naturally.
```

<sub>Source: 300 aws questions</sub>

## 69. What are CloudWatch Alarms?

```text
Akhilesh Chaudhari  Page 27  TechShiksha

 Ans: CloudWatch Alarms monitor metrics and trigger actions when thresholds are
 breached. States: OK, ALARM, INSUFFICIENT_DATA. Actions: SNS notifications (email,
 SMS, Lambda, PagerDuty), Auto Scaling policies, EC2 actions (stop, reboot, terminate,
 recover). Composite Alarms combine multiple alarms with AND/OR logic — reduce
 alert noise by alerting only when both high CPU AND high latency occur. Anomaly
 Detection Alarms use ML to establish baselines and alert on unusual patterns without
 fixed thresholds. Best practice: create alarms for SLI (Service Level Indicators) and set
 alarm thresholds at SLO (Service Level Objective) boundaries.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; 300 aws questions</sub>

## 70. What is Amazon Athena?

```text
Akhilesh Chaudhari  Page 44  TechShiksha

 Ans: Athena is a serverless, interactive query service for analyzing data in S3 using
 standard SQL. No infrastructure to manage — pay per query ($5 per TB scanned,
 reduced by compression and partitioning). Supported formats: CSV, JSON, Parquet,
 ORC, Avro, and more. Use Parquet/ORC with Snappy compression to reduce costs
 10–100x. Partitioning (e.g., by year/month/day) skips irrelevant data. Athena Federated
 Query accesses data in RDS, DynamoDB, Redshift, CloudWatch Logs, and custom
 sources. Athena for Apache Spark runs Spark workloads. Connect to QuickSight for
 visualization. Ideal for log analysis, ad-hoc queries on data lake.
```

<sub>Source: 300 aws questions</sub>

## 71. What is rightsizing in AWS?

```text
Akhilesh Chaudhari  Page 35  TechShiksha

 Ans: Rightsizing matches instance size to workload requirements — eliminating
 over-provisioned resources that waste money. Process: collect CloudWatch metrics
 (CPU, memory, network), identify instances with consistently low utilization (CPU <
 20% for 14+ days), recommend downsizing (m5.xlarge m5.large saves 50%). AWS
 Compute Optimizer uses ML to analyze CloudWatch metrics and recommend optimal
 EC2, Auto Scaling, Lambda, ECS, and EBS configurations. Tools: Cost Explorer
 Rightsizing Recommendations, Trusted Advisor, third-party tools (CloudHealth, Apptio
 Cloudability). Establish rightsizing as a monthly FinOps review process.
```

<sub>Source: 300 aws questions</sub>

## 72. What is AWS Wavelength?

```text
Akhilesh Chaudhari  Page 39  TechShiksha

 Ans: Wavelength embeds AWS compute and storage at telecom providers' 5G networks,
 enabling ultra-low latency (single-digit milliseconds) for mobile applications by
 processing data at the edge near end users — eliminating backhaul to AWS regions. Use
 cases: real-time gaming, AR/VR, autonomous vehicles, live video streaming, and IoT
 applications needing < 10ms latency. Wavelength Zones appear as availability zones in
 your region — you deploy EC2 instances, ECS, and EKS worker nodes into Wavelength
 Zones. Traffic from 5G devices reaches Wavelength without traversing the internet.
 Carriers: Verizon, KDDI, SK Telecom, Vodafone.
```

<sub>Source: 300 aws questions</sub>

## 73. What is AWS Backup?

```text
AWS Backup is a centralized, managed backup service across AWS resources —
 EC2 AMIs, EBS, RDS, DynamoDB, EFS, FSx, Aurora, Storage Gateway, S3, VMware
 on-premises. Create Backup Plans with rules defining frequency (hourly to yearly),
 retention, lifecycle (transition to cold storage after X days), and target vault. Backup
 Policies via Organizations enforce backup rules across all accounts. Cross-region and
 cross-account copy for DR. Vault Lock (WORM) prevents backup deletion for
 compliance. Restore testing (automated restore + validation) verifies backup integrity.
 AWS Backup replaces custom backup scripts and provides unified compliance
 reporting for auditors.
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 74. Explain the concept of shift-left testing.

```text
Akhilesh Chaudhari                        Page 13    TechShiksha

 Ans: Shift-left testing moves quality assurance earlier in the development process —
 'shifting' tests left on the timeline toward development. Instead of testing only before
 deployment, tests run at every stage: unit tests on commit, integration tests in CI,
 security scans in build phase, performance tests in staging. Benefits: bugs found earlier
 are cheaper to fix, faster feedback loops, higher code quality. AWS CodeBuild integrates
 with SonarQube, Checkmarx, and OWASP ZAP for shift-left security testing. Tools like
 AWS CodeGuru Reviewer provide AI-powered code reviews automatically in PRs.
```

<sub>Source: 300 aws questions</sub>

## 75. What is AWS Security Hub?

```text
Akhilesh Chaudhari  Page 29  TechShiksha

 Ans: Security Hub provides a centralized security posture management view. It
 aggregates findings from GuardDuty, Inspector, Macie, IAM Access Analyzer, Firewall
 Manager, and third-party tools (CrowdStrike, Palo Alto) into a normalized format.
 Security Hub runs automated security checks against CIS AWS Foundations
 Benchmark, PCI-DSS, and AWS Foundational Security Best Practices. Findings are
 prioritized by severity. Integrates with EventBridge for automated remediation
 workflows. In multi-account Organizations setups, a designated Security Hub
 administrator account aggregates findings from all member accounts.
```

<sub>Source: 300 aws questions</sub>

## 76. What is AWS Cost Explorer?

```text
Cost Explorer is a cost analysis tool — visualize, understand, and manage AWS
 spending. Features: 13 months of historical data, hourly/daily/monthly granularity,
 filtering by service/tag/region/account, Savings Plans and Reserved Instance
 coverage reports, and rightsizing recommendations. RI Coverage and SP Utilization
 dashboards identify unused commitments. Cost Explorer API enables programmatic
 cost analysis. Use with Cost Allocation Tags (activate tags like Environment, Team,
 Project) to chargeback costs to business units. Forecasting predicts future costs based
 on historical patterns. Cost Anomaly Detection uses ML to alert on unexpected
 spending.
```

<sub>Source: 300 aws questions</sub>

## 77. What is AWS Config?

```text
Akhilesh Chaudhari  Page 21  TechShiksha

 Ans: AWS Config continuously monitors and records AWS resource configurations and
 changes. It evaluates resources against Config Rules (managed rules like
 s3-bucket-public-read-prohibited or custom Lambda-backed rules). Use cases:
 compliance auditing (prove resources have been correctly configured), security
 analysis (detect misconfigured security groups), change management (who changed
 what and when), and troubleshooting (configuration history). Conformance Packs
 bundle multiple rules for compliance frameworks like CIS, PCI-DSS, or HIPAA. Config
 integrates with Security Hub for centralized security findings.
```

<sub>Source: 300 aws questions; devops interview</sub>

## 78. Explain VPC Flow Logs.

```text
VPC Flow Logs capture IP traffic information at the VPC, subnet, or ENI level.
 Fields: source/destination IP and port, protocol, packets, bytes, action
 (ACCEPT/REJECT), and more. Use cases: network troubleshooting (why is traffic being
 rejected), security analysis (detect port scanning, unusual traffic patterns), compliance
 auditing, and cost optimization (identify cross-AZ data transfer). Flow Logs go to
 CloudWatch Logs or S3. Query with CloudWatch Logs Insights or Athena (for S3).
 Enable at VPC level for comprehensive coverage. Custom flow log formats add fields
 like traffic type, pkt-srcaddr (true source through NAT), and connection tracking state.
```

<sub>Source: 300 aws questions</sub>

## 79. Explain AWS Landing Zone and Control Tower.

```text
Akhilesh Chaudhari  Page 23  TechShiksha

 Ans: A Landing Zone is a well-architected, multi-account AWS environment baseline —
 provides networking (hub-and-spoke VPC), identity (SSO), logging (centralized
 CloudTrail/Config), and security guardrails. AWS Control Tower automates Landing
 Zone setup — it creates a management account, Log Archive account, and Audit
 account. Account Factory (based on Service Catalog) provisions new accounts with
 pre-configured baselines. Guardrails are mandatory (enforced via SCPs) or strongly
 recommended policies. Controls library includes 500+ proactive, preventive, and
 detective controls aligned with AWS best practices.
```

<sub>Source: 300 aws questions</sub>

## 80. What are CloudWatch Logs and how do you analyze them?

```text
Akhilesh Chaudhari  Page 25  TechShiksha

 Ans: CloudWatch Logs centralizes logs from EC2 (via CloudWatch Agent), Lambda
 (automatic), ECS, EKS, API Gateway, and more. Concepts: Log Group
 (application/service), Log Stream (individual instance/function). CloudWatch Logs
 Insights provides SQL-like query language — fields @timestamp, @message, parse,
 filter, stats, sort, limit. Example: filter @message like /ERROR/ | stats count(*) as errors
 by bin(5m). Log metric filters extract numeric values from logs and create CloudWatch
 metrics for alarming. Export logs to S3 for long-term storage; use Kinesis Firehose for
 real-time streaming to OpenSearch or S3.
```

<sub>Source: 300 aws questions</sub>

## 81. What is AWS EventBridge?

```text
EventBridge is a serverless event bus that connects applications via events.
 Components: Event Bus (default AWS bus for AWS service events, custom bus for your
 events, partner event buses for SaaS like Zendesk/Datadog), Rules (event patterns that
 route matching events to targets), Targets (Lambda, SQS, SNS, Step Functions, API
 Gateway, Kinesis, EC2, ECS — 20+ targets), Pipes (point-to-point integration with
 filtering and enrichment), and Schema Registry (auto-discovers event schemas for code
 generation). Use cases: React to AWS resource changes (EC2 state change), trigger
 deployments on CodeCommit push, scheduled jobs (cron), and SaaS integration.
```

<sub>Source: 300 aws questions</sub>

## 82. What is Amazon FSx?

```text
FSx provides fully managed, high-performance file systems. FSx for Windows File
 Server: SMB protocol, Active Directory integration, Windows NTFS — for Windows
 workloads, .NET apps, SQL Server, home directories. FSx for Lustre: parallel file system
 for HPC, ML training, video processing — integrates with S3 as a data repository,
 sub-millisecond latency, hundreds of GB/s throughput. FSx for NetApp ONTAP:
 multi-protocol (NFS, SMB, iSCSI), data management features (snapshots, cloning,
 tiering), SnapMirror for cross-region replication. FSx for OpenZFS: Linux-based
 workloads, NFS. Use FSx when workloads require specific filesystem protocols beyond
 EFS.
```

<sub>Source: 300 aws questions</sub>

## 83. Explain immutable infrastructure.

```text
Immutable infrastructure means servers are never modified after deployment —
 instead of patching or updating in-place, you build a new image and replace the old
 one. Benefits: eliminates configuration drift (servers diverging from their intended
 state), faster rollbacks (switch to previous AMI), consistent environments, and simpler
 troubleshooting. AWS implementation: build a new AMI with Packer when app changes,
 update the Launch Template, and perform an Auto Scaling rolling update to replace
 instances. All state is stored externally (RDS, ElastiCache, S3). Containers (Docker) are
 inherently immutable — you replace containers, not modify them.
```

<sub>Source: 300 aws questions</sub>

## 84. What is AWS GuardDuty?

```text
GuardDuty is a threat detection service that continuously monitors CloudTrail,
 VPC Flow Logs, and DNS logs using ML and threat intelligence to identify malicious
 activity. It detects: compromised EC2 instances (communicating with known C2
 servers), credential compromise (unusual API calls from unexpected locations),
 privilege escalation attempts, cryptomining, data exfiltration, and IAM anomalies.
 Findings appear in GuardDuty console and EventBridge for automated remediation
 (quarantine compromised instances, revoke IAM credentials). No agents required —
 fully managed, low-latency detection. Enable in all regions via Organizations
 integration.
```

<sub>Source: 300 aws questions</sub>

## 85. What is AWS Certificate Manager (ACM)?

```text
Akhilesh Chaudhari  Page 32  TechShiksha

 Ans: ACM provisions, manages, and renews SSL/TLS certificates for AWS services. It
 offers free public certificates for domains you control — validated via DNS
 (recommended, auto-renewals with Route 53) or email. Certificates are deployed to
 ALB, CloudFront, API Gateway, and NLB. ACM Private CA issues private certificates for
 internal services, mTLS, and code signing. Key benefits: automatic renewal (ACM
 renews certificates 60 days before expiration), no certificate private key management
 (private keys are never accessible — ACM manages them), and integration with Route
 53 for DNS validation in seconds.
```

<sub>Source: 300 aws questions</sub>

## 86. What is AWS Global Accelerator?

```text
Global Accelerator improves global application performance using AWS's private
 backbone network. Users connect to the nearest AWS edge location via Anycast IP
 addresses, then traffic routes to your application endpoint (ALB, NLB, EC2, Elastic IP)
 over AWS's high-performance network — avoiding congested public internet paths.
 Benefits: up to 60% improved latency for global users, automatic failover between
 regions in < 30 seconds, DDoS protection via Shield Standard, and static IP addresses (2
 Anycast IPs per accelerator). Compare to CloudFront: CloudFront caches content at
 edge; Global Accelerator proxies traffic to origin with TCP/UDP support.
```

<sub>Source: 300 aws questions; all devops interview; devops over all/1785088563664</sub>

## 87. What is the ELK Stack and how is it used on AWS?

```text
Akhilesh Chaudhari  Page 24  TechShiksha

 Ans: ELK Stack consists of Elasticsearch (search/analytics engine), Logstash (data
 ingestion pipeline), and Kibana (visualization dashboard). On AWS, Amazon OpenSearch
 Service (formerly Elasticsearch Service) is the managed option. Log pipeline:
 application CloudWatch Logs Lambda or Kinesis Firehose OpenSearch Kibana
 dashboards. Use Firehose for high-throughput log delivery with automatic batching
 and compression. OpenSearch supports full-text search, complex aggregations, and
 anomaly detection. Alternative: use CloudWatch Logs Insights for simpler ad-hoc log
 querying without the OpenSearch overhead.
```

<sub>Source: 300 aws questions</sub>

## 88. What is AWS Transit Gateway?

```text
Akhilesh Chaudhari  Page 36  TechShiksha

 Ans: Transit Gateway is a regional network hub that connects VPCs and on-premises
 networks. Instead of VPC peering (N*(N-1)/2 connections for N VPCs — complex mesh),
 Transit Gateway creates a hub-and-spoke topology — all VPCs connect to the TGW.
 Supports: VPC attachments, VPN connections, Direct Connect Gateways, SD-WAN (via
 third-party appliances), and inter-region peering between TGWs. Route Tables on
 TGW control VPC-to-VPC connectivity (isolate prod from dev). Multicast support for
 media streaming. Bandwidth up to 50 Gbps per VPC attachment. Simplifies network
 management at enterprise scale.
```

<sub>Source: 300 aws questions</sub>

## 89. What are Lambda Layers?

```text
Lambda Layers are ZIP archives containing libraries, runtime dependencies, or
 custom runtimes that can be shared across multiple Lambda functions. Benefits: reduce
 deployment package size (layers are stored separately, functions reference them),
 share common code (utility libraries, security SDKs) across functions, and separate
 concerns. A function can reference up to 5 layers. Layers are extracted to /opt in the
 execution environment. Public layers (AWS SDK, AWS Data Wrangler) are maintained
 by AWS. Best practice: put large, stable dependencies (numpy, pandas) in layers; keep
 business logic in the function package for fast deployments.
```

<sub>Source: 300 aws questions</sub>

## 90. What is AWS Inspector?

```text
Inspector is an automated vulnerability management service. Inspector v2
 continuously scans: EC2 instances (OS packages and software vulnerabilities using CVE
 database), ECR container images (on push and continuously for new CVEs), and Lambda
 functions (code vulnerabilities and outdated packages). It prioritizes findings by
 exploitability and environmental context, not just CVSS score. Integrates with Security
 Hub and EventBridge for automated patching workflows. Enable once — Inspector
 automatically discovers and scans new resources as they're launched. Replace legacy
 periodic scans with continuous, automated vulnerability detection.
```

<sub>Source: 300 aws questions</sub>

## 91. What is the serverless architecture pattern?

```text
Serverless architecture means building and running applications without
 managing servers. Cloud provider handles provisioning, scaling, patching, and HA. You
 pay only for actual execution (no idle capacity cost). AWS serverless stack: Lambda
 (compute), API Gateway (HTTP API), DynamoDB (database), S3 (storage),
 SQS/SNS/EventBridge (messaging), Cognito (authentication), Step Functions
 (workflow orchestration), AppSync (GraphQL). Benefits: no server management,
 automatic scaling to zero, pay-per-use, faster time to market. Challenges: cold starts,
 execution limits, debugging complexity, vendor lock-in, and stateless design
 requirements.
```

<sub>Source: 300 aws questions</sub>

## 92. What is Route 53 Resolver?

```text
Route 53 Resolver provides DNS resolution for VPCs. Inbound Endpoints allow
 on-premises DNS servers to forward queries for AWS resources to Route 53 Resolver.
 Outbound Endpoints allow VPC resources to forward queries for on-premises domains
 to on-premises DNS servers — enabling split-horizon DNS. Resolver Rules define
 forwarding rules (domain DNS server). DNS Firewall (Route 53 Resolver DNS Firewall)
 blocks DNS queries to malicious domains — uses AWS managed domain lists (malware,
 botnet C2 servers) or custom domain lists. Essential for hybrid cloud architectures
 where on-premises systems need to resolve AWS resources and vice versa.
```

<sub>Source: 300 aws questions</sub>

## 93. What is IAM Access Analyzer?

```text
IAM Access Analyzer identifies resources shared with external principals — finding
 unintended public or cross-account access. It analyzes resource-based policies on S3
 buckets, IAM roles, KMS keys, Lambda functions, SQS queues, and Secrets Manager
 secrets. Findings show the external principal, access level, and source (internet, specific
 account, organization). Policy Validation checks IAM policies against best practices and
 suggests improvements. Unused access analyzer identifies IAM roles, users, and
 permissions not used in the last 90 days — helps right-size permissions. Archive
 findings once reviewed and confirmed intentional.
```

<sub>Source: 300 aws questions</sub>

## 94. What is AWS WAF?

```text
Akhilesh Chaudhari  Page 30  TechShiksha

 Ans: WAF (Web Application Firewall) protects web applications from common exploits
 — SQL injection, cross-site scripting (XSS), HTTP floods, bot traffic, and OWASP Top 10
 vulnerabilities. Deploy WAF on ALB, CloudFront, API Gateway, or AppSync. Rules:
 IP-based (block specific IPs/ranges), Rate-based (limit requests per IP per 5 minutes),
 Managed Rule Groups (AWS or Marketplace — pre-built rules for OWASP, Bot Control,
 Account Takeover Prevention, Fraud Control). WAF Logs go to S3, CloudWatch Logs, or
 Kinesis Firehose for analysis. Use Shield Advanced for DDoS protection combined with
 WAF.
```

<sub>Source: 300 aws questions; aws/AWS Interview Guide (Practical + Scenario Based) ; devops interview</sub>

## 95. What is AWS Cognito?

```text
Cognito provides authentication, authorization, and user management for
 web/mobile apps. Two components: User Pools (user directory — signup/signin, MFA,
 social identity federation with Google/Facebook/Apple, SAML federation with
 enterprise IdPs, JWT tokens for API authorization), App Clients (OAuth 2.0
 authorization code flow). Identity Pools (Federated Identities — exchange User Pool
 tokens or social IdP tokens for temporary AWS credentials via STS, enabling direct AWS
 service access from frontend without backend proxy). Use Cognito User Pools + API
 Gateway + Lambda + DynamoDB for a fully serverless, auth-protected application.
```

<sub>Source: 300 aws questions</sub>

## 96. What is AWS Database Migration Service (DMS)?

```text
DMS migrates databases to AWS with minimal downtime. Supports: homogeneous
 migrations (MySQL RDS MySQL) and heterogeneous migrations (Oracle Aurora, SQL
 Server PostgreSQL). How it works: create replication instance (EC2 for migration
 compute), define source and target endpoints, create task (Full Load, CDC — Change
 Data Capture, or both). Full Load + CDC: copies existing data then replicates ongoing
 changes, allowing you to keep source running until cutover. AWS Schema Conversion
 Tool (SCT) converts schemas and stored procedures between database engines. DMS is
 also used for continuous replication to data warehouses and Kafka.
```

<sub>Source: 300 aws questions</sub>

## 97. What are CloudFormation StackSets?

```text
StackSets extend CloudFormation stacks across multiple AWS accounts and
 regions from a single operation. Use cases: deploy baseline security controls
 (CloudTrail, Config, GuardDuty) across all accounts in an AWS Organization,
 standardize VPC configurations, enforce tagging policies. StackSets use
 service-managed permissions (AWS Organizations integration) or self-managed
 permissions (IAM roles). Operations: CreateStackInstances, UpdateStackInstances,
 DeleteStackInstances — all operate across target account/region combinations. Drift
 detection works at StackSet level. Automatic deployment to new accounts when they
 join an OU.
```

<sub>Source: 300 aws questions</sub>

## 98. Explain AWS Reserved Instances.

```text
Reserved Instances (RIs) provide up to 72% discount over On-Demand for EC2,
 RDS, ElastiCache, Redshift, and OpenSearch in exchange for a 1 or 3-year commitment.
 Payment options: All Upfront (highest discount), Partial Upfront, No Upfront (lowest
 discount). Types: Standard RIs (highest discount, specific instance family/region/OS),
 Convertible RIs (lower discount but can change instance family, OS, tenancy — more
 flexibility). RI Marketplace allows selling unused Standard RIs. RIs apply automatically
 to matching usage. Prefer Savings Plans over EC2 Standard RIs for flexibility, but use
 RDS RIs for database cost optimization.
```

<sub>Source: 300 aws questions</sub>

## 99. What is AWS Health Dashboard?

```text
AWS Health Dashboard provides personalized information about AWS service
 events affecting your account. Personal Health Dashboard shows: events impacting
 your specific resources (not just general service degradation), upcoming maintenance
 windows, planned lifecycle events (deprecations), and security bulletins. AWS Health
 API allows programmatic access — use it to automate responses (e.g., EventBridge rule
 triggers Lambda when an EC2 host retirement event occurs, automatically stopping
 and restarting the instance on a new host). Integrate with Slack or PagerDuty via
 EventBridge for real-time notifications to on-call teams.
```

<sub>Source: 300 aws questions</sub>

## 100. What is the AWS Well-Architected Framework?

```text
The Well-Architected Framework provides AWS best practices across six pillars:
 Operational Excellence (run and monitor systems, continuous improvement), Security
 (protect data, systems, assets), Reliability (ability to recover from failures, meet
 demand), Performance Efficiency (use resources efficiently), Cost Optimization (avoid
 unnecessary costs), and Sustainability (minimize environmental impact). The
 Well-Architected Tool in AWS console runs reviews against these pillars, identifying
 high-risk issues (HRIs) and generating improvement plans. Use it for new workload
 design and periodic reviews of existing architectures.
```

<sub>Source: 300 aws questions</sub>

## 101. What is AWS KMS and how does it work?

```text
KMS (Key Management Service) is a managed service for creating and controlling
 cryptographic keys. KMS Keys (formerly CMKs): AWS Managed (created and rotated by
 AWS for each service), Customer Managed (you create, control, and optionally rotate
 annually), and External (import your own key material). Envelope Encryption: KMS
 generates a Data Encryption Key (DEK), encrypts data with the DEK, then encrypts the
 DEK with the KMS key — only the encrypted DEK is stored. Services using KMS: S3,
 EBS, RDS, DynamoDB, Secrets Manager, CloudTrail. All KMS API calls logged in
 CloudTrail. Key policies and grants control who can use keys.
```

<sub>Source: 300 aws questions; devops interview</sub>

## 102. What is AWS Macie?

```text
Macie is a data security service that uses ML to automatically discover, classify,
 and protect sensitive data in S3. It identifies PII (personally identifiable information —
 names, addresses, SSNs, credit card numbers), financial data, and credentials in S3
 buckets. Macie also identifies security risks: publicly accessible buckets, unencrypted
 buckets, cross-account access. Findings sent to Security Hub and EventBridge. Use
 cases: GDPR/HIPAA compliance, data lake security, breach prevention. Macie samples
 data (doesn't scan every byte) and assigns confidence scores. Schedule sensitive data
 discovery jobs or run on-demand.
```

<sub>Source: 300 aws questions</sub>

## 103. What is AWS Proton?

```text
AWS Proton is a managed deployment service for container and serverless
 applications, targeting platform engineering teams. Platform teams create environment
 and service templates (CloudFormation or Terraform) that developers self-service to
 deploy standardized infrastructure. Templates enforce organizational standards for
 networking, security, monitoring, and deployment. Developers don't need to know
 CloudFormation — they just select a template and deploy. Proton manages template
 versioning and propagates updates to services when templates change. Ideal for large
 organizations standardizing infrastructure across teams.
```

<sub>Source: 300 aws questions</sub>

## 104. What is Amazon Managed Service for Prometheus (AMP)?

```text
Akhilesh Chaudhari  Page 26  TechShiksha

 Ans: AMP is a fully managed, Prometheus-compatible monitoring service for container
 metrics. Prometheus is the CNCF standard for Kubernetes metrics collection. AMP
 eliminates the need to manage Prometheus servers, storage, and HA. ADOT Collector
 or Prometheus with remote_write scrapes EKS pod metrics and sends to AMP
 workspace. Metrics are queried using PromQL in Grafana (Managed Grafana integrates
 natively with AMP). AMP retains data for 150 days, with configurable alerting rules that
 trigger SNS. Use AMP + Managed Grafana for the fully managed Prometheus/Grafana
 stack on AWS.
```

<sub>Source: 300 aws questions</sub>

## 105. What is Amazon Aurora and its advantages?

```text
Aurora is AWS's cloud-native relational database — MySQL and PostgreSQL
 compatible, up to 5x faster than MySQL and 3x faster than PostgreSQL at 1/10th the
 cost of commercial databases. Architecture: storage (distributed across 6 copies in 3
 AZs, auto-healing, grows in 10GB increments up to 128TB) is separate from compute
 (instances). Features: Aurora Serverless v2 (scales capacity in fractions of ACUs, from 0
 to 128 ACUs in seconds), Global Database (cross-region replication < 1 second RPO, < 1
 minute RTO), parallel query, Babelfish (SQL Server T-SQL compatibility). Use Aurora for
 new relational workloads requiring HA.
```

<sub>Source: 300 aws questions</sub>

## 106. What is Amazon ECS and how do tasks work?

```text
ECS (Elastic Container Service) is AWS's container orchestration service. Key
 concepts: Task Definition (blueprint — Docker image, CPU/memory, environment
 variables, volumes, IAM task role), Task (running instance of a task definition), Service
 (ensures N tasks run continuously, integrates with ALB for traffic distribution), Cluster
 (logical grouping of tasks — EC2 or Fargate). ECS Services support rolling updates and
 blue/green deployments via CodeDeploy. Container insights provides CloudWatch
 monitoring. ECS is simpler than EKS and deeply integrated with AWS services like
 Secrets Manager, Service Discovery, and IAM.
```

<sub>Source: 300 aws questions</sub>

## 107. Explain container security best practices on AWS.

```text
Container security layers: Image Security (use minimal base images like
 Alpine/Distroless, scan with ECR Image Scanning or Trivy, enable tag immutability,
 sign images with Notary), Runtime Security (run containers as non-root user, use
 read-only root filesystem, drop unnecessary Linux capabilities, use Seccomp profiles),
 Network Security (restrict pod-to-pod traffic with Kubernetes NetworkPolicies, use
 VPC CNI for pod-level security groups on EKS), IAM (use IRSA for least-privilege pod
 permissions, never pass host IAM role to containers), and Secrets (use Secrets Manager,
 not environment variables for sensitive data).
```

<sub>Source: 300 aws questions; devops over all/Ace Your DevOps Interview</sub>

## 108. What is AWS Systems Manager (SSM)?

```text
SSM is a unified operations hub for AWS resources — no SSH required. Key
 features: Session Manager (browser-based or CLI shell access to EC2 without opening
 port 22, full audit trail via CloudTrail), Run Command (execute scripts/commands
 across multiple instances), Patch Manager (automated OS patching with maintenance
 windows), State Manager (enforce desired configuration state), Parameter Store
 (centralized config and secrets storage), Inventory (collect software/hardware
 inventory from instances), and Automation (runbooks for common operational tasks
 like AMI creation). SSM Agent must be installed on EC2 instances.
```

<sub>Source: 300 aws questions</sub>

## 109. What is AWS Budgets?

```text
AWS Budgets lets you set custom cost and usage budgets with alerts. Budget
 types: Cost (total spend), Usage (service-specific units — EC2 hours, S3 GB), RI/SP
 Utilization, RI/SP Coverage. Alerts: Actual (when spend exceeds threshold) or
 Forecasted (when predicted to exceed). Actions: automatically apply IAM policies, SCP,
 or run SSM Automation when budget thresholds are reached (e.g., restrict EC2
 launches when budget is 80% consumed). Budgets Reports schedule
 daily/weekly/monthly email summaries. Use budget filters (service, region, tag,
 account) for granular tracking. Ideal for chargeback and showback reporting.
```

<sub>Source: 300 aws questions</sub>

## 110. What is a CloudWatch Dashboard?

```text
CloudWatch Dashboards are customizable views of metrics from multiple services
 and regions in a single pane. You add widgets: Line/Bar charts (metric trends), Number
 (current value), Alarm Status, Logs Insights results, or custom text/markdown.
 Dashboards support variables for filtering by account, region, or custom dimensions.
 Cross-account/cross-region dashboards consolidate metrics from multiple AWS
 accounts. Export dashboards as JSON for version control and sharing. Automatic
 Dashboards (pre-built by AWS) provide instant visibility for services like EC2, RDS,
 Lambda, and API Gateway without any configuration.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; 300 aws questions</sub>

## 111. What is Amazon OpenSearch Service?

```text
OpenSearch Service is a managed, scalable search and analytics service based on
 OpenSearch (Apache 2.0 fork of Elasticsearch). Use cases: log analytics, full-text search,
 real-time application monitoring, security analytics. Features: managed cluster
 provisioning, automated backups, OpenSearch Dashboards (Kibana equivalent),
 encryption at rest/transit, VPC isolation, fine-grained access control with IAM and
 internal user database, and UltraWarm/Cold storage tiers for cost optimization. Ingest
 data via Kinesis Firehose, Lambda, or Logstash. Scale by adding nodes or enabling
 auto-tune for performance optimization.
```

<sub>Source: 300 aws questions</sub>

## 112. What is AWS VPN?

```text
AWS provides two VPN options: Site-to-Site VPN (encrypted IPsec tunnel between
 on-premises network and VPC via Virtual Private Gateway or Transit Gateway — two
 tunnels for redundancy, up to 1.25 Gbps per tunnel, BGP or static routing), and Client
 VPN (OpenVPN-based managed service enabling remote users to securely access AWS
 and on-premises resources — scales to thousands of concurrent users, mutual
 certificate authentication or Active Directory/SAML). VPN is the low-cost option for
 internet-based encrypted connectivity. For consistent performance, use Direct
 Connect; add VPN as backup or encryption layer.
```

<sub>Source: 300 aws questions</sub>

## 113. What is Amazon ECR and how do you use it?

```text
Akhilesh Chaudhari  Page 14  TechShiksha

 Ans: ECR (Elastic Container Registry) is AWS's fully managed Docker container registry.
 It integrates with IAM for authentication — you log in via aws ecr get-login-password
 command. Repositories are private by default; public repos exist in ECR Public Gallery.
 Key features: image scanning (basic or enhanced with Inspector), lifecycle policies
 (auto-delete old images), image tag immutability (prevent tag overwrites), replication
 (cross-region or cross-account), and encryption at rest with KMS. Use ECR to store
 images for ECS, EKS, and Lambda container deployments.
```

<sub>Source: 300 aws questions</sub>

## 114. What is AWS X-Ray?

```text
X-Ray provides distributed tracing for applications — it traces requests as they
 travel through microservices, Lambda, API Gateway, DynamoDB, and more. The X-Ray
 SDK instruments your application code to emit trace data. X-Ray Daemon collects and
 batches trace data before sending to X-Ray service. Service Map visualizes your
 architecture with latency and error rates per service. Trace analysis identifies
 bottlenecks, errors, and throttling. Sampling rules control what percentage of requests
 are traced (to manage cost). AWS X-Ray integrates with ECS, Lambda, EC2, API
 Gateway, and EKS (via ADOT Collector).
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops interview</sub>

## 115. What is AWS Firewall Manager?

```text
Firewall Manager is a centralized security management service for multi-account,
 multi-region environments. It enforces WAF rules, Shield Advanced protections,
 Security Groups, Network Firewalls, and Route 53 Resolver DNS Firewall policies across
 all accounts in an Organization. When new accounts join or new resources are created,
 Firewall Manager automatically applies security policies. Audit policies identify
 non-compliant resources. Use cases: ensure all ALBs have WAF, ensure all EC2
 instances have compliant security groups, enforce VPC network firewall rules. Requires
 Security Hub and Organizations.
```

<sub>Source: 300 aws questions</sub>

## 116. What is AWS Service Catalog?

```text
Service Catalog allows organizations to create and manage approved
 CloudFormation templates as Products in a Portfolio. Administrators create
 standardized products (pre-approved EC2 setups, RDS configurations, VPC templates);
 end users self-service provision them without needing CloudFormation expertise.
 Governance: administrators control which products are available to which teams via
 Portfolio sharing and IAM constraints. Launch constraints allow products to be
 provisioned with elevated permissions. Integrates with Config for compliance. Reduces
 time-to-provision while maintaining security standards.
```

<sub>Source: 300 aws questions</sub>

## 117. What is AWS Organizations and SCPs?

```text
Organizations lets you manage multiple AWS accounts centrally. Hierarchy:
 Management Account Organizational Units (OUs — e.g., Production, Sandbox,
 Security) Member Accounts. Service Control Policies (SCPs) are permission guardrails
 applied to OUs or accounts — they restrict what actions IAM users and roles can
 perform, even if they have permissive IAM policies. Example SCP: deny all actions
 outside us-east-1 (data residency), deny S3 bucket public access, require MFA for IAM
 user changes. SCPs don't grant permissions — they only restrict. Use with Control
 Tower Guardrails for comprehensive governance.
```

<sub>Source: 300 aws questions</sub>

## 118. What is AWS Glue?

```text
Glue is a fully managed ETL (Extract, Transform, Load) service. Components: Data
 Catalog (centralized metadata repository — tables, schemas, partitions — shared by
 Athena, Redshift Spectrum, EMR), Crawlers (automatically infer schema from S3, RDS,
 DynamoDB, JDBC sources), ETL Jobs (PySpark or Scala Spark for data transformation,
 generated or custom code), Triggers (schedule or event-based job execution), and Glue
 DataBrew (visual, no-code data preparation). Glue Studio provides visual ETL job
 designer. Use Glue for data lake ETL pipelines, data catalog management, and
 integrating diverse data sources.
```

<sub>Source: 300 aws questions</sub>

## 119. What is VPC Peering?

```text
VPC Peering creates a direct network connection between two VPCs — traffic uses
 the AWS backbone, never transits the internet. Peered VPCs can communicate using
 private IPs as if in the same network, but CIDRs must not overlap. VPC Peering is
 non-transitive — if VPC A peers with B, and B peers with C, A cannot reach C via B.
 Limitations: no bandwidth limits (scales with instance type), no transitive routing, no
 edge-to-edge routing (can't use VPN or Direct Connect from peered VPC). Use Transit
 Gateway for complex multi-VPC topologies. Peering works across accounts and regions
 (inter-region peering).
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; 300 aws questions; all devops interview; aws/250awsinterview; aws/AWS-2; devops over all/1785088563664</sub>

## 120. What is AWS App Mesh?

```text
App Mesh is a service mesh that provides application-level networking for
 microservices. It uses Envoy proxy sidecars alongside each service to control traffic
 flow, implement circuit breaking, retries, timeouts, and canary routing — without
 changing application code. Features: traffic splitting (route X% to service-v2), mutual
 TLS between services, distributed tracing via X-Ray, and metrics via CloudWatch. App
 Mesh abstracts away service discovery and resilience patterns. Use it when you have
 complex microservices with fine-grained traffic control needs. AWS now also supports
 Gateway API for EKS.
```

<sub>Source: 300 aws questions</sub>

## 121. What is Karpenter?

```text
Akhilesh Chaudhari  Page 18  TechShiksha

 Ans: Karpenter is an open-source node provisioner for Kubernetes, created by AWS.
 Unlike Cluster Autoscaler (which scales ASGs), Karpenter directly calls EC2 APIs to
 provision the right node for pending pods — selecting optimal instance types based on
 pod requirements. Benefits: faster node provisioning (30 seconds vs 3+ minutes),
 bin-packing (selects cheapest instance types), Spot instance support with automatic
 fallback, and scheduled de-provisioning. Karpenter is the recommended node
 autoscaler for EKS, replacing Cluster Autoscaler for most use cases.
```

<sub>Source: 300 aws questions; devops interview</sub>

## 122. What is AWS Cost Anomaly Detection?

```text
Cost Anomaly Detection uses ML to continuously monitor your AWS costs and
 identify unusual spending. It learns your spending patterns and alerts when costs
 deviate significantly — detecting compromised credentials causing unexpected EC2
 launches, misconfigured Auto Scaling, runaway data transfer, or sudden Spot price
 spikes. Configure monitors by AWS Service, Member Account, Cost Allocation Tag, or
 Cost Category. Set alert thresholds (e.g., alert if anomaly > $100 or 30% above
 expected). Alerts via SNS/email include root cause analysis identifying the service and
 usage type driving the anomaly.
```

<sub>Source: 300 aws questions</sub>

## 123. What is AWS Trusted Advisor?

```text
Trusted Advisor is an automated best practices recommendation service. It checks
 your AWS account across five categories: Cost Optimization (idle EC2, unused EIPs,
 underutilized RDS), Security (open security groups, MFA on root, S3 bucket
 permissions), Fault Tolerance (no Multi-AZ RDS, insufficient Auto Scaling capacity),
 Performance (high EC2 utilization, CloudFront misconfiguration), and Service Limits
 (approaching AWS service quotas). Basic checks are free; Business and Enterprise
 Support plans unlock all checks and Trusted Advisor API. Set up weekly Trusted Advisor
 notifications via email.
```

<sub>Source: 300 aws questions; devops interview</sub>

## 124. What is a rollback strategy in deployments?

```text
A rollback returns the system to the last known good state when a deployment
 fails. Strategies: Automated Rollback (CodeDeploy triggers rollback if CloudWatch
 alarm breaches during deployment), Manual Rollback (redeploy previous version),
 Blue/Green Rollback (switch traffic back to Blue environment instantly), Git Revert
 (revert commit and redeploy). Best practice: define rollback criteria upfront (error rate
 threshold, latency, health check failures), test rollback procedures regularly, maintain
 at least 2 previous deployment artifacts, and practice rollbacks in non-production
 environments.
```

<sub>Source: 300 aws questions</sub>

## 125. What is the difference between Terraform and CloudFormation?

```text
CloudFormation is AWS-native, deeply integrated, free, and supports all AWS
 services on day of launch. Terraform is multi-cloud (AWS, Azure, GCP, 1000+
 providers), uses HCL (more readable than JSON/YAML), has a larger community, and
 supports advanced logic with loops and conditionals. CloudFormation has better
 AWS-specific features (StackSets, Drift Detection, Service Catalog integration).
 Terraform requires state management. For AWS-only organizations, CloudFormation is
 often preferred; for multi-cloud, Terraform is standard. AWS CDK bridges the gap —
 code-first with CloudFormation backend.
```

<sub>Source: 300 aws questions; devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 126. What is AWS Distro for OpenTelemetry (ADOT)?

```text
ADOT is AWS's distribution of the OpenTelemetry project — a vendor-neutral,
 open-source observability framework for collecting traces, metrics, and logs. ADOT
 Collector runs as a sidecar (ECS/EKS) or agent (EC2), receiving telemetry from
 applications via OTLP protocol and exporting to AWS X-Ray, CloudWatch, and Amazon
 Managed Prometheus. OpenTelemetry SDKs (available for Java, Python, Node.js, .NET,
 Go) instrument application code. ADOT enables multi-backend observability — same
 instrumentation exports to X-Ray AND Datadog without code changes. It's the
 future-proof observability standard.
```

<sub>Source: 300 aws questions</sub>

## 127. What are AWS Savings Plans?

```text
Savings Plans provide up to 66% savings over On-Demand pricing in exchange for
 a commitment to consistent usage (measured in $/hour) for 1 or 3 years. Types:
 Compute Savings Plans (most flexible — applies to any EC2 instance, Lambda, Fargate,
 regardless of region, family, OS), EC2 Instance Savings Plans (highest discount —
 specific instance family in a region), SageMaker Savings Plans. Unlike Reserved
 Instances, Savings Plans automatically apply as you change instance types or migrate
 workloads to Fargate. Recommendation: start with Compute Savings Plans to cover
 baseline, not peak usage.
```

<sub>Source: 300 aws questions</sub>

## 128. What is Amazon Managed Grafana?

```text
Amazon Managed Grafana is a fully managed Grafana service — AWS handles
 provisioning, patching, scaling, and high availability. Grafana is the leading open-source
 visualization platform for metrics and logs. Managed Grafana integrates with AWS data
 sources out-of-the-box: CloudWatch, X-Ray, OpenSearch, Athena, Timestream, and
 third-party sources like Prometheus, InfluxDB, and Datadog. Authentication via AWS
 SSO or SAML. Use it for unified dashboards combining AWS metrics with application
 metrics, creating NOC-style operational dashboards, and on-call runbook integration
 with PagerDuty.
```

<sub>Source: 300 aws questions</sub>

## 129. What is AWS Shield?

```text
Shield provides DDoS protection. Shield Standard is free, automatic, protects all
 AWS resources against common Layer 3/4 attacks (SYN floods, UDP reflection). Shield
 Advanced (paid — $3,000/month + data transfer) adds: Layer 7 DDoS protection (HTTP
 floods), real-time attack visibility, DDoS cost protection (no surge charges during
 attacks), access to AWS DDoS Response Team (DRT), and WAF integration for
 automatic rule creation during attacks. Protects EC2 EIPs, ELB, CloudFront, Route 53,
 and Global Accelerator. Use Shield Advanced for mission-critical, revenue-generating
 applications.
```

<sub>Source: 300 aws questions; aws/AWS Interview Guide (Practical + Scenario Based) ; devops interview</sub>

## 130. What is Packer and how is it used?

```text
Packer (by HashiCorp) automates machine image creation — builds identical AMIs,
 Docker images, or VMware images from a single template. A Packer template defines:
 source (base AMI, region, instance type), builders (where to build), provisioners (shell
 scripts, Ansible playbooks, Chef cookbooks to configure the image), and
 post-processors (compress, push to registry). In CI/CD: Packer runs in CodeBuild,
 bakes the application into an AMI, tags it with build number, and stores the AMI ID in
 Parameter Store for Auto Scaling Group updates. This enables immutable
 infrastructure patterns.
```

<sub>Source: 300 aws questions</sub>

## 131. What is AWS Fargate?

```text
Fargate is serverless compute for containers — you run ECS tasks or EKS pods
 without managing EC2 instances. AWS handles OS patching, capacity provisioning, and
 node management. You specify CPU and memory per task; Fargate provisions
 appropriate compute. Benefits: no node management, per-second billing, strong task
 isolation (each task gets its own kernel), and automatic scaling. Fargate is ideal for
 variable workloads, batch jobs, and teams without infrastructure expertise. Trade-offs:
 higher per-unit cost than EC2, no GPU support, and some K8s features unavailable in
 Fargate.
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 132. What is Ansible and how is it used with AWS?

```text
Ansible is an agentless configuration management and automation tool — uses
 SSH/WinRM to connect to servers and YAML Playbooks to define desired state. AWS
 modules (amazon.aws collection) manage EC2 instances, S3 buckets, RDS, security
 groups, and more. Dynamic inventory fetches running EC2 instances by tags. Ansible
 complements IaC: Terraform provisions infrastructure, Ansible configures servers
 (install packages, deploy apps, configure services). Use cases: OS hardening, application
 deployment, configuration drift remediation. Ansible Tower/AWX provides GUI and
 scheduling.
```

<sub>Source: 300 aws questions</sub>

## 133. What is Kinesis and how is it used for log streaming?

```text
Kinesis is AWS's real-time data streaming platform. Components: Kinesis Data
 Streams (durable, ordered stream — producers put records, consumers process in
 real-time, 1–365 day retention), Kinesis Firehose (delivery service — buffers and loads
 to S3, OpenSearch, Redshift, Splunk with transformation via Lambda), Kinesis Data
 Analytics (SQL or Apache Flink for real-time stream processing). Log use case:
 CloudWatch Logs Kinesis subscription filter Firehose S3 (raw archive) +
 OpenSearch (real-time search). Kinesis scales by adding shards (1MB/s write, 2MB/s
 read per shard).
```

<sub>Source: 300 aws questions</sub>

## 134. How do you implement multi-environment deployments on AWS?

```text
Multi-environment (dev/staging/prod) deployments use: separate AWS accounts
 (best for strict isolation, using AWS Organizations), or separate VPCs/namespaces
 within one account. CodePipeline implements promotion gates — code moves from dev
 to staging to prod with automated tests and manual approvals at each gate. Use
 Parameter Store or environment-specific CloudFormation stacks for
 environment-specific configurations. CodeDeploy deployment groups separate
 environments. Tagging resources with Environment:dev/staging/prod enables cost
 tracking and access control.
```

<sub>Source: 300 aws questions</sub>

## 135. What is Route 53 and what routing policies does it support?

```text
Akhilesh Chaudhari  Page 6  TechShiksha

 Ans: Route 53 is AWS's scalable DNS and domain registration service. Routing policies:
 Simple (single resource, no health checks), Weighted (split traffic by percentage —
 useful for A/B testing), Latency-based (routes to lowest-latency region), Failover
 (active-passive with health checks), Geolocation (routes based on user location),
 Geoproximity (routes based on geographic distance with bias), Multivalue Answer
 (returns multiple IPs with health checks). Route 53 integrates with CloudWatch for
 health monitoring.
```

<sub>Source: 300 aws questions</sub>

## 136. What is Jenkins and how is it used with AWS?

```text
Jenkins is an open-source CI/CD automation server. On AWS, it's deployed on EC2
 or EKS. Jenkins Pipelines (Jenkinsfile) define stages: Checkout, Build, Test, Docker Build,
 ECR Push, Deploy. AWS credentials are managed via IAM roles (EC2 instance profile) or
 Jenkins credentials store. Jenkins plugins include: AWS Steps, ECR, ECS Deploy,
 CloudFormation, Kubernetes (for EKS). While powerful and flexible, Jenkins requires
 self-management (patching, scaling). Many teams migrate from Jenkins to CodePipeline
 or GitHub Actions to reduce operational overhead.
```

<sub>Source: 300 aws questions</sub>

## 137. What is AWS CodeArtifact?

```text
CodeArtifact is a fully managed artifact repository for software packages —
 supports npm, PyPI, Maven, NuGet, Swift, and generic packages. It acts as a proxy for
 public repositories (npmjs.com, PyPI, Maven Central), caching packages internally for
 reliability and control. Teams use CodeArtifact to: centralize package management,
 enforce approved packages, share private packages across teams, and reduce
 dependency on public registries. Integrates with CodeBuild for build-time package
 resolution. Access is controlled via IAM and resource policies.
```

<sub>Source: 300 aws questions</sub>

## 138. Explain AWS CodePipeline architecture.

```text
CodePipeline is a fully managed CI/CD orchestration service. A pipeline consists
 of stages (Source, Build, Test, Deploy), each containing actions. Source stage: monitors
 CodeCommit, GitHub, S3, or ECR for changes. Build stage: triggers CodeBuild to
 compile and test. Deploy stage: uses CodeDeploy, CloudFormation, ECS, or Elastic
 Beanstalk. Pipelines are defined in JSON and support parallel actions, manual approval
 gates, and cross-region deployments. Artifacts are passed between stages via S3.
 CodePipeline charges per active pipeline per month.
```

<sub>Source: 300 aws questions</sub>

## 139. What deployment strategies does CodeDeploy support?

```text
CodeDeploy supports: In-Place (stop app on each instance, deploy new version,
 restart — simple but causes downtime), Blue/Green for EC2 (launch new instances with
 new version, shift traffic, terminate old), Blue/Green for Lambda (shift traffic between
 function versions using Linear or Canary), Blue/Green for ECS (replace task set with
 new task definition). Deployment configurations control rollout speed: AllAtOnce,
 HalfAtATime, OneAtATime, or custom (e.g., Canary10Percent5Minutes shifts 10% of
 traffic first, then 100% after 5 minutes).
```

<sub>Source: 300 aws questions</sub>

## 140. What is AWS CodeBuild and how do you configure it?

```text
CodeBuild is a fully managed build service that compiles code, runs tests, and
 produces deployable artifacts. Configuration is via buildspec.yml at the repo root. It has
 phases: install (install dependencies), pre_build (login to ECR, set variables), build (run
 mvn package, docker build), post_build (docker push, create deployment package).
 Build environments are Docker containers — AWS provides curated images for Java,
 Python, Node.js, etc., or you can use custom images. Results include build logs in
 CloudWatch and artifacts in S3.
```

<sub>Source: 300 aws questions</sub>

## 141. What is RDS and what databases does it support?

```text
RDS (Relational Database Service) is a managed relational database service
 supporting MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon Aurora.
 AWS handles backups, patching, failover, and replication. Key features: Multi-AZ
 (synchronous standby for HA), Read Replicas (async replication for read scaling, up to 15
 for Aurora), automated backups (1–35 day retention), encryption at rest/transit, and
 Parameter Groups for configuration. Aurora is AWS's proprietary engine — up to 5x
 faster than MySQL, 3x faster than PostgreSQL.
```

<sub>Source: 300 aws questions</sub>

## 142. What is AWS CloudWatch and what can it monitor?

```text
CloudWatch is AWS's monitoring and observability service. It collects: Metrics
 (EC2 CPU, RDS connections, Lambda duration, etc.), Logs (application logs via
 CloudWatch Logs agent or Lambda), Events/EventBridge (react to AWS resource state
 changes), Alarms (trigger SNS/Auto Scaling based on metric thresholds). Features: Log
 Insights (query logs with SQL-like syntax), Container Insights, Application Insights,
 Contributor Insights. Custom metrics can be published via the PutMetricData API.
 Dashboards provide visual monitoring.
```

<sub>Source: 300 aws questions</sub>

## 143. What is DynamoDB and when should you use it?

```text
DynamoDB is a fully managed, serverless NoSQL key-value and document
 database. Use it when you need single-digit millisecond latency at any scale, horizontal
 scalability, or a schema-less data model. Key concepts: Table, Item (row), Attribute
 (column), Primary Key (Partition Key alone, or Partition Key + Sort Key). Features:
 DynamoDB Streams (change events), Global Tables (multi-region replication), DAX
 (in-memory cache for microsecond reads), on-demand and provisioned capacity
 modes. Avoid for complex relational queries.
```

<sub>Source: 300 aws questions</sub>

## 144. Explain S3 storage classes and when to use each.

```text
S3 offers several storage classes: Standard (frequent access, low latency),
 Intelligent-Tiering (auto-moves objects between tiers based on access patterns),
 Standard-IA (infrequent access, lower cost, retrieval fee), One Zone-IA (single AZ, 20%
 cheaper than Standard-IA), Glacier Instant Retrieval (archive, millisecond retrieval),
 Glacier Flexible Retrieval (minutes to hours), Glacier Deep Archive (cheapest, 12-hour
 retrieval). Use lifecycle policies to automatically transition objects between classes
 based on age.
```

<sub>Source: 300 aws questions</sub>

## 145. What are GitHub Actions and how can they deploy to AWS?

```text
GitHub Actions is GitHub's CI/CD platform — workflows defined in YAML files
 under .github/workflows/ trigger on push, PR, or schedule. To deploy to AWS: use
 configure-aws-credentials action with IAM role via OIDC (OpenID Connect — no
 long-term keys), then use AWS CLI or CDK deploy commands. Example steps: checkout
 code configure AWS credentials build Docker image push to ECR deploy to ECS
 via ecs-deploy-task-definition action. GitHub Actions integrates with all AWS services
 and is widely used for AWS deployments.
```

<sub>Source: 300 aws questions</sub>

## 146. Explain AWS Lambda and its key concepts.

```text
Lambda is a serverless compute service — you upload code and AWS runs it
 without provisioning servers. Key concepts: Function (code + runtime + configuration),
 Trigger (event source like API Gateway, S3, SQS, or CloudWatch Events), Execution
 Role (IAM role granting permissions), Cold Start (initial delay when no warm container
 exists), Concurrency (parallel executions, default limit 1000/region), Timeout (max 15
 minutes), Memory (128MB–10GB). Lambda charges per request and compute duration
 (millisecond billing).
```

<sub>Source: 300 aws questions; devops over all/Ace Your DevOps Interview</sub>

## 147. What is GitOps and how does it relate to AWS?

```text
GitOps is a DevOps practice where Git is the single source of truth for
 infrastructure and application configuration. All changes are made via pull requests,
 reviewed, and merged — triggering automated deployments. On AWS, GitOps is
 implemented using CodePipeline or Jenkins triggered by CodeCommit/GitHub
 webhooks, deploying via CloudFormation, Helm charts on EKS, or Terraform. Tools like
 ArgoCD or Flux can sync Kubernetes state with Git. GitOps provides auditability,
 rollback via git revert, and collaboration.
```

<sub>Source: 300 aws questions</sub>

## 148. What is SNS and SQS and how are they different?

```text
SNS (Simple Notification Service) is a pub/sub messaging service — a publisher
 sends a message to a topic, and all subscribers (Lambda, SQS, HTTP, email, SMS)
 receive it simultaneously. Good for fan-out patterns. SQS (Simple Queue Service) is a
 message queue — producers send messages to a queue, and consumers poll and
 process them one at a time. Good for decoupling services and handling load spikes.
 They complement each other: SNS fans out to multiple SQS queues, each processed by
 different consumers.
```

<sub>Source: 300 aws questions</sub>

## 149. What is an AWS Region and Availability Zone?

```text
An AWS Region is a geographic location (e.g., us-east-1 in N. Virginia) containing
 multiple isolated data centers called Availability Zones (AZs). Each AZ is a separate
 physical facility with independent power, cooling, and networking. A region typically
 has 2–6 AZs. You deploy resources across multiple AZs for high availability. AZs within a
 region are connected via low-latency private fiber links. Example: deploying an RDS
 Multi-AZ instance keeps a standby in a separate AZ for automatic failover.
```

<sub>Source: 300 aws questions</sub>

## 150. What is CloudFront and how does it work?

```text
Akhilesh Chaudhari  Page 5  TechShiksha

 Ans: CloudFront is AWS's Content Delivery Network (CDN). It caches content at 450+
 global edge locations, reducing latency for end users. When a user requests content,
 CloudFront serves it from the nearest edge location. If not cached, it fetches from the
 origin (S3, ALB, EC2, or custom HTTP server) and caches it. CloudFront supports
 HTTPS, WAF integration, geo-restriction, signed URLs for private content, and
 Lambda@Edge for running code at edge locations.
```

<sub>Source: 300 aws questions; aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 151. What is AWS and what are its core service categories?

```text
AWS (Amazon Web Services) is a comprehensive cloud computing platform by
 Amazon. It offers 200+ fully-featured services grouped into core categories: Compute
 (EC2, Lambda, ECS), Storage (S3, EBS, EFS), Database (RDS, DynamoDB, Aurora),
 Networking (VPC, Route 53, CloudFront), Security (IAM, KMS, Shield), and DevOps tools
 (CodePipeline, CodeBuild, CodeDeploy). AWS follows a shared responsibility model —
 AWS manages infrastructure security, while customers manage their data and
 application security.
```

<sub>Source: 300 aws questions</sub>

## 152. What is a Blue/Green deployment?

```text
Blue/Green deployment maintains two identical production environments — Blue
 (current live) and Green (new version). Traffic shifts from Blue to Green after validation.
 Benefits: zero downtime, instant rollback (switch back to Blue), easy validation before
 full release. AWS implements it via: CodeDeploy (EC2/ECS/Lambda), Elastic Beanstalk
 environment swap, Route 53 weighted routing, or ALB target group switching. The key
 trade-off is cost — you temporarily run double the infrastructure.
```

<sub>Source: 100devopsinterview; 300 aws questions; 300 devops ; devops over all/300+ Devops scenario</sub>

## 153. What is Auto Scaling and how does it work?

```text
Auto Scaling automatically adjusts the number of EC2 instances (or other
 resources) based on demand. You define a Launch Template (AMI, instance type, SG,
 etc.) and an Auto Scaling Group (ASG) with minimum, desired, and maximum instance
 counts. Scaling policies trigger based on CloudWatch metrics (e.g., CPU > 70% add 2
 instances). Types: Simple Scaling, Step Scaling, Target Tracking (most intelligent —
 maintains a target metric value), and Scheduled Scaling for predictable patterns.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; 300 aws questions; aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS Interview Questions & Answers; aws/AWS interview Guide; aws/Aws-5</sub>

## 154. What is AWS OpsWorks?

```text
OpsWorks is a configuration management service supporting Chef and Puppet.
 OpsWorks Stacks uses layers (Load Balancer, Application, Database) with Chef recipes
 for automated configuration. OpsWorks for Chef Automate and OpsWorks for Puppet
 Enterprise are managed Chef/Puppet masters. Use OpsWorks when migrating existing
 Chef/Puppet workflows to AWS. For new implementations, AWS recommends Systems
 Manager or Ansible. OpsWorks Stacks reached end-of-life in May 2024 for new
 customers.
```

<sub>Source: 300 aws questions</sub>

## 155. What is Elastic Load Balancing and what types exist?

```text
ELB distributes incoming traffic across multiple targets. Types: ALB (Application
 Load Balancer) — Layer 7, HTTP/HTTPS, path/host-based routing, best for
 microservices; NLB (Network Load Balancer) — Layer 4, TCP/UDP, ultra-low latency,
 millions of requests/sec, static IP support; CLB (Classic Load Balancer) — legacy, Layer
 4 and 7; GWLB (Gateway Load Balancer) — for deploying inline virtual appliances like
 firewalls. ALB is the most commonly used for web applications.
```

<sub>Source: 300 aws questions</sub>

## 156. What is the difference between IAM Roles and IAM Users?

```text
IAM Users are long-term identities with permanent credentials
 (username/password or access keys), used for humans logging into AWS. IAM Roles are
 temporary identities assumed by AWS services, applications, or federated users — they
 use short-term credentials via STS (Security Token Service). For example, an EC2
 instance should use an IAM Role to access S3 rather than storing access keys on the
 instance. Roles are more secure because credentials rotate automatically.
```

<sub>Source: 300 aws questions</sub>

## 157. What is a cloud service model, and what are the different types?

```text
A cloud service model defines how cloud services are provided and
         managed. The different types are:

    • Infrastructure as a Service (IaaS): Provides virtualized computing resources over the
         internet, such as virtual machines, storage, and networks (e.g., AWS EC2, Azure VMs).

    • Platform as a Service (PaaS): Provides a platform that allows developers to build,
         deploy, and manage applications without worrying about underlying infrastructure
         (e.g., AWS Elastic Beanstalk, Google App Engine).

    • Software as a Service (SaaS): Provides fully managed applications over the internet,
         accessible via web browsers or APIs (e.g., Google Workspace, Salesforce).
```

<sub>Source: 300 devops ; aws/250awsinterview; aws/AWS-2; devops over all/300+ Devops scenario</sub>

## 158. How do you use AWS CodeDeploy for application

```text
deployments?

Answer: To use AWS CodeDeploy for application deployments:

- Create a deployment application: Define the application in the AWS
Management Console or CLI.

- Define a deployment group: Specify the target instances or Lambda
functions for the deployment.

- Configure deployment settings: Define the deployment type (e.g., in-place
or blue/green) and other settings.

- Create an AppSpec file: Define the deployment instructions in
an appspec.yml file.

- Deploy application: Use the AWS Management Console, CLI, or SDKs to
start the deployment process.

- Monitor deployment: Use the AWS Management Console to monitor
deployment status and view logs.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 159. How do you use AWS Lambda for serverless computing?

```text
To use AWS Lambda for serverless computing:

- Create a Lambda function: Define the function code and configuration in the AWS
Management Console, CLI, or using Infrastructure as Code tools.

- Set up triggers: Configure event sources (e.g., S3, API Gateway, CloudWatch) to
trigger the function.

- Deploy function: Upload the function code and dependencies to

AWS Lambda.

- Monitor execution: Use AWS CloudWatch to monitor function execution and
performance.

- Scale automatically: AWS Lambda automatically scales the function based on the
number of incoming requests.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 160. How do you use AWS CodePipeline for continuous delivery?

```text
To use AWS CodePipeline for continuous delivery:

- Create a pipeline: Define a pipeline in the AWS Management Console, CLI,
or using Infrastructure as Code tools.

- Configure stages: Add stages for source, build, test, and deploy steps.

- Set up integrations: Integrate with other AWS services (e.g., CodeCommit,
CodeBuild, CodeDeploy) and third-party tools.

- Trigger pipeline: Configure triggers to automatically start the pipeline
based on events (e.g., code commits).

- Monitor pipeline: Use the AWS Management Console to monitor pipeline
execution and view logs.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 161. How do you use AWS CloudFormation for infrastructure

```text
provisioning?

Answer: To use AWS CloudFormation for infrastructure provisioning:

- Create a CloudFormation template: Define the desired AWS resources in a
JSON or YAML template.

- Upload the template: Use the AWS Management Console, CLI, or SDKs to
upload the template and create a stack.

- Provision resources: CloudFormation provisions the defined resources and
manages dependencies.

- Update stack: Modify the template and update the stack to make changes
to the infrastructure.

- Delete stack: Delete the stack to deprovision all resources.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 162. What is a VPC (Virtual Private Cloud), and how is it used in cloud computing?

```text
A VPC (Virtual Private Cloud) is a private, isolated section of a public
         cloud where users can deploy resources such as virtual machines, databases,
         and applications. It provides control over network settings, such as IP address
         ranges, subnets, route tables, and security groups, allowing users to create a
         secure and customized network environment within the cloud.
```

<sub>Source: 300 devops ; aws/AWS Interview Questions & Answers; devops over all/300+ Devops scenario</sub>

## 163. What is Amazon Web Services (AWS)?

```text
Amazon Web Services (AWS) is a comprehensive and widely adopted
         cloud platform that offers over 200 fully featured services from data centers
         globally. It includes services for computing, storage, databases, machine
         learning, and more.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 164. How do you rotate database credentials used by a production app with zero downtime?

```text
Use a secrets manager that supports rotation (AWS Secrets Manager with a rotation
Lambda), create the new credential alongside the old one, update the app to fetch the
latest secret dynamically rather than caching it at startup, then disable the old credential
only after confirming the app is using the new one.
```

<sub>Source: 50 real time production</sub>

## 165. You need to move Docker images from local builds into ECS/EKS in production. Describe the pipeline end-to-end.

```text
Build the image in CI, tag it with the git SHA, authenticate to ECR ('aws ecr
get-login-password'), push it to the ECR repo, then trigger deployment — update the
ECS task definition and service, or update the Kubernetes deployment's image and let it
roll out — gated by an automated health check.
```

<sub>Source: 50 real time production</sub>

## 166. A Lambda function that worked fine in testing is timing out in production under real load. How do you fix it?

```text
Check CloudWatch logs/metrics for duration and throttling, increase memory (which also
scales CPU) or timeout if the workload genuinely needs it, check for cold-start impact,
and consider whether the function should be doing synchronous work at all versus
offloading to SQS and processing async.
```

<sub>Source: 50 real time production</sub>

## 167. 50 Production-Level DevOps Scenario Q&A | Muhammad Tayyab | linkedin.com/in/mtayyabsattar An IAM user's automation script fails with AccessDenied even though you gave it broad permissions. What do you check?

```text
Look for an explicit Deny in an attached policy or SCP (explicit deny always wins over
allow), check permission boundaries on the user/role, confirm the resource-based policy
(e.g. S3 bucket policy) also allows the action, and verify you're not hitting an IAM policy
size/propagation delay.
```

<sub>Source: 50 real time production</sub>

## 168. 50 Production-Level DevOps Scenario Q&A | Muhammad Tayyab | linkedin.com/in/mtayyabsattar How do you enforce least-privilege access for a growing DevOps team without slowing everyone down?

```text
Use role-based access via IAM groups/roles mapped to job function rather than per-user
permissions, grant temporary elevated access for specific tasks instead of standing
admin rights, and audit access periodically with a tool like AWS IAM Access Analyzer to
remove unused permissions.
```

<sub>Source: 50 real time production</sub>

## 169. Your AWS bill spiked 3x this month with no obvious traffic increase. How do you investigate?

```text
Use Cost Explorer filtered by service and tag to find the spike's source, check for
orphaned resources (unattached EBS volumes, idle NAT Gateways, forgotten load
balancers), review data transfer costs, and check if autoscaling or a runaway process is
spinning up excess instances.
```

<sub>Source: 50 real time production</sub>

## 170. How would you design a highly available architecture for a production web app on AWS?

```text
Deploy across at least two Availability Zones with an Application Load Balancer in front
of an Auto Scaling Group, use a Multi-AZ RDS instance for the database, store static
assets in S3 behind CloudFront, and add health checks so unhealthy instances are
automatically replaced.
```

<sub>Source: 50 real time production</sub>

## 171. An EC2-based production app suddenly can't connect to the RDS database. Where do you look first?

```text
Check security groups first (most common cause) — confirm the EC2 instance's SG is
allowed inbound on the DB port in the RDS SG. Then check RDS status/failover events,
NACLs, DNS resolution of the endpoint, and whether the DB hit max_connections.
```

<sub>Source: 50 real time production</sub>

## 172. Cloud Services

```text
AWS CLI (Amazon Web Services)
• aws – Command-line tool for managing AWS services o aws configure – Configure AWS CLI with your credentials
Page | 14

o aws s3 cp file.txt s3://bucket-name/ – Copy a file to an S3 bucket
o aws ec2 describe-instances – Describe EC2 instances o aws ec2 start-instances --instance-ids <id> –
Start an EC2 instance o aws ec2 stop-instances --instance-ids <id> –
Stop an EC2 instance o aws s3 sync – Sync directories with an S3 bucket
Azure CLI (Microsoft Azure)
• az – Command-line tool for managing Azure services o az login – Log in to your Azure account o az vm list – List all virtual machines o az vm start --name <vm_name> --resource-group <resource_group> – Start an Azure VM o az storage blob upload – Upload files to an Azure blob storage o az group create – Create a new resource group in Azure
Google Cloud SDK (gcloud)
• gcloud – Command-line tool for Google Cloud Platform o gcloud auth login – Log in to Google Cloud o gcloud compute instances list – List compute instances o gcloud compute instances stop <instance_name> – Stop a Google Cloud VM instance o gcloud app browse – Open the current Google App Engine application in a browser
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet; linux/Linux command </sub>

## 173. How does AWS contribute to DevOps?

```text
AWS stands for Amazon Web Services and it is a well known cloud provider. AWS
helps DevOps by providing the below benefits:

      Flexible Resources: AWS provides ready-to-use flexible resources for usage.
      Scaling: Thousands of machines can be deployed on AWS by making use of
      unlimited storage and computation power.
      Automation: Lots of tasks can be automated by using various services provided
      by AWS.
      Security: AWS is secure and using its various security options provided under
      the hood of Identity and Access Management (IAM), the application
      deployments and builds can be secured.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 174. Public Websites (like Amazon)

```text
• User authentication happens later, like when we log in with
    username and password.

•••••• Real-Life Example (Putting it All Together)
```

<sub>Source: Kubernetes/Kubernetes Security Interview Concepts</sub>

## 175. Our browser sends a request to Amazon.

```text
2. Amazon sends a certificate to prove it’s really Amazon.
```

<sub>Source: Kubernetes/Kubernetes Security Interview Concepts</sub>

## 176. Node Autoscaling Failures

```text
• Why it happens: Hitting cloud quota, wrong autoscaler config.
• How to fix: Increase quotas, validate autoscaler policies, enable multiple instance types.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 177. What are the different deployment models in Cloud computing?

```text
Cloud computing supports following deployment models:

         I. Private Cloud: Some companies build their private cloud. A private cloud is a fully functional platform that is owned, operated
              and used by only one organization.
                   Primary reason for private cloud is security. Many companies feel secure in private cloud. The other reasons for building
                   private cloud are strategic decisions or control of operations.
                   There is also a concept of Virtual Private Cloud (VPC). In VPC, private cloud is built and operated by a hosting company.
                   But it is exclusively used by one organization.

        II. Public Cloud: There are cloud platforms by some companies that are open for general public as well as big companies for use and
              deployment. E.g. Google Apps, Amazon Web Services etc.
                   The public cloud providers focus on layers and application like- cloud application, infrastructure management etc. In this model
                   resources are shared among different organizations.

       III. Hybrid Cloud: The combination of public and private cloud is known as Hybrid cloud. This approach provides benefits of both
              the approaches- private and public cloud. So it is very robust platform.
                   A client gets functionalities and features of both the cloud platforms. By using Hybrid cloud an organization can create its own
                   cloud as well as they can pass the control of their cloud to another third party.
```

<sub>Source: adavance interview questions; quetions </sub>

## 178. What are the main components of Eucalyptus cloud architecture?

```text
The main components of Eucalyptus cloud architecture are as follows:

         I. Cloud Controller (CLC) : This is the controller that manages virtual resources like servers, network and storage. It is at the
              highest level in hierarchy. It is a Java program with web interface for outside world. It can do resource scheduling as well as
              system accounting. There is only one CLC per cloud. It can handle authentication, accounting, reporting and quota management in
              cloud.

        II. Walrus : This is another Java program in Eucalyptus that is equivalent to AWS S3 storage. It provides persistent storage. It also
              contains images, volumes and snapshots similar to AWS. There is only one Walrus in a cloud.

       III. Cluster Controller (CC) : It is a C programthat is the front end for a Eucalyptus cloud cluster. It can communicate with Storage
              controller and Node controller. It manages the instance execution in cloud.

       IV. Storage Controller (SC) : It is a Java programequivalent to EBS in AWS. It can interface with Cluster Controller and Node
              Controller to manage persistent data via Walrus.

        V. Node Controller (NC) : It is a C programthat can host a virtual machine instance. It is at the lowest level in Eucalyptus cloud. It
              downloads images from Walrus and creates an instance for computing requirements in cloud.

       VI. VMWare Broker : It is an optional component in Eucalyptus. It provides AWS compatible interface to VMWare environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 179. What are main components in Google Cloud?

```text
Google is a newer cloud alternative than Amazon. But Google provides many additional features than AWS. Some of the main components of
Google Cloud are as follows:

         I. Compute Engine : This component provides computing power to Google Cloud users.
        II. Cloud Storage : As the name suggests this is a cloud storage solution from Google for storing large files for application use or just

              serving over the Internet.
       III. Cloud Bigtable : It is a Google proprietary database from Google in Cloud. Now users can use this unique database for creating

              their applications.
       IV. Cloud Load Balancing : This is a cloud-based load balancing service from Google.
        V. BigQuery : It is a data-warehouse solution fromGoogle in Cloud to performdata analytics of large scale.
       VI. Cloud Machine Learning Platform: It is a powerful cloud based machine learning product fromGoogle to performmachine

              learning with APIs like- Job Search, Text Analysis, Speech Recognition, Dynamic translation etc.
      VII. Cloud IAM : This is an Identity and Access management tool from Google to help administrators run the security and

              authorization/authentication policies of an organization.
```

<sub>Source: adavance interview questions; quetions </sub>

## 180. What are the different layers of Cloud computing?

```text
Three main layers of Cloud computing are as follows:

         I. Infrastructure as a Service (IAAS): IAAS providers give low-level abstractions of physical devices. Amazon Web Services
              (AWS) is an example of IAAS. AWS provides EC2 for computing, S3 buckets for storage etc. Mainly the resources in this layer
              are hardware like memory, processor speed, network bandwidth etc.

        II. Platform as a Service (PAAS): PAAS providers offer managed services like Rails, Django etc. One good example of PAAS is
              Google App Engineer. These are the environments in which developers can develop sophisticated software with ease.
                   Developers just focus on developing software, whereas scaling and performance is handled by PAAS provider.

       III. Software as a Service (SAAS) : SAAS provider offer an actual working software application to clients. Salesforce and Github
              are two good examples of SAAS. They hide the underlying details of the software and just provide an interface to work on the
              system. Behind the scenes the version of Software can be easily changed.
```

<sub>Source: adavance interview questions; quetions </sub>

## 181. What are the main features of AWS OpsWorks Stacks?

```text
Some of the main features of AWS OpsWorks Stacks are as follows:
         I. Server Suppo rt: AWS OpsWorks Stacks we can automate operational tasks on any server in AWS as well
               as our own data center.
        II. Scalable Automation : We get automated scaling support with AWS OpsWorks Stacks. Each new instance
               in AWS can read configuration from OpsWorks. It can even respond to system events in same way as other
               instances do.

       III. Dashboard : We can create dashboards in OpsWorks to display the status of all the stacks in AWS.
       IV. Configuration as Code : AWS OpsWorks Stacks are built on the principle of “Configuration as Code”. We

               can define and maintain configurations like application source code. Same configuration can be replicated on
               multiple servers and environments.
        V. Application Support : OpsQorks supports almost all kinds of applications. So it is universal in nature.
```

<sub>Source: adavance interview questions; quetions </sub>

## 182. How will you optimize the Cloud Computing environment?

```text
In a Cloud Computing environment we pay by usage. In such a scenario our usage costs are much higher. To optimize the Cloud Computing
environment we have to keep a balance between our usage costs and usage.

If we are paying for computing instances we can choose options like Lambda in AWS, which is a much cheaper options for computing in cloud.

In case of Storage, if the data to be stored is not going to be accesses frequently we can go for Glacier option in AWS.

Similarly when we pay for bandwidth usage, it makes sense to implement a caching strategy so that we use less bandwidth for the content that is
accessed very frequently.

It is a challenging task for an architect in cloud to match the options available in cloud with the budget that an organization has to run its
applications.

Optimizations like server-less computing, load balancing, and storage selection can help in keeping the Cloud computing costs low with no
degradation in User experience.
```

<sub>Source: adavance interview questions; quetions </sub>

## 183. What are the main components in Amazon Cloud?

```text
Amazon provides a wide range of products in Amazon Web Services for implementing Cloud computing architecture. In AWS some of the main
components are as follows:

         I. Amazon EC2 : This is used for creating instances and getting computing power to run applications in AWS.
        II. Amazon S3 : This is a Simple Storage Service from AWS to store files and media in cloud.
       III. Amazon DynamoDB : It is the database solution by AWS in cloud. It can store very large-scale data to meet needs of even

              BigData computing.
       IV. Amazon Route53 : This is a cloud based Domain Name System(DNS) service fromAWS.
        V. Amazon Elastic Load Balancing (ELB): This component can be used to load balance the various nodes in AWS cloud.
       VI. Amazon CodeDeploy : This service provides feature to automate the code deployment to any instance in AWS.
```

<sub>Source: adavance interview questions; quetions </sub>

## 184. How do you take DevOps approach with Amazon Web Services?

```text
Amazon Web Services (AWS) provide many tools and features to deploy and manage applications in AWS. As per DevOps,
we treat infrastructure as code. We mainly use following two services from AWS for DevOps:

         I. CloudFormation : We use AWS CloudFormation to create and deploy AWS resources by using templates.
               We can describe our dependencies and pass special parameters in these templates. CloudFormation can read
               these templates and deploy the application and resources in AWS cloud.

        II. OpsWorks : AWS provides another service called OpsWorks that is used for configuration management by
               utilizing Chef framework. We can automate server configuration, deployment and management by using
               OpsWorks. It helps in managing EC2 instances in AWS as well as any on-premises servers.
```

<sub>Source: adavance interview questions; quetions </sub>

## 185. What are the objects created by Docker Cloud in Amazon Web Services (AWS) EC2?

```text
Docker Cloud creates following objects in AWS EC2 instance:
         I. VPC : Docker Cloud creates a Virtual Private Cloud with the tag name dc-vpc. It also creates Class Less
               Inter-Domain Routing (CIDR) with the range of 10.78.0.0/16 .
        II. Subnet : Docker Cloud creates a subnet in each Availability Zone (AZ). In Docker Cloud, each subnet
               is tagged with dc-subnet.

       III. Internet Gateway : Docker Cloud also creates an internet gateway with name dc-gateway and attaches it
               to the VPC created earlier.

       IV. Routing Table : Docker Cloud also creates a routing table named dc-route-table in Virtual Private Cloud. In
               this Routing Table Docker Cloud associates the subnet with the Internet Gateway.
```

<sub>Source: adavance interview questions; quetions </sub>

## 186. What are the main services of AWS that you have used?

```text
We use following main services of AWS in our environment:
         I. EC2 : This is the Elastic Compute Cloud by Amazon. It is used to for providing computing capability to a
               system. We can use it in places of our standalone servers. We can deploy different kinds of applications on
               EC2.

        II. S3 : We use S3 in Amazon for our storage needs.
       III. DynamoDB : We use DynamoDB in AWS for storing data in NoSQL database form.
       IV. Amazon CloudWatch : We use CloudWatch to monitor our application in Cloud.
        V. Amazon SNS : We use Simple Notification Service to inform users about any issues in Production

               environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 187. What is Auto-scaling in Cloud computing?

```text
Amazon Web Services (AWS) provides an important feature called Auto-scaling in the cloud. With Auto-scaling setup we can automatically

provision and start new instances in AWS cloud without any human intervention.
Auto-scaling is triggered based on load and other metrics.
Let say if the load reaches a threshold we can setup auto-scaling to kick in and start a new server to handle additional load.
```

<sub>Source: adavance interview questions; quetions </sub>

## 188. Can you explain how to set up auto-scaling for an application?

```text
Launch and configure an EC2 instance as the template, create a Launch Template or Configuration capturing the
AMI, instance type, security groups, and user data, create an Auto Scaling Group referencing that template across
chosen subnets and AZs, define scaling policies -- target tracking, step scaling, or scheduled -- based on metrics like
CPU utilization, attach a load balancer if traffic needs to be distributed across instances, and monitor with
CloudWatch to fine-tune the policies over time.

          KEY POINTS TO MENTION
          • Launch template → ASG → scaling policy (target tracking/step/scheduled) → attach LB → monitor & tune
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 189. How do you ensure high availability and scalability in the cloud?

```text
For high availability: deploying across multiple availability zones for redundancy, Elastic Load Balancing to distribute
traffic, and Auto Scaling Groups to automatically adjust instance count based on demand. For scalability: horizontal
scaling by adding or removing instances, leveraging managed services like RDS read replicas or DynamoDB for
database scalability, and caching with ElastiCache to reduce database load and improve response times.

          KEY POINTS TO MENTION
          • HA: Multi-AZ, ELB, Auto Scaling Groups
          • Scalability: horizontal scaling, RDS read replicas/DynamoDB, ElastiCache
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 190. What cloud platforms and AWS services have you worked with?

```text
I've worked extensively with EC2 for scalable compute, S3 for object storage, RDS for managed relational
databases, Lambda for serverless workloads, VPC for network isolation, CloudFormation and Terraform for
infrastructure as code, and EKS for managing Kubernetes clusters -- the core services that make up most real-world
AWS architectures I've built or maintained.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 191. What are the best practices for securing cloud infrastructure?

```text
IAM roles and policies following least privilege, encryption for data at rest and in transit, security groups and NACLs
to control traffic along with AWS WAF for web application protection, CloudTrail and CloudWatch for logging and
monitoring account activity, and regular security audits to catch vulnerabilities and confirm ongoing compliance.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 192. What is a Transit Gateway?

```text
Transit Gateway acts as a central hub connecting multiple VPCs and on-prem networks, which dramatically simplifies
networking once you have more than a couple of VPCs that need to talk to each other, replacing what would
otherwise be a messy mesh of individual VPC peering connections.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; all devops interview; devops over all/1785088563664</sub>

## 193. How do you monitor network traffic in AWS?

```text
VPC Flow Logs capture accepted and rejected traffic at the ENI level, which is my first stop for understanding
whether traffic is being blocked and where, and I pair that with CloudWatch metrics and alarms for ongoing visibility
into network-level health.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 194. What is a Point-to-Point Connection in DevOps?

```text
A point-to-point connection is a direct link between two networks, commonly used in hybrid environments to securely
connect on-prem infrastructure to a cloud VPC -- AWS Direct Connect is a real example of exactly this kind of
dedicated link.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 195. What is a VPC in AWS?

```text
A VPC is a private, logically isolated network within AWS where I control the IP address range, subnets, route tables,
and gateways -- it's the foundational building block for every piece of AWS infrastructure I provision.
```

<sub>Source: all devops interview; devops interview; devops over all/1785088563664; devops over all/Ace Your DevOps Interview</sub>

## 196. What is Route 53?

```text
Route 53 is AWS's DNS service, and I use it for more than basic hosting -- health-check-based failover routing and
weighted routing policies let it actively contribute to application availability, not just resolve names.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 197. What is an Internet Gateway in AWS?

```text
An Internet Gateway attaches to a VPC and enables two-way internet connectivity for resources in public subnets,
which is the piece that actually makes a subnet "public" once paired with the right route table entry.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 198. What are the security best practices for Amazon Ec2 examples?

```text
There are various accepted procedures for anchoring Amazon EC2 occurrences that are
pertinent whether occasions are running on-preface server farms or on virtual machines. How about
we view some broad prescribed procedures:

Minimum Access: Make beyond any doubt that your EC2 example has controlled access to the case
and in addition to the system. Offer access specialists just to the confided in substances.

Slightest Privilege: Follow the vital guideline of minimum benefit for cases and clients to play out the
capacities. Produce jobs with confined access for the occurrences.

Setup Management: Consider each EC2 occasion a design thing and use AWS arrangement the
executives administrations to have a pattern for the setup of the occurrences as these administrations
incorporate refreshed enemy of infection programming, security highlights and so forth.

Whatever be the activity job, you may go over security based AWS inquiries questions. Along these
lines, motivate arranged with this inquiry to break the AWS designer meet.

Q196) Clarify the highlights of Amazon EC2 administrations.

Answer:Amazon EC2 administrations have following highlights:

     • Virtual Computing Environments
     • Proffers Persistent capacity volumes
     • Firewall approving you to indicate the convention
     • Pre-designed layouts
     • Static IP address for dynamic Cloud Computing
```

<sub>Source: aws/250awsinterview; aws/AWS-2; aws/top-15-aws-interview-questions</sub>

## 199. What Is an Ami? How Do I Build One?

```text
An Amazon Machine Image (AMI) explains the programs and settings that will be applied
when you launch an EC2 instance. Once you have finished organizing the data, services, and
submissions on your ArcGIS Server instance, you can save your work as a custom AMI stored in
Amazon EC2. You can scale out your site by using this institution AMI to launch added instances Use
the following process to create your own AMI using the AWS Administration Console:

*Configure an EC2 example and its attached EBS volumes in the exact way you want them created in
the custom AMI.

     1. Log out of your instance, but do not stop or terminate it.

     2. Log in to the AWS Management Console, display the EC2 page for your region, then click
          Instances.

     3. Choose the instance from which you want to create a custom AMI.
     4. Click Actions and click Create Image.
     5. Type a name for Image Name that is easily identifiable to you and, optionally, input text for

          Image Description.
     6. Click Create Image.

Read the message box that appears. To view the AMI standing, go to the AMIs page. Here you can
see your AMI being created. It can take a though to create the AMI. Plan for at least 20 minutes, or
slower if you’ve connected a lot of additional applications or data.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/250awsinterview; aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS Interview Questions & Answers; aws/AWS-2; aws/top-15-aws-interview-questions</sub>

## 200. Clarify the principle components of AWS?

```text
The principle components of AWS are:

Highway 53: Route53 is an exceptionally versatile DNS web benefit.

Basic Storage Service (S3): S3 is most generally utilized AWS stockpiling web benefit.

Straightforward E-mail Service (SES): SES is a facilitated value-based email benefit and enables one
to smoothly send deliverable messages utilizing a RESTFUL API call or through an ordinary SMTP.

Personality and Access Management (IAM): IAM gives enhanced character and security the board for
AWS account.

Versatile Compute Cloud (EC2): EC2 is an AWS biological community focal piece. It is in charge of
giving on-request and adaptable processing assets with a “pay as you go” estimating model.

Flexible Block Store (EBS): EBS offers consistent capacity arrangement that can be found in
occurrences as a customary hard drive.

CloudWatch: CloudWatch enables the controller to viewpoint and accumulate key measurements and
furthermore set a progression of cautions to be advised if there is any inconvenience.

This is among habitually asked AWS engineer inquiries questions. Simply find the questioner psyche
and solution appropriately either with parts name or with the portrayal alongside.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 201. How to compare EBS Volumes?

```text
Magnetic Volume: Magnetic volumes have the lowest performance characteristics of all
Amazon EBS volume types.

EBS Volume size: 1 GB to 1 TB Average IOPS: 100 IOPS Maximum throughput: 40-90 MB

General-Purpose SSD: General purpose SSD volumes offers cost-effective storage that is ideal for a
broad range of workloads. General purpose SSD volumes are billed based on the amount of data space
provisioned regardless of how much of data you actually store on the volume.

EBS Volume size: 1 GB to 16 TB Maximum IOPS: upto 10000 IOPS Maximum throughput: 160 MB

Provisioned IOPS SSD: Provisioned IOPS SSD volumes are designed to meet the needs of I/O
intensive workloads, particularly database workloads that are sensitive to storage performance and
consistency in random access I/O throughput. Provisioned IOPS SSD Volumes provide predictable,
High performance.

EBS Volume size: 4 GB to 16 TB Maximum IOPS: upto 20000 IOPS Maximum throughput: 320 MB
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 202. You are the designing an application that a contains protected health information.

```text
Security and Then compliance requirements for your application mandate that all protected to
health information in application use to encryption at rest and in the transit module. The
application to uses an three-tier architecture. where should data flows through the load
balancers and is stored on the Amazon EBS volumes for the processing, and the results are
stored in the Amazon S3 using a AWS SDK. Which of the options satisfy the security
requirements?

Answer: Use TCP load balancing on load balancer system, SSL termination on Amazon to create EC2
instances, OS-level disk take encryption on Amazon EBS volumes, and The amazon S3 with
serverside to encryption and Use the SSL termination on load balancers, an SSL listener on the
Amazon to create EC2 instances, Amazon EBS encryption on the EBS volumes containing the PHI,
and Amazon S3 with a server-side of encryption.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 203. What is the distinction between Amazon S3 and EBS ?

```text
EBS is for mounting straightforwardly onto EC2 server examples. S3 is Object Oriented
Storage that isn’t continually waiting be gotten to (and is subsequently less expensive). There is then
much less expensive AWS Glacier which is for long haul stockpiling where you don’t generally hope
to need to get to it, however wouldn’t have any desire to lose it.

There are then two principle kinds of EBS – HDD (Hard Disk Drives, i.e. attractive turning circles),
which are genuinely ease back to access, and SSD, which are strong state drives which are excessively
quick to get to, yet increasingly costly.

     • Finally, EBS can be purchased with or without Provisioned IOPS.
     • Obviously these distinctions accompany related estimating contrasts, so it merits focusing on

          the distinctions and utilize the least expensive that conveys the execution you require.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 204. I’m not catching your meaning by AMI? What does it incorporate?

```text
You may run over at least one AMI related AWS engineer inquiries amid your AWS designer
meet. Along these lines, set yourself up with a decent learning of AMI.

AMI represents the term Amazon Machine Image. It’s an AWS format which gives the data (an
application server, and working framework, and applications) required to play out the dispatch of an
occasion. This AMI is the duplicate of the AMI that is running in the cloud as a virtual server. You
can dispatch occurrences from the same number of various AMIs as you require. AMI comprises of
the followings:

A pull volume format for a current example

Launch authorizations to figure out which AWS records will inspire the AMI so as to dispatch the
occasions
Mapping for square gadget to compute the aggregate volume that will be appended to the example at
the season of dispatch
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 205. Distinguish Between Scalability And Flexibility?

```text
Cloud computing offers industries flexibility and scalability when it comes to computing
needs:
Flexibility. Cloud computing agrees your workers to be more flexible – both in and out of the
workplace. Workers can access files using web-enabled devices such as smartphones, laptops and
notebooks. In this way, cloud computing empowers the use of mobile technology.

One of the key assistances of using cloud computing is its scalability. Cloud computing allows your
business to easily expensive or downscale your IT requests as and when required. For example, most
cloud service workers will allow you to increase your existing resources to accommodate increased
business needs or changes. This will allow you to support your commercial growth without exclusive
changes to your present IT systems.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 206. You are migrating to legacy client-server application for AWS. The application responds to a specific DNS visible domain (e.g. www.example.com) and server 2-tier architecture, with

```text
multiple application for the servers and the database server. Remote clients use to TCP to connect
to the application of servers. The application servers need to know the IP address of clients in
order to the function of properly and are currently taking of that information from TCP socket.
A Multi-AZ RDS MySQL instance to will be used for database. During the migration you change
the application code but you have file a change request. How do would you implement the
architecture on the AWS in order to maximize scalability and high availability?

Answer: File a change request to get implement of Proxy Protocol support in the application. Use of
ELB with TCP Listener and A Proxy Protocol enabled to distribute the load on two application
servers in the different AZs.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 207. What is the distinction between Amazon S3 and EC2?

```text
The contrast between Amazon S3 and EC2 is given beneath:

Amazon S3

Amazon EC2

The significance of S3 is Simple Storage Service. The importance of EC2 is Elastic Compute Cloud.

It is only an information stockpiling administration which is utilized to store huge paired files. It is a
cloud web benefit which is utilized to have the application made.

It isn’t required to run a server. It is sufficient to run a server.

It has a REST interface and utilizations secure HMAC-SHA1 validation keys. It is much the same as a
tremendous PC machine which can deal with application like Python, PHP, Apache and some other
database.

When you are going for an AWS designer meet, set yourself up with the ideas of Amazon S3 and
EC2, and the distinction between them.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 208. How would one be able to associate a VPC to corporate server farm?

```text
AWS Direct Connect empowers you to safely associate your AWS condition to your
onpremises server farm or office area over a standard 1 gigabit or 10 gigabit Ethernet fiber-optic
association. AWS Direct Connect offers committed fast, low dormancy association, which sidesteps
web access suppliers in your system way. An AWS Direct Connect area gives access to Amazon Web
Services in the locale it is related with, and also access to different US areas. AWS Direct Connect
enables you to consistently parcel the fiber-optic associations into numerous intelligent associations
called Virtual Local Area Networks (VLAN). You can exploit these intelligent associations with
enhance security, separate traffic, and accomplish consistence necessities.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 209. An AWS customer are deploying an web application that is the composed of a front-end running on the Amazon EC2 and confidential data that are stored on the Amazon S3. The

```text
customer security policy is that all accessing operations to this sensitive data must authenticated
and authorized by centralized access to management system that is operated by separate
security team. In addition, the web application team that be owns and administers the EC2 web
front-end instances are prohibited from having the any ability to access data that circumvents
this centralized access to management system. Which are configurations will support these
requirements?

Answer:The configure to the web application get authenticate end-users against the centralized access
on the management system. Have a web application provision trusted to users STS tokens an entitling
the download of the approved data directly from a Amazon S3.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 210. A Enterprise customer is starting on their migration to the cloud, their main reason for the migrating is agility and they want to the make their internal Microsoft active directory

```text
available to the many applications running on AWS, this is so internal users for only have to
remember one set of the credentials and as a central point of user take control for the leavers
and joiners. How could they make their actions the directory secures and the highly available

with minimal on-premises on infrastructure changes in the most cost and the timeefficient
way?

Answer: By Using a VPC, they could be create an the extension to their data center and to make use
of resilient hardware IPSEC on tunnels, they could then have two domain consider to controller
instances that are joined to the existing domain and reside within the different subnets in the different
availability zones.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 211. What happens when an Amazon EC2 occurrence is halted or ended?

```text
At the season of ceasing an Amazon EC2 case, a shutdown is performed in a typical way.
From that point onward, the changes to the ceased state happen. Amid this, the majority of the
Amazon EBS volumes are stayed joined to the case and the case can be begun whenever. The
occurrence hours are not included when the occasion is the ceased state.

At the season of ending an Amazon EC2 case, a shutdown is performed in an ordinary way. Amid
this, the erasure of the majority of the Amazon EBS volumes is performed. To stay away from this,
the estimation of credit deleteOnTermination is set to false. On end, the occurrence additionally
experiences cancellation, so the case can’t be begun once more.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 212. Is it feasible for an EC2 exemplary occurrence to wind up an individual from a virtual private cloud?

```text
Amazon Virtual Private Cloud (Amazon VPC) empowers you to characterize a virtual system
in your very own consistently disengaged zone inside the AWS cloud, known as a virtual private
cloud (VPC). You can dispatch your Amazon EC2 assets, for example, occasions, into the subnets of
your VPC. Your VPC nearly looks like a conventional system that you may work in your very own
server farm, with the advantages of utilizing adaptable foundation from AWS. You can design your
VPC; you can choose its IP address extend, make subnets, and arrange course tables, organize portals,
and security settings. You can interface occurrences in your VPC to the web or to your own server
farm
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 213. You have a web application running on the six Amazon EC2 instances, consuming about

```text
45% of resources on the each instance. You are using the auto-scaling to make sure that a six
instances are running at all times. The number of requests this application processes to
consistent and does not experience to spikes. Then application are critical to your business and
you want to high availability for at all times. You want to the load be distributed evenly has
between all instances. You also want to between use same Amazon Machine Image (AMI) for all
instances. Which are architectural choices should you make?

Answer: Deploy to 3 EC2 instances in one of availability zone and 3 in another availability of zones
and to use of Amazon Elastic is Load Balancer.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 214. What are the virtualization types available in AWS?

```text
Hardware assisted Virtualization: HVM instances are presented with a fully virtualized set of
hardware and they executing boot by executing master boot record of the root block device of the
image. It is default Virtualization.

Para virtualization: This AMI boot with a special boot loader called PV-GRUB. The ability of the guest
kernel to communicate directly with the hypervisor results in greater performance levels than other
virtualization approaches but they cannot take advantage of hardware extensions such as networking,
GPU etc. Its customized Virtualization image. Virtualization image can be used only for particular
service.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 215. What is Status Checks in AWS Ec2?

```text
System Status Checks – System Status checks will look into problems with instance which
needs AWS help to resolve the issue. When we see system status check failure, you can wait for AWS
to resolve the issue, or do it by our self.

     • Network connectivity
     • System power
     • Software issues Data Centre’s
     • Hardware issues
     • Instance Status Checks – Instance Status checks will look into issues which need our

          involvement to fix the issue. if status check fails, we can reboot that particular instance.
     • Failed system status checks
     • Memory Full
     • Corrupted file system
     • Kernel issues
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 216. What is SES, SQS and SNS?

```text
SES (Simple Email Service): SES is SMTP server provided by Amazon which is designed to
send bulk mails to customers in a quick and cost-effective manner.SES does not allows to configure
mail server.

SQS (Simple Queue Service): SQS is a fast, reliable and scalable, fully managed message queuing
service. Amazon SQS makes it simple and cost Effective. It’s temporary repository for messages to
waiting for processing and acts as a buffer between the component producer and the consumer.

SNS (Simple Notification Service): SNS is a web service that coordinates and manages the delivery or
sending of messages to recipients.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 217. Is it conceivable to push off S3 with EC2 examples ?

```text
Truly, it very well may be pushed off for examples with root approaches upheld by local
event stockpiling. By utilizing Amazon S3, engineers approach the comparative to a great degree
versatile, reliable, quick, low-valued information stockpiling substructure that Amazon uses to follow
its own overall system of sites. So as to perform frameworks in the Amazon EC2 air, engineers utilize
the instruments giving to stack their Amazon Machine Images (AMIs) into Amazon S3 and to

exchange them between Amazon S3 and Amazon EC2. Extra use case may be for sites facilitated on
EC2 to stack their stationary substance from S3.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 218. Difference between EBS,EFS and S3

```text
• We can access EBS only if its mounted with instance, at a time EBS can be mounted only
          with one instance.

     • EFS can be shared at a time with multiple instances
     • S3 can be accessed without mounting with instances

Q217) Maximum number of bucket which can be crated in AWS.

Answer:100 buckets can be created by default in AWS account.To get more buckets additionally you
have to request Amazon for that.

Q218) Maximum number of EC2 which can be created in VPC.

Answer:Maximum 20 instances can be created in a VPC. we can create 20 reserve instances and
request for spot instance as per demand.
```

<sub>Source: 300 aws questions; aws/250awsinterview; aws/AWS-2</sub>

## 219. What are the Difference Between Route53 and ELB?

```text
Amazon Route 53 will handle DNS servers. Route 53 give you web interface through which
the DNS can be managed using Route 53, it is possible to direct and failover traffic. This can be
achieved by using DNS Routing Policy.

One more routing policy is Failover Routing policy. we set up a health check to monitor your
application endpoints. If one of the endpoints is not available, Route 53 will automatically forward the
traffic to other endpoint.

Elastic Load Balancing

ELB automatically scales depends on the demand, so sizing of the load balancers to handle more
traffic effectively when it is not required.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 220. What do you comprehend by AWS?

```text
This is one of the generally asked AWS engineer inquiries questions. This inquiry checks
your essential AWS learning so the appropriate response ought to be clear. Amazon Web Services
(AWS) is a cloud benefit stage which offers figuring power, investigation, content conveyance,
database stockpiling, sending and some different administrations to help you in your business
development. These administrations are profoundly versatile, solid, secure, and cheap distributed
computing administrations which are plot to cooperate and, applications in this manner made are
further developed and escalade.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 221. What is the association among AMI and Instance?

```text
Various sorts of examples can be propelled from one AMI. The sort of an occasion for the
most part manages the equipment segments of the host PC that is utilized for the case. Each kind of
occurrence has unmistakable registering and memory adequacy.

When an example is propelled, it gives a role as host and the client cooperation with it is same
likewise with some other PC however we have a totally controlled access to our occurrences. AWS
engineer inquiries questions may contain at least one AMI based inquiries, so set yourself up for the
AMI theme exceptionally well.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 222. What is AWS Certificate Manager ?

```text
AWS Certificate Manager is an administration that lets you effortlessly arrangement, oversee,
and send open and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) endorsements
for use with AWS administrations and your inward associated assets. SSL/TLS declarations are
utilized to anchor arrange interchanges and set up the character of sites over the Internet and
additionally assets on private systems. AWS Certificate Manager expels the tedious manual procedure
of obtaining, transferring, and reestablishing SSL/TLS endorsements.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 223. You use the Amazon CloudWatch as your primary monitoring system for web application. After a recent to software deployment, your users are to getting

```text
Intermittent the 500 Internal Server to the Errors, when you using web application. You want
to create the CloudWatch alarm, and notify the on-call engineer let when these occur. How can
you accomplish the using the AWS services?

Answer: An Create a CloudWatch get Logs to group and A define metric filters that assure capture
500 Internal Servers should be Errors. Set a CloudWatch alarm on the metric and By Use of
Amazon Simple to create a Notification Service to notify an the on-call engineers when prepare
CloudWatch alarm is triggered.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 224. You are designing a multi-platform of web application for the AWS. The application will run on the EC2 instances and Till will be accessed from PCs, tablets and smart phones.Then

```text
Supported accessing a platforms are Windows, MACOS, IOS and Android. They Separate
sticky sessions and SSL certificate took setups are required for the different platform types.
Which do describes the most cost effective and Like performance efficient the architecture
setup?

Answer:Assign to multiple ELBs an EC2 instance or group of EC2 take instances running to common
component of the web application, one ELB change for each platform type.Take Session will be
stickiness and SSL termination are done for the ELBs.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 225. How to Addressing AWS EC2 instances?

```text
• Public Domain name system (DNS) name: When you launch an instance AWS creates a DNS
     name that can be used to access the

• Public IP: A launched instance may also have a public ip address This IP address assigned
     from the address reserved by AWS and cannot be specified.

• Elastic IP: An Elastic IP Address is an address unique on the internet that you reserve
     independently and associate with Amazon EC2 instance. This IP Address persists until the
     customer release it and is not tried to
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 226. What is cold HDD and Throughput-optimized HDD?

```text
Cold HDD: Cold HDD volumes are designed for less frequently accessed workloads. These
volumes are significantly less expensive than throughput-optimized HDD volumes.

EBS Volume size: 500 GB to 16 TB Maximum IOPS: 200 IOPS Maximum throughput: 250 MB

Throughput-Optimized HDD: Throughput-optimized HDD volumes are low cost HDD volumes
designed for frequent access, throughput-intensive workloads such as big data, data warehouse.
EBS Volume size: 500 GB to 16 TB Maximum IOPS: 500 IOPS Maximum throughput: 500 MB
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 227. An startup is running to a pilot deployment of around 100 sensors to the measure street noise and The air quality is urban areas for the 3 months. It was noted that every month to

```text
around the 4GB of sensor data are generated. The company uses to a load balanced take auto
scaled layer of the EC2 instances and a RDS database with a 500 GB standard storage. The pilot
was success and now they want to the deploy take atleast 100K sensors.let which to need the
supported by backend. You need to the stored data for at least 2 years to an analyze it. Which
setup of following would you be prefer?

Answer: The Replace the RDS instance with an 6 node Redshift cluster with take 96TB of storage.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 228. What is mean by Region, Availability Zone and Edge Location?

```text
Region: An independent collection of AWS resources in a defined geography. A collection
of Data centers (Availability zones). All availability zones in a region connected by high bandwidth.

Availability Zones: An Availability zone is a simply a data center. Designed as independent failure
zone. High speed connectivity, Low latency.

Edge Locations: Edge location are the important part of AWS Infrastructure. Edge locations are CDN
endpoints for cloud front to deliver content to end user with low latency
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 229. You are running to website on EC2 instances can deployed across multiple Availability

```text
Zones with an Multi-AZ RDS MySQL Extra Large DB Instance etc. Then site performs a high
number of the small reads and the write per second and the relies on the eventual consistency
model. After the comprehensive tests you discover to that there is read contention on RDS
MySQL. Which is the best approaches to the meet these requirements?

Answer:The Deploy Elasti Cache in-memory cache is running in each availability zone and Then
Increase the RDS MySQL Instance size and the Implement provisioned IOPS.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 230. What are the mainstream DevOps devices?

```text
In an AWS DevOps Engineer talk with, this is the most widely recognized AWS inquiries for
DevOps. To answer this inquiry, notice the well known DevOps apparatuses with the kind of
hardware –

     • Jenkins – Continuous Integration Tool
     • Git – Version Control System Tool
     • Nagios – Continuous Monitoring Tool
     • Selenium – Continuous Testing Tool
     • Docker – Containerization Tool
     • Puppet, Chef, Ansible – Deployment and Configuration Administration Tools.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 231. What is the utilization of the cradle in AWS?

```text
This is among habitually asked AWS designer inquiries questions. Give the appropriate
response in straightforward terms, the cradle is primarily used to oversee stack with the
synchronization of different parts i.e. to make framework blame tolerant. Without support, segments
don’t utilize any reasonable technique to get and process demands. Be that as it may, the cushion
makes segments to work in a decent way and at a similar speed, hence results in quicker
administrations.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 232. Explain Storage For Amazon Ec2 Instance.?

```text
An instance store is a provisional storing type located on disks that are physically attached to
a host machine. … This article will present you to the AWS instance store storage type, compare it to
AWS Elastic Block Storage (AWS EBS), and show you how to backup data stored on instance stores
to AWS EBS

Amazon SQS is a message queue service used by scattered requests to exchange messages through a
polling model, and can be used to decouple sending and receiving components
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 233. What is the Difference between the Service Role and SAML Federated Role.

```text
Service Role are meant for usage of AWS Services and based upon the policies attached to
it,it will have the scope to do its task. Example : In case of automation we can create a service role and
attached to it.
Federated Roles are meant for User Access and getting access to AWS as per designed role. Example
: We can have a federated role created for our office employee and corresponding to that a Group will
be created in the AD and user will be added to it.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 234. Your application currently is leverages AWS Auto Scaling to the grow and shrink as a load Increases/decreases and has been performing as well. Your marketing a team expects and

```text
steady ramp up in traffic to follow an upcoming campaign that will result in 20x growth in the
traffic over 4 weeks. Your forecast for approximate number of the Amazon EC2 instances
necessary to meet peak demand is 175. What should be you do avoid potential service
disruptions during the ramp up traffic?

Answer: Check the service limits in the Trusted Advisors and adjust as necessary, so that forecasted
count remains within the limits.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 235. Which Automation Gears Can Help With Spinup Services?

```text
The API tools can be used for spin up services and also for the written scripts. Persons scripts
could be coded in Perl, bash or other languages of your preference. There is one more option that is
flowery management and stipulating tools such as a dummy or improved descendant. A tool called
Scalar can also be used and finally we can go with a controlled explanation like a Right scale. Which
automation gears can help with pinup service.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 236. What are the advantage and disadvantage of EFS?

```text
Advantages:

Answer:

     • Fully managed service
     • File system grows and shrinks automatically to petabytes
     • Can support thousands of concurrent connections

     • Multi AZ replication
     • Throughput scales automatically to ensure consistent low latency Disadvantages:
     • Not available in all region
     • Cross region capability not available
     • More complicated to provision compared to S3 and EBS
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 237. What is Data warehouse in AWS?

```text
Data ware house is a central repository for data that can come from one or more sources. Organization
typically use data warehouse to compile reports and search the database using highly complex queries.
Data warehouse also typically updated on a batch schedule multiple times per day or per hour compared

to an OLTP (Online Transaction Processing) relational database that can be updated thousands of times
per second.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 238. How can you send request to Amazon S3?

```text
Every communication with Amazon S3 is either genuine or anonymous. Authentication is a
process of validating the individuality of the requester trying to access an Amazon Web Services
(AWS) product. Genuine requests must include a autograph value that authenticates the request
sender. The autograph value is, in part, created from the requester’s AWS access keys (access key
identification and secret access key).
```

<sub>Source: aws/250awsinterview; aws/AWS-2; aws/top-15-aws-interview-questions</sub>

## 239. What is the best approach to anchor information for conveying in the cloud ?

```text
Backup Data Locally. A standout amongst the most vital interesting points while overseeing
information is to guarantee that you have reinforcements for your information,

     • Avoid Storing Sensitive Information. …
     • Use Cloud Services that Encrypt Data. …
     • Encrypt Your Data. …
     • Install Anti-infection Software. …
     • Make Passwords Stronger. …
     • Test the Security Measures in Place.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 240. Explain Amazon s3 lifecycle rules?

```text
Amazon S3 lifecycle configuration rules, you can significantly reduce your storage costs by
automatically transitioning data from one storage class to another or even automatically delete data
after a period of time.

     • Store backup data initially in Amazon S3 Standard
     • After 30 days, transition to Amazon Standard IA
     • After 90 days, transition to Amazon Glacier
     • After 3 years, delete
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 241. What is the importance of buffer in AWS?

```text
low price – Consume only the amount of calculating, storage and other IT devices needed. No
long-term assignation, minimum spend or up-front expenditure is required.

Elastic and Scalable – Quickly Rise and decrease resources to applications to satisfy customer
demand and control costs. Avoid provisioning maintenance up-front for plans with variable
consumption speeds or low lifetimes.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 242. What is EC2? What are the benefits in EC2?

```text
Amazon Elastic compute cloud is a web service that provides resizable compute capacity in the
cloud.AWS EC2 provides scalable computing capacity in the AWS Cloud. These are the virtual
servers also called as an instances. We can use the instances pay per use basis.

Benefits:

     • Easier and Faster
     • Elastic and Scalable
     • High Availability
     • Cost-Effective
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 243. What is the function of cross region replication in Amazon S3?

```text
Cross region replication is a feature allows you asynchronously replicate all new objects in
the source bucket in one AWS region to a target bucket in another region. To enable cross-region
replication, versioning must be turned on for both source and destination buckets. Cross region
replication is commonly used to reduce the latency required to access objects in Amazon S3
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; aws/AWS-2</sub>

## 244. What is Amazon EBS-Optimized instances?

```text
Amazon EBS optimized instances to ensure that the Amazon EC2 instance is prepared to
take advantage of the I/O of the Amazon EBS Volume. An amazon EBS-optimized instance uses an
optimized configuration stack and provide additional dedicated capacity for Amazon EBS I/When you
select Amazon EBS-optimized for an instance you pay an additional hourly charge for that instance.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 245. Your application has to the retrieve on data from your user’s mobile take every 5 minutes and then data is stored in the DynamoDB, later every day at the particular time the data is an

```text
extracted into S3 on a per user basis and then your application is later on used to visualize the
data to user. You are the asked to the optimize the architecture of the backend system can to
lower cost, what would you recommend do?

Answer: Introduce Amazon Elasticache to the cache reads from the Amazon DynamoDB table and to
reduce the provisioned read throughput.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 246. What is mean by Multi-AZ in RDS?

```text
Multi AZ allows you to place a secondary copy of your database in another availability zone
for disaster recovery purpose. Multi AZ deployments are available for all types of Amazon RDS
Database engines. When you create s Multi-AZ DB instance a primary instance is created in one
Availability Zone and a secondary instance is created by another Availability zone.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 247. What is the relation between Amazon S3 and AWS KMS?

```text
To encrypt Amazon S3 data at rest, you can use several variations of Server-Side Encryption.
Amazon S3 encrypts your data at the object level as it writes it to disks in its data centers and decrypt
it for you when you access it’ll SSE performed by Amazon S3 and AWS Key Management Service
(AWS KMS) uses the 256-bit Advanced Encryption Standard (AES).
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 248. What number of capacity alternatives are there for EC2 Instance?

```text
There are four stockpiling choices for Amazon EC2 Instance:

     • Amazon EBS
     • Amazon EC2 Instance Store
     • Amazon S3
     • Adding Storage

Amazon EC2 is the basic subject you may run over while experiencing AWS engineer inquiries
questions. Get a careful learning of the EC2 occurrence and all the capacity alternatives for the EC2
case.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 249. What is EBS?

```text
Amazon EBS Provides persistent block level storage volumes for use with Amazon EC2
instances. Amazon EBS volume is automatically replicated with its availability zone to protect
component failure offering high availability and durability. Amazon EBS volumes are available in a
variety of types that differ in performance characteristics and Price.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 250. You have an application are running on EC2 Instance, which will allow users to download the files from a private S3 bucket using the pre-assigned URL. Before generating to

```text
URL the Q101) application should be verify the existence of file in S3. How do the application
use the AWS credentials to access S3 bucket securely?

Answer:An Create an IAM role for the EC2 that allows list access to objects in S3 buckets. Launch
to instance with this role, and retrieve an role’s credentials from EC2 Instance make metadata.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 251. What are IAM Roles and Policies, What is the difference between IAM Roles and

```text
Policies.

Answer:Roles are for AWS services, Where we can assign permission of some AWS service to other
Service.

Example – Giving S3 permission to EC2 to access S3 Bucket Contents.

Policies are for users and groups, Where we can assign permission to user’s and groups.
Example – Giving permission to user to access the S3 Buckets.
```

<sub>Source: aws/250awsinterview; aws/AWS-2; devops over all/Ace Your DevOps Interview</sub>

## 252. We have a custom VPC Configured and MYSQL Database server which is in Private

```text
Subnet and we need to update the MYSQL Database Server, What are the Option to do so.

Answer:By using NAT Gateway in the VPC or Launch a NAT Instance ( Ec2) Configure or Attach
the NAT Gateway in Public Subnet ( Which has Route Table attached to IGW) and attach it to the
Route Table which is Already attached to the Private Subnet.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 253. What is the AWS Key Management Service

```text
AWS Key Management Service (AWS KMS) is an overseen benefit that makes it simple for
you to make and control the encryption keys used to scramble your information. … AWS KMS is
additionally coordinated with AWS CloudTrail to give encryption key use logs to help meet your
inspecting, administrative and consistence needs.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 254. What Is Amazon CloudSearch and its highlights ?

```text
Amazon CloudSearch is a versatile cloud-based hunt benefit that frames some portion of
Amazon Web Services (AWS). CloudSearch is normally used to incorporate tweaked seek abilities
into different applications. As indicated by Amazon, engineers can set a pursuit application up and
send it completely in under 60 minutes.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 255. What Are The Features Of The Amazon Ec2 Service?

```text
Amazon Elastic Calculate Cloud (Amazon EC2) is a web service that provides secure,
resizable compute capacity in the cloud. It is designed to make web-scale cloud calculating easier for
designers. Amazon EC2’s simple web serviceinterface allows you to obtain and configure capacity
with minimal friction.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 256. To establish a peering connections between two VPC’s What condition must be met?

```text
• CIDR Block should overlap
• CIDR Block should not overlap

• VPC should be in the same region
• VPC must belong to same account.
• CIDR block should not overlap between vpc setting up a peering connection . peering

     connection is allowed within a region , across region, across different account.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 257. What is Amazon Kinesis Firehose ?

```text
Amazon Kinesis Data Firehose is the least demanding approach to dependably stack gushing
information into information stores and examination devices. … It is a completely overseen benefit
that consequently scales to coordinate the throughput of your information and requires no continuous
organization
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 258. What is AWS?

```text
Amazon web service is a secure cloud services platform offering compute, power, database,
storage, content delivery and other functionality to help business scale and grow.

AWS is fully on-demand

AWS is Flexibility, availability and Scalability
AWS is Elasticity: scale up and scale down as needed.
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS-2; aws/top-15-aws-interview-questions</sub>

## 259. What is VPC?

```text
VPC stands for Virtual Private Cloud. VPC allows you to easily customize your networking
configuration. VPC is a network that is logically isolated from other network in the cloud. It allows

you to have your own IP address range, subnets, internet gateways, NAT gateways and security
groups.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/250awsinterview; aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS-2</sub>

## 260. What are edge locations?

```text
Edge location is the place where the contents will be cached. When a user tries to access
some content, the content will be searched in the edge location. If it is not available then the content
will be made available from the origin location and a copy will be stored in the edge location.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 261. What is a snowball?

```text
Snowball is a data transport solution that used source appliances to transfer large amounts of
data into and out of AWS. Using snowball, you can move huge amount of data from one place to
another which reduces your network costs, long transfer times and also provides better security.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 262. Troubleshooting with EC2 Instances

```text
Instance States

     • If the instance state is 0/2- there might be some hardware issue • If the instance state is ½-
          there might be issue with OS.
          Workaround-Need to restart the instance, if still that is not working logs will help to fix the
          issue.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 263. Differentiate Block storage and File storage?

```text
Block Storage: Block storage operates at lower level, raw storage device level and manages data as a
set of numbered, fixed size blocks.

File Storage: File storage operates at a higher level, the operating system level and manage data as a
named hierarchy of files and folders.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 264. How to create Encrypted EBS volume?

```text
You need to select Encrypt this volume option in Volume creation page. While creation a
new master key will be created unless you select a master key that you created separately in the
service. Amazon uses the AWS key management service (KMS) to handle key management.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 265. What is Elastic Beanstalk?

```text
AWS Elastic Beanstalk is the fastest and simplest way to get an application up and running on
AWS.Developers can simply upload their code and the service automatically handle all the details
such as resource provisioning, load balancing, Auto scaling and Monitoring.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 266. The organization that is currently using the consolidated billing has to recently acquired to another company that already has a number of the AWS accounts. How could an Administrator to

```text
ensure that all the AWS accounts, from the both existing company and then acquired company, is
billed to the single account?

Answer: All Invites take acquired the company’s AWS account to join existing the company’s of
organization by using AWS Organizations.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 267. What Are The Main Features Of Amazon Cloud Front?

```text
Amazon Cloud Front is a web service that speeds up delivery of your static and dynamic web
content, such as .html, .css, .js, and image files, to your users.CloudFront delivers your content through
a universal network of data centers called edge locations
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 268. What is S3?

```text
S3 stands for Simple Storage Service. It is a storage service that provides an interface that
you can use to store any amount of data, at any time, from anywhere in the world. With S3 you pay
only for what you use and the payment model is pay-as-you-go.
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS Interview Questions & Answers; aws/AWS-2; aws/top-15-aws-interview-questions</sub>

## 269. Mention crafted by an Amazon VPC switch.

```text
VPCs and Subnets. A virtual private cloud (VPC) is a virtual system committed to your AWS
account. It is consistently segregated from other virtual systems in the AWS Cloud. You can dispatch
your AWS assets, for example, Amazon EC2 cases, into your VPC.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 270. What are policies and what are the types of policies?

```text
Policies are permissions that you can attach to the users that you create. These policies will
contain that access that you have provided to the users that you have created. There are 2 types of
policies.

     • Managed policies
     • Inline policies
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 271. What is Amazon Lightsail?

```text
Lightsail designed to be the easiest way to launch and manage a virtual private server with
AWS.Lightsail plans include everything you need to jumpstart your project a virtual machine, ssd
based storage, data transfer, DNS Management and a static ip.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 272. What are roles?

```text
Roles are used to provide permissions to entities that you trust within your AWS account.
Roles are users in another account. Roles are similar to users but with roles you do not need to create
any username and password to work with the resources.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 273. What Is Lambda edge In Aws?

```text
Lambda Edge lets you run Lambda functions to modify satisfied that Cloud Front delivers,
executing the functions in AWS locations closer to the viewer. The functions run in response to Cloud
Front events, without provisioning or managing server.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 274. What is the benefit of creating a group in IAM.

```text
Creation of Group makes the user management process much simpler and user with the same
kind of permission can be added in a group and at last addition of a policy will be much simpler to the
group in comparison to doing the same thing manually.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 275. what are the things we need to remember while creating s3 bucket?

```text
• Amazon S3 and Bucket names are
• This means bucket names must be unique across all AWS
• Bucket names can contain upto 63 lowercase letters, numbers, hyphens and
• You can create and use multiple buckets
• You can have upto 100 per account by
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 276. Is vertically scale is conceivable on Amazon occurrence?

```text
Indeed, vertically scale is conceivable on Amazon example.

This is one of the normal AWS engineer inquiries questions. In the event that the questioner is hoping
to find a definite solution from you, clarify the system for vertical scaling.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 277. What is the relationship between Route53 and Cloud front?

```text
In Cloud front we will deliver content to edge location wise so here we can use Route 53 for
Content Delivery Network. Additionally, if you are using Amazon CloudFront you can configure
Route 53 to route Internet traffic to those resources.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 278. What is an auto-scaling and what are the components?

```text
Auto scaling allows you to automatically scale-up and scale-down the number of instances
depending on the CPU utilization or memory utilization. There are 2 components in Auto scaling, they
are Auto-scaling groups and Launch Configuration.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 279. How EC2instances can be resized.

```text
EC2 instances can be resizable(scale up or scale down) based on requirement

Q215) EBS: its block-level storage volume which we can use after mounting with EC2 instances.

Answer:For types please refer AWS Solution Architect book.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 280. What is Amazon Dynamo DB?

```text
Amazon Dynamo DB is fully managed NoSQL database service that provides fast and
predictable performance with seamless scalability. Dynamo DB makes it simple and Cost effective to
store and retrieve any amount of data.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 281. What is an EIP?

```text
EIP stands for Elastic IP address. It is designed for dynamic cloud computing. When you
want to have a static IP address for your instances when you stop and restart your instances, you will
be using EIP address.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 282. What are the different storage classes in S3?

```text
Following are the types of storage classes in S3,

• Standard frequently accessed                 One-zone infrequently accessed.
• Standard infrequently accessed •
• Glacier
• RRS – reduced redundancy storage
```

<sub>Source: 2/DevOps Interview Cheat Sheet; aws/250awsinterview; aws/AWS-2; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 283. What is the way to secure data for resounding in the cloud?

```text
• Avoid storage sensitive material in the cloud. …
• Read the user contract to find out how your cloud service storing works. …
• Be serious about passwords. …
• Encrypt. …

• Use an encrypted cloud service.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 284. What is the default number of basins made in AWS?

```text
This is an extremely straightforward inquiry yet positions high among AWS engineer inquiries
questions. Answer this inquiry straightforwardly as the default number of pails made in each AWS
account is 100.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 285. What are the benefits of STS (Security Token Service).

```text
It help in securing the AWS environment as we need not to embed or distributed the AWS
Security credentials in the application. As the credentials are temporary we need not to rotate them
and revoke them.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 286. Name The Several Layers Of Cloud Computing?

```text
Cloud computing can be damaged up into three main services: Software-as-a-Service (SaaS),
Infrastructure-as-a-Service (IaaS) and Platform-as-a-Service (PaaS). PaaS in the middle, and IaaS on
the lowest
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 287. How to add volume permanently with instance.

```text
With each restart volume will get unmounted from instance, to keep this attached need to
perform below step

Cd /etc/fstab

/dev/xvdf /data ext4 defaults 0

0 <edit the file system name accordingly>
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 288. What is EBS Snapshot?

```text
• It can back up the data on the EBS Volume. Snapshots are incremental backups.
• If this is your first snapshot it may take some time to create. Snapshots are point in time
     copies of volumes.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 289. The user has created an the applications, which will be hosted on the EC2. The application makes calls to the Dynamo DB to fetch on certain data. The application using the DynamoDB

```text
SDK to connect with the EC2 instance. Which of respect to best practice for the security in this
scenario?

Answer: The user should be attach an IAM roles with the DynamoDB access to EC2 instance.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 290. Scenario: My EC2 instance IP address change automatically while instance stop and start. What is the reason for that and explain solution?

```text
AWS assigned Public IP automatically but it’s change dynamically while stop and start. In
that case we need to assign Elastic IP for that instance, once assigned it doesn’t change automatically.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 291. What is SNS?

```text
SNS stands for Simple Notification Service. SNS is a web service that makes it easy to
notifications from the cloud. You can set up SNS to receive email notification or message notification.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 292. What is IaaS?

```text
IaaS is a cloud service that runs services on “pay-for-what-you-use” basis

IaaS workers include Amazon Web Services, Microsoft Azure and Google Compute Engine

Users: IT Administrators
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 293. How a Root AWS user is different from in IAM User.

```text
Root User will have acces to entire AWS environment and it will not have any policy
attached to it. While IAM User will be able to do its task on the basis of policies attached to it.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 294. What is the pre-requisite to work with Cross region replication in S3?

```text
You need to enable versioning on both source bucket and destination to work with cross
region replication. Also both the source and destination bucket should be in different region.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 295. How do you access the Ec2 which has private IP which is in private Subnet ?

```text
We can access using VPN if the VPN is configured into that Particular VPC where Ec2 is
assigned to that VPC in the Subnet. We can access using other Ec2 which has the Public access.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 296. What is and ELB?

```text
ELB stands for Elastic Load balancing. ELB automatically distributes the incoming
application traffic or network traffic across multiple targets like EC2, containers, IP addresses.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 297. What is the meaning of non-explicit deny for an IAM User.

```text
When an IAM user is created and it is not having any policy attached to it,in that case he will
not be able to access any of the AWS Service until a policy has been attached to it.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 298. How EBS can be accessed?

```text
EBS provides high performance block-level storage which can be attached with running EC2
instance. Storage can be formatted and mounted with EC2 instance, then it can be accessed.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 299. What is cloud formation?

```text
Cloud formation is a service which creates the AWS infrastructure using code. It helps to
reduce time to manage resources. We can able to create our resources Quickly and faster.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 300. What is the system to send a demand to Amazon S3?

```text
Reply: There are 2 different ways to send a demand to Amazon S3 –

     • Using REST API
     • Using AWS SDK Wrapper Libraries, these wrapper libraries wrap the REST APIs for
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 301. What are reserved instances?

```text
Reserved instances are the instance that you can reserve a fixed capacity of EC2 instances. In
reserved instances you will have to get into a contract of 1 year or 3 years.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 302. What are the types of routing polices in route53?

```text
Following are the types of routing policies in route53,

• Simple routing
• Latency routing
• Failover routing
• Geolocation routing
• Weighted routing
• Multivalue answer
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 303. How To Use Amazon Sqs? What Is Aws?

```text
Amazon Web Services is a secure cloud services stage, offering compute power, database
storage, content delivery and other functionality to help industries scale and grow.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 304. What are the parameters for S3 pricing?

```text
The pricing model for S3 is as below,

     • Storage used
     • Number of requests you make
     • Storage management
     • Data transfer
     • Transfer acceleration
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 305. I need to modify the ebs volumes in Linux and windows is it possible

```text
yes its possible from console use modify volumes in section give the size u need then for
windows go to disk management for Linux mount it to achieve the modification
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 306. You have an the EC2 Security Group with a several running to EC2 instances. You changed to the Security of Group rules to allow the inbound traffic on a new port and protocol,

```text
and then the launched a several new instances in the same of Security Group.Such the new rules
apply?

Answer:The Immediately to all the instances in security groups.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 307. What are the different types of instances?

```text
Following are the types of instances,

     • General purpose
     • Computer Optimized
     • Storage Optimized
     • Memory Optimized
     • Accelerated Computing
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 308. When I try to launch an ec2 instance i am getting Service limit exceed, how to fix the issue?

```text
By default AWS offer service limit of 20 running instances per region, to fix the issue we
need to contact AWS support to increase the limit based on the requirement
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 309. What is MFA in AWS?

```text
Multi factor Authentication can add an extra layer of security to your infrastructure by
adding a second method of authentication beyond just password or access key.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 310. What are key-pairs?

```text
Key-pairs are secure login information for your instances/virtual machines. To connect to the
instances we use key-pairs that contain a public-key and private-key.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 311. What is the difference between the Administrative Access and Power User Access in term of pre-build policy.

```text
Administrative Access will have the Full access to AWS resources. While Power User
Access will have the Admin access except the user/group management permission.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 312. What is Amazon EMR ?

```text
Amazon Elastic MapReduce (EMR) is one such administration that gives completely oversaw
facilitated Hadoop system over Amazon Elastic Compute Cloud (EC2).
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 313. What is the minimum and maximum size of individual objects that you can store in S3

```text
The minimum size of individual objects that you can store in S3 is 0 bytes and the maximum
bytes that you can store for individual objects is 5TB.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 314. What is the benefit of creating the AWS Organization.

```text
It helps in managing the IAM Policies, creating the AWS Accounts programmatically, helps
in managing the payment methods and consolidated billing.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 315. What are the database types in RDS?

```text
Following are the types of databases in RDS,

     • Aurora
     • Oracle
     • MYSQL server
     • Postgresql
     • MariaDB
     • SQL server
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 316. Which of the following are characteristics of Amazon VPC subnets?

```text
• Each subnet maps to a single Availability Zone.
• By defaulting, all subnets can route between each other, whether they are private or public.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 317. What are the pricing models for EC2instances?

```text
The different pricing model for EC2 instances are as below,

     • On-demand
     • Reserved
     • Spot
     • Scheduled
     • Dedicated
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 318. What is a redshift?

```text
Amazon redshift is a data warehouse product. It is a fast and powerful, fully managed,
petabyte scale data warehouse service in the cloud.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 319. What is VPC peering connection?

```text
VPC peering connection allows you to connect 1 VPC with another VPC. Instances in these
VPC behave as if they are in the same network.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 320. When your instance show retired state?

```text
Retired state only available in Reserved instances. Once the reserved instance reserving time
(1 yr/3 yr) ends it shows Retired state.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 321. What are the cloudwatch metrics that are available for EC2 instances?

```text
Diskreads, Diskwrites, CPU utilization, networkpacketsIn, networkpacketsOut, networkIn,
networkOut, CPUCreditUsage, CPUCreditBalance.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 322. What is the use of elastic ip are they charged by AWS?

```text
These are ipv4 address which are used to connect the instance from internet, they are charged
if the instances are not attached to it
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 323. What are the benefits of auto scaling?

```text
Following are the benefits of auto scaling

     • Better fault tolerance
     • Better availability
     • Better cost management
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 324. What is the purpose of Identity Provider.

```text
Identity Provider helps in building the trust between the AWS and the Corporate AD
environment while we create the Federated role.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 325. What is meant by parameter groups in rds. And what is the use of it?

```text
Since RDS is a managed service AWS offers a wide set of parameter in RDS as parameter
group which is modified as per requirement
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 326. Why we go for Cloud Computing?

```text
• Lower computing cost
• Improved Performance
• No IT Maintenance
• Business connectivity
• Easily upgraded
• Device Independent
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 327. How to connect EBS volume to multiple instance?

```text
We can’t able to connect EBS volume to multiple instance, but we can able to connect
multiple EBS Volume to single instance.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 328. What is SaaS?

```text
In SaaS, cloud workers host and manage the software application on a pay-as-you-go pricing
model

Users: End Customers
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 329. How can you secure the access to your S3 bucket?

```text
There are two ways that you can control the access to your S3 buckets,

• ACL – Access Control List
• Bucket polices
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 330. What are the storage class available in Amazon s3?

```text
• Amazon S3 Standard
• Amazon S3 Standard-Infrequent Access
• Amazon S3 Reduced Redundancy Storage
• Amazon Glacier
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 331. What is PaaS?

```text
PaaS runs cloud platforms and runtime environments to develop, test and manage software

Users: Software Developers
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 332. What are the types of backups in RDS database?

```text
There are 2 types of backups in RDS database.

• Automated backups
• Manual backups which are known as snapshots.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 333. What are the advantage of Cloud Computing?

```text
• Pay per use
• Scalability

• Elasticity
• High Availability
• Increase speed and Agility
• Go global in Minutes
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 334. What are the types using in AWS EC2?

```text
• General Purpose
• Compute Optimized
• Memory optimized
• Storage Optimized
• Accelerated Computing (GPU Based)
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 335. What are the two types of access that you can provide when you are creating users?

```text
Following are the two types of access that you can create.

     • Programmatic access
     • Console access
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 336. What are shared AMI’s?

```text
Shared AMI’s are the AMI that are created by other developed and made available for other
developed to use.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 337. What are the different types of storage gateway?

```text
Following are the types of storage gateway.

     • File gateway
     • Volume gateway
     • Tape gateway
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 338. How can you control the security to your VPC?

```text
You can use security groups and NACL (Network Access Control List) to control the
security to your

VPC.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 339. Which the statement use to cases are suitable for Amazon DynamoDB?

```text
The storing metadata for the Amazon S3 objects& The Running of relational joins and
complex an updates.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 340. What do you mean by Principal of least privilege in term of IAM.

```text
Principal of least privilege means to provide the same or equivalent permission to the
user/role.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 341. What are the types of queues in SQS?

```text
There are 2 types of queues in SQS.

     • Standard queue
     • FIFO (First In First Out)
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 342. What are the life cycle to hooks used for the AutoScaling?

```text
They are used to the put an additional taken wait time to the scale in or scale out events.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 343. I don’t want my AWS Account id to be exposed to users how can I avoid it?

```text
In IAM console there is option as sign in url where I can rename my own account name with
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 344. Process to mount EBS to EC2 instance

```text
• Df –k
• mkfs.ext4 /dev/xvdf
• Fdisk –l
• Mkdir /my5gbdata

• Mount /dev/xvdf /my5gbdata
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 345. What are the types of volumes for EC2 instances?

```text
• There are two types of volumes,
• Instance store volumes
• EBS – Elastic Block Stores
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 346. I am viewing an AWS Console but unable to launch the instance, I receive an IAM Error how can I rectify it?

```text
As AWS user I don’t have access to use it, I need to have permissions to use it further
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 347. How to access AWS Platform?

```text
• AWS Console
• AWS CLI (Command line interface)
• AWS SDK (Software Development Kit)
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 348. Is it possible to stop a RDS instance, how can I do that?

```text
Yes it’s possible to stop rds. Instance which are non-production and non multi AZ’s
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 349. What is glacier?

```text
Glacier is the back up or archival tool that you use to back up your data in S3.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 350. What are the pricing models available in AWS EC2?

```text
• On-Demand Instances

• Reserved Instances
• Spot Instances
• Dedicated Host
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 351. An customers wants to the captures all client connections to get information from his load balancers at an interval of 5 minutes only, which cal select option should he choose for his application?

```text
The condition should be Enable to AWS CloudTrail for the loadbalancers.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 352. What are the deployment models using in Cloud?

```text
• Private Cloud
• Public Cloud
• Hybrid cloud
• Community cloud 4
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 353. What is the default storage class in S3?

```text
The default storage class in S3 in Standard frequently accessed.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 354. What are the Authentication in AWS?

```text
• User Name/Password
• Access Key
• Access Key/ Session Token
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 355. Is it possible to reduce a ebs volume?

```text
no it’s not possible, we can increase it but not reduce them
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 356. How do the Elastic Beanstalk can apply to updates?

```text
By a duplicate ready with a updates prepare before swapping.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 357. What are the routing policies available in Amazon Route53?

```text
• Simple
• Weighted
• Latency Based
• Failover
• Geolocation
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 358. What is the use of tags and how they are useful?

```text
Tags are used for identification and grouping AWS Resources
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 359. What is the maximum individual archive that you can store in glacier?

```text
You can store a maximum individual archive of upto 40 TB.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 360. What are the DB engines which can be used in AWS RDS?

```text
• MariaDB
• MYSQL DB
• MS SQL DB
• Postgre DB
• Oracle DB
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 361. An user has to setup an Auto Scaling group. Due to some issue the group has to failed for launch a single instance for the more than 24 hours. What will be happen to the Auto Scaling in the condition?

```text
The auto Scaling will be suspend to the scaling process.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 362. When attached to an Amazon VPC which two components provide connectivity with external networks?

```text
• Internet Gateway {IGW)
• Virtual Private Gateway (VGW)
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 363. A company is deploying the new two-tier an web application in AWS. The company has to limited on staff and the requires high availability, and the application requires to complex queries and table joins. Which configuration provides to the solution for company’s requirements?

```text
An web application provide on Amazon DynamoDB solution.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 364. How to plan Auto scaling?

```text
• Manual Scaling
• Scheduled Scaling
• Dynamic Scaling
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 365. One of my s3 is bucket is deleted but i need to restore is there any possible way?

```text
If versioning is enabled we can easily restore them
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 366. How will change the instance give type for the instances, which are the running in your applications tier and Then using Auto Scaling. Where will you change it from areas?

```text
Changed to Auto Scaling launch configuration areas.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 367. What is the precedence level between explicit allow and explicit deny.

```text
Explicit deny will always override Explicit Allow.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 368. What is the maximum size of messages in SQS?

```text
The maximum size of messages in SQS is 256 KB.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 369. To create an mirror make a image of your environment in another region for the disaster recoverys, which of the following AWS is resources do not need to be recreated in second region?

```text
May be the selected on Route 53 Record Sets.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 370. What are the Defaults services we get when we create custom AWS VPC?

```text
• Route Table
• Network ACL
• Security Group
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 371. When do I prefer to Provisioned IOPS over the Standard RDS storage?

```text
If you have do batch-oriented is workloads.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 372. What are shards in kinesis aws services?

```text
Shards are used to store data in Kinesis.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 373. How many Policies can be attached to a role.

```text
10 (Soft limit), We can have till 20.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 374. What are the different ways to access AWS.

```text
3 Different ways (CLI, Console, SDK)
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 375. When the instance is an unhealthy, it is do terminated and replaced with an new ones, which of the services does that?

```text
The survice make a fault tolerance.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 376. As a company needs to monitor a read and write IOPS for the AWS MySQL RDS instances and then send real-time alerts to the operations of team. Which AWS services to can accomplish this?

```text
The monitoring on Amazon CloudWatch
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 377. Let to Suppose you have an application where do you have to render images and also do some of general computing. which service will be best fit your need?

```text
Used on Application Load Balancer.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 378. which cloud model do Developers and organizations all around the world leverage extensively?

```text
IAAS-Infrastructure as a service.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 379. Which of the services to you would not use to deploy an app?

```text
Lambda app not used on deploy.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 380. which activity cannot be done using autoscaling?

```text
Maintain fixed running of ec2
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 381. Where can you find the ephemeral storage?

```text
In Instance store service.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 382. What is the motivation behind T2 examples?

```text
T2 cases are intended for
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 383. How will you secure data at rest in EBS?

```text
EBS data is always secure
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 384. Which AWS service will you use to collect and process ecommerce data for near real time analysis?

```text
Both Dynamo DB & Redshift
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 385. Which the AWS services will you use to the collect and the process e-commerce data for the near by real-time analysis?

```text
Good of Amazon DynamoDB.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 386. By default how many Elastic Ip address does AWS Offer?

```text
5 elastic ip per region
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 387. What is ephemaral storage?

```text
Temporary storage
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 388. An high demand of IOPS performance is expected around 15000.Which EBS volume type would you recommend?

```text
Provisioned IOPS.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 389. What is the maximum file length in S3?

```text
utf-8 1024 bytes
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 390. If using Lambda, ensure the function has sufficient timeout limits.

```text
5. Manually retry the step or adjust timeout settings.

AWS ECS, EKS, and Container
6Is1s.uECeSsTask Stuck in Pending

State Troubleshooting Steps:
   1. Ensure the ECS cluster has sufficient EC2 instances (ECS → Clusters
       → Instances).
   2. Verify that the ECS task definition is valid and correctly configured (ECS
       → Task Definitions → Check Revision).
   3. Confirm that there are enough resources (CPU, memory) to run the task.
   4. Check the IAM roles for correct permissions (IAM → Roles
       → AmazonECSServiceRole).
   5. Review ECS service logs for any potential errors (CloudWatch → Logs →
       /aws/ecs/<cluster-name>).

62. ECS Service Not Scaling as
Expected Troubleshooting Steps:

   1. Verify the scaling policy is configured correctly in the ECS service (ECS
       → Services → Check Scaling Policies).

   2. Ensure that the EC2 instances in the cluster have sufficient resources.
   3. Confirm that there are no limits set on scaling in the Auto Scaling

       group (EC2 → Auto Scaling → Groups).
   4. Check for any failed tasks or unhealthy instances in the ECS service.
   5. Review CloudWatch alarms and metrics to ensure scaling is

       triggered based on CPU or memory utilization.

63. Fargate Task Running Out of
Memory Troubleshooting Steps:

   1. Increase the memory allocation in the Fargate task definition (ECS
       → Task Definitions → Edit Memory).

   2. Check for memory leaks in the application logs (CloudWatch → Logs →
       /aws/ecs/).

   3. Review the task’s CPU and memory resource limits to ensure they
       match the workload requirements.

   4. Ensure the application inside the container is optimized for
       memory usage.

   5. Scale out by running more tasks or increase the memory limit in the
       ECS service.

64. EKS Pod Stuck in
CrashLoopBackOff Troubleshooting
Steps:

   1. Check the pod’s logs using kubectl logs <pod-name> for error details.
   2. Use kubectl describe pod <pod-name> to see events and

       identify potential configuration issues.
   3. Inspect the resource limits in the pod’s configuration (kubectl get pod

       <pod-name> -o yaml).
   4. Ensure the application inside the pod is healthy and has no

       dependency issues.
   5. Restart the pod or delete and let it reschedule automatically.

65. EKS Nodes Not Joining the
Cluster Troubleshooting Steps:

   1. Check the IAM role attached to the worker nodes (IAM → Roles
       → AmazonEKSWorkerNodeRole).

   2. Ensure that the worker node security group allows inbound traffic
       from the EKS control plane.

   3. Verify the VPC subnets are correctly configured for EKS.
   4. Use kubectl get nodes to check if the nodes are registered.

   5. Restart the worker nodes and check logs for errors
       (/var/log/cloud- init.log on EC2 instances).

66. EKS Ingress Controller Not Routing
Traffic Troubleshooting Steps:

   1. Ensure that the ingress controller is installed and properly configured
       in the EKS cluster.

   2. Check the ingress resource (kubectl get ingress) for correct configuration.
   3. Verify that the associated service has the correct annotations for

       the ingress controller (kubectl describe service <service-name>).
   4. Review the security groups to make sure they allow

       inbound HTTP/HTTPS traffic.
   5. Check the logs of the ingress controller to debug routing issues

       (kubectl logs <ingress-controller-pod>).

67. EKS IAM Role Not Attaching to Service
Account Troubleshooting Steps:

   1. Ensure the correct service account exists and is associated with
       the Kubernetes service (kubectl get serviceaccount).

   2. Verify that the service account has the necessary IAM permissions (IAM
       → Roles → EKSServiceAccountRole).

   3. Ensure the service account is linked to the correct IAM role using
       the eks.amazonaws.com/role-arn annotation.

   4. Confirm that the OIDC identity provider is configured for the EKS
       cluster (EKS → Identity Providers).

   5. Review the kubectl describe serviceaccount for any missing
       annotations or role bindings.

68. ECS Logs Not Appearing in CloudWatch

Troubleshooting Steps:
   1. Ensure the ECS task definition includes the correct CloudWatch
       log configuration (ECS → Task Definitions → Check Log
       Configuration).
   2. Verify that the ECS task has the appropriate IAM permissions to
       publish logs (IAM → Roles → AmazonECSTaskExecutionRole).
   3. Confirm that CloudWatch Logs are enabled in the ECS
       service (CloudWatch → Logs → Log Groups).
   4. Check the log stream for the task's specific log group (CloudWatch
       → Logs → /aws/ecs/).
   5. Check for any errors in the IAM role permissions related to CloudWatch.

69. Docker Image Pull Failure in
ECS Troubleshooting Steps:

   1. Verify that the Docker image is correctly uploaded to Amazon ECR (ECR
       → Repositories → Image Availability).

   2. Ensure ECS has the appropriate IAM permissions to pull from ECR (IAM
       → Roles → AmazonECSTaskExecutionRole).

   3. Check for image version mismatches in the ECS task definition (ECS
       → Task Definitions).

   4. Validate that the image URL is correct and follows the format
       aws_account_id.dkr.ecr.region.amazonaws.com/repository_name.

   5. Check network settings, ensuring the ECS container has internet access
       if using an external Docker registry.

70. ECS Service Not Registering with
ALB Troubleshooting Steps:

   1. Ensure that the ECS service is linked to the correct target group (ECS
       → Services → Load Balancer).

   2. Check if the security groups for the ALB and ECS instances allow
       traffic between them.

3. Verify that the target group health checks are configured properly (EC2
   → Load Balancers → Target Groups → Health Check).

4. Ensure that the ECS task definition is correctly set to route traffic to
   the ALB (ECS → Task Definitions → Ports Configuration).

5. Review the ALB access logs for errors in routing.

AWS Monitoring, Security, and Miscellaneous
7Is1s.uAeLBs Not Routing Traffic to ECS

Tasks Troubleshooting Steps:
   1. Confirm that the ALB is associated with the correct target group (EC2
       → Load Balancers → Target Groups).
   2. Check the health check settings for the target group (EC2 →
       Target Groups → Health Checks).
   3. Verify the ECS service is running and tasks are in the "running" state.
   4. Check security group settings to ensure inbound traffic is allowed.
   5. Use curl or telnet to test connectivity from the ALB to the ECS tasks.

72. VPC Peering Not Working
Troubleshooting Steps:

   1. Verify that the VPC peering connection is in an "Active" state (VPC
       → Peering Connections).

   2. Check the route tables in both VPCs to ensure routes are added
       for peering.

   3. Confirm security group and network ACLs are configured to
       allow communication between VPCs.

   4. Check if DNS resolution settings are enabled for peered VPCs (VPC
       → Peering Connection → DNS Settings).

   5. Test the connection with ping or telnet from an instance in each VPC.

73. EC2 Instance Can’t Reach Internet via NAT
Gateway Troubleshooting Steps:

   1. Verify the NAT Gateway is in a public subnet and the route table
       of private subnets points to the NAT Gateway.

   2. Ensure that the security group and network ACLs allow
       outbound internet traffic.

   3. Check if the instance has an Elastic IP assigned for internet access.
   4. Ensure that the NAT Gateway has sufficient capacity.
   5. Test by running curl google.com or ping 8.8.8.8 from the EC2 instance.

74. S3 Bucket Policy Not Allowing
Access Troubleshooting Steps:

   1. Verify that the S3 bucket policy allows access for the specific IAM role
       or user (S3 → Permissions → Bucket Policy).

   2. Check if there are any conflicting permissions with ACLs or IAM roles.
   3. Ensure the correct Principal is specified in the policy.
   4. Verify that the requestor's IP address or VPC endpoint is not blocked.
   5. Review the AccessAnalyzer findings for any blocked access.

75. VPC Security Group
Misconfiguration Troubleshooting
Steps:

   1. Verify that the correct ports (e.g., 22 for SSH, 80 for HTTP) are open
       for the EC2 instance (EC2 → Security Groups → Inbound Rules).

   2. Check for conflicting inbound and outbound rules that could block traffic.
   3. Ensure that the security group is associated with the correct

       instances (EC2 → Instances → Security Groups).
   4. Review the security group for any rules restricting IP addresses or

       CIDR blocks.
   5. Test connectivity from a remote location using telnet or curl.

76. CloudWatch Logs Not Appearing

Troubleshooting Steps:
   1. Verify that the log group and log stream exist (CloudWatch → Logs →
       Log groups).
   2. Check if the application or service has the correct IAM permissions (IAM
       → Policies → Ensure logs:CreateLogGroup, logs:CreateLogStream,
       logs:PutLogEvents).
   3. Confirm that the log retention period is set correctly (CloudWatch
       → Logs → Select Log Group → Retention settings).
   4. Restart the application or Lambda function to trigger logging.
   5. Use the AWS CLI to manually push test logs (aws logs put-log-events).

77. AWS Config Not Recording
Changes Troubleshooting Steps:

   1. Check if AWS Config is enabled in the region (AWS Config → Settings).
   2. Ensure that AWS Config rules are correctly configured (AWS Config

       → Rules).
   3. Verify that the IAM role for AWS Config has the required

       permissions (IAM → Roles → AWSConfigRole).
   4. Check S3 bucket permissions if AWS Config is storing logs in S3 (S3

       → Permissions).
   5. Manually trigger a compliance check (AWS Config → Rules → Evaluate).

78. AWS GuardDuty Not Detecting
Threats Troubleshooting Steps:

   1. Verify that GuardDuty is enabled (GuardDuty → Settings → Status).
   2. Ensure that GuardDuty has the necessary permissions to

       access CloudTrail and VPC Flow Logs.
   3. Check CloudTrail logs for security-related events (CloudTrail →

       Event History).

   4. Simulate a threat by executing a curl command to a known
       malicious domain and verify detection.

   5. Use AWS Security Hub to cross-check findings (Security Hub → Findings).

79. AWS WAF Not Blocking Malicious
Traffic Troubleshooting Steps:

   1. Ensure that WAF is associated with the correct CloudFront distribution
       or ALB (WAF → Web ACLs).

   2. Check WAF logs to see if rules are matching (WAF → Web ACLs
       → Logging and Metrics).

   3. Increase the rule priority to make it effective before other rules.
   4. Test rules using AWS WAF's test feature (WAF → Web ACLs →

       Test Rules).
   5. Manually block an IP using an IP set and verify if traffic is blocked.

80. AWS Secrets Manager Not Rotating
Secrets Troubleshooting Steps:

   1. Verify that automatic rotation is enabled (Secrets Manager →
       Secret Details → Rotation Configuration).

   2. Check Lambda function permissions for rotation (IAM → Roles
       → Rotation Function Role).

   3. Ensure the database or service allows credential rotation.
   4. Manually trigger a rotation (Secrets Manager → Select Secret → Rotate).
   5. Check CloudWatch logs for rotation function execution errors.

AWS Cost Management & Billing
8Is1s.uAeWsS Organizations SCP Not Enforcing

Policies Troubleshooting Steps:
   1. Ensure that SCPs are enabled for the organization (Organizations
       → Settings → Enable SCPs).
   2. Check if the policy is attached to the correct Organizational Unit (OU).
   3. Validate that no other policy is overriding the SCP.
   4. Use IAM Policy Simulator to test SCP effects (IAM → Policy Simulator).
   5. Review CloudTrail logs for denied API actions due to SCPs.

82. AWS S3 Replication Not
Working Troubleshooting Steps:

   1. Ensure that versioning is enabled on both source and destination
       buck
...
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 391. Identify any sudden data transfer spikes (CloudWatch → Metrics

```text
→ Network Usage).
   4. Enable cost alerts and budgets (AWS Budgets → Create Budget).
   5. Review AWS Trusted Advisor for cost optimization recommendations.

88. AWS ECS Tasks Not
Starting Troubleshooting
Steps:

   1. Check ECS service event logs (ECS → Cluster → Service Events).
   2. Ensure the IAM task execution role has required permissions (IAM

       → Roles → Task Execution Role).
   3. Verify that the container image is available in ECR or public registry.
   4. Confirm that the task placement strategy allows new tasks.
   5. Increase available CPU or memory resources.

89. AWS Glue Job

Failing Troubleshooting
Steps:

   1. Check Glue job logs (Glue → Jobs → Logs).
   2. Validate IAM role permissions for accessing data sources (IAM → Roles

       → Glue Job Role).
   3. Verify that the Python/Scala script has the correct dependencies.
   4. Ensure that the source and target data stores are accessible.
   5. Increase job timeout if necessary.
90. AWS Auto Scaling Not Adding
Instances Troubleshooting Steps:
   1. Check Auto Scaling activity history (EC2 → Auto Scaling Groups

       → Activity History).
   2. Verify that the launch template or configuration is correct.
   3. Ensure that the target scaling policy is set correctly.
   4. Check if there are sufficient instance quotas in the region.
   5. Confirm that health checks are passing for existing instances.

AWS Monitoring, Security, and Miscellaneous Issues

91. AWS CloudTrail Logs Not Capturing
Events Troubleshooting Steps:

   1. Verify that CloudTrail is enabled (CloudTrail → Trails → Check Status).
   2. Ensure that logging is turned on (CloudTrail → Edit Trail →

       Enable Logging).
   3. Check the S3 bucket policy to allow CloudTrail to write logs.
   4. Validate IAM permissions for CloudTrail (IAM → Policies →

       Ensure cloudtrail:PutEventSelectors and cloudtrail:UpdateTrail).
   5. Check CloudTrail Insights to identify potential issues.

92. AWS GuardDuty Not Detecting
Threats Troubleshooting Steps:

   1. Confirm that GuardDuty is enabled (GuardDuty → Settings).
   2. Check if threat intelligence feeds are enabled (GuardDuty → Settings

       → Data Sources).
   3. Verify that CloudTrail, VPC Flow Logs, and DNS logs are being monitored.
   4. Ensure the GuardDuty findings are not being filtered out (GuardDuty

       → Findings → Filters).
   5. Check IAM permissions for GuardDuty to access necessary logs.

93. AWS WAF Blocking Legitimate Traffic
Troubleshooting Steps:

   1. Check WAF logs in CloudWatch to identify blocked requests (CloudWatch
       → Logs → Select WAF Log Group).

   2. Review the WebACL rules and ensure no overly restrictive
       conditions exist (WAF → WebACLs → Rules).

   3. Modify or disable any rule that incorrectly blocks legitimate traffic.

   4. Whitelist trusted IPs or user agents.
   5. Test traffic flow using AWS WAF logging.

94. AWS Organizations SCP Not Applying to
Accounts Troubleshooting Steps:

   1. Ensure the SCP is attached to the correct AWS Organizational Unit (OU).
   2. Verify that the SCP is enabled (AWS Organizations → Policies →

       Service Control Policies).
   3. Check IAM role permissions for affected accounts (IAM → Policies

       → Check Permissions).
   4. Refresh AWS IAM policy cache using aws organizations describe-policy.
   5. Remove and reapply the SCP if needed.

95. AWS Backup Failing for RDS
Snapshots Troubleshooting Steps:

   1. Check backup policies in AWS Backup (AWS Backup → Backup Plans).
   2. Ensure the RDS instance has automated backups enabled (RDS → Modify

       → Backup Retention Period).
   3. Validate IAM permissions for AWS Backup (IAM → Policies →

       Ensure backup:StartBackupJob).
   4. Check AWS Backup logs for errors (AWS Backup → Jobs → Select

       Failed Job → Logs).
   5. Retry the backup manually and monitor CloudWatch logs for issues.

96. AWS SNS Notifications Not Being
Sent Troubleshooting Steps:

   1. Check the SNS topic subscription status (SNS → Topics → Subscriptions).

   2. Verify that the SNS topic has the correct IAM permissions (IAM →
       Policies → Ensure sns:Publish).

   3. Confirm that the endpoint (email, Lambda, SQS) is active and reachable.
   4. Check CloudWatch logs for SNS errors (CloudWatch → Logs → Select

       SNS Log Group).
   5. Resend a test message via AWS CLI (aws sns publish).

97. AWS EventBridge Rule Not
Triggering Troubleshooting Steps:

   1. Verify that the rule is enabled (EventBridge → Rules → Check Status).
   2. Ensure the rule target (Lambda, SQS, SNS) exists and has the

       correct permissions.
   3. Check CloudWatch metrics to see if the rule was invoked.
   4. Use AWS CloudTrail to check if the event was generated.
   5. Manually trigger a test event using AWS CLI (aws events put-events).

98. AWS Systems Manager (SSM) Session Manager Not Connecting to
EC2 Troubleshooting Steps:

   1. Ensure SSM Agent is installed and running on the instance
       (sudo systemctl status amazon-ssm-agent).

   2. Verify that the instance has the correct IAM role (IAM → Roles →
       Ensure ssm:StartSession).

   3. Check VPC endpoints if using a private instance (VPC → Endpoints
       → Ensure SSM Endpoint Exists).

   4. Review SSM logs in CloudWatch (CloudWatch → Logs → /aws/ssm).
   5. Restart the SSM agent (sudo systemctl restart amazon-ssm-agent).

99. AWS Glue Job Failing

Troubleshooting Steps:
   1. Check job logs in CloudWatch (CloudWatch → Logs →
       /aws- glue/jobs/output).
   2. Verify that the IAM role assigned to the job has correct permissions (IAM
       → Roles → Ensure s3:PutObject, glue:StartJobRun).
   3. Confirm that the Glue Data Catalog tables are correctly defined.
   4. Ensure the script does not have syntax errors (Glue → Jobs →
       Script Editor).
   5. Increase the worker type or memory allocation if the job runs out
       of resources.

100. AWS Cost Anomalies
Detected Troubleshooting Steps:

   1. Check AWS Cost Explorer for unusual spikes (AWS Billing →
       Cost Explorer).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 392. If needed, redeploy a previous working version from EB →

```text
Application Versions.

AWS Networking, ECS, and EKS
5Is1s. VuPeCsPeering Not

Working Troubleshooting
Steps:

   1. Verify that the VPC peering connection is in an "Active" state (VPC
       → Peering Connections).

   2. Update route tables to include routes for the peered VPC (VPC →
       Route Tables → Edit Routes).

   3. Check security groups and network ACLs to allow traffic between
       the VPCs.

   4. Ensure that DNS resolution is enabled for private IP addresses (VPC
       → Peering Connection → DNS Settings).

   5. Test connectivity using ping or telnet between instances in both VPCs.

52. EC2 Instance Can’t Reach Internet via NAT
Gateway Troubleshooting Steps:

   1. Verify the instance is in a private subnet (EC2 → Instances → Subnet).
   2. Check that the NAT Gateway is associated with a public subnet (VPC

       → NAT Gateways).
   3. Ensure the route table for the private subnet has a route to the

       NAT Gateway (VPC → Route Tables).
   4. Check security groups and network ACLs for outbound rules

       allowing internet access.
   5. Test by running curl google.com or ping 8.8.8.8 from the private

       instance.

53. ECS Task Stuck in Pending
State Troubleshooting Steps:

   1. Check if there are enough available EC2 instances in the ECS cluster (ECS

AWS Networking, ECS, and EKS
Issue→s Clusters → Instances).

   2. Verify that the ECS service IAM role has required permissions (IAM
       → Roles → AmazonECSServiceRole).

   3. Ensure the container image exists in the registry (ECR → Repositories
       → Check Image).

   4. Check if the task definition is valid (ECS → Task Definitions →
       Check Revision).

   5. Inspect ECS service logs for errors (CloudWatch → Logs →
       /aws/ecs/cluster-name).

54. EKS Worker Nodes Not Joining
Cluster Troubleshooting Steps:

   1. Ensure that worker nodes have the correct IAM role (IAM → Roles
       → AmazonEKSWorkerNodeRole).

   2. Verify that the worker node security group allows inbound traffic
       from the EKS control plane.

   3. Check if the nodes are registered in the cluster (kubectl get nodes).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 393. Identify specific services causing the cost increase (AWS Billing → Cost

```text
& Usage Reports).

   3. Review recent deployments and scaling changes.
   4. Enable AWS Budgets and configure alerts (AWS Billing → Budgets).
   5. Investigate possible security breaches (AWS IAM → Check

       Unusual Activity).

Conclusion

This AWS DevOps Troubleshooting Guide has covered a comprehensive range
of common issues you may face across various AWS services, including EC2, S3,
IAM, RDS, Lambda, ECS, EKS, and more. Each section has provided clear,
actionable steps to diagnose and resolve errors, helping you minimize
downtime and optimize your cloud infrastructure's performance.

In cloud environments, problems can arise from misconfigurations, resource
limitations, security settings, or unexpected service behavior. By following the
troubleshooting processes outlined in this guide, you can quickly pinpoint the
root cause and implement the necessary fixes, ensuring your AWS services are
running smoothly.

While troubleshooting can be challenging, having a structured approach
significantly reduces the complexity of resolving issues. This guide is designed
not only to assist with solving problems but also to enhance your
understanding of AWS services, making it easier for you to prevent future
issues from occurring.

By leveraging these troubleshooting strategies, you can maintain a more stable
and efficient AWS environment, enabling your team to focus on building and
scaling applications with confidence.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 394. Identify the state where it got stuck and inspect the output.

```text
3. Validate if Lambda functions or services invoked by Step Functions

       are responding correctly.
   4. Increase timeout settings if necessary.
   5. Restart execution with valid input data.

85. AWS Elastic Beanstalk Deployment
Failing Troubleshooting Steps:

   1. Check Elastic Beanstalk logs (Elastic Beanstalk → Logs → Request Logs).
   2. Verify if environment variables are correctly set (Elastic Beanstalk

       → Configuration → Environment Properties).
   3. Ensure the EC2 instance running Beanstalk has the

       necessary permissions.
   4. Check if the application code has dependencies missing

       (Elastic Beanstalk → Events).
   5. Rebuild the application package and redeploy.

86. AWS CloudFormation Stack Failing to
Create Troubleshooting Steps:

   1. Check the error message in CloudFormation → Events.

   2. Validate the template syntax (AWS CLI → aws cloudformation
       validate- template).

   3. Ensure IAM roles used in the template have necessary permissions.
   4. Verify resource limits (e.g., max EC2 instances, S3 bucket

       name uniqueness).
   5. Delete failed stack and retry.

87. AWS Cost Explorer Showing Unexpected High
Costs Troubleshooting Steps:

   1. Review cost breakdown by service (Cost Explorer → Service Breakdown).
   2. Check if any new resources were provisioned unexpectedly (AWS Config

       → Resource Changes).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 395. If cross-account access is needed, update the resource policy to

```text
allow external access.

48. AWS SNS Notifications Not Being
Delivered Troubleshooting Steps:

   1. Verify that the SNS topic is active (SNS → Topics → Check
       Subscription Status).

   2. Ensure the correct endpoint (email, SMS, Lambda, etc.) is subscribed.
   3. Check if the recipient email/SMS provider is blocking messages.
   4. Use AWS SNS → Delivery Status Logging to check failed messages.
   5. Resubscribe to the topic if needed and test with a simple message.

49. AWS Config Not Recording
Changes Troubleshooting Steps:

   1. Check if AWS Config is enabled (Config → Settings).
   2. Ensure the required AWS resources (S3, EC2, IAM, etc.) are included

       in the rules.

   3. Verify IAM permissions (config:PutEvaluations,
       config:GetComplianceDetailsByResource).

   4. Check AWS Config logs in CloudWatch for errors.
   5. Manually trigger resource evaluation (aws configservice start-

       config- rules-evaluation).
50. AWS Elastic Beanstalk Deployment
Failing Troubleshooting Steps:

   1. Check Elastic Beanstalk logs (EB → Environment → Logs).
   2. Verify that the instance type and resources meet

       application requirements.
   3. Ensure the correct runtime and platform version is selected.
   4. Check environment health (EB → Environment → Health).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 396. If using npm, Python, or Maven, ensure dependencies are correctly

```text
listed in package.json, requirements.txt, or pom.xml.
   3. Check if the build container has access to the internet (VPC →

       NAT Gateway → Ensure internet access).
   4. Run aws codebuild batch-get-builds to get more error details.
   5. Use a custom build image with pre-installed dependencies if necessary.

43. AWS CodeDeploy Deployment Stuck in
Pending Troubleshooting Steps:

   1. Check instance status in EC2 → Instances to ensure they are running.
   2. Verify that the CodeDeploy agent is installed (sudo service

       codedeploy- agent status).
   3. Restart the agent (sudo service codedeploy-agent restart).
   4. Ensure IAM permissions allow codedeploy:CreateDeployment.

   5. Manually trigger the deployment again and monitor logs.

44. AWS Secrets Manager Secrets Not
Rotating Troubleshooting Steps:

   1. Check Secrets Manager rotation status (Secrets Manager → Secrets
       → Rotation).

   2. Ensure the Lambda function assigned for rotation has
       correct permissions (secretsmanager:RotateSecret).

   3. Check CloudWatch logs for errors related to rotation.
   4. Test manual rotation by clicking Rotate secret now.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 397. If the issue persists, create a new instance from a snapshot.

```text
3. Unable to SSH into EC2
Instance Troubleshooting Steps:

   1. Verify the security group has inbound rules allowing SSH (port 22).
   2. Ensure the instance has a public IP or elastic IP assigned.
   3. Check that the key pair used matches the one assigned to the instance.
   4. Use the EC2 serial console for debugging if SSH is not accessible.
   5. Restart the instance and try connecting again.

4. Elastic Load Balancer (ELB) Not Distributing
Traffic Troubleshooting Steps:

   1. Ensure target instances are healthy (Load Balancer → Target Groups
       → Health Status).

   2. Check security groups and network ACLs allowing traffic to and from ELB.
   3. Verify that listeners are configured properly (e.g., HTTP/HTTPS on

       correct ports).
   4. Ensure proper instance registration in the target group.
   5. Check CloudWatch metrics for ELB traffic patterns.

5. EC2 Instance Running Out of Disk
Space Troubleshooting Steps:

   1. Run df -h to check disk usage.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 398. If restoring fails, try exporting to S3 and re-importing manually.

```text
5. Use Point-in-Time Recovery (PITR) for automated rollback.

30. RDS Read Replica Lagging Behind Primary
Troubleshooting Steps:

   1. Check replication status (SHOW SLAVE STATUS; for
       MySQL, pg_stat_replication for PostgreSQL).

   2. Increase instance size if the replica is underpowered.
   3. Tune replication settings (rds_replica_transaction_apply_delay).
   4. Reduce write load on the primary instance.
   5. Restart the replica instance and monitor performance.

AWS Lambda, API Gateway, and CloudFront Issues

31. AWS Lambda Timeout
Error Troubleshooting Steps:

   1. Check the function’s timeout settings (Lambda → Function →
       Configuration → General settings).

   2. Increase the timeout if necessary (default is 3 seconds).
   3. Optimize the function code (e.g., avoid unnecessary loops,

       optimize database queries).
   4. Check CloudWatch logs (Lambda → Monitor → View Logs

       in CloudWatch) for performance bottlenecks.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 399. Identify large tables with SELECT table_schema, table_name,

```text
round(sum(data_length + index_length) / 1024 / 1024, 2) FROM
       information_schema.tables GROUP BY table_schema,
       table_name;
   4. Delete old or unnecessary data.
   5. Enable automatic storage scaling to prevent future issues.

26. DynamoDB Throttling Errors (Provisioned Throughput
Exceeded) Troubleshooting Steps:

   1. Check CloudWatch logs for ThrottledRequests.
   2. Increase read/write capacity (DynamoDB → Tables → Capacity).
   3. Enable Auto Scaling to prevent future throttling.
   4. Use exponential backoff in API requests.

   5. Consider enabling DAX (DynamoDB Accelerator) for read-
       heavy workloads.

27. RDS Multi-AZ Failover Not
Working Troubleshooting Steps:

   1. Check if Multi-AZ is enabled (RDS → Modify Instance).
   2. Ensure the standby instance is available (RDS → Events).
   3. Manually force a failover (Actions → Failover).
   4. Verify DNS endpoint resolution (nslookup <RDS_Endpoint>).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 400. If calling external APIs, ensure they respond within the timeout limit.

```text
32. Lambda Function Exceeds Memory Limit
Troubleshooting Steps:

   1. Check memory settings in the Lambda configuration (Lambda
       → Function → Configuration → General settings).

   2. Increase memory allocation incrementally and test performance.
   3. Optimize the function by reducing payload size and avoiding

       redundant computations.
   4. Use CloudWatch logs to identify which part of the function consumes

       the most memory.
   5. Consider using AWS Step Functions for large workloads.

33. API Gateway Returning 403
Forbidden Troubleshooting Steps:

   1. Verify that the API Gateway resource policies allow access (API Gateway
       → Permissions).

   2. Check if IAM roles and permissions are set up correctly (IAM → Policies).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 401. If the backend is an EC2 instance, ensure it has an open security

```text
group rule.

59. S3 Event Notification Not Triggering
Lambda Troubleshooting Steps:

   1. Verify that S3 event notifications are enabled (S3 → Properties →
       Event Notifications).

   2. Check if the Lambda function has the correct execution role (IAM
       → Roles → AWSLambdaS3ExecutionRole).

   3. Test manually by uploading a file to the S3 bucket and checking
       Lambda logs (CloudWatch → Logs).

   4. Ensure the Lambda function’s permission policy allows S3 to invoke
       it (Lambda → Configuration → Permissions).

   5. Delete and recreate the S3 event notification.

60. AWS Step Function Stuck in Running
State Troubleshooting Steps:

   1. Check execution history in AWS Step Functions (Step Functions
       → Executions).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 402. If manually provisioned, increase capacity.

```text
4. Optimize queries to reduce the number of read/write requests.

   5. Use DAX (DynamoDB Accelerator) to improve read performance.

24. RDS Connection Timeout
Troubleshooting Steps:

   1. Confirm the database is running (RDS → Instances → Status).
   2. Check VPC security groups and ensure inbound rules allow access.
   3. Verify subnet group and whether the database is in the

       correct availability zone.
   4. Try connecting from another instance within the same VPC.
   5. Ensure that Public Access is enabled if accessing from outside AWS.

25. RDS Database Storage
Full Troubleshooting Steps:

   1. Check RDS → Monitoring → Free Storage Space.
   2. Increase allocated storage (Modify Instance → Storage).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 403. If needed, restart the primary instance and test failover again.

```text
28. Unable to Restore RDS
Snapshot Troubleshooting Steps:

   1. Check snapshot status (RDS → Snapshots → Status).
   2. Ensure the snapshot is not encrypted with a missing KMS key.
   3. Choose a compatible instance type when restoring.
   4. Verify that the correct VPC and security group settings are used.
   5. Check CloudTrail logs for permission-related errors.

29. DynamoDB Backup and Restore
Issues Troubleshooting Steps:

   1. Verify backup status (DynamoDB → Backups).
   2. Ensure proper IAM permissions

       (dynamodb:CreateBackup,
       dynamodb:RestoreTableFromBackup).
   3. Check if the restore region is supported.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 404. If accessing other AWS services, ensure the necessary

```text
service permissions are added.
   4. Check AWS CloudTrail for permission denial logs.
   5. Update and attach the correct role to the Lambda function.

58. API Gateway Returning 502 Bad
Gateway Troubleshooting Steps:

   1. Check if the Lambda function or backend service is running (Lambda
       → Function → Monitor Logs).

   2. Verify that the correct endpoint is configured in API Gateway (API
       Gateway → Stages → Check Endpoints).

   3. Enable logging and check execution logs (CloudWatch → Logs →
       API Gateway Logs).

   4. Test API Gateway manually using Postman or curl.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 405. Implement retries with exponential backoff in your application.

```text
5. Consider using AWS AppSync or AWS Step Functions for high-

       throughput workloads.

35. CloudFront Returning 502 Bad
Gateway Troubleshooting Steps:

   1. Check the origin server's health in CloudFront (CloudFront → Origins
       → Health).

   2. Verify that the origin is responding to requests (use curl or Postman
       to test).

   3. Increase the timeout setting (CloudFront → Behavior → Origin
       Response Timeout).

   4. Check if SSL/TLS settings are misconfigured (CloudFront → Distribution
       → SSL Settings).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 406. If using layers, confirm that dependencies are correctly packaged.

```text
5. Deploy using AWS SAM or Serverless Framework for better
       dependency management.

39. Lambda Cold Start Issues
Troubleshooting Steps:

   1. Use Provisioned Concurrency to keep instances warm (Lambda
       → Configuration → Concurrency).

   2. Reduce package size by removing unnecessary dependencies.
   3. Use AWS SDK connections outside the function handler to

       persist between invocations.
   4. Optimize initialization logic to minimize execution delays.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 407. Identify slow queries using Performance Insights.

```text
3. Check SHOW PROCESSLIST; (MySQL) or pg_stat_activity (PostgreSQL)

       for long-running queries.
   4. Scale up the instance or optimize queries and indexes.
   5. Enable read replicas to distribute the load.

23. DynamoDB Table Not
Scaling Troubleshooting Steps:

   1. Check CloudWatch metrics for ReadCapacityUnits
       and WriteCapacityUnits.

   2. Verify that Auto Scaling is enabled in DynamoDB → Tables → Capacity.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 408. If possible, switch to a different runtime that has better cold

```text
start performance (e.g., JavaScript over Java).

40. Lambda Logs Not Appearing in
CloudWatch Troubleshooting Steps:

   1. Ensure the Lambda function’s execution role has
       CloudWatchLogs:CreateLogGroup, CreateLogStream, and PutLogEvents
       permissions.

   2. Verify that logs are being generated (Lambda → Test → View Logs).
   3. Check CloudWatch log groups manually (CloudWatch → Log Groups

       → Lambda).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 409. If using an organization trail, confirm it is properly configured (AWOSrganizations → Service Control Policies).

```text
5. Restart CloudTrail logging (aws cloudtrail start-logging --name <trail-

       name>).

47. AWS KMS Key Access
Denied Troubleshooting Steps:

   1. Check KMS key policy (KMS → Customer Managed Keys → Key Policy).
   2. Ensure IAM role or user has kms:Decrypt and kms:Encrypt permissions.
   3. Verify that the principal using the key is listed in the key policy.
   4. Check if the key is enabled (KMS → Key → Status).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 410. If automatic rotation fails, update the Lambda rotation function

```text
and retry.

45. CloudFormation Stack Failing to
Create Troubleshooting Steps:

   1. Check CloudFormation → Stack Events for error messages.
   2. Validate template syntax (aws cloudformation validate-template

       -- template-body file://template.yml).
   3. Ensure required IAM roles exist before running the stack.
   4. Verify that resources (e.g., S3 buckets, EC2 instances) are available.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 411. If using Lambda@Edge, ensure the function isn’t causing an error in the response.

```text
36. CloudFront Serving Stale Content

Troubleshooting Steps:
   1. Invalidate the cache manually (CloudFront → Invalidations →
       Create Invalidation).
   2. Reduce TTL settings (CloudFront → Behavior → Cache Policy).
   3. Ensure the origin server returns correct cache headers (Cache-
       Control: no-cache).
   4. Enable Origin Shield to reduce outdated cached responses.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 412. Identify the stage causing the issue (Source, Build, Deploy).

```text
3. Check AWS CodeBuild logs for errors (CodeBuild → Build history → Logs).
   4. Verify IAM role permissions (IAM → Roles → Check Pipeline Role
       for required policies).
   5. Restart the failed stage or retry the pipeline execution.

42. CodeBuild Failing Due to Dependency
Errors Troubleshooting Steps:

   1. View build logs in CodeBuild → Build history → Logs.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 413. If a corrupted boot volume is suspected, detach the root volume,

```text
attach it to another instance, and inspect logs.

2. EC2 Instance Stuck in “Initializing”
State Troubleshooting Steps:

   1. Check CloudWatch metrics for CPU, disk, and memory usage.
   2. Verify if instance status checks are failing.
   3. Restart the instance and check if it passes health checks.
   4. Review /var/log/messages or /var/log/syslog using SSH.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 414. If logs are missing, add explicit logging in the function (console.log()

```text
for Node.js, print() for Python).
   5. Ensure that the CloudWatch log retention policy isn’t

       automatically deleting logs.

AWS CI/CD, Security, and Miscellaneous
4Is1s.uAeWsS CodePipeline Stuck in

Progress Troubleshooting Steps:
   1. Check AWS CodePipeline execution history (CodePipeline → Pipelines
       → Execution History).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 415. If using S3, check bucket settings for Object Lock or Versioning.

```text
37. API Gateway Returning 504 Gateway
Timeout Troubleshooting Steps:

   1. Check if the backend service (Lambda, EC2, RDS) is responding within
       the timeout limit.

   2. Increase the Integration Response Timeout in API Gateway settings.
   3. Optimize the backend service’s response time (e.g., reduce DB

       query times).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 416. EC2 Instance Not

```text
Starting Troubleshooting
Steps:

   1. Check instance status in AWS Console (EC2 → Instances).

   2. Check if the instance has sufficient permissions to start.

   3. Verify instance type and available limits in your AWS account.

   4. Check the system logs using EC2 → Actions → Monitor and troubleshoot
       → Get system log.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 417. If rollback happens, enable Rollback on failure to debug the issue.

```text
46. CloudTrail Not Logging
Events Troubleshooting Steps:

   1. Verify CloudTrail is enabled (CloudTrail → Trails → Status).
   2. Check if logs are being written to the specified S3 bucket (S3 → Bucket

       → Check for log files).
   3. Ensure the IAM role for CloudTrail has permissions to write to S3.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 418. If using VPC Link, ensure the target resource is accessible from the

```text
API Gateway.
   5. Check CloudWatch logs to identify slow responses.

38. AWS Lambda Function Deployment
Failing Troubleshooting Steps:

   1. Ensure the deployment package is under the allowed size limit (50MB
       for direct upload, 250MB for S3).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 419. If using AWS WAF, check if any rules are blocking the request.

```text
34. API Gateway Throttling Requests (429
Error) Troubleshooting Steps:

   1. Check the API Gateway rate limits (API Gateway → Stages → Throttling).
   2. Increase rate and burst limits if necessary.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 420. If using a ZIP file, verify the structure (should contain index.js or handler.py).

```text
3. Check IAM execution role permissions for Lambda (IAM → Roles
    → Lambda Execution Role).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 421. Identify which step is causing the delay (Step Functions →

```text
Execution Graph).

3. Check logs for the failing step (CloudWatch → Logs).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 422. If using Lambda, ensure the function’s execution role has lambda:InvokeFunction permissions.

```text
4. Review API Gateway logs in CloudWatch to identify the exact issue.
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 423. If using Lambda, ensure the concurrency limit isn’t exceeded (Lambda

```text
→ Concurrency).
```

<sub>Source: aws/AWS DevOps Troubleshooting Guide; aws/AWS troubleshooting guide</sub>

## 424. After increasing from AWS console – run command resize2fs /dev/xvdf

```text
How to retrive meta data of your server/instance?

    Run command: curl http://169.254.169.254/latest/meta-data

                    Virtual Private Cloud (VPC)

   VPC is a Virtual Private Network. It allows you to create isolated and
   logically segmented virtual networks within a cloud environment.

• It is logically isolated from other virtual networks in the AWS Cloud.
• Max 5 VPC can be created in one region and 200 subnets in one VPC. =1000
• VPC is Region Specific.
• Subnet is Availability zone specific.
• We can allocate max 5 Elastic IPs.
• A VPC is confined to an AWS Region and does not extend between Regions.
• Once the VPC is created, you cannot change it’s CIDR block range.
• If you need a different CIDR size then create a new VPC.

Components of VPC:

         • CIDR and IP Address subnets.
         • Implied router & Routing table.
         • Internet gateway.
         • Security groups.
         • NACL (Networks access control list).
         • Virtual private gateway.
         • Peering connections.
         • Elastic IP.

Private IP Range of CIDR:

10.0.0.0

172.0.0.0

192.0.0.0

Steps to creating a VPC:

    1. Create a VPC
    2. Create the Subnet
    3. Create Internet gateway
    4. Create Route table

    • When you create a VPC, you must specify an IPv4 CIDR Block for the VPC. The
         allowed block size is between /16 to /28.

    • The fist four and last IP addresses of subnet cannot be assigned.
    • For Example – 10.0.0.0/24

         Total host = 256
         Reserved host = 5
         Available host = 256-5 = 251

         Reserved host:
         1.0.0.0 – Networks address
         1.0.0.1 – Reserved by AWS for the VPC router
         1.0.0.2 – The IP address of DNS server (Reserved by AWS)
         1.0.0.3 – Reserved for future use

                   .
                   .
         10.0.0.255 – Broadcast address

ssh -i keyname.pem ubuntu@ip_address
chmod 600

                        VPC Endpoints

A VPC endpoint enables you to privately connect your VPC to supported AWS services.

Instances in your VPC do not require public IP address to communicate with resources in the
service.

Practice :-

    1. Create a VPC.
    2. Create two subnets (Public & Private)
    3. Create internet gateway and attach it to your VPC.
    4. Create two route tables, One for Public subnet and one for private subnet.
    5. Create two EC2 server – one in public subnet and another one in private subnet.

    6. Now go into – VPC Services – Endpoints
    7. Create an Endpoint – Select AWS Services – select S3, type – gateway.
    8. Select your VPC – select your private subnet – create endpoint.

Login to your private instance through public instance.

To get your AWS access key ID and secret access key – Open (Login) the AWS – click on your
name (Account name) on the right top side. Click on security credentials – go down and
click on create access key, check the I understand box and proceed. And download the .csv
file. You will see your Access key ID and secret access key in this file.

Commands:
aws configure
Fill your access key ID & secret access key

aws s3 mb s3://Bucketname (mb = make bucket) (This command is used to create a s3

…………………………………………………………………………….                   bucket in your AWS account)

aws s3 ls (To see the list of existing buckets)

aws s3 ls s3://Bucketname (To see the content, what is inside your bucket)

aws s3 rb s3://Bucketname (To remove (delete) the bucket), (rb = remove bucket).

Bucket must be empty, only after you can remove (delete) it.

If you are not able to use the command aws configure:
    1. Download the AWS CLI bundle installer, by below command:
    wget https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip
    once download done run the below command:
    unzip awscli-exe-linux-x86_64.zip
    sudo ./aws/install

Now try to run the aws configure command and fill the credentials.

                            AWS Storage

Block storage: Block storage is suitable for transactional databases, random read/write Loads
and structured database storage.
Block storage divide the data into the blocks, to be stored in evenly sized blocks for instance,
a file can we split into evenly sized blocks before it is stored.
Data blocks stored in block storage would not contain meta data (data created, data
modified, content type etc).
Block storage only keeps the address (index) where the data blocks are stored. It does not
care what is in that block, just how to retrieve it when required.
Example of block storage – EBS
Data can be retrieved only through instance, where the EBS is connected.

Object storage: Object storage stores the file as a whole and does not divide them.
In object storage an object is – The file/data itself – Its meta data – object global unique ID.

The object globally unique ID is a unique identifier for the object (can be the object name
itself) and it must be unique such that it can be retrieved this regarding where its physical
storage location is.

Object storage cannot be mounted as a drive.

Example of object storage solution, Amazon S3, Dropbox.

Data can be retrieved from anywhere via http or https.

Simple storage services (S3):

     • S3 is a storage for the internet. It has a simple webservice interface for simple
         storing and retrieving of any amount of data, anytime from anywhere from the
         internet.

     • S3 is an object-based storage.
     • You can not install operating system on S3.
     • Data is stored in bucket.
     • Max capacity of a Bucket is 5TB.
     • You can create folders in your bucket.
     • You cannot create nested Buckets.
     • Bucket ownership is non-transferable.
     • S3 Bucket is region specific.
     • You can have up to 100 Buckets per account.

S3 Bucket Naming rules:

     • S3 bucket name are globally unique.
     • Bucket names cannot be changed.
     • Bucket name must be at least 3 and no more than 63 characters.
     • Bucket names are the part of URL, used to access a bucket.
     • Bucket names can contain lowercase letter, numbers, and hyphen. Cannot use

         uppercase letter.
     • Bucket name should not be an IP address.
     • By default, Buckets and its objects are private. So only owner can access this bucket.

S3 Bucket Versioning:

    • Bucket versioning is a S3 Bucket sub-resource, used to protect data/object, against
         accidental deletion or overwrites.

    • Once you enable versioning on a bucket, it cannot be disabled, however it can be
         suspended.

    • When enabled, bucket versioning will protect existing and new objects, and maintain
         their versions as they are updated.

    • When versioning is enabled, and you try to delete an object, a delete marker is
         placed on the object.

    • You can still view the object and the delete marker.
    • If you want to reconsider the deleted object, you can delete the “delete marker” and

         the object will be available again.
    • Versioning applies to all the objects in the bucket.

Storage classes of Amazon S3:

S3 Standard: This is the default storage class, offering high durability, availability, and low
latency. It is suitable for frequently accessed data and is designed for high-performance
applications.

S3 Intelligent-Tiering: This storage class automatically moves objects between two access
tiers: frequent and infrequent access, based on changing access patterns. It is designed to
optimize costs for data with unknown or changing access patterns.

S3 One Zone-IA (Infrequent Access): Data stored in this class is stored in a single availability
zone and is ideal for infrequently accessed data that can be recreated if lost.

S3 Glacier: This class is designed for archiving data that is rarely accessed. Data retrieval
times can be longer compared to other classes, but it offers very cost-effective storage.

S3 Glacier Deep Archive: This storage class offers the lowest cost storage for archiving data,
but with even longer retrieval times. It is suitable for data that is rarely, if ever, accessed.

S3 Outposts: This class is used with AWS Outposts, allowing you to extend Amazon S3
storage to on-premises environments.

S3 Replication: While not a traditional storage class, S3 provides options for replicating data
to other S3 buckets, which can be in the same or different regions. This can help improve
data durability and availability.

S3 Object Lock: This feature enforces retention policies on objects to ensure they are not
deleted or modified for a specified period. It helps with compliance and data protection.

Lab to practice:

    • S3 Bucket creation.
    • Enable versioning on S3 Bucket.
    • Cross region replication (CRR).
    • Lifecycle management

https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html

EFS (Elastic File System) LAB:

    • It is a shared storage.
    • Create two EC2 instance in different availability zone (diff subnet).
    • Allow NFS in the security group.
    • Go into storage – EFS – Create one EFS (Elastic file system).
    • Choose the same security group, which you have made for your EC2 instances.
    • Login your EC2 instance.
    • Run command Sudo apt install nfs-common
    • mkdir efs
    • Copy the mount address (command) from EFS details, from attach option.
    • Make sure the EFS security group must be same for both EC2 and EFS, otherwise you

         will not able to attach it.
    • To check the security group in EFS – open your EFS – go into network option and

         check there.

EBS (Elastic block store): (NAS) (network attached storage).

It is persistent – Means data will be deleted only after termination.
It is network attached storage.
An EBS volume can attach to a single EC2 instance only, at a time.
Both EBS volume and EC2 instance must be in the same AZ.

EBS Volume Types:
             • Solid state drive (SSD) volumes [Bootable]
                        General purpose SSD Volumes - (GP2 & GP3).
                        Provisioned IOPS SSD volumes – (iO2 & iO1)
             • Hard disk drive (HDD) volumes [non-Bootable]
                        Throughput optimized HDD Volumes – (st1)
                        Cold HDD Volumes – (sc1)
             • Previous generation volumes [Bootable]
                        Magnetic

Instance store backed: Direct Attached Storage

EBS Snapshot:

             • EBS snapshots are point in time images/copies of your EBS volume.
             • Any data written to the volume after the snapshot process is initiated, will not

                  be included in the resulting snapshot.
             • Per AWS account, up to 5000 EBS volumes can be created.
             • Per account, up to 10,000 snapshots can be created.
             • While EBS volumes are AZ specific, the snapshots are region specific.
             • Any AZ in region can use snapshot to create EBS volume.
             • To migrate an EBS from one AZ to another – create a snapshot and create an

                  EBS volume from the snapshot in the intended AZ.
             • You can create a snapshot to an EBS volume of the same or larger size than

                  the original volume.
             • You can take a snapshot or a non-root (boot) EBS volume, while the volume is

                  in the use on a running EC2 instance.
             • This means, you can still access the non-root volume, while the snapshot is

                  being processed.

             • However, the snapshot will only include that data, that is already written to
                  your volume.

             • The snapshot is created immediately, but it may stay in pending state, until
                  the full snapshot is completed. This may take few hours to complete, specially
                  for the first-time snapshot of a volume.

             • During the period when the snapshot status is pending, you can still access
                  the volume (non-root), but 
...
```

<sub>Source: aws/AWS Guide</sub>

## 425. How They Work Together:

```text
• When a request comes into the ALB, the listener checks which rule matches
                  the request based on the conditions specified (e.g., path patterns, host
                  headers).

             • Once a rule is matched, the listener forwards the request to the associated
                  target group.

             • The target group then determines which target(s) should receive the request
                  based on its own configuration and health status of the targets.

             • The request is finally sent to the selected target(s) within the target group.

In summary, listeners define the protocol and port where the ALB listens for incoming traffic,
while target groups define where the traffic should be routed to. Listeners help determine
which target group to send the request to based on the rules defined within the listener.

                              Auto Scaling

Autoscaling in AWS (Amazon Web Services) is a feature that allows you to automatically
adjust the number and size of your compute resources (such as EC2 instances) based on the
current demand for your application. The goal of autoscaling is to ensure that your
application can handle varying levels of traffic without manual intervention.

Here's how autoscaling works:

1. Monitoring Metrics: Autoscaling relies on CloudWatch metrics or custom metrics that you
define. These metrics could include things like CPU utilization, network traffic, or any other
performance indicator relevant to your application.

2. Scaling Policies: You set up scaling policies that define the conditions under which new
instances are launched or existing instances are terminated. These policies are based on the
thresholds you establish in your chosen metrics. –

**Scale Out Policy: When the metric exceeds a certain threshold (e.g., high CPU usage),
autoscaling will add more instances to your group. –

**Scale In Policy: When the metric falls below a certain threshold (e.g., low CPU usage),
autoscaling will remove instances from your group.

3. Launch Configurations/Templates: Autoscaling uses a launch configuration or a launch
template that defines the specifications for the new instances. This includes the Amazon
Machine Image (AMI), instance type, security groups, and other settings.

4. Autoscaling Groups: These are the entities that manage your EC2 instances. An
autoscaling group is a collection of Amazon EC2 instances that are created from a common
Amazon Machine Image (AMI). The group ensures that a specified number of instances are
running at all times.

5. Desired Capacity: You specify the desired number of instances that should be running at
any given time. Autoscaling will automatically adjust the number of instances to meet this
desired capacity.

6. Cooldown Period: After a scaling activity (launching or terminating instances), a cooldown
period is enforced. During this period, further scaling activities are suspended to allow the
newly launched instances to start and stabilize.

Benefits of Autoscaling:

1. Cost Optimization: Autoscaling helps to optimize costs by ensuring you only run the
necessary number of instances to handle your current load. This prevents over-provisioning
of resources.

2. High Availability: It increases the availability and fault tolerance of your applications by
ensuring that there are always a sufficient number of instances available.

3. Performance Optimization: Autoscaling can dynamically adjust the capacity of your
application to maintain consistent performance even during traffic spikes.

4. Time Efficiency: It automates the process of adding or removing instances, reducing the
need for manual intervention. Overall, autoscaling is a crucial component of building
scalable and resilient applications in the AWS cloud environment.

             IDENTITY AND ACCESS MANAGEMENT (IAM)

AWS IAM, OR AMAZON WEB SERVICES IDENTITY AND ACCESS MANAGEMENT, IS A SERVICE THAT ALLOWS YOU
TO MANAGE ACCESS TO AWS RESOURCES SECURELY. IT ENABLES YOU TO CONTROL WHO CAN ACCESS YOUR AWS
SERVICES AND WHAT ACTIONS THEY CAN PERFORM.

IAM IS A GLOBAL SERVICE MEANS IT’S NOT REGION SPECIFIC.

HERE ARE SOME KEY POINTS ABOUT AWS IAM:

    1. USERS AND GROUPS:

              • IAM ALLOWS YOU TO CREATE USERS AND GROUPS. USERS ARE INDIVIDUAL AWS ACCOUNTS,
                   WHILE GROUPS ARE COLLECTIONS OF USERS.

              • EACH USER CAN HAVE SPECIFIC PERMISSIONS ASSIGNED TO THEM, AND USERS CAN BE ADDED
                   OR REMOVED FROM GROUPS TO MANAGE ACCESS MORE EFFICIENTLY.

    2. POLICIES:

              • IAM POLICIES ARE JSON DOCUMENTS THAT DEFINE PERMISSIONS. THEY CAN BE ATTACHED TO
                   USERS, GROUPS, OR RESOURCES.

              • A POLICY SPECIFIES THE ACTIONS A USER, GROUP, OR RESOURCE CAN TAKE, AS WELL AS THE
                   RESOURCES THEY CAN PERFORM THOSE ACTIONS ON.

    3. ROLES:

              • IAM ROLES ARE SIMILAR TO USERS, BUT THEY ARE NOT ASSOCIATED WITH A SPECIFIC PERSON
                   OR IDENTITY. INSTEAD, THEY ARE INTENDED TO BE ASSUMED BY OTHER AWS SERVICES OR
                   RESOURCES.

              • ROLES ARE COMMONLY USED IN SCENARIOS LIKE GRANTING PERMISSIONS TO AWS LAMBDA
                   FUNCTIONS, EC2 INSTANCES, OR OTHER SERVICES.

    4. ACCESS KEY AND SECRET KEY:

              • IAM USERS CAN HAVE ACCESS KEYS ASSOCIATED WITH THEIR ACCOUNTS. THESE CONSIST OF AN
                   ACCESS KEY ID AND A SECRET ACCESS KEY. THESE KEYS ARE USED TO AUTHENTICATE API
                   REQUESTS MADE TO AWS SERVICES.

    5. MULTI-FACTOR AUTHENTICATION (MFA):

              • IAM SUPPORTS THE USE OF MFA, WHICH ADDS AN EXTRA LAYER OF SECURITY TO USER
                   ACCOUNTS. THIS REQUIRES USERS TO PROVIDE A SECOND FORM OF AUTHENTICATION (E.G., A
                   TIME-BASED ONE-TIME PASSWORD) IN ADDITION TO THEIR USERNAME AND PASSWORD.

    6. IDENTITY FEDERATION:

              • IAM CAN INTEGRATE WITH EXTERNAL IDENTITY PROVIDERS, SUCH AS ACTIVE DIRECTORY OR
                   SAML-BASED SYSTEMS, ALLOWING YOU TO GRANT ACCESS TO AWS RESOURCES USING
                   EXISTING CREDENTIALS.

    7. RESOURCE-BASED POLICIES:

              • IN ADDITION TO ATTACHING POLICIES TO USERS AND GROUPS, YOU CAN ALSO ATTACH POLICIES
                   DIRECTLY TO AWS RESOURCES LIKE S3 BUCKETS, SQS QUEUES, ETC.

    8. POLICY CONDITIONS:

              • IAM POLICIES CAN INCLUDE CONDITIONS THAT MUST BE MET FOR THE POLICY TO TAKE EFFECT.
                   FOR EXAMPLE, YOU CAN CREATE A POLICY THAT ALLOWS CERTAIN ACTIONS ONLY IF THEY ARE
                   REQUESTED FROM A SPECIFIC IP RANGE.

    9. ACCESS ANALYZER:

              • IAM ACCESS ANALYZER HELPS YOU IDENTIFY RESOURCES THAT CAN BE ACCESSED BY EXTERNAL
                   PRINCIPALS, ALLOWING YOU TO REVIEW AND REFINE YOUR POLICIES FOR BETTER SECURITY.

    10. AUDIT TRAILS AND LOGGING:

              • AWS IAM PROVIDES DETAILED LOGS THAT TRACK USER ACTIVITY, WHICH CAN BE USED FOR
                   AUDITING AND COMPLIANCE PURPOSES.

IAM IS A CRITICAL COMPONENT OF AWS SECURITY AND ACCESS MANAGEMENT. IT ALLOWS YOU TO IMPLEMENT
THE PRINCIPLE OF LEAST PRIVILEGE, ENSURING THAT USERS AND RESOURCES HAVE ONLY THE PERMISSIONS THEY
NEED TO PERFORM THEIR TASKS. THIS HELPS ENHANCE THE SECURITY OF YOUR AWS ENVIRONMENT.

THERE ARE SEVERAL WAYS TO APPLY POLICIES TO USERS:

    1. ATTACHING POLICIES DIRECTLY TO USERS:

              • YOU CAN ATTACH POLICIES DIRECTLY TO INDIVIDUAL IAM USERS. THIS MEANS THAT THE USER
                   WILL HAVE THE PERMISSIONS SPECIFIED IN THE ATTACHED POLICY.

              • WHEN YOU ATTACH A POLICY DIRECTLY TO A USER, THE PERMISSIONS SPECIFIED IN THAT POLICY
                   APPLY ONLY TO THAT USER.

    2. ADDING USERS TO GROUPS WITH POLICIES:

              • INSTEAD OF ATTACHING POLICIES DIRECTLY TO USERS, YOU CAN CREATE IAM GROUPS AND
                   ATTACH POLICIES TO THESE GROUPS.

              • USERS CAN THEN BE ADDED TO THESE GROUPS. BY DOING SO, THEY INHERIT THE PERMISSIONS
                   ASSOCIATED WITH THE GROUP.

              • THIS IS A MORE SCALABLE WAY TO MANAGE PERMISSIONS, ESPECIALLY IN SITUATIONS WHERE
                   MULTIPLE USERS REQUIRE SIMILAR LEVELS OF ACCESS.

    3. APPLYING POLICIES TO ROLES:

              • IAM ROLES ARE NOT ASSOCIATED WITH A SPECIFIC USER, BUT INSTEAD, THEY ARE INTENDED TO
                   BE ASSUMED BY OTHER AWS SERVICES OR RESOURCES.

              • POLICIES CAN BE ATTACHED DIRECTLY TO ROLES. THESE POLICIES DEFINE WHAT ACTIONS THE
                   ROLE CAN TAKE AND WHAT RESOURCES IT CAN ACT ON.

              • ROLES ARE COMMONLY USED IN SCENARIOS LIKE GRANTING PERMISSIONS TO AWS LAMBDA
                   FUNCTIONS, EC2 INSTANCES, OR OTHER SERVICES.

DIFFERENCE BETWEEN ROOT AND ADMIN USER
1. ACCOUNT LEVEL CONFIGURATION (CONTACT INFO, ETC.) CANNOT BE DONE BY IAM ADMIN AND IT CAN
ONLY BE DONE BY ROOT USER.
```

<sub>Source: all devops interview; aws/AWS Guide; devops over all/1785088563664</sub>

## 426. SHOW TABLES;

```text
12. NOW INSERT SOMETHING IN THIS TABLE –

    INSERT INTO USERS (USER_ID, USERNAME, EMAIL, CREATED_AT) VALUES

    13. SELECT * FROM TABLENAME;
    14. DELETE FROM USERS

         WHERE USER_ID = 5;

ONCE DONE THIS LAB, DELETE THE RDS INSTANCE AND EC2 INSTANCE.

AND IN RDS INSTANCE DON’T TAKE THE BACKUP. JUST UNMARK THAT OPTION.

NON-RELATIONAL DATABASE (NO-SQL DB)

    - NON-RELATIONAL DATABASES, STORES DATA WITHOUT A STRUCTURED MECHANISM TO LINK DATA
         FROM DIFFERENT TABLES TO ONE ANOTHER.

    - REQUIRE LOW COST HARDWARE.
    - MUCH FASTER PERFORMANCE (READ/WRITE) COMPARE TO RELATIONAL DATABASE.
    - HORIZONTAL SCALING IS POSSIBLE.
    - NEVER PROVIDE TABLE WITH FLAT FIXED COLUMN RECORDS. IT MEANS SCHEMA FREE.
    - BEST SUITED FOR ONLINE ANALYTICAL PROCESSING.

    - EXAMPLES OF NO-SQL DATABASES: MONGODB, CASSANDRA, DYNAMODB, POSTEGRESQL.

TYPES OF NOSQL DATABASES---------------------------
NOSQL DATABASES ARE DESIGNED TO HANDLE VARIOUS TYPES OF UNSTRUCTURED OR SEMI-STRUCTURED
DATA AND PROVIDE FLEXIBILITY, SCALABILITY, AND HIGH PERFORMANCE. THERE ARE SEVERAL TYPES OF
NOSQL DATABASES, EACH DESIGNED FOR SPECIFIC USE CASES. HERE ARE THE MAIN TYPES:

    1. DOCUMENT-ORIENTED DATABASES:
EXAMPLE: MONGODB, COUCHDB, RAVENDB.
DESCRIPTION: THESE DATABASES STORE DATA IN DOCUMENTS, WHICH ARE SIMILAR TO JSON OR XML
FILES. EACH DOCUMENT CAN HAVE A DIFFERENT STRUCTURE, MAKING THEM VERY FLEXIBLE. DOCUMENTS
DB ARE EFFICIENT FOR STORING CATALOGUE.

    2. KEY-VALUE STORES:
EXAMPLES: REDIS, DYNAMODB, RIAK.
DESCRIPTION: DATA IS STORED IN A KEY-VALUE PAIR FORMAT, WHERE EACH PIECE OF DATA IS ASSOCIATED
WITH A UNIQUE KEY. THESE DATABASES OFFER HIGH-SPEED ACCESS AND ARE USED FOR CACHING, REAL-
TIME ANALYTICS, AND SESSION MANAGEMENT.

    3. COLUMN-FAMILY STORES (WIDE-COLUMN STORES):
EXAMPLES: CASSANDRA, HBASE, SCYLLADB.
DESCRIPTION: DATA IS ORGANIZED IN COLUMNS, WHICH ARE GROUPED TOGETHER IN COLUMN FAMILIES.
THIS DESIGN ALLOWS FOR EFFICIENT STORAGE AND RETRIEVAL OF LARGE AMOUNTS OF DATA AND IS OFTEN
USED IN BIG DATA APPLICATIONS. AND IT USES LESS DISK SPACE THAT A RDBMS CONTAINING THE SAME
DATA. IT CAN EASILY PERFORM THE OPERATION LIKE – MIN, MAX & AVG.

    4. GRAPH DATABASES:
EXAMPLES: NEO4J, AMAZON NEPTUNE, ORIENTDB.
DESCRIPTION: THESE DATABASES USE GRAPH STRUCTURES TO REPRESENT AND STORE DATA. NODES
REPRESENT ENTITIES, AND EDGES REPRESENT RELATIONSHIPS BETWEEN THEM. THEY ARE IDEAL FOR
APPLICATIONS THAT INVOLVE COMPLEX RELATIONSHIPS, SUCH AS SOCIAL NETWORKS, RECOMMENDATION
ENGINES, AND FRAUD DETECTION.

DATABASES TYPES:

    1. UNSTRUCTURED DATA: IS INFORMATION THAT EITHER DOES NOT HAVE A PRE-DEFINED DATA MODEL
         OR IS NOT ORGANISED IN A PRE-DEFINED MANNER.
         IT CAN BE TEXT-HEAVY OR CONTAIN MEDIA FILES (IMAGES, AUDIO, VIDEO).
         IT LACKS A SPECIFIC SCHEMA, MAKING IT DIFFICULT TO PROCESS WITH TRADITIONAL DATABASE
         SYSTEMS.
         IT REQUIRES ADVANCED TECHNIQUES LIKE NATURAL LANGUAGE PROCESSING (FOR TEXT) OR
         COMPUTER VISION (FOR IMAGES AND VIDEOS) FOR MEANINGFUL ANALYSIS.
         EXAMPLES:
         TEXT DOCUMENTS (PDFS, WORD DOCUMENTS).
         SOCIAL MEDIA POSTS.
         IMAGES AND VIDEOS.
         EMAILS.
         USE CASES:
         IMAGE RECOGNITION IN SECURITY SYSTEMS.
         VOICE-TO-TEXT PROCESSING.

    2. SEMI-STRUCTURED DATA: SEMI STRUCTURED DATA IS INFORMATION THAT DOES NOT RESIDE IN A
         RELATIONAL DATABASE, BUT IT DOES HAVE SOME ORGANISATIONAL PROPERTIES THAT MAKE IT EASIER TO

           ANALYSE

         CHARACTERISTICS:
         IT CAN BE REPRESENTED IN VARIOUS FORMATS LIKE JSON, XML, YAML.
         IT OFTEN CONTAINS METADATA THAT DESCRIBES THE CONTENT.
         EXAMPLES:
         JSON OR XML DOCUMENTS.
         LOG FILES.
         USE CASES:
         WEB APIS THAT RETURN DATA IN JSON FORMAT.
         CONFIGURATION FILES.
         DATA EXCHANGED BETWEEN DIFFERENT SYSTEMS.

    3. STRUCTURED DATA: STRUCTURED DATA REFERS TO DATA THAT IS ORGANIZED IN A HIGHLY PREDICTABLE
         AND ORGANIZED MANNER. IT FOLLOWS A SPECIFIC, PRE-DEFINED DATA MODEL OR SCHEMA. THIS TYPE
         OF DATA IS TYPICALLY FOUND IN RELATIONAL DATABASES OR SPREADSHEETS.
         CHARACTERISTICS:
         IT IS ORGANIZED INTO TABLES, ROWS, AND COLUMNS.
         EACH FIELD HAS A SPECIFIC DATA TYPE (E.G., INTEGERS, STRINGS, DATES).
         IT'S EASILY SEARCHABLE, QUERYABLE, AND CAN BE PROCESSED USING STRUCTURED QUERY
         LANGUAGES LIKE SQL.
         EXAMPLES:
         RELATIONAL DATABASES (MYSQL, POSTGRESQL, ORACLE).
         EXCEL SPREADSHEETS.

USE CASES:
FINANCIAL RECORDS.
INVENTORY MANAGEMENT.
CUSTOMER INFORMATION IN CRM SYSTEMS.

DYNAMODB AND IT’S FEATURES:

1. DYNAMODB TABLE:
    - A TABLE IS A COLLECTION OF DATA ITEMS.
    - LIKE ALL OTHER DATABASE, DYNAMODB STORES DATA IN TABLES.

2. ITEMS:
    - EACH TABLES CONTAINS MULTIPLE ITEMS.
    - AN ITEM IS A GROUP OF ATTRIBUTES, THAT IS UNIQUELY IDENTIFIABLE AMONG ALL OF THE OTHER
    ITEMS.
    - AN ITEM CONSIST OF A PRIMARY OR COMPOSITE KEY AND A FLEXIBLE NUMBERS OF ATTRIBUTE.

3. ATTRIBUTE:
    - EACH ITEM IS COMPOSED OF ONE OR MORE ATTRIBUTES.
    - AN ATTRIBUTE CONSIST OF THE ATTRIBUTE NAME AND A VALUE OF A SET OF VALUES.
    - AN ATTRIBUTE IS A FUNDAMENTAL ELEMENT, SOMETHING THAT DOES NOT NEED TO BE BROKEN
    DOWN ANY FURTHER.

TABLE       23
ITEM        Rahul
C. No       30
Name        Del
Age
Add         45
ITEM        Ajay
C. No       Gwl
Name        C204
City
Home no     76
ITEM        Singing
C. No       Manager
Hobby       Married
Position
Marital S.

C. NO = PRIMARY KEY
AND REST ALL THE INFORMATION = ATTRIBUTES

    NOTES:
    ITEM SIZE: MUST NOT MORE THAN 400KB. IF IT IS GREATER THAN 400KB THEN YOU MUST PUT
    THAT DATA IN S3 BUCKET AND PASTE THE URL HERE IN ITEMS.
    - DYNAMODB ALLOWS LOW LATENCY READ/WRITE ACCESS TO ITEMS RANGING FROM 1 BYTE TO
    400KB.
    - DYNAMODB CAN BE USED TO STORE POINTERS TO S3 STORED OBJECTS, OR ITEMS OF SIZE LARGER
    THAN 400KB TOO IF NEEDED.
    - DYNAMODB STORES DATA INDEXED BY A PRIMARY KEY – YOU SPECIFY THE PRIMARY KEY WHEN
    YOU CREATE THE TABLE.
    - EACH ITEM OF THE TABLE HAS A UNIQUE IDENTIFIER OR PRIMARY KEY.
    - THE PRIMARY KEY IS THE ONLY REQUIRED ATTRIBUTE FOR ITEMS IN A TABLE.
    - DYNAMODB TABLES ARE SCHEMA LESS, WHICH MEANS THAT NEITHER THE ATTRIBUTES NOR THEIR
    DATA TYPES NEED TO BE DEFINED BEFOREHEAD.
    - EACH ITEMS CAN HAVE ITS OWN DISTINCT ATTRIBUTES.

               AWS SIMPLE NOTIFICATION SERVICE (SNS)

1. SNS IS A FAST, FLEXIBLE, FULLY MANAGED, PUSH NOTIFICATION SERVICE.
2. IT IS A WEBSERVICE THAT CO-ORDINATES AND MANAGES THE DELIVERY OR SENDING OF MESSAGES

    TO SUBSCRIBING ENDPOINTS OR CLIENTS.
3. IT ALLOWS FOR SENDING INDIVIDUAL MESSAGES OR FAN OUT MESSAGES TO A LARGE NUMBER OF

    RECIPIENTS OR TO OTHER DISTRIBUTED SERVICES.
4. MESSAGES PUBLISHED TO AN SNS TOPICS WILL BE DELIVERED TO THE SUBSCRIBER IMMEDIATELY.
5. INEXPENSIVE, PAY-AS-YOU-GO MODEL WITH NO UPFRONT COST.
6. RELIABLE – AT LEAST THREE COPIES OF THE DATA ARE STORE ACROSS MULTIPLE AZ IN SAME REGION.
7. IT IS A WAY OF SENDING MESSAGES, WHEN YOU ARE AUTOSCALING, IT TRIGGERS AN SNS SERVICE

    WHICH WILL EMAIL YOU THAT ‘YOUR EC2 INSTANCE IS GROWING’.

PUBLISHER: PUBLISHERS ARE ALSO KNOWN AS PRODUCERS THAT PRODUCE AND SEND THE MESSAGE TO
THE SNS WHICH IS A LOGICAL ACCESS POINT.

SUBSCRIBER: SUBSCRIBERS SUCH AS WEBSERVERS, EMAIL ADDRESSES, AMAZON SQS QUEUE, AWS LAMBDA,
RECEIVE THE MESSAGES FROM THE SNS OVER ONE OF THE SUPPORTED PROTOCOLS.

SNS TOPIC:

- IT IS A LOGICAL ACCESS POINT AND COMMUNICATION CHANNEL.

- EACH TOPIC HAS A QUEUE NAME.

- A TOPIC NAME IS LIMITED TO 256 ALPHANUMERIC CHARACTERS.

- THE TOPIC NAME MUST BE UNIQUE WITHIN THE AWS ACCOUNT.

- EACH TOPIC IS ASSIGNED AN AWS ARN ONCE IT GETS CREATED.

- A TOPIC CAN SUPPORT SUBSCRIBERS AND NOTIFICATION DELIVERIES OVER MULTIPLE PROTOCOLS.

- MESSAGES/REQUESTS PUBLISHED TO A SINGLE TOPIC CAN BE DELIVERED OVER MULTIPLE PROTOCOLS AS
CONFIGURED WHEN CREATING EACH SUBSCRIBER.

- DELIVERY FORMAT/TRANSFER PROTOCOLS (ENDPOINT) – SMS, E-MAIL, HTTP/HTTPS, SQS, LAMBDA
```

<sub>Source: aws/AWS Guide</sub>

## 427. You can use Amazon EC2 to launch as many or as few virtual servers as you need.

```text
3. Amazon EC2 enables you to scale up or scale down the instance.
    4. Amazon EC2 is having 2 storage options – EBS (Elastic block store) and instance store.
    5. Pre-configured templates are available, known as amazon machine image (AMI).
    6. By default, when you create an EC2 account with amazon, your account is limited to a

         maximum of 20 instances per EC2 region with two default high I/O instances.
Types of EC2 Instances:

                   • General purpose
                   • Compute optimized
                   • Memory optimized
                   • Accelerated computing
                   • Storage optimized
                   • HPC (High performance computing) optimized

         Compute – Amazon EC2 Instance Types – AWS.html

EC2 Purchasing options

Amazon EC2 offers several purchasing options to cater to different usage scenarios and
budget considerations. These purchasing options allow you to optimize costs and
performance based on your specific needs. As of my last update in September 2021, here are
the main EC2 instance purchasing options:

1. On-Demand Instances:
 On-Demand instances allow you to pay for compute capacity by the hour or by the second

without any long-term commitments. This option is ideal for short-term workloads,
unpredictable workloads, or when you need instances quickly without upfront costs.

2. Reserved Instances (RIs):
 Reserved Instances provide a discount (compared to On-Demand prices) in exchange for a

commitment to use a specific instance type in a particular Availability Zone for a 1-year or 3-
year term. There are three types of Reserved Instances:

 - Standard RIs: Provide a significant upfront cost saving compared to On-Demand
instances.

 - Convertible RIs: Offer flexibility to change the instance type later if your needs evolve,
while still benefiting from cost savings.

 - Scheduled RIs: Allow you to reserve instances for specific time periods, which is useful for
predictable workloads.
```

<sub>Source: aws/AWS Guide</sub>

## 428. Give the name tag to the volume, and create it.

```text
4. Once volume creation completed, Select the volume, and go into the Action and attach it

     to your instance (EC2), where you wanted to attach this additional volume.
5. Now login your instance. Run the lsblk command to list the available block devices and

     their mount points. It will be showing in xvdf.
6. Now run the command df -h to check if the added volume is showing here or not. As of

     now you won’t see it here.
7. Create a filesystem on the volume – Run sudo mkfs -t ext4 /dev/xvdf (or mkfs.ext4

     /dev/xvdf )
8. Create a mount point – sudo mkdir /mnt/myvolume
9. Mount the volume – sudo mount /dev/xvdf /mnt/myvolume
10. Run df -h to check.
11. Verify and Test: cd /mnt/myvolume & ls -l
```

<sub>Source: aws/AWS Guide</sub>

## 429. Capacity Reservations

```text
Capacity Reservations allow you to reserve capacity for On-Demand instances in a specific

Availability Zone. This option helps ensure you have the capacity you need even during peak
times.

   How to attach extra volume in your existing server?
   -----Launch an EC2 instance (free tier one)

    1. Go into your AWS account – Ec2 – Elastic block store – Volumes.
    2. Create a Volume – Select the volume type – Give the volume size as per your

         requirement – Availability zone of the Volume and your instance must be the same.
```

<sub>Source: aws/AWS Guide</sub>

## 430. Spot Instances

```text
Spot Instances allow you to bid for unused EC2 capacity in the Spot market. These

instances can provide significant cost savings, sometimes up to 90% off On-Demand prices.
However, they can be terminated if the capacity is needed by someone willing to pay more
than your bid.
```

<sub>Source: aws/AWS Guide</sub>

## 431. Dedicated Hosts

```text
Dedicated Hosts are physical servers with EC2 instance capacity dedicated to your use. This

option is useful for compliance requirements, software licensing, or when you need control
over the underlying physical infrastructure.
```

<sub>Source: aws/AWS Guide</sub>

## 432. Dedicated Instances

```text
Dedicated Instances are instances that run on hardware dedicated to a single customer.

While not necessarily a separate purchasing option, they ensure isolation from instances of
other customers on the same physical hardware.
```

<sub>Source: aws/AWS Guide</sub>

## 433. WHAT IS DATA?

```text
DATA CAN BE FACTS RELATED TO ANY OBJECT. FOR EXAMPLE, YOUR AGE, YOUR ADDRESS, YOUR CONTACT
NO.
```

<sub>Source: aws/AWS Guide</sub>

## 434. You can create files, read, and write data to this directory to ensure that the mounted

```text
volume is working as expected.
```

<sub>Source: aws/AWS Guide</sub>

## 435. Identify top cost services

```text
2. Analyze idle/unused resources
    3. Optimize instance types and storage
    4. Use reserved/savings plans

15) Practical Scenario Questions (Real
Interview Style)

Scenario 1: Website is slow in production

✅ Debug checklist:

    1. Check ALB latency
    2. Check EC2 CPU/memory
    3. Check scaling activity

    4. Check DB connections
    5. Check CloudWatch logs

Scenario 2: S3 access denied for an application

Check:
    ● IAM role attached?
    ● bucket policy blocked?
    ● public access block enabled?
    ● KMS permissions missing?

Scenario 3: EC2 in private subnet cannot access internet

Likely missing:
    ● NAT Gateway route
    ● route table entry
    ● security group outbound rules

✅ Quick MCQs (Interview Practice)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 436. What is the difference between a Region and an Availability Zone (AZ)?

```text
● Region: A geographic location (example: Mumbai, N. Virginia)
    ● AZ: A physically separate datacenter within a region

✅ Best practice: Deploy across multiple AZs for high availability.

Follow-up: What is a Local Zone?
Local Zones provide AWS services closer to large metro areas to reduce latency.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 437. Stop vs Terminate an EC2 instance

```text
✅ Stop

    ● Instance shuts down (can start again)
    ● EBS root volume remains (by default)

✅ Terminate

    ● Instance is deleted permanently
    ● Root EBS volume is deleted (default behavior)

Follow-up: Can you prevent accidental termination?
Yes → enable termination protection.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 438. IAM User vs IAM Role (Most asked)

```text
IAM User
    ● Has long-term credentials (password/access keys)
    ● Used by humans or external systems

IAM Role
    ● Has temporary credentials (assumed role)
    ● Best for AWS services (EC2, Lambda, ECS, EKS)

✅ Best practice: Use roles instead of storing access keys.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 439. Which service helps detect sensitive data stored in S3?

```text
Firewall Manager

✅ B) IAM

C) Macie
D) CloudHSM

✅ Final Interview Answer Framework

(Use This!)

Whenever answering AWS questions, follow:

✅ What is it?
✅ Why do we use it?
✅ How does it work?
✅ Common real-world use case
✅ Troubleshooting approach
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 440. How do you recover an EC2 instance if you lost the key?

```text
✅ Typical approach:

    1. Stop instance
    2. Detach root EBS volume
    3. Attach volume to a temporary instance

    4. Fix SSH config / authorized_keys
    5. Re-attach volume back
    6. Start instance
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 441. EC2 pricing models (Very common)

```text
● On-Demand: Flexible, pay per second/minute
● Reserved Instances: 1–3 year commitment → cheaper
● Spot Instances: cheapest, can be interrupted
● Savings Plans: flexible alternative to RIs
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 442. When do you use ALB vs NLB?

```text
✅ ALB

    ● HTTP routing (path-based, host-based)
    ● SSL termination
    ● microservices

✅ NLB

    ● TCP/UDP traffic
    ● low latency
    ● static IP support

6) Amazon S3 (Storage)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 443. S3 vs EBS (Very common)

```text
✅ S3

    ● Object storage
    ● Not attached to EC2
    ● Used for backups, logs, static assets

✅ EBS

    ● Block storage
    ● Attached to EC2
    ● Used like a disk
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 444. CloudFormation vs Elastic Beanstalk

```text
✅ CloudFormation

    ● Infrastructure provisioning
    ● resources as code

✅ Elastic Beanstalk

    ● app deployment platform
    ● abstracts infrastructure management
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 445. What is RTO and RPO?

```text
✅ RTO (Recovery Time Objective): max acceptable downtime
✅ RPO (Recovery Point Objective): max acceptable data loss

13) Security Services (High Value
Questions)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 446. Types of AWS Load Balancers

```text
● ALB (Application Load Balancer) → L7 HTTP/HTTPS routing
● NLB (Network Load Balancer) → L4 TCP/UDP, high performance
● CLB (Classic Load Balancer) → legacy
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS interview Guide; aws/Aws-5; devops over all/Ace Your DevOps Interview</sub>

## 447. Which AWS services are global (not region-specific)?

```text
Common global services include:
    ● IAM
    ● Route 53
    ● CloudFront
    ● WAF (global mode with CloudFront)

2) IAM (Identity and Access Management)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS interview Guide; aws/Aws-5</sub>

## 448. RDS scaling types

```text
✅ Vertical scaling (increase DB size)
✅ Horizontal scaling using read replicas (mostly read scaling)

For massive scale: consider Aurora or DynamoDB.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 449. Can you add an existing EC2 instance to an Auto Scaling Group?

```text
✅ Yes (from EC2 console):

    ● Instances → Actions → Instance Settings
    ● Attach to Auto Scaling Group

5) Load Balancing (ELB)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 450. What happens if a CloudFormation resource fails to create?

```text
✅CloudFormation typically:
     rolls back and deletes created resources automatically.

12) Disaster Recovery Concepts (RTO /
RPO)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 451. Domain vs Hosted Zone

```text
✅ Domain

    ● Your registered name (example.com)

✅ Hosted Zone

    ● DNS record container for routing traffic for that domain
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 452. How do you find if you are overpaying in AWS?

```text
Use:
    ● Cost Explorer
    ● Budgets
    ● Cost allocation tags
    ● Trusted Advisor
    ● Compute Optimizer

✅ Best approach:
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 453. How do you auto-recover EC2 using CloudWatch?

```text
Steps:
    1. Create a CloudWatch alarm
    2. Choose Recover this instance action
    3. Alarm triggers recovery automatically
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 454. What is Macie?

```text
Macie discovers and classifies sensitive data in S3 using ML.

14) Cost Optimization (Frequently asked)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 455. What is GuardDuty?

```text
GuardDuty is threat detection using:
    ● VPC flow logs
    ● DNS logs
    ● CloudTrail events
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 456. What is an Instance Profile?

```text
An Instance Profile is how an IAM Role is attached to an EC2 instance.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 457. VPC DNS not resolving — what could be wrong?

```text
Fix by enabling:

✅ DNS Hostnames
✅ DNS Resolution

8) Route 53 (DNS)
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 458. Which service provides sign-up / sign-in for mobile apps?

```text
Shield
B) Macie

✅ C) Inspector
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 459. Which database is best for single-digit millisecond latency?

```text
RDS
B) Neptune

✅ C) Snowball
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 460. What are strategies for reducing AWS costs?

```text
Compute Optimization:
  Right-sizing:

          Use CloudWatch metrics to analyze utilization
          Downsize over-provisioned instances

AWS Interview Q&A For Top MNCs                                   51

          Use AWS Compute Optimizer for recommendations
          Savings: 2030%
  Instance Purchasing Options:
          Reserved Instances for baseline: 4070% discount
          Spot Instances for flexible workloads: 7090% discount
          On-Demand for variable workloads
          Mix for optimal cost
  Stop/Delete Unused Resources:
          Identify stopped instances (still charged for EBS
          Delete unattached EBS volumes
          Remove unused Elastic IPs
          Cleanup old snapshots
Storage Optimization:
  S3 Lifecycle Policies:
          Transition to cheaper storage: Standard  Standard-IA  Glacier
          Savings: 5090% for archived data
  Intelligent-Tiering:
          Automatic tiering based on access patterns
          No management overhead
  Delete Old Snapshots:
          Snapshots have ongoing costs
          Delete after data is stored elsewhere
Database Optimization:
  Aurora: Better cost-per-performance than RDS
  RDS Read Replicas: Scale reads without scaling primary
  DynamoDB On-Demand: For variable workloads

AWS Interview Q&A For Top MNCs                                             52

Data Transfer Optimization:
  Minimize Inter-AZ Traffic:

          Use resources in same AZ when possible
          Data transfer between AZs is charged
  CloudFront for Distribution:
          Reduces outbound data transfer
          Caches content at edge locations
  VPC Endpoints:
          Avoid data transfer charges for AWS services
Monitoring & Alerts:
  Cost Explorer:
          Analyze spending by service
          Identify trends
          Set budgets
  AWS Budgets:
          Set spending limits
          Receive alerts on overage
          Create custom filters
  Trusted Advisor:
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 461. What is the AWS Well-Architected Framework, and what are its five pillars?

```text
The AWS Well-Architected Framework provides best practices for building secure,
high-performing, resilient, and efficient infrastructure. The five pillars are:

  Operational Excellence: Focuses on running and monitoring systems to
     deliver business value and continuously improve processes. Emphasis on IaC,
     monitoring, automation, and incident response.

  Security: Protects data, systems, and assets through risk management.
     Includes identity management, data encryption, network isolation, and
     compliance.

AWS Interview Q&A For Top MNCs                                                     2

  Reliability: Ensures workloads perform as intended and can recover quickly
     from failures. Involves distributed systems design, redundancy, and automated
     recovery.

  Performance Efficiency: Optimizes computing resources and adapts to
     changing requirements. Includes right-sizing, caching, and using managed
     ser vices.

  Cost Optimization: Minimizes unnecessary expenses while maximizing
     business value. Involves resource optimization, reserved capacity, and waste
     elimination.
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 462. Explain VPC Peering vs. Transit Gateway.

```text
AWS Interview Q&A For Top MNCs                               20

VPC Peering:
 Direct connection between two VPCs
 Non-transitive AB and BC doesnʼt mean AC
 Requires explicit peering connections
 Routing updates needed for each peering relationship
 Simple for small number of VPCs
 Scalability issues: n VPCs require n(n-1)/2 connections

Transit Gateway TGW
 Central hub connecting multiple VPCs
 Transitive routing (all VPCs connected through hub)
 Simplifies multi-VPC architecture
 Scales efficiently
 Route control via Transit Gateway Route Tables
 Supports on-premises connections via Direct Connect
 Better for large environments 10 VPCs)
Comparison Table:

Aspect                          VPC Peering         Transit Gateway
Connections
Transitivity                    One-to-one          Hub-and-spoke
Sc alabilit y
Management                      Non-transitive      Transitive
Cost
                                Limited             Large scale

                                Complex (many peerings) Centralized

                                Lower for few VPCs  Higher (per connection)
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 463. How do you migrate a 10TB database to AWS with minimal downtime?

```text
Migration Strategy:

Phase 1 Preparation
1. Assess source database
2. Use AWS Database Migration Service DMS
3. Create DMS replication instance
4. Create target RDS instance (appropriately sized)

Phase 2 Full Load
1. Run full data load from source
2. Source database remains online

AWS Interview Q&A For Top MNCs                               50

3. Verify data completeness 4. Measure initial load time

Phase 3 Change Data Capture CDC
1. Enable CDC on DMS
2. Continuous replication of changes
3. Minimal latency (seconds behind source)
4. Allows time for testing

Phase 4 Testing 1. Validate data integrity 2. Test application
with target database 3. Run query validation 4. Performance
testing

Phase 5 Cutover
1. Stop application (brief maintenance window: 1530 minutes)
2. Final sync of CDC changes
3. Enable foreign keys, triggers
4. Update connection strings
5. Restart application
6. Monitor closely

Tools:  AWS DMS  AWS Schema Conversion Tool SCT 
AWS DataSync (for on-premises data)

Downtime: 1530 minutes (cutover window)

13. COST OPTIMIZATION
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 464. What is AWS KMS and how does encryption work?

```text
AWS KMS Key Management Service) manages cryptographic keys for
encr yption.

Key Types:

Customer Master Keys CMK  AWS managed (default for services) 
Customer managed (customer creates/controls)  Can be imported from
external sources  Stored in HSM Hardware Security Module)

AWS Interview Q&A For Top MNCs                                       27

Data Keys:
 Generated from CMK
 Used to encrypt data directly
 Sent in plaintext with encrypted data
 Customer never sees unencrypted CMK

Envelope Encryption Process:
1. Request data key from KMS GenerateDataKey()
2. Receive plaintext and ciphertext versions
3. Use plaintext key to encrypt data locally
4. Discard plaintext key after encryption
5. Store ciphertext key alongside encrypted data
6. To decrypt: Use ciphertext key with KMS to get plaintext
7. Use plaintext key to decrypt data
Benefits:
 Centralized key management
 Encryption at rest for S3, RDS, EBS, DynamoDB
 Audit logging via CloudTrail
 Key rotation policies
 Compliance support HSM in AWS CloudHSM
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 465. What is Elastic Load Balancing, and what are the different t ypes?

```text
Elastic Load Balancing ELB distributes incoming traffic across multiple targets
for high availability and fault tolerance.

Application Load Balancer ALB
 Layer 7 Application) routing
 Path-based routing (/images, /api)
 Host-based routing (domain routing)
 Hostname and header-based routing
 Best for: Microservices, REST APIs, web applications
 Supports: HTTP/HTTPS, WebSocket

Network Load Balancer NLB
 Layer 4 Transport) ultra-high performance
 Millions of requests per second
 Extremely low latency 100 microseconds)
 Support for static IPs and elastic IPs
 Best for: Gaming, IoT, non-HTTP protocols, extreme performance
 Supports: TCP, UDP, TLS

Gateway Load Balancer GWLB
 Layer 3 Network) for third-party appliances
 Scales virtual appliances (firewalls, IDS/IPS
 Best for: Deep packet inspection, network security
 Preserves source/destination IP

Classic Load Balancer CLB
 Legacy, Layer 4 and 7 support
 Connection pooling, sticky sessions
 Not recommended for new applications
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs</sub>

## 466. What is a disaster recovery strategy?

```text
Disaster Recovery DR prepares for system failures/outages.

Recovery Metrics:
- RTO Recovery Time Objective): Max acceptable downtime
- RPO Recovery Point Objective): Max acceptable data loss

DR Strategies (ordered by cost/complexity):

1. Backup & Restore:
 Automated backups to S3
 Restore on failure
 RTO Hours to days
 RPO Hours
 Cost: Lowest
 Use: Non-critical applications

2. Pilot Light:
 Minimal resources running in DR region
 Replicate data asynchronously

AWS Interview Q&A For Top MNCs                                36

 Scale up on failover  RTO 1530 minutes  RPO
1530 minutes  Cost: Low

3. Warm Standby:
 Fully functional but scaled-down DR environment
 Continuous data replication
 Automatic failover Route 53
 RTO 510 minutes
 RPO 15 minutes
 Cost: Moderate

4. Multi-Site Active/Active:  Full-scale systems in
multiple regions  Both handling production traffic 
RTO Near zero  RPO Near zero  Cost: Highest 
Use: Mission-critical applications
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 467. What are IAM policies and policy types?

```text
IAM Policies are JSON documents defining permissions.
Policy Structure:

{ "Version": "20121017", "Statement": [ {        "Effect": "Allow", "Action":

"s3GetObject", "Resource": "arn:aws:s3:::bucket-name/*", "Condition":

{ "IpAddress": {                "aws:SourceIp": "10.0.0.0/8" } } } ]}

Policy Types:

AWS Managed Policies:
 Pre-built by AWS
 Cannot modify
 Curated for common use cases
 Versioned, AWS maintains
 Examples: ReadOnlyAccess, PowerUserAccess

Customer Managed Policies:
 Created and maintained by you
 Full control
 Versioning support
 Share across users/roles
 Best for: Organization-specific permissions
Inline Policies:
 Directly attached to single user/group/role
 One-to-one relationship
 Deleted when entity deleted
 Not recommended for production

Resource-Based Policies:
 Attached to resources S3, SQS, SNS
 Define who can access resource
 Useful for: Cross-account access, public access
 Example: S3 bucket policy
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 468. What are Auto Scaling Groups, and how do they work?

```text
An Auto Scaling Group ASG automatically adjusts the number of EC2 instances
based on demand. Components:

Launch Template/Configuration:
 Specifies AMI, instance type, key pair, security groups, storage
 Can include user data scripts for initialization

Scaling Policies: 1. Target Tracking: Maintains a specific metric (e.g., 70% CPU 2.
Step Scaling: Scales based on CloudWatch alarm thresholds 3. Simple Scaling:
Single threshold triggers scale-in/out 4. Scheduled Scaling: Scales at
predetermined times

Capacity Configuration:
 Minimum capacity: Always maintain at least this many instances
 Maximum capacity: Never exceed this number
 Desired capacity: Target number to maintain
Health Checks:
 EC2 status checks (default)
 ELB health checks
 Custom health checks

AWS Interview Q&A For Top MNCs                                                        8

Lifecycle Hooks:
 Add delay before scaling in/out
 Run scripts during scaling events
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; aws/AWS-2</sub>

## 469. Explain the different EC2 pricing models.

```text
On-Demand Instances:
 Pay per hour/second used
 No long-term commitments
 Highest cost but maximum flexibility
 Good for: Development, testing, variable workloads
 Useful for: Unpredictable traffic patterns

Reserved Instances RI
 1-year or 3-year commitment
 Up to 72% discount vs On-Demand 40% for 1-year)
 Upfront payment options: All Upfront, Partial Upfront, No Upfront

AWS Interview Q&A For Top MNCs                                       7

 Good for: Steady-state production workloads
 Can be sold in Reserved Instance Marketplace

Spot Instances:
 Up to 90% discount vs On-Demand
 Can be interrupted with 2-minute notice
 Good for: Batch jobs, data processing, testing
 Cannot be interrupted: Use Capacity Reservations or Savings Plans

Savings Plans:
 Commitment to usage 1 or 3 years)
 2040% discount vs On-Demand
 More flexible than RI (works across instance families)
 Good for: Organizations with variable workloads
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 470. What is AWS Direct Connect?

```text
AWS Direct Connect creates dedicated network connections between on-
premises and AWS.

Benefits:
 Consistent network performance
 Lower latency than internet
 Dedicated bandwidth
 More secure than internet VPN
 Reduced internet bandwidth costs

AWS Interview Q&A For Top MNCs                                               21

Components:
- Direct Connect Location: AWS facility where connection is established
- Virtual Interface: Logical connection
- Connection: Physical network connection

Virtual Interface Types:

Private VIF
 Connect to VPC via VGW
 Access to private EC2 instances
 Up to 100 VPCs per connection

Public VIF
 Access to public AWS services S3, DynamoDB
 No internet traffic

Transit VIF
 Connect to Transit Gateway
 Access multiple VPCs

Setup Process:
1. Create virtual interface
2. Download router configuration
3. Configure on-premises router
4. Create VGW or Transit Gateway
5. Create VPC connection
```

<sub>Source: 300 aws questions; all devops interview; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops over all/1785088563664</sub>

## 471. What is the difference between stopping, terminating, and rebooting an EC2 instance?

```text
AWS Interview Q&A For Top MNCs                                                 6

Stopping an Instance:
 Performs graceful shutdown
 Instance moves to “stoppedˮ state
 EBS volumes remain attached (data preserved)
 No compute charges, but EBS storage charges continue
 Can be restarted, maintaining private IP (if in same subnet)
 Use when: Temporary pause or configuration changes

Terminating an Instance:
 Permanently deletes the instance
 EBS root volume is deleted by default
 All associated Elastic IPs are released
 Stopped instance charged for EBS, not compute
 Cannot be restarted
 Use when: No longer needed

Rebooting an Instance:
 Equivalent to restarting a computer
 Instance remains in “runningˮ state
 IP addresses unchanged
 Takes 15 minutes typically
 No charge changes
 Use when: OS updates, software installation
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 472. Explain the difference between S3 and EBS.

```text
Aspect                          S3                    EBS
Storage Type
Access                          Object storage        Block storage
Use Case
Durability                      HTTP/HTTPS, REST API  Block-level, attached to EC2

                                Backups, archives, static files Databases, boot volumes

                                99.999999999%         99.9% (multi-AZ

AWS Interview Q&A For Top MNCs                                                           15

Aspect                          S3                  EBS
Sc alabilit y                   Unlimited objects   Limited by instance attachment
Performance                     Variable latency    Consistent, low latency
Pricing                         Per GB stored       Per GB provisioned
Replication                     Across AZs/regions  Single AZ or multi-AZ
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops over all/Ace Your DevOps Interview</sub>

## 473. What is AWS Lambda, and what are its key characteristics?

```text
AWS Lambda is a serverless compute service running code without managing
ser vers.

Key Characteristics:
- Event-driven: Triggered by AWS services S3, DynamoDB, API Gateway)
- Stateless: Each invocation is independent
- Auto-scaling: Automatically handles concurrent requests
- Pay-per-use: Charged for execution time 1ms granularity) and requests
- Timeout: Maximum 15 minutes 900 seconds) per invocation
- Memory: 128MB to 10,240MB 128MB increments)
- Environment: No direct server access
- Languages: Python, Node.js, Java, C#, Go, Ruby, custom runtimes

Advantages:
 No infrastructure management
 Lower costs for variable workloads
 Quick scaling
 Easy integration with AWS services

Limitations:
 Cold start latency
 Maximum execution time
 Temporary storage (/tmp) limited to 512MB
 Not suitable for long-running processes
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 474. What is AWS Secrets Manager?

```text
Secrets Manager securely stores and rotates secrets (passwords, API keys,
database credentials).

Features:
 Automatic secret rotation
 Encryption at rest KMS
 Audit logging CloudTrail)
 Permission control IAM policies)
 Versioning of secrets
 JSON or plaintext secrets

Use Cases:
 Database credentials
 API keys

AWS Interview Q&A For Top MNCs                                             28

 SSH keys Secrets Manager  Systems Manager)
 Third-party integration credentials

Rotation:
 Built-in rotation for RDS, DocumentDB, Aurora
 Custom Lambda for other services
 Automatic or manual
 Credentials remain valid during rotation

vs. Systems Manager Parameter Store:
 Secrets Manager: Passwords, keys, automatic rotation
 Parameter Store: Configuration, less sophisticated
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 475. Explain the difference between AWS Free Tier, Reserved

```text
Instances, and Spot Instances.

AWS Free Tier:
 Enables new customers to explore AWS services for free
 12 months of free services EC2 750 hours/month, S3 5GB, RDS 750 hours,
Lambda 1 million free requests)
 Some services CloudWatch, DynamoDB have perpetual free tiers
 Ideal for learning and testing

Reserved Instances RI
 Commit to using instances for 1 or 3 years
 Provides up to 72% discount compared to On-Demand pricing
 Good for predictable, steady-state workloads
 Can be purchased per region or AZ

Spot Instances:
 Spare EC2 capacity available at up to 90% discount
 Can be interrupted with 2-minute notice
 Suitable for fault-tolerant, flexible, and batch workloads
 Requires bidding or using Savings Plans
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 476. Common Issues & Solutions

```text
AWS Interview Q&A For Top MNCs                                 49

High CPU
 Solution: Optimize queries, indexes, or scale up instance
 Tools: Slow query log, query optimizer

Memory Pressure:
 Solution: Increase instance size, tune buffer pool
 Tools: Memory utilization metrics

Disk I/O
 Solution: Use SSD-backed instances, optimize queries
 Tools: I/O metrics, query plans

Slow Queries:
 Solution: Add indexes, optimize queries, partitioning
 Tools: Query analyzer, slow log

Connection Pool Exhaustion:
 Solution: Use RDS Proxy for connection pooling
 Benefits: Reduce connections, improve performance
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 477. What is Amazon ElastiCache?

```text
ElastiCache is an in-memory data store service.

Use Cases:
 Session caching
 Database query caching
 Real-time leaderboards
 Real-time analytics

AWS Interview Q&A For Top MNCs                                   34

Engines:
- Memcached: Simple, distributed memory caching
- Redis: Advanced data structures, persistence

Deployment:
 Single-node (development)
 Multi-node cluster (production)
 Automatic failover
 Encryption support

Best Practices:
 Cache frequently accessed data
 Appropriate TTL values
 Monitor cache hit rates
 Backup strategies for persistent data

7. ADVANCED ARCHITECTURE AND DESIGN
```

<sub>Source: 300 aws questions; aws/250awsinterview; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; aws/AWS-2</sub>

## 478. What is a VPC, and why is it important?

```text
A Virtual Private Cloud VPC is a logically isolated network within AWS that you
fully control. Importance:
- Network Isolation: Resources are isolated from other customersʼ resources
- Customization: Define your own IP address range, subnets, route tables, and
gateways
- Security: Implement security groups, network ACLs, and VPC endpoints
- Hybrid Connectivity: Connect to on-premises networks via VPN or AWS Direct
Connect

AWS Interview Q&A For Top MNCs                                                     4

- Multi-tier Architecture: Deploy public and private subnets for different
application layers
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 479. What is an Amazon Machine Image (AMI)?

```text
An AMI is a pre-configured template containing all the necessary information to
launch an EC2 instance. It includes:

AWS Interview Q&A For Top MNCs                                                      3

 Operating system Linux, Windows, macOS
 Pre-installed applications and software
 Root volume configuration
 Block device mappings for additional storage
 Launch permissions (who can use it)

AMIs can be public (available to all), shared with specific accounts, or private
(personal use). You can create custom AMIs from existing instances to
standardize deployments across your organization.
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 480. What is Amazon EKS?

```text
EKS Elastic Kubernetes Service) is managed Kubernetes.

Benefits:
 Managed Kubernetes control plane
 VPC networking
 IAM integration
 AWS resource compatibility

AWS Interview Q&A For Top MNCs                                        44

 Automatic patching
 High availability

vs. ECS
 ECS AWS-native, simpler, less learning curve
 EKS Kubernetes, portable, larger ecosystem

Use Cases:
 Kubernetes migration from on-premises
 Multi-cloud strategy Kubernetes on multiple clouds)
 Advanced container orchestration needs
 Team familiar with Kubernetes
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 481. What is AWS CodeDeploy?

```text
CodeDeploy automates application deployment.

Deployment Options:
 In-place deployment (replace on existing instances)
 Blue/Green deployment (maintain parallel environments)

Supported Targets:
 EC2 instances
 On-premises servers
 Lambda
 ECS (via CodePipeline)

Deployment Strategies:
 OneAtATime
 HalfAtATime
 AllAtOnce
 Custom percentage

AWS Interview Q&A For Top MNCs                            56

Repost and Follow

Nensi Ravaliya

for more content

Want to build your
career in cloud?
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 482. Explain the difference between an AWS Region and an

```text
Availability Zone.

An AWS Region is a separate geographical area containing multiple data centers.
There are currently 33 AWS regions worldwide. An Availability Zone AZ is a
distinct data center within a region with independent power, cooling, and
networking. Each region has multiple AZs (typically 34. AZs are isolated from
each other to prevent correlated failures, while being connected via low-latency,
high-bandwidth networks. This architecture ensures high availability and fault
tolerance.
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 483. What is AWS, and what are its primary services?

```text
AWS Amazon Web Services) is a comprehensive cloud computing platform
provided by Amazon. It offers over 200 services including computing power,
storage, databases, networking, security, analytics, and machine learning. The
primary services include EC2 (compute), S3 (storage), RDS (relational databases),

AWS Interview Q&A For Top MNCs                                                     1

and VPC (networking). AWS operates on a pay-as-you-go model, eliminating
upfront infrastructure costs.
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 484. What is AWS Amplify?

```text
Amplify accelerates web and mobile app development.

Features:
 Frontend hosting
 Backend API creation
 Database/storage
 Authentication
 Real-time data sync
 CI/CD deployment

Components:
 Amplify CLI Development
 Amplify Console: Hosting and CI/CD
 Amplify Libraries: Frontend integration
 Amplify Studio: Visual development

Use Cases:
 Full-stack web application development
 Mobile app backend
 Rapid prototyping
 Increasing development velocity

9. CONTAINER ORCHESTRATION
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 485. Design a system to handle a sudden spike in traffic.

```text
Immediate 05 minutes):
1. Auto Scaling Group increases instances based on CloudWatch metrics
2. ALB distributes traffic across instances
3. ElastiCache becomes active for frequently accessed data
4. CloudFront caches static content at edge

AWS Interview Q&A For Top MNCs                                         48

Short-term 530 minutes):
5. Monitor CloudWatch metrics
6. Add read replicas to RDS if database under load
7. Scale up application servers (vertical if needed)
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 486. What are the three types of cloud computing models, and provide examples of AWS services for each?

```text
The three cloud computing models are:
- IaaS Infrastructure as a Service): Provides virtualized computing resources
over the internet. AWS Examples: EC2, VPC, AWS Direct Connect.
- PaaS Platform as a Service): Provides a platform to develop, run, and manage
applications. AWS Examples: Elastic Beanstalk, AWS AppSync, AWS Amplify.
- SaaS Software as a Service): Provides fully managed software applications.
AWS Examples: Amazon Chime, Amazon WorkMail, Amazon Connect.
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 487. Review cost implications

```text
Architecture Components:
 Route 53 with latency-based routing
 CloudFront for static content
 ALB for request distribution
 EC2 with ASG (min 2, max 20 instances)
 RDS with read replicas
 ElastiCache for caching
 S3 for static assets
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 488. RDS Proxy Solution

```text
 Connection pooling between application and database
 Transparent to application
 Reduces database load
 Improves connection efficiency
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 489. Estimate usage volumes

```text
AWS Interview Q&A For Top MNCs            54
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 490. Factor in growth

```text
14. DEVOPS AND INFRASTRUCTURE AS CODE
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 491. What’s the difference between instance store and EBS?

```text
Issue
I’m not sure whether to store the data associated with my Amazon EC2 instance in instance
store or in an attached Amazon Elastic Block Store (Amazon EBS) volume. Which option is
best for me?
Resolution
Some Amazon EC2 instance types come with a form of directly attached, block-device storage
known as the instance store. The instance store is ideal for temporary storage, because the
data stored in instance store volumes is not persistent through instance stops, terminations, or
hardware failures. You can find more detailed information about the instance store
at Amazon EC2 Instance Store.
For data you want to retain longer-term, or if you need to encrypt the data, we recommend
using EBS volumes instead. EBS volumes preserve their data through instance stops and
terminations, can be easily backed up with EBS snapshots, can be removed from instances
and reattached to another, and support full-volume encryption. For more detailed
information about EBS volumes, see Features of Amazon EBS.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 492. What is the Cloud Computing?

```text
Practice of using a network of the remote servers, hosted on the Internet to store, manage,
and process data,

Rather more than a local server or a personal computer is called Cloud Computing.

Companies offering the computing services are called “cloud providers” and typically charge
for cloud.

Computing services based on the usage, similar to how you are billed for water or electricity
at home.

E.g.: AWS, AZURE, IBM BLUEMIX, GOOGLE CLOUD

This cloud model is composed of the five essential characteristics, three service models and
four deployment models.

The primary reasons for the moving to the cloud are: –

       • It will never run out of the capacity, since it is a virtually infinite.
       • You can access your cloud-based on applications from anywhere, you just need a

           device which can Connect to the Internet.
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 493. What is merits of the Cloud Computing?

```text
• Totally free from Maintenance i.e., You do not have to maintain or administer any
    infrastructurefor the same.

• Lower Computing Cost.
• Improved Performance.
• Reduced Software Cost.
• Instant Software Updates.
• Unlimited Storage Capacity i.e., It will never run out of the capacity, since it is

    virtually infinite.
• Increased Data Reliability.
• Device Independence and the “always on! Anywhere and any of place” i.e., You can

    access your Cloud – based on applications from anywhere, you just need a device
    which can connect to the Internet.Cloud Computing is the fastest growing part
    of the network-based computing. It provides to tremendous.Benefits to customers
    of the all sizes: simple users, developers, enterprises and all types of organizations.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 494. What is the difference between Volume and Snapshot in the Amazon Web Services?

```text
In Amazon Web Services, a Volume is durables, block level storage can device that can be
attached to a singles EC2 instance. In plain words it is like an hard disk on which we can be
write or read from.A Snapshot is created by copying the data of volume to the another
location at a specific time. We can even replicate samen of Snapshot to multiple availability
zones. So, Snapshot is the single point in time view of a volume. We can create an Snapshot
only when we have a Volumes. Also, from a Snapshot we can create an Volumes. In AWS, we
have to pay for the storage that is used by Volume as well as the one used by a Snapshots.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 495. What are all the different Instance categories based on pricing and explain them briefly ?

```text
On-demand Instances: On-demand instances are the virtual servers that are provisioned by
AWS EC2 service at an hourly price basis.
Reserved Instances: Instances which are reserved for a time, 1 year or 3 years , is called
reserved Instances. Hourly prices are reduced significantly compared to on-demand
Instances with reservation.
Spot Instances: Spot Instances are the special instance category where you request the unused
resources of EC2 from the datacenter for steep discounts. Spot prices are fixed by AWS EC2
and you need to bid the spot price more than the pricing of AWS EC2.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 496. Your company wants to use AWS for their newly designed analytics platform. They have got around 20 TB of data In the on-premises. They

```text
want to construct an analytics platform in AWS with this 20 TB of data
for analysis. Once analysis is done they want to archive this data for best
backup and recovery. What are the services that best matches this use
case and say why ?

Redshift would be the proper analytics platform which AWS provides. For data storage S3 is
the ideal option and once data analytics is done, data must get moved to glacier for backup &
Archival system. To do this data migration from s3 to glacier wee need to setup a lifecycle
management policy in S3 to get moved to glacier.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 497. How will do upload a file greater than 100 megabytes in Amazon S3?

```text
Amazon S3 supports of storing objects or files up to 5 terabytes. To upload an file greater
than 100 megabytes, we have to use of Multipart upload utility from AWS. By using
Multipart upload we can upload an large file in multiple parts. Each part will be
independently to be uploaded. It doesn’t matter in what order to each part is uploaded. It
even to supports uploading these parts of parallel to decrease overall time. Once of all the
parts are uploaded, this utility makes a these as one single objects or file from which the parts
were do created.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 498. How does AWS Lambda to handle failure during event processing?

```text
In AWS Lambda we can run a function of synchronous or asynchronous modes. In
synchronous mode, if AWS Lambda function is fails, then it will just give on the exception to
the calling application. In asynchronous modes, if AWS Lambda function is fails then it will
retry to the same function at least 3 times. If AWS Lambda is running in response to an
event in the Amazon DynamoDB or Amazon Kinesis, then event will be retried till that
Lambda function succeeds or the data expires. In DynamoDB or Kinesis, AWS maintains
datas for at least 24 hours.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 499. What is the significance of an Elastic IP?

```text
The Public IP is associated with the instance until it is stopped or terminated Only. A
Public IP is not static. Every time your instance is stopped or terminated the associated
Public IP gets vanished and a new Public IP gets assigned with that instance. To over come
this issue a public IP can be replaced by an Elastic IP address, which stays with the instance
as long as the user doesn’t manually detach it. Similarly when if you are hosting multiple
websites on your EC2 server, in that case you may require more than one Elastic IP address.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 500. How do disable Password-Based Logins for the Root in Amazon EC2 Instance?

```text
Using a fixed for the root password for a public AMI is a security risk that can be quickly
become known. Even Relying on users to change the password after to the first login opens a
small window of the opportunity for potential abuses.

Following are the steps to disable password-based on remote logins for the root users.

1.Open the /etc/ssh/sshd config file with an text editor and locate to the following line:

#PermitRootLogin yes.

2.Change to the line to:

PermitRoot Login without-password.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 501. What are the different layers (Service Models) of cloud computing?

```text
Cloud computing consists of the 3 layers in the hierarchy and these are as follows:

       1. Infrastructure as a Service (IAAS) provides cloud infrastructure in terms of the
           hardware like memory, processor speed etc.

       2. Platform as a Service (PAAS) provides cloud applications platform for the
           developers.

       3. Software as a Service (SAAS) provides cloud applications which is used by the user
           directly without Installing anything on the system.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 502. A XYZ company is using AWS services for the past one month for its production servers. They have established a VPN connectivity from on-

```text
premises to AWS with a single IPSEC tunnel. During peak production
hours, servers are not reachable in the AWS Cloud due to network
problem. How would you mitigate this problem with minimal cost ?

Considering the cost factor, we should first consider increasing the number if IPSEC tunnels
that are used for the secure connectivity to AWS. If the problem persists even after increasing
the tunnels, consider the other options for better a network.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 503. What are the Storage of classes of Amazon?

```text
• Amazon S3
• Scalable Storage in Cloud
• Amazon EBS
• Block Storage for EC2
• AWS Elastic File System

• Managed File Storage for EC2
• Amazon Glacier
• Low-cost Achieve Storage in the
• cloud
• AWS Storage Gateway
• Hybrid Storage Integration
• Amazon Snowball
• Petabyte-Scale Data Transport
• AWS Snowball Edge
• Petabyte-scale Data to Transport with
• On-Demand Compute
• AWS Snowmobile
• Exabyte-scale Data to Transport
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 504. There is a production DB server running in a EC2 Linux instance which has a ext4 formatted EBS volumes/disks attached. The database is about to run out of storage space. How can you address this problem ?

```text
First, we need to increase the EBS volumes level to a consistent amount in the AWS
management console. Next step we should use resize2fs command to use the provisioned space
in the Operating system level because an increase in the EBS volumes doesn’t guarantee the
increase in the OS level. For this to happen we should consider increasing the provisioned
space in the operating system level.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 505. You have launched a Linux instance in AWS EC2. While configuring security group, you have selected SSH, HTTP, HTTPS protocol. Why do we need to select SSH?

```text
To verity that there is a rule that allows traffic from your computer to port 22
To verify that there is a rule that allows traffic from EC2 Instance to your computer
Allows web traffic from instance to your computer
Allows web traffic from your computer to EC2 instance
Ans: To verify that there is a rule that allows traffic from EC2 Instance to your computer
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 506. A user has Launched an EC2 instance which of the below mentioned statements is not true respect to instance addressing?

```text
The private IP addresses are not reachable from the internet
The user can communicate using the private IP across regions
The private IP address and pubic IP address for an instance are directly mapped to each
other using NAT
The private IP address for the instance is assigned using DHCP
Ans: The user can communicate using the private IP across regions
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 507. What is the difference between S3 and Glacier storage ?

```text
S3 is a simple storage service, which is used to store and retrieve data. We can store any
amount of data and any type of data. Data that we are storing here are referred as objects.
Whereas the Glacier storage is an archival store which is used to store infrequently accessed
data or cold data. Major use case of glacier is data archiving and backup.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 508. A user is identify that a huge data download is occurring on his instance he has already set the auto scaling policy to increase the instance

```text
count when the network Input Output increase beyond a threshold limits
how can the user ensure that this temporary event does not result in
scaling

The network I/O are not affecting during data download
The policy cannot be set on the network I/O
There is no way the can stop scaling as it already configured
Suspend scaling
Ans: Suspend scaling
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 509. what is CloudWatch and mention what can we do with it ?

```text
CloudWatch is native service used to monitor our resources and applications in the AWS
cloud. CloudWatch does this by collecting information in the form of logs, metrics and events
from the resources that we provisioned in the AWS environment. We can define alarms,
troubleshoot issues using logs to optimize our infrastructure using CloudWatch.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 510. A user is launching an instance under the free usage tier from the AMI with a snapshot size of 50 GB. How can the user launch the instance under the free usage tier?

```text
Launch a micro instance
Launch a micro instance, but in the EBS configuration modify the size of EBS to 50 GB.
Launch a micro instance, but do not store the data of more than 30 GB on the EBS storage.

It is not possible to have this instance under the free usage tier
Ans: It is not possible to have this instance under the free usage tier
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 511. Explain Regions and Available Zones in EC2?

```text
Amazon has hosted EC2 in various locations around the world. These locations are
called REGIONS. For example in Asia, Mumbai is one region and Singapore is another
region. Each region is composed of isolated locations which are known as AVAILABLE
ZONES. Region is independent. But the Available Zones are linked thru low-latency links.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 512. What is the difference between S3 availability & durability ?

```text
Availability and durability are closely related to each other, but they are not the same.
Availability refers to the uptime of the service i.e.., S3 storage system’s uptime and can able to
deliver the requests and data. Durability on the other hand, refers to the data that is stored
should not suffer from degradation and corruption.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 513. Can you explain the term SQS is pull based, not pushed base.

```text
It means that you have to actively poll the queue in order to receive a messages.
The messages are pushed into the queue by the producers but pulled out of the queue by the
consumers.You have to call the Receive Message action from the consumer in order to get the
messages, they are not pushed to you automatically when they arrive.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 514. What does “elastic” refer to in Elastic Compute Cloud(EC2)?

```text
Select all that apply.

Increasing and decreasing capacity as needed
Monitoring services on multiple devices
Operating on Mac, Windows and Linux
Paying only for running virtual machines
Stretching applications across virtual machines
Ans: 1. Increasing and decreasing capacity as needed & 4. Paying only for running virtual
machines
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 515. Difference between Stopping and Terminating the Instances?

```text
When you STOP an instance it is a normal shutdown. The corresponding EBS volume
attached to that instance remains attached and you can restart the instance later. When you
TERMINATE an instance it gets deleted and you cannot restart that instance again later.
And any EBS volume attached with that instance also deleted.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 516. Name the messaging service available in AWS and point out a use case of it ?

```text
Simple Notification Services is a complete messaging service to deliver the messages end to
end. It is shortly referred to as SNS. A real time use case would be a banking system where
SNS will be sending a real time message (Email, SMS etc.,) to the end users who debits his
account by withdrawing some amount of money.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 517. A company wants to migrate the on-premises servers to the AWS cloud platform. The company wants to estimate the cost of the machines

```text
that is going to get provisioned in the cloud. How would you proceed to
determine the cost ?

Perform a mapping of the on-premises server’s cores and RAM to the nearest machine types
in the AWS Cloud. Then use the online AWS pricing calculator to estimate the cost of the
machines in the AWS Cloud.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 518. Can you edit a Security Group (SG) rules when it is used by multiple EC2 instances?

```text
Will new rules apply to all previously running
EC2 instances?

A. No, you cannot edit a SG when used by a EC2 instance
B. Yes, you can edit. Immediately apply to all instances.
C. You can edit only the Outbound rules
D. Only Outbound rules apply to all EC2 instances
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 519. Your Relational database engine in AWS got crashes often when the traffic to your RDS instance is high. The Replica of the RDS instance is

```text
not promoted as master instance. What would you do to handle this
situation ??

Under these circumstances, we need to choose a bigger RDS instance type for handling the
huge amount of traffic. Creation of manual or automated snapshots is a must to recover from
the disaster cases.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 520. Which one is the valid scenario?

```text
Creating PEERING connection to a VPC in a Different Region
B. Creating PEERING connection between VPCs in Same Region
C. Attaching VOLUME in one subnet/zone with EC2 instance in another subnet/zone
D. Keeping your primary db and secondary db in the same zone
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 521. How do you safeguard your EC2 instances running in a VPC?

```text
Security Groups can be used to protect your EC2 instances in a VPC. We can configure
both INBOUND and OUTBOUND traffic in a Security Group which enables secured access
to your EC2 instances. Security Group automatically denies any unauthorized access to your
EC2 instances.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 522. What is autoscaling & mentions some of its benefits ?

```text
Autoscaling is a service that automatically scales EC2 instance capacity out and in based on
the criteria’s that we are going to set. Autoscaling benefits its use for dynamic workloads like
web spikes, retail shop flash sales, ticket booking system on the vacations etc.,
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 523. What is the use of Connection Draining?

```text
Connection Draining is a service under Elastic Load Balancing. It keeps monitoring the
healthiness of the instances. If any instance fails Connection Draining pulls all the traffic
from that particular failed instance and re-route the traffic to other healthy instances.
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 524. Which of the following statements are true with Route 53?

```text
Amazon Route 53 is a scalable and highly available Domain Name System (DNS)
B. Amazon Route 53 is fully compliant with IPv6 as well
C. Will automatically configure DNS settings for your domains
D. Route 53 provides low latency database service
The answers are: A,B and C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 525. You have a webserver running on an Amazon EC2 instances that is approaching 100% CPU utilization. Which option will reduce load on the Amazon EC2 instance and describe why ?

```text
We should create an Elastic load balancer with Autoscaling , and associate it with the EC2
instances. Layer 7 or Application layer Load balancers are used for this use case. ELB should
be used because ELB can balance the incoming load across the EC2 resources.
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 526. Can a AMI be shared?

```text
Yes. A developer can create an AMI and share it with other developers for their use. A
shared AMI is packed with the components you need and you can customize the same as per
your needs. As you are not an owner of a shared AMI there is a risk always involved.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 527. You need to quickly set up an email service because a client needs to start using it in the next hour. Amazon service seems to be the logical

```text
choice but there are several options available to set it up. Which of the
following options to set up AWS service would best meet the needs of the
client?

Amazon SES console
AWS Cloud Formation
SMTP interface
AWS Elastic Beanstalk
Ans: Amazon SES console
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 528. What are the significances of AWS CloudTrail?

```text
Takes care of Message Queuing Service
B. It enables governance, compliance, operational auditing and risk auditing of your AWS
account.
C. Used as a database service
D. It provides an event history of your AWS account activities
The answers are: B and D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 529. Which one is the highly secured design?

```text
Keeping both EC2 and Database instances in a public subnet
B. Keep EC2 in public subnet and Database in private subnet
C. Keep EC2 in public subnet and Database in a S3 bucket
D. Defining ANYWHERE in the DB security group INBOUND rule
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 530. Choose the valid scenarios regarding VPC?

```text
You can delete the Default VPC available in your region
B. VPC can span across multiple Availability Zones
C. Trying to launch an instance without having VPC in a region
D. Launching an instance onto a VPC created by you
The answers are: A,B and D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 531. How can I take an Snapshot of a RAID Array?

```text
Problem – Take an snapshot excludes data held in the cache by the applications and the OS.
This tends not to matter on a single volume, however using a multiple volumes in the RAID
Array, this can be a problem due to inter dependencies of arrays.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 532. How do you connect a VPC to your Office Datacenter?

```text
By keeping AWS VPC and Office Datacenter in same IP range
B. Establishing VPN connection between VPC and Datacenter
C. Establishing a dedicated hotlink between VPC and Datacenter
D. You cannot connect VPC and your Datacenter
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 533. What is the use of Route Table?

```text
Route Table is used to route the network pockets. Generally one route table would be
available in each subnet. Route table can have any no. of records or information, hence
attaching multiple subnets to a route table is also possible.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 534. Which one is a valid statement regarding EBS-Volumes?

```text
You can attach maximum of 5 volumes to an instance
B. You can attach multiple instances to one volume
C. You can attach multiple volumes to a single EC2 instance
D. You cannot attach a additional volume to an instance
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 535. How do Encryption is done in S3?

```text
• In Transit: SSL/TLS
• At Rest
• Server-Side in Encryption
• S3 Managed Keys – SSE-S3
• AWS Key Management Service, Managed of Keys – SSE-KMS
• 6.Server-Side Encryption with Customer Provided Keys – SSE-C
• Client-Side Encryptions
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 536. How do you ensure an EC2 instance is launched in a particular Available Zone?

```text
After selecting your AMI Template and Instance Type, in the third step while
configuring the instance you must select the SUBNET in which you wish to launch your
instance. It will be launched in the AZ associated with that SUBNET.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 537. You are enabled sticky session with ELB. What does it do with your instance?

```text
Routes all the requests to a single DNS
Binds the user session with a specific instance
Binds the user IP with a specific session
Provides a single ELB DNS for each IP address
Ans: Binds the user session with a specific instance
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 538. What are Lifecycle Hooks?

```text
Lifecycle Hooks are used in Auto Scaling. Lifecycle hooks enable you to perform custom
actions by pausing instances as an Auto Scaling group launches or terminates them. Each
Auto Scaling group can have multiple lifecycle hooks.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 539. What is the significance of a Default VPC?

```text
When you launch your instances in a Default VPC in a Region, you would be getting the
benefit of advanced Network Functionalities. You can also make use of Security Groups,
multiple IP addresses, and multiple Network interfaces.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 540. What is an Elastic IP?

```text
There is no such IP. Only public & private IPs are valid.
B. Used in Elastic Load Balancing
C. An Elastic IP address is a static IPv4 address
D. An Elastic IP address is for use in a specific region only
The answers are: C and D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 541. When you launch a standby Relational Database Service instance will it be available in the same Available Zone?

```text
Not advisable. Because the purpose of having standby RDS instance is to avoid an
infrastructure failure. So you have to keep your standby RDS service in a different
Availability Zone, which may have different infrastructure.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 542. What are the uses of Elastic Beanstalk?

```text
Quickly deploy and manage applications in the AWS Cloud
B. Supports Java, .NET, Node.js, PHP, Python applications
C. It is an Application Server from AWS
D. Use to deploy only Java-Beans applications
The answers are: A and B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 543. Which of the following statements are applicable to AWS Elastic File System(EFS)?

```text
EFS provides simple, scalable file storage for use with Amazon EC2
B. EFS with MS-Windows based EC2 instances is not supported
C. EFS supports the Network File System version 4 protocol
D. All of the above
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 544. What is the difference between Stack and Template in Cloud Formation ?

```text
Stack : Cloud-based applications usually require a group of related resources—
application servers, database servers, and so on—that must be created and managed
collectively. This collection of instances is called a stack
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 545. Select the correct statement from the below

```text
You can have multiple ACLs for a subnet
B. Security Group is not necessary for an EC2 instance
C. You can attach multiple Zones/Subnets to a Route Table
D. You can create S3 bucket using AWS AMI templates
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 546. Can objects in S3 be delivered by Amazon CloudFront?

```text
Yes, you can place any objects in S3 which CloudFront quickly delivers
B. CloudFront delivers only movie type objects
C. No, S3 cannot be integrated with CloudFront
D. Amazon VPC will deliver the objects
The answer is: A
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 547. We can create multiple server for same stack ?

```text
you can select one “instance type” e.g: t2.micro at a time but you can set more then one
“Webserver Capacity” which is “The initial number of Webserver instances“ means
automatically same kind of instances will launch.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 548. You have launched an instance in EC2-Classic and you want to make some change to the security group rule. How will these changes be effective?

```text
Security group rules cannot be changed
B) Changes are automatically applied to all instances that are associated with the security
group
C) Changes will be effective after rebooting the instance in that security group
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 549. The cloud infrastructure is shared by several organizations and supports specific group that has shared concerns. Government

```text
departments, universities, central banks etc. often find this type of cloud
useful. What kind of cloud deployment model is this?

A. Private Cloud
B. Hybrid Cloud
C. Community Cloud
D. Public Cloud
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 550. What is Application Load Balancing?

```text
It is a feature of Elastic Load Balancing
B. Use to distribute traffic to different Target Groups
C. It is a service generating Elastic IPs for AWS customers
D. It is a kind of Firewall
The answers are: A and B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 551. What is a Hypervisor?

```text
A Hypervisor is a kind of software that enables Virtualization. It combines physical
hardware resources into a platform which is delivered virtually to one or more users. XEN is
the Hypervisor for EC2.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 552. What is the feature of ClassicLink?

```text
ClassicLink allows instances in EC2 classic platform to communicate with instances in
VPC using Private IP address. EC2 classic platform instances cannot not be linked to more
than one VPC at a time.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 553. Which one is a valid statement regarding EBS-Snapshots?

```text
You can access Snapshots thru S3 APIs
B. You can store your Snapshots in a S3 BUCKET
C. Snapshots are available only thru EC2 instances
D. You can access your Snapshots thru VPC APIs
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 554. How to update AMI tools at the Boot Time?

```text
AWS is recommends that your AMIs downloads and upgrade to the Amazon EC2 AMI
creation tools during the startup. This ensures that a new AMIs based on your shared AMIs
have to the

latest AMI tools.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 555. Key Pair and its uses?

```text
You use Key Pair to login to your Instance in a secured way. You can create a key pair
using EC2 console. When your instances are spread across regions you need to create key
pair in each region.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 556. How can you automate resource provisioning in AWS ?

```text
We can use the native service tool called AWS Cloud Formation for automation. It is also a
good option to consider the third-party tools like Ansible, Chef, Puppet etc. to automate the
services.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 557. Any default stack is available in Cloud Formation ?

```text
You can not create default stack but you can choose the type of stack to create e.g :
A sample stack

A Linux-based chef 12 stack
A Windows-based Chef 12.2 stack
A Linux-based Chef 11.10 stack
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 558. You have configured ELB with three instances connected to that. If your instances are unhealthy or terminated, the traffic should be

```text
automatically replaced to another instance, what type of service can be
used to achieve this requirement?

Sticky session
Fault Tolerance
Connection drainage
Monitoring
Ans: Fault Tolerance
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 559. Brief about S3 service in AWS?

```text
S3, a Simple Storage Service from Amazon. You can move your files TO and FROM S3.
Its like a FTP storage. You can keep your SNAPSHOTS in S3. You can also ENCRYPT your
sensitive data in S3.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 560. How the EC2 instances inside a VPC directly access the internet?

```text
With the help of instance’s Public IP
B. By attaching a Elastic IP to that instance
C. Internet Gateway enables the access to the internet
D. With the help of Route Table
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 561. What are all the measures that you take to protect the data in S3 ?

```text
lists and pre-signed Encrypt the data using Server-Side Encryption or Client-Side
Encryption.
Enable MFA delete to protect data against accidental deletion.
Usage of access control URL’s.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 562. Can you connect your company’s datacenter to the Amazon Cloud network?

```text
Not possible
B. You can connect thru a Dedicated N/W line
C. By establishing a Virtual Private Network (VPN) between your datacenter and VPC
D. Connect with a hotline
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 563. What is an Availability Zone?

```text
A Container where all your S3 buckets are stored
B. Denotes an Entire Region
C. A location inside a Region which is protected from failures
D. Collection of Regions
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 564. List the components required to build Amazon VPC?

```text
Subnet, Internet Gateway, NAT Gateway, HW VPN Connection, Virtual Private
Gateway, Customer Gateway, Router, Peering Connection, VPC Endpoint for S3, Egress-
only Internet Gateway.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 565. What is the use of Lambda?

```text
Lambda is used for running server-less applications
B. It is a testing tool from AWS
C. It is a database service from AWS
D. It is an Anti Virus software from AWS
The answer is: A
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 566. How will you use S3 with your EC2 instances?

```text
Websites hosted on your EC2 instances can load their static contents directly from S3. It
provides highly scalable, reliable, fast, inexpensive data storage infrastructure.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 567. What is AWS Lambada?

```text
Lambda is an event-driven platform. It is a compute service that runs code in response
to events and automatically manages the compute resources required by that code.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 568. What you should do if you want to launch an EC2 instance with a pre-allocated private IP address?

```text
Launch it in a Subnet Group
B. Launch the instance from a Private AMI
C. Assign EIP address to that instance
D. Launch that instance in AWS VPC cloud
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 569. Difference between Amazon RDS, DynamoDB and Redshift?

```text
RDS is meant for structured data only. DynamoDB is meant for unstructured data
which is a NoSQL service. Redshift is a data warehouse product used for data analysis.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 570. Is AWS offering Reserved Instances facility for Multiple-Subnet deployments?

```text
Yes, available for all kind of instances
B. No, available only for Dedicated Tenancy
C. Offering only for LINUX based instances
D. None of the above
The answer is: A
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 571. Difference between Security Groups and ACLs in a VPC?

```text
A Security Group defines which traffic is allowed TO or FROM EC2 instance. Whereas
ACL, controls at the SUBNET level, scrutinize the traffic TO or FROM a Subnet.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 572. How will you classify the cloud, based on the services ?

```text
We can classify the cloud computing platform into three types based on the services.
Infrastructure As A Service.

Platform As A Service.
Software As A Service.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 573. What is the use of Amazon Transfer Acceleration Service?

```text
ATA service speeds up your data transfer with the use of optimized network paths. Also,
speed up your CDN up to 300% compared to normal data transfer speed
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 574. What is Elastic Computing ?

```text
Data will be replicate to different AZs
You can spin up and spin down VMs
Automatically VMs will be add and remove
Ans: You can spin up and spin down VMs
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 575. Name some cloud service providers for public & private cloud ?

```text
Public: Amazon web services, Microsoft Azure, Google Cloud, Oracle Cloud, Alibaba Cloud.
Private: Redhat-Openstack, Rackspace, VMware, IBM Private Cloud.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 576. What is the name of AWS CEO or Chief ?

```text
Jeff Bezos
Lisa Su
Denise Morrison
Ans: Jeff Bezos

Q53: EC2 officially launch in …..

Ans: 2006

Q54: S3 Launched officially lunched in …..

Ans: 2006
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 577. Can you edit a Route Table in VPC?

```text
Yes. You can always modify route rules to specify which subnets are routed to the
Internet gateway, the virtual private gateway, or other instances.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 578. Which of the following is a service of AWS Simple Storage

```text
Service(S3)? Select all that apply.

Database Indexing
File searching
Secure Hosting

Storage Scaling
Ans: 3. Secure Hosting & 4. Storage Scaling
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 579. Which of the below mentioned service is provided by Cloud watch?

```text
Monitor estimated AWS usage
Monitor EC2 log files
Monitor S3 storage
Monitor AWS calls using Cloud trail
Ans: Monitor estimated AWS usage
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 580. A data transport solution that accelerates moving terabytes to petabytes of data into and out of AWS using storage devices designed to

```text
be secure for physical transport. Name this solution.

A. Amazon EFS
B. Amazon S3
C. Amazon Glacier
D. Amazon Snowball
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 581. Can a EC2 instance inside your VPC connect with the EC2 instance belonging to other VPCs?

```text
Yes, Possible. Provided an Internet Gateway is configured in such a way that traffic
bounded for EC2 instances running in other VPCs.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 582. By Default, Instance-Backed and EBS-Backed root volumes delete

```text
all data. However, when using EBS-Backed storage, you can configure it
to save the data on the root volume.

True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 583. For Internet Gateways do you find any Bandwidth constraints?

```text
NO. Normally an IG is HORIZONTALLY SCALLED, Redundant and Highly
Available. It is not having nay Bandwidth constraints usually.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 584. Which of the following metrics cannot have a cloud watch alarm?

```text
EC2 instance status check failed
EC2 CPU utilization
RRS lost object
Auto scaling group CPU utilization
Ans: RRS lost object
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 585. PEM file is one time physical password…

```text
True
False
Ans: True

Q72: Windows user required PPK file to connect Linux instance hosted on
AWS.

True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 586. As an added layer of security for AWS management, which of the following should be you do ?

```text
Create multiple Admin accounts
Generate a new security key each time you log in
Create IAM users
Ans: Create IAM users
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 587. Which of the following might prevent your EC2 instance from appearing in the list of instances?

```text
EC2 is not selected
Correct region is not selected
AWS marketplace is not selected
Ans: Correct region is not selected
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 588. Where does the user specify the maximum number of instances with the auto scaling commands?

```text
Auto scaling Launch Config
Auto scaling group
Auto scaling policy
Auto scaling size
Ans: Auto scaling Launch Config
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 589. What will happen when you delete a PEERING CONNECTION in your side?

```text
The PEERING CONNECTION available in the other side would also get terminated.
There will no more traffic flow.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 590. Is this possible to connect your company datacenter to Amazon Cloud?

```text
Yes, you can very well do this by establishing a VPN connection between your
company’s network and Amazon VPC.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 591. DynamoDB _______________________. Which one of the following is true regarding DynamoDB?

```text
Manages Notification Service
B. Stores Metadata
C. Manages Queue Service
D. None of the above
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 592. Which service of Amazon AWS is used to host a static website?

```text
Amazon Simple Storage Service(S3)
B. Amazon CloudFront
C. Amazon Route53
D. Amazon CloudWatch
The answer is: A
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 593. What happens if my application to stops responding to requests in beanstalk?

```text
AWS Beanstalk applications have an system in place for avoiding to failures in the
underlying infrastructures.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 594. Which is virtual network interface that you can attach to an instance in a VPC?

```text
Elastic IP
AWS Elastic Interface
Elastic Network Interface
AWS Network ACL
Ans: Elastic Network Interface
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 595. Can you change the Private IP of an EC2 instance while it is running or stopped?

```text
A Private IP is STATIC. And it is attached with an instance throughout is lifetime and
cannot be changed.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 596. What is the name to the additional network interfaces that can be created and attached to any Amazon EC2 instance in your VPC?

```text
Elastic IP
Elastic Network Interface
AWS Elastic Interface
AWS Network ACL
Ans: Elastic Network Interface
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 597. Which are the types of AMI provided by AWS?

```text
EBS Backed
Instance Store backed

None its volume type and not AMI types
Both A and B
Ans: Both A and B
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 598. In a VPC how many EC2 instances can you use?

```text
Initially you are limited to launch 20 EC2 Instances at one time. Maximum VPC size is
65,536 instances.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 599. Regions, AZs and Edge Locations all terms are same…

```text
True
False
Ans: False

Q78: AWS every service is available at every regions….

True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 600. Can you increase micro to large of instance ?

```text
True
False
Ans: True

Q82: On-demand instances is based on a bid mechanism.

True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 601. Amazon S3 is storage for the Internet

```text
True
False
Ans: True

Q90: Temporary storage access speed is not guaranteed.

True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 602. Ephemeral storage is block-level storage ?

```text
True
False
Ans: True

Q93: Single object size is up to 5 TB in Amazon S3.

True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 603. Which service distribute the contents from Edge Locations to the end users to reduce the latency?

```text
Amazon CloudWatch
B. Amazon CloudTrail
C. Amazon CloudFront
D. Amazon PushData
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 604. Different types of Cloud Computing as per services?

```text
PAAS (Platform As A Service), IAAS (Infrastructure As A Service), SAAS (Software
As A Service)
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 605. After configuring ELB, you need to ensure that the user requests are always attached to a single instance. What setting can you use?

```text
Session cookie
Cross one load balancing
Connection drainage
Sticky session
Ans: Sticky session
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 606. Which of the following service provides the edge – storage or content delivery system that caches data at different locations?

```text
Amazon RDS
Simple DB
Amazon Cloud Front
Amazon associates web services
Ans: Amazon Cloud Front
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 607. Which AWS Service you would use to transfer objects from your data center, when you are using Amazon CloudFront?

```text
AWS CloudWatch
B. AWS SNS Service
C. AWS SMS Service
D. AWS Direct Connect
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 608. You have commissioned PRIVATE servers in your premises. You also distributed some of your workloads with the PUBLIC cloud. What type of architecture is this?

```text
Virtual Private Cloud
B. Community Cloud
C. Public Cloud
D. Hybrid Cloud
The answer is: D
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 609. _____________ is a fully managed in-memory data store service offered by Amazon Web Services (AWS)?

```text
Amazon Neptune
B. Amazon Redshift
C. Amazon ElastiCache
D. Amazon Aurora
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 610. In AWS which service is used to create Domain Name for their customers?

```text
Amazon CloudWatch
B. Amazon Route53
C. Amazon CloudDomain
D. Amazon VPC
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 611. Name the AWS DB Service which is Server-Less and NoSQL DB which delivers consistent single-digit millisecond latency at any scale?

```text
Amazon Redshift
B. Amazon Neptune
C. Amazon Aurora

D. Amazon DynamoDB
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 612. You want complex querying capabilities but don’t want data warehouse. Which database service you would choose?

```text
Amazon DynamoDB
B. Amazon Redshift
C. Amazon RDS
D. Amazon ElastiCache
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 613. Can you make use of default EBS Snapshots?

```text
You can use, provided if it is located in the same region where your VPC is presented.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 614. _____________ is a fully managed Data Warehouse service from AWS?

```text
Amazon Redshift
B. Amazon Neptune
C. Amazon Aurora
D. Amazon DynamoDB
The answer is: A
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 615. What are On-demand, RI and Spot instances ? Which instance is best on Production?

```text
On-demand
RI
Depends on Application or Website
Ans: Depends on Application or Website
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 616. Can you establish a peering connection to a VPC in a different REGION?

```text
Not possible. Peering Connection are available only between VPC in the same region.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 617. What are all the different connectivity options available for your VPC?

```text
Internet Gateway, Virtual Private Gateway, NAT, EndPoints, Peering Connections.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 618. Which AWS service exists only to redundantly cache data and images ?

```text
AWS Availability Zones
AWS Edge Locations
AWS Regions
Ans: AWS Edge Locations
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 619. You can add ________________ to your Auto Scaling group so that you can perform custom actions when instances launch or terminate.

```text
CloudWatch
B. CloudTrail
C. Load Balancer
D. Lifecycle Hooks
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 620. What is the maximum size of a S3 Bucket?

```text
3 Terabytes
B. 10 Terabytes
C. 5 Terabytes
D. 7 Terabytes
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 621. Can you connect your VPC with a VPC owned by another AWS account?

```text
Yes, Possible. Provided the owner of other VPCs accepts your connection.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 622. Amazon Glacier enables customers to offload the administrative

```text
burdens of operating and scaling storage to AWS.

True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 623. If you want to launch your instance on a single-tenancy platform, which option you would select against Instance Tenancy Attribute parameter?

```text
One to one
B. Sole Owner
C. Dedicated
D. Reserved
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 624. Which of the following main reason to terminate an unused EC2 instance ?

```text
Security Concerns
Additional fees
Data Loss
Ans: Additional fees
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 625. I have a REST API interface and uses secure HMAC-SHA1 authentication keys. I am also a data storage system. Who am I?

```text
SS3
B. Elastic Block Store
C. S3
D. Snapshots
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 626. I am a cloud web service used for hosting your application. Who am I?

```text
AWS Route 53
B. AWS VPC
C. AWS S3
D. AWS EC2
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 627. I am a structured data store. I support indexing and data queries to both EC2 and S3. Who am I?

```text
DynamoDB
B. SimpleDB
C. MySQL
D. Aurora
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 628. How many Elastic IPs can you create?

```text
5 VPC Elastic IP addresses per AWS account per region
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 629. EC2 Machine types define which of the following ?

```text
AWS Region
Core Count
User Location
Ans: Core Count
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 630. How can you monitor network traffic in your VPC?

```text
It is possible using Amazon VPC Flow-Logs feature.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 631. In S3 how many buckets can be created?

```text
By default 100 buckets can be created in a region.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 632. AWS Cloud Front has been configured to handle the customer requests to the web server launched in Linux machine. How many requests per second can Amazon Cloud Front handle?

```text
There is no such limit
Ans: There is no such limit
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 633. Data is rarely retrieved, and retrieval latency of several hours is

```text
acceptable in Glacier

True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 634. Hon an EC2 instance in a VPC establish the connection with the internet?

```text
Using either a Public IP or an Elastic IP.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 635. Which is default instance type

```text
On-demand
RI
Spot instance
Ans: On-demand
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 636. Which is default types options in AWS?

```text
On-demand
RI
Spot instance
Ans: On-demand
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 637. Which is most expensive options in instance ?

```text
On-demand
RI
Spot instance
Ans: On-demand
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 638. How many Buckets you can create in S3?

```text
150
B. 250
C. 500
D. 100
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 639. How many subnets you can have per VPC?

```text
100
B. 300
C. 250
D. 200
The answer is: D
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 640. Amazon Glacier is a great storage choice when low storage cost is

```text
paramount.

True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 641. Which is a main email platform that provides an easy, cost effective way for you to send compliance and receive a response using your own email address and domains?

```text
SES
SNS
SQS
SAS
Ans: SES
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 642. You cannot store unlimited data in Amazon Web Services…..

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 643. A hybrid setup is one in which part of your resources are AWS and the rest are with another cloud provider. True or False ?

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 644. Amazon S3 is not a object level of storage

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 645. You can switch from an Instance-Backed to an EBS-Backed root volume at any time. True or False ?

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 646. EBS is internet accessible

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 647. VPC does not enable hybrid cloud(site-to-site VPN)

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 648. Rapid provisioning allows you to very quickly spin up a new virtual machine with minimal effort. True or false ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 649. Is AMI template ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 650. EC2 Instances are Virtual Server in AWS

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 651. You can upload a custom configuration virtual image and sell it on the AWS Marketplace. True or false ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 652. Can We launch multiple instances with same AMI ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 653. You can purchase time on EC2 directly from other users and specify the price you want to pay. True or false ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 654. Premium support is Available in AWS for Developer, Business & Enterprise level ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 655. Can you add new Debit/Credit card in your AWS Account ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 656. RI can be sold on the AWS marketplace?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 657. Amazon S3 is internet accessible storage via HTTP /HTTPS

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 658. You can create unlimited bucket size in Amazon S3.

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 659. By default, Instance-Backed and EBS-Backed root volumes delete all data. However, when using EBS-Backed storage, you can configure it to save the data on the root volume. True or false ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 660. When using an EBS-Backed machine, you can override the terminate option and save the root volume. True or False ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 661. BS can be attached to any running instance that is in the same Availability Zone ?

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 662. EBS has persistent file system for EC2

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 663. EBS supports incremental snapshots

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 664. Glacier is basically for data archival

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 665. It is very cheap storage

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 666. Glacier has very, very slow retrieval times

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 667. VPC is Private, Isolated, Virtual Network

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 668. VPC would be logically isolated network in AWS cloud

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 669. VPC is also give control of network architecture

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 670. VPC is also going to enhanced security

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 671. VPC has ability to interwork with other organizations

```text
True
False
Ans: True
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 672. Mention some important features of S3 buckets ?

```text
Static web hosting
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 673. Which of the following is a means 12. Which service do you use if you for accessing human researchers would like to host real-time audio

```text
or consultants to help solve              and video conferencing application
     problems on a contractual or              on AWS, this service provides you
     temporary basis?                          with a secure and easy-to-use
                                               application?
A. Amazon Mechanical Turk
B. Amazon Elastic Mapreduce               A. Amazon Chime
C. Amazon DevPay                          B. Amazon WorkSpaces
D. Multi-Factor Authentication            C. Amazon MQ
                                          D. AMazon AppStream
9. This service is used to make it
     easy to deploy, manage, and scale    13. As your company's AWS Solutions
     containerized applications using          Architect, you are in charge of
     Kubernetes on AWS. Which of the           designing thousands of similar
     following is this AWS service?            individual jobs. Which of the
                                               following services best meets your
A. Amazon Elastic Container Service            requirement?
B. AWS Batch
C. AWS Elastic Beanstalk                  A. AWS EC2 Auto Scaling
D. Amazon Lightsail                       B. AWS Snowball
                                          C. AWS Fargate
10. This service lets you run code        D. AWS Batch
     without provisioning or managing
     servers. Select the correct service  14. You are a Machine Learning
     from the below options                    engineer and you are looking for
                                               a service that helps you build and
A. Amazon EC2 Auto Scaling                     train Machine Learning models in
B. AWS Lambda                                  AWS. Which among the following
C. AWS Batch                                   are we referring to?
D. Amazon Inspector
                                          A. Amazon SageMaker
11. As an AWS Developer, using this       B. AWS DeepLens
     pay-per-use service, you can         C. Amazon Comprehend
     send, store and receive messages     D. AWS Device Farm
     between software components.
     Which of the following is it?        15. Imagine that you are working for
                                               your company's IT team. You are
A. AWS Step Functions                          assigned to adjusting the capacity
B. Amazon MQ                                   of AWS resources based on the
C. Amazon Simple Queue Service                 incoming application and network
D. Amazon Simple Notification                  traffic. How would you do it?

     Service                              A. Amazon VPC
                                          B. AWS IAM
                                          C. Amazon Inspector
                                          D. Amazon Elastic Load Balancing

16. This cross-platform video game                                             Interview Guide
     development engine that supports
     PC, XBox, Playstation, iOS,            A. AWS CloudFormation
     and Android platforms allows           B. AWS Aurora
     developers to build and host their     C. AWS Auto Scaling
     games on Amazon's servers.             D. Amazon API Gateway

A. Amazon GameLift                          19. As a database administrator. you
B. AWS Greengrass                                will employ a service that is used
C. Amazon Lumberyard                             to set up and manage databases
D. Amazon Sumerian                               such as MySQL, MariaDB, and
                                                 PostgreSQL. Which service are we
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 674. You are the chief Cloud Architect at your company. How can you A. AWS CloudTrail

```text
automatically monitor and adjust       B. AWS Config
     computer resources to ensure           C. Amazon Chime
     maximum performance and                D. AWS Simple Notification Service
     efficiency of all scalable resources?

GET AHEAD IN YOUR
CLOUD CAREER

These AWS questions and answers are just some of the examples of what
you can come across while interviewing in the AWS domain. If you want to
learn AWS in detail, check out the AWS Solutions Architect Certification
Training Course. This course helps you achieve a thorough expertise in
AWS solutions, and will be a valuable resource when looking for that new,
rewarding career in the cloud!

                                    Interview Guide

INDIA                               USA
Simplilearn Solutions Pvt Ltd.      Simplilearn Americas, Inc.
# 53/1 C, Manoj Arcade, 24th Main,  201 Spear Street, Suite 1100,
Harlkunte                           San Francisco, CA 94105
2nd Sector, HSR Layout              United States
Bangalore: 560102                   Phone No: +1-844-532-7688
Call us at: 1800-212-7688
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 675. What are the tools and techniques that you can use in AWS to identify if you are paying more than you should be, and how to correct it?

```text
You can know that you are paying the correct amount for the resources that
     you are using by employing the following resources:
     Check the top services table - It is a dashboard in the cost management
     console that shows you the top five most used services. This will let you know
     how much money you are spending on the resources in question.
     Cost explorer - There are cost explorer services available which will help you
     to view and analyze your usage costs for the last 13 months. You can also get a
     cost forecast for the upcoming three months.
     AWS Budgets - This allows you to plan a budget for the services. Also, it allows
     you to check if the current plan meets your budget and the details of how you
     use the services.
     Cost allocation tags - This helps in identifying the resource that has cost more
     in a particular month. It lets you organize your resources and cost allocation
     tags to keep track of your AWS costs.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 676. What are the native AWS Security logging capabilities?

```text
Most of the AWS services have their own logging options. Also, some of them

     have an account level logging, like in AWS CloudTrail, AWS Config, and others.
     Let’s take a look at two services in specific:
     AWS CloudTrail - This is a service that provides a history of the AWS API
     calls for every account. It lets you perform security analysis, resource change
     tracking, and compliance auditing of your AWS environment as well. The best
     part about this service is that it lets you configure it to send notifications via
     AWS SNS when new logs are delivered.
     AWS Config - This helps you understand the configuration changes that
     happen in your environment. This service provides an AWS inventory that
     includes configuration history, configuration change notification, and
     relationships between AWS resources. It can also be configured to send
     notification via AWS SNS when new logs are delivered.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 677. What is the difference between template and modify them if EBS and Instance Store?

```text
necessary

A: EBS is a kind of permanent storage      Q: How do you auto delete old
     in which the data can be restored          snapshots?
     at a later point. When you save
     data in the EBS, it stays even after  A: Here’s the procedure for auto
     the lifetime of the EC2 instance.          deleting old snapshots:
     On the other hand, Instance
     Store is temporary storage that            As per procedure and best
     is physically attached to a host           practices, take snapshots of the
     machine. With an Instance Store,           EBS volumes on Amazon S3.
     you cannot detach one instance
     and attach it to another. Unlike in        Use AWS Ops Automator to
     EBS, data in an Instance Store is          automatically handle all the
     lost if any instance is stopped or         snapshots.
     terminated.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 678. What is the difference between A: Here’s how you accomplish this: stopping and terminating an EC2 instance?

```text
2. Go to the category SSH -> Auth
A: While you may think that both           3. Enable SSH agent forwarding to
     stopping and terminating are
     the same, there is a difference.           your instance
     When you stop an EC2 instance,
     it performs a normal shutdown         Q: What are Solaris and AIX
     on the instance and moves to a             operating systems? Are they
     stopped state. However, when you           available with AWS?
     terminate the instance, it is moved
     to a stopped state and the EBS        A: Solaris is an operating system
     volumes attached to it are deleted         that uses SPARC processor
     and can never be recovered.                architecture, which is not
                                                supported by public cloud
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 679. As a web developer, you are

```text
developing an app, targeted          6. Which service do you use if you
     especially for the mobile platform.       want to allocate various private
     Which of the following lets you           and public IP addresses in order to
     add user sign-up, sign-in, and            make them communicate with the
     access control to your web and            internet and other instances?
     mobile apps quickly and easily?
                                          A. Amazon Route 53
A. AWS Shield                             B. Amazon VPC
B. AWS Macie                              C. Amazon API Gateway
C. AWS Inspector                          D. Amazon CloudFront
D. Amazon Cognito
                                          7. This service provides you with
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 680. What are the policies that you can set for your users’ passwords?

```text
Here are some of the policies that you can set:

                                                                                                     Interview Guide

     You can set a minimum length of the password or you can ask the users to add
     at least one number or special characters in it.
     You can assign requirements of special character types including uppercase
     letters, lowercase letters, numbers, and non-alphanumeric characters.
     You can enforce automatic password expiration, prevent reuse of old
     passwords, and request for a password reset upon their next AWS sign in.
     You can have the AWS users contact an account administrator when the user
     has allowed the password to expire.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 681. How does AWS config work with AWS CloudTrail?

```text
AWS CloudTrail records user API activity on your account and allows you to
     access information about the activity. Using CloudTrail, you can get full details
     about API actions such as the identity of the caller, time of the call, request
     parameters, and response elements. On the other hand, AWS Config records
     point-in-time configuration details for your AWS resources as Configuration
     Items (CIs).

     You can use a CI to ascertain what your AWS resource looks like at any given
     point in time. Whereas, by using CloudTrail, you can easily answer who made
     an API call to modify the resource. You can also use Cloud Trail to detect if a
     security group was incorrectly configured.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS interview Guide; aws/Aws-5</sub>

## 682. How can you add an existing Q: How do you configure instance to a new Auto Scaling CloudWatch to recover an EC2 group? instance?

```text
Here’s how you can add an existing    A: Here’s how you can configure
instance to a new Auto Scaling             them:
group:                                     Create an Alarm using Amazon
                                           CloudWatch
Open EC2 console
                                           In the Alarm, go to Define Alarm ->
Select your instance under                 Actions tab
Instances
                                           Choose Recover this instance
Choose Actions -> Instance
Settings -> Attach to Auto Scaling
Group

Select a new Auto Scaling group

Attach this group to the Instance

Edit the Instance if needed

Once done, you can successfully
add the instance to a new Auto
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 683. How is AWS CloudFormation different from AWS Elastic Beanstalk?

```text
Here are some differences between AWS CloudFormation and AWS Elastic

     Beanstalk:
     AWS CloudFormation helps you provision and describe all of the infrastructure
     resources that are present in your cloud environment. On the other hand, AWS
     Elastic Beanstalk provides an environment that makes it easy to deploy and run
     applications in the cloud.
     AWS CloudFormation supports the infrastructure needs of various types of
     applications, like legacy applications and existing enterprise applications. On
     the other hand, AWS Elastic Beanstalk is combined with the developer tools to
     help you manage the lifecycle of your applications.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 684. How can you recover/login to an option EC2 instance for which you have lost the key?

```text
Q: What are the common types of
                                                AMI designs?
A: Follow the steps provided below
     to recover an EC2 instance if you     A: There are many types of AMIs, but
     have lost the key:                         some of the common AMIs are:
                                                Fully Baked AMI
1. Verify that the EC2Config service is         Just Enough Baked AMI (JeOS
     running                                    AMI)
                                                Hybrid AMI
2. Detach the root volume for the
     instance

3. Attach the volume to a temporary
     instance
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 685. What are the different types of virtualization in AWS and what are the differences between them?

```text
The three major types of virtualization in AWS are:
     Hardware Virtual Machine (HVM) - It is a fully virtualized hardware, where all
     the virtual machines act separate from each other. These virtual machines boot
     by executing a master boot record in the root block device of your image.
     Paravirtualization (PV) - Paravirtualization-GRUB is the bootloader which
     boots the PV AMIs. The PV-GRUB chain loads the kernel specified in the menu.
     Paravirtualization on HVM - PV on HVM actually helps operating systems take
     advantage in storage and network I/O available through the host.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 686. What are the different types of currently. EC2 instances based on their AIX is an operating system that costs?

```text
runs only on Power CPU and not
                                                on Intel, which means that you
A: The three types of EC2 instances             cannot create AIX instances in
     are:                                       EC2.
     On-demand instance - It is cheap
     for a short time but not when
     taken for the long term

     Spot instance - It is cheaper than
     the on-demand instance and can
     be bought through bidding.

     Reserved instance - If you are
     planning to use an instance for a
     year or more, then this is the right
     one for you.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 687. How can you automate EC2 Amazon EFS. Follow these steps: backup using EBS?

```text
1. Sign in to the AWS Management
A: Use the following steps in order to          Console
     automate EC2 backup using EBS:
                                           2. Click the launch EFS-to-EFS-
1. Get the list of instances and                restore button
     connect to AWS through API to list
     the Amazon EBS volumes that are       3. Use the region selector in the
     attached locally to the instance.          console navigation bar to select
                                                region
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 688. What are the consistency models in DynamoDB?

```text
There are two consistency models In DynamoDB. First, there is the Eventual
     Consistency Model, which actually maximizes your read throughput. However,
     it might not reflect the results of a recently completed write. Fortunately, all the
     copies of data usually reach consistency within a second. The second model
     is called the Strong Consistency Model. This model has a delay in writing the
     data, but it guarantees that you will always see the updated data every time
     you read it.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS interview Guide; aws/Aws-5</sub>

## 689. You are trying to provide a service in a particular region but you are not seeing the service in that region. Why is this happening and how do you fix it?

```text
Not all Amazon AWS services are available in all regions. When Amazon initially
     launches a new service, it doesn’t get immediately published in all the regions.
     They start small and then slowly expand to other regions. So, if you don’t see
     a specific service in your region, chances are the service hasn’t been published
     in your region yet. However, if you want to get the service that is not available,
     you can switch to the nearest region that provides the services.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 690. If you need to perform real-time to create and manage AWS users monitoring of AWS services and and use permissions to allow

```text
get actionable insights, which            and deny their access to AWS
     services would you use?                   resources. Which of the following
                                               services suits you best?
A. Amazon Firewall Manager
B. Amazon GuardDuty                       A. AWS IAM
C. Amazon CloudWatch                      B. AWS Firewall Manager
D. Amazon EBS                             C. AWS Shield
                                          D. Amazon API Gateway
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 691. How do you upgrade or downgrade a system with near zero downtime?

```text
You can upgrade or downgrade a system with near zero downtime using the

     following steps of migration:
     Open EC2 console
     Choose Operating System AMI
     Launch an instance with the new instance type
     Install all the updates
     Install applications
     Test the instance to see if it’s working
     If working, deploy the new instance and replace the older instance
     Once it’s deployed, you can upgrade or downgrade the system with near zero
     downtime.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 692. What is the difference between an IAM role and an IAM user?

```text
The two key differences between IAM role and IAM user are:

     An IAM role is an IAM entity that defines a set of permissions for making AWS
     service requests, while an IAM user has permanent long-term credentials and is
     used to directly interact with the AWS services.
     In the IAM role, trusted entities, like IAM users, applications, or an AWS
     service assume roles. Whereas the IAM user has full access to all the AWS IAM
     functionalities.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5; devops interview</sub>

## 693. What is a maintenance window in Amazon RDS? Will your DB instance be available during maintenance events?

```text
RDS maintenance window lets you decide when DB instance modifications,
     database engine version upgrades, and software patching have to occur. The
     automatic scheduling is done only for patches that are related to security and
     durability. By default, there is a 30-minute value assigned as the maintenance
     window and the DB instance will still be available during these events though
     you might observe a minimal effect on performance.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 694. Name and explain some security products and features available in VPC?

```text
Here is a selection of security products and features:

     Security groups - This acts as a firewall for the EC2 instances, controlling
     inbound and outbound traffic at the instance level.

     Network access control lists - It acts as a firewall for the subnets, controlling
     inbound and outbound traffic at the subnet level.

     Flow logs - These capture the inbound and outbound traffic from the network
     interfaces in your VPC.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 695. What are the steps involved in a CloudFormation Solution?

```text
Create or use an existing CloudFormation template using JSON or YAML
     format.
     Save the code in an S3 bucket, which serves as a repository for the code.
     Use AWS CloudFormation to call the bucket and create a stack on your
     template.
     CloudFormation reads the file and understands the services that are called,
     their order, the relationship between the services, and provisions the services
     one after the other.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 696. Which type of scaling would you recommend for RDS and why?

```text
There are two types of scaling - vertical scaling and horizontal scaling. Vertical
     scaling lets you vertically scale up your master database with the press of a
     button. A database can only be scaled vertically and there are 18 different
     instances in which you can resize the RDS. on the other hand, horizontal
     scaling are good for replicas. These are read-only replicas that can only be
     done through Amazon Aurora.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 697. You are a Machine Learning cost-efficient and resizable engineer who is on the lookout capacity while automating time-

```text
for a solution that will discover         consuming administration tasks
sensitive information that your
enterprise stores in AWS and then    A. Amazon Relational Database
use NLP to classify the data and          Service
provide business-related insights.
Which among the services would       B. Amazon Elasticache
you choose?                          C. Amazon VPC
                                     D. Amazon Glacie
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 698. You are the system administrator

```text
Amazon RDS                                  in your company, which is running
B. Amazon Neptune                              most of its infrastructure on AWS.
C. Amazon Snowball                             You are required to track your
D. Amazon DynamoDB                             users and keep tabs on how they
                                               are being authenticated. You wish
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 699. A part of your marketing work

```text
AWS Budgets                                   requires you to push messages
B. AWS Cost Explorer                             onto Google, Facebook, Windows
C. Amazon WorkMail                               and Apple through APIs or AWS
D. Amazon Connect                                Management Console. Which of
                                                 the following services do you use?
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 700. Define and explain the three basic types of cloud services and the AWS products that are built based on them?

```text
The three basic types of cloud services are:
     Computing
     Storage
     Networking
     Here are some of the AWS products that are built based on the three cloud
     service types:
     Computing - These include EC2, Elastic Beanstalk, Lambda, Auto-Scaling, and
     Lightsat.
     Storage - These include S3, Glacier, Elastic Block Storage, Elastic File System.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 701. How can you use AWS WAF in monitoring your AWS applications?

```text
AWS WAF, or AWS Web Application Firewall protects your web applications

     from web exploitations. It helps you control the traffic flow to your
     applications. With WAF, you can also create custom rules that block common
     attack patterns. It can be used for three cases: allow all requests, block all
     requests, and count all requests for a new policy.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 702. How can you monitor S3 cross region replication to ensure consistency without actually checking the bucket?

```text
Follow the flow diagram provided below to monitor S3 cross-region replication:

                                     Interview Guide

Amazon VPC

Q: VPC is not resolving the server through DNS. What might be the issue
     and how can you fix it?

A: To fix this problem, you need to enable the DNS hostname resolution, so that
     the problem resolves itself.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 703. If you would like to transfer huge amounts of data, which is the best option among Snowball, Snowball Edge, and Snowmobile?

```text
AWS Snowball is basically a data transport solution for moving high volumes
     of data into and out of a specified AWS region. On the other hand, AWS
     Snowball Edge adds additional computing functions apart from providing a
     data transport solution. Snowmobile is an exabyte-scale migration service that
     allows you to transfer data up to 100 PB.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 704. List the snapshots of each volume, and assign a retention period of 4. Verify if you have selected the

```text
the snapshot. Later on, create a           right template on the Select
     snapshot of each volume.                   Template page

3. Make sure to remove the snapshot        5. Assign a name to your solution
     if it is older than the retention          stack
     period.
                                           6. Review the parameters for the
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 705. What happens when one of the resources in a stack cannot be created successfully?

```text
If the resource in the stack cannot be created, then the CloudFormation
     automatically rolls back and terminates all the resources that were created
     in the CloudFormation template. This is a very useful feature when you
     accidentally exceed your limit of Elastic IP addresses or don’t have access to an
     EC2 AMI.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 706. What are the different uses of the various load balancers in AWS Elastic Load Balancing?

```text
Application Load Balancer - Used if you need flexible application management
     and TLS termination.
     Network Load Balancer - Used if you require extreme performance and static
     IPs for your applications.
     Classic Load Balancer - Used if your application is built within the EC2 Classic
     network
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 707. How does AWS IAM help your business?

```text
IAM enables to:

     Manage IAM users and their access - AWS IAM provides secure resource access
     to multiple users
     Manage access for federated users – AWS allows you to provide secure access
     to resources in your AWS account to your employees and applications without
     creating IAM roles
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 708. What are the managed policies in AWS IAM?

```text
There are two types of managed policies; one that is managed by you and one

     that is managed by AWS. They are IAM resources that express permissions
     using IAM policy language. You can create, edit, and manage them separately
     from the IAM users, groups, and roles to which they are attached.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 709. What is geo-targeting in CloudFront?

```text
Geo-Targeting is a concept where businesses can show personalized content

     to their audience based on their geographic location without changing the
     URL. This helps you create customized content for the audience of a specific
     geographical area, keeping their needs in the forefront.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 710. What is the relation between the Availability Zone and Region?

```text
AWS regions are separate geographical areas, like the US-West 1 (North

     California) and Asia South (Mumbai). On the other hand, availability zones are
     the areas that are present inside the regions. These are generally isolated zones
     that can replicate themselves whenever required.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 711. What is RTO and RPO in AWS?

```text
RTO or Recovery Time Objective is the maximum time your business or
organization is willing to wait for a recovery to complete in the wake of an
outage. On the other hand, RPO or Recovery Point Objective is the maximum
amount of data loss your company is willing to accept as measured in time.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 712. You are the Project Manager of referring to?

```text
your company's Cloud Architects
team. You are required to visualize,   A. Amazon Aurora
understand and manage your AWS         B. AWS RDS
costs and usage over time. Which       C. Amazon Elasticache
of the following services works        D. AWS Database Migration Service
best?
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 713. What is a DDoS attack and what services can minimize them?

```text
DDoS is a cyber-attack in which the perpetrator accesses a website and creates

     multiple sessions so that the other legitimate users cannot access the service.
     The native tools that can help you deny the DDoS attacks on your AWS
     services are:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 714. What services can be used to create a centralized logging solution?

```text
A The basic services that you can use are Amazon CloudWatch Logs, store them

     in Amazon S3, and then use Amazon Elastic Search to visualize them. You can
     use Amazon Kinesis Firehose to move the data from Amazon S3 to Amazon
     ElasticSearch.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 715. How do you set up SSH agent forwarding so that you do not have to copy the key every time

```text
you login?

                                      Interview Guide

Since both the operating systems      4. Modify the configuration file
have their limitations, they are not
currently available with AWS.         5. Restart the original instance
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 716. What are the different AWS IAM categories that you can control?

```text
Using AWS IAM, you can do the following:

     Create and manage IAM users
     Create and manage IAM groups
     Manage the security credentials of the users
     Create and manage policies to grant access to AWS services and resources
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 717. What type of query functionality does DynamoDB support?

```text
DynamoDB supports GET/PUT operations by using a user-defined primary key.
     It provides flexible querying by letting you query on non-primary key attributes
     using global secondary indexes and local secondary indexes.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 718. Can you give an example of an IAM policy and a policy summary?

```text
Here’s an example of an IAM policy to grant access to add, update, and delete

     objects from a specific folder

                                         Interview Guide

Here’s the example of a policy summary:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 719. How do you connect multiple sites to a VPC?

```text
If you have multiple VPN connections, you can provide secure communication

     between sites using the AWS VPN CloudHub. Here’s a diagram that will show
     you how to connect multiple sites to a VPC:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 720. Can AWS Config aggregate data across different AWS accounts?

```text
Yes, you can set up AWS Config to deliver configuration updates from different
     accounts to one S3 bucket, once the appropriate IAM policies are applied to
     the S3 bucket.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 721. What are the factors to consider while migrating to Amazon Web Services?

```text
Here are the factors to consider during AWS migration:
Operational Costs - These include the cost of infrastructure, ability to match
demand and supply, transparency, and others.
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 722. How do you set up a system to monitor website metrics in real-time in AWS?

```text
Amazon CloudWatch helps you to monitor application status of various AWS

     services and custom events. It helps you to monitor:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 723. Suppose you are a game designer A. AWS Firewall Manager and want to develop a game with B. AWS IAM

```text
single digit millisecond latency,    C. AWS Macie
which of the following database      D. AWS CloudHSM
services would you use?
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 724. What are the elements of an AWS CloudFormation template?

```text
AWS CloudFormation templates are YAML or JSON formatted text files that
are comprised of five basic elements, they are:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 725. Can you take a backup of EFS and delete Amazon EBS snapshots. like EBS, and if yes, how?

```text
Yes, you can use EFS-to-EFS
     backup solution to recover from
     unintended changes or deletion in
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 726. How do you allow a user to gain access to a certain bucket?

```text
You need to follow the four steps provided below to allow access. They are:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 727. Is there any other alternative tool to log into the cloud environment other than console?

```text
The that can help you log into the AWS resources are:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 728. What are some key differences between AWS S3 and EBS?

```text
Here are some differences between AWS S3 and EBS
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 729. How do you monitor Amazon VPC?

```text
You can monitor VPC by using:
```

<sub>Source: aws/AWS interview Guide; aws/Aws-5</sub>

## 730. How do you implement auto-scaling for an application?

```text
Auto Scaling Components:

1. Launch Template:

   - AMI specification
   - Instance type
   - Security groups
   - Key pair
   - User data scripts
   - Monitoring

2. Auto Scaling Group (ASG):

   - Minimum capacity (always running)
   - Maximum capacity (never exceed)

AWS Interview Q&A For Top MNCs                             37

   - Desired capacity (target)
   - Subnets (across AZs)
   - Load balancer attachment
   - Health check configuration

3. Scaling Policies:

Target Tracking:
- Maintain metric at target value
- Example: 70% CPU utilization
- Automatically adjusts scaling
- Simplest to configure
- Most popular approach

Step Scaling:
- Multiple thresholds with different actions
- Example: >80% CPU: +2, >90% CPU: +4
- More granular control
- Better for bursty traffic

Simple Scaling:
- Single threshold
- Single action
- Less flexible

4. Metrics:
- CPU utilization (default)
- Network metrics (in/out)
- Custom CloudWatch metrics
- Target group request count

5. Lifecycle Hooks:
- Delay actions before termination
- Run scripts (deregistration, cleanup)
- Connection draining

Example Configuration:

   Launch Template:
   - Ubuntu 20.04 AMI

AWS Interview Q&A For Top MNCs                38

   - t3.medium instance
   - Auto-scaling SG
   - User data: Install app

   ASG:
   - Min: 1, Max: 5, Desired: 2
   - Subnets: 2 AZs
   - Attach ALB
   - Health check: ALB (300s grace period)

   Scaling Policy:
   - Target tracking
   - Average CPU: 70%
   - Scale-up cooldown: 300s
   - Scale-down cooldown: 300s
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 731. How do you configure Route 53 for DNS management?

```text
Route 53 provides DNS and domain registration services.

Routing Policies:

Simple Routing:
- Single resource per name
- Default policy
- No special routing logic

Weighted Routing:
- Distribute traffic by percentage
- Example: 70% to version A, 30% to version B

AWS Interview Q&A For Top MNCs                                           22

- Useful for canary deployments
- Set weight values (0-255)

Latency-Based Routing:
- Route to resource with lowest latency
- Automatic based on source location
- Useful for global applications
- Requires health checks

Failover Routing (Active-Passive):
- Primary and secondary resources
- Route 53 monitors primary with health checks
- Automatic failover on primary failure
- Health check interval: 10 or 30 seconds

Geolocation Routing:
- Route based on geographic origin
- Country, continent, or state level
- Useful for content localization
- Compliance with data residency

Geoproximity Routing:
- Route based on geographic proximity plus bias
- More complex than geolocation
- Bias shifts traffic (positive or negative)

Multi-value Answer Routing:
- Multiple resources with health checks
- Random selection among healthy
- Similar to simple routing but with health checks

Health Checks:
- CloudWatch metrics
- Calculated health checks
- CloudWatch logs
- SNI for HTTPS health checks
- Automatic failover triggering

5. IAM AND SECURITY
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 732. Describe S3 storage classes and their use cases.

```text
S3 Standard:
- Default storage class

AWS Interview Q&A For Top MNCs                                                   13

- Frequent access, millisecond retrieval
- 99.99% availability
- Cost: Highest per GB
- Use: Active data, frequently accessed files

S3 Standard-IA (Infrequent Access):
- Infrequent access but rapid retrieval
- Minimum 30-day storage and 128KB object size
- 99.9% availability
- Lower storage cost, retrieval charges
- Use: Backup, disaster recovery

S3 One Zone-IA:
- Single AZ (lower durability)
- Infrequent access, rapid retrieval
- Lower cost than Standard-IA
- Use: Reproducible data, backup copies

S3 Intelligent-Tiering:
- Automatically moves objects between tiers
- Frequent → infrequent after 30 days
- Archive access: 90+ days
- Deep archive: 180+ days
- No retrieval charges
- Use: Unknown access patterns

S3 Glacier Instant Retrieval:
- Long-term archive (90+ days)
- Millisecond retrieval
- Use: Compliance, regulatory archives

S3 Glacier Flexible Retrieval:
- Long-term archive (90+ days)
- Retrieval: Minutes to hours (3 tiers)
- Lowest cost for archival
- Use: Long-term backup

S3 Glacier Deep Archive:
- Long-term archive (180+ days)
- Retrieval: 12 hours or more

AWS Interview Q&A For Top MNCs                  14

- Lowest storage cost
- Use: Regulatory compliance, rarely accessed data
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 733. What are Lambda cold starts and how do you minimize them?

```text
Cold Start: Delay when Lambda environment initializes before code execution.

Causes:
- Function not invoked for some time
- Auto-scaling new instances
- Large deployment package
- Heavy initialization code

Duration:
- Provisioned runtime: 1-10ms
- Interpreted languages (Node.js, Python): 100-300ms
- Java: 500-1000ms
- .NET: 300-500ms

Mitigation Strategies:

1. Provisioned Concurrency:
- Pre-warmed function instances
- Eliminates cold starts
- Higher cost
- Use for critical APIs

2. Reserved Concurrency:
- Reserved capacity
- Prevents throttling
- Doesn’t eliminate cold start
- Cost-effective than provisioned

3. Lambda Layers:
- Separate dependencies from code

AWS Interview Q&A For Top MNCs                                                40

- Reduces package size
- Faster download/initialization

4. Lightweight Runtimes:
- Node.js/Python: Faster cold start than Java
- Go: Compiled, very fast
- Custom runtime: Minimal overhead

5. Initialization Optimization:
- Move initialization outside handler
- Use connection pools
- Lazy-load libraries
- Avoid large data structures

6. Keep Functions Warm:
- Periodic invocations (CloudWatch Events)
- Scheduled trigger every 5 minutes
- Prevents auto-termination
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 734. What is a VPC and its core components?

```text
VPC (Virtual Private Cloud) is a logically isolated network within AWS.

Core Components:

Subnets:
- Segment of VPC IP address range
- Contained within single AZ
- Public (via internet gateway) or private

AWS Interview Q&A For Top MNCs                                           18

- CIDR block defines address range
- Reserved addresses: Network, gateway, broadcast, DNS

Internet Gateway (IGW):
- Enables internet connectivity for public subnets
- Allows resources to reach internet
- Allows inbound traffic from internet
- Attached to one VPC at a time

NAT Gateway:
- Network Address Translation for private subnets
- Enables outbound internet access
- Highly available, managed by AWS
- Requires Elastic IP address
- Placed in public subnet

Route Tables:
- Define traffic routing rules
- Associated with subnets
- Local routes created automatically
- Custom routes for internet/other resources
- Main route table for subnets without explicit association

Network ACLs:
- Stateless firewall at subnet level
- Allow and deny rules
- Processes top to bottom
- Default allows all traffic

Security Groups:
- Stateful firewall at instance level
- Allow rules only
- Per-instance or per-ENI configuration
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 735. How do you design a multi-tier VPC architecture?

```text
Typical Three-Tier Design:

Web Tier (Public Subnet):
- Application load balancer

AWS Interview Q&A For Top MNCs                               19

- Web servers with auto-scaling
- No direct database access
- Accessible from internet (port 80/443)
- Uses NAT Gateway for outbound access

Application Tier (Private Subnet):
- Application servers
- Cannot initiate outbound internet connections without NAT
- Security group allows traffic only from web tier
- Internal load balancer (optional)

Database Tier (Private Subnet):
- RDS Multi-AZ or Amazon Aurora
- No internet access
- Security group allows traffic only from app tier
- Backup to separate subnet/region

Additional Components:

Bastion Host (Jump Server):
- Public-facing EC2 for admin access
- SSH/RDP gateway to private instances
- Restricted security group (admin IPs only)

VPN Gateway:
- Connect to on-premises network
- Site-to-site VPN
- Managed failover

NAT Gateway Placement:
- One per AZ for high availability
- Placed in public subnet
- Associated Elastic IP for outbound traffic

VPC Endpoints:
- PrivateLink connections to AWS services
- No internet gateway required
- Lower latency, better security
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 736. What is MFA and how do you enable it in AWS?

```text
MFA (Multi-Factor Authentication) requires multiple verification factors.

MFA Factors:
1. Something you know (password/PIN)
2. Something you have (MFA device)
3. Something you are (biometric)

AWS MFA Support:

Virtual MFA Device:
- Google Authenticator, Authy, Microsoft Authenticator
- Time-based one-time passwords (TOTP)
- Free, convenient
- Supported per user

AWS Interview Q&A For Top MNCs                                                  26

U2F Security Key:
- Physical device (YubiKey, etc.)
- Highest security
- Works across multiple services
- Browser-based authentication

Hardware MFA Device:
- AWS-provided hardware tokens
- Long-term credentials
- Suitable for sensitive roles
- VPN and console access

Enabling MFA for Root Account:
1. Sign in as root user
2. Account settings → Security Credentials
3. MFA devices → Activate MFA
4. Choose device type
5. Scan QR code/enter serial
6. Enter consecutive codes to verify

Benefits:
- Additional security layer
- Protects against password compromise
- Required for sensitive operations (delete, modify)
- Compliance requirement (many organizations)
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 737. What is Amazon Aurora and how does it differ from RDS?

```text
Aurora is AWS’s next-generation managed relational database.

Differences:

AWS Interview Q&A For Top MNCs                                               31

Aspect                          RDS                          Aurora

Engine                          Multiple (MySQL, PostgreSQL, etc.) Aurora MySQL/PostgreSQL

Performance                     Standard                     3x MySQL, 3x PostgreSQL

Availability                    Multi-AZ failover            Auto-healing, 3-way replication

Scaling                         Vertical (resize instances)  Auto-scaling read replicas

Backup                          Snapshots                    Continuous incremental

Cost                            Lower per instance           Higher per node, efficient

Data Replication Single-master                               Shared storage

Aurora Key Features:
- Aurora Global Database: Cross-region read replicas
- Serverless Aurora: Auto-scaling based on demand
- Compatible with MySQL/PostgreSQL
- Automatic scaling up to 15 read replicas
- Intelligent routing
- Parallel query execution
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 738. What is IAM and what are its components?

```text
IAM (Identity and Access Management) securely controls access to AWS
services.

Components:

Users:
- Individual identities
- Long-term credentials (access keys, passwords)
- Not for services/applications
- Useful for: Developers, administrators, consultants

Groups:
- Collection of users
- Easier permission management
- Users inherit group permissions
- Useful for: Departments, teams

Roles:
- Assume-able identities
- Temporary security credentials
- Auto-rotated keys
- Trust policy defines who can assume
- Useful for: EC2 instances, Lambda, cross-account access

Policies:
- JSON documents defining permissions
- Attached to users, groups, or roles
- Allow and deny statements
- Resource-based or identity-based

Best Practices:
- Root account: Enable MFA, don’t use for daily work
- Users: One per person, unique credentials
- Groups: Organize by role/department
- Roles: Prefer for applications/services
- Least privilege: Minimum necessary permissions
- MFA: Enforce for sensitive operations

AWS Interview Q&A For Top MNCs                                        24
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 739. What is Elastic Load Balancing, and what are the different types?

```text
Elastic Load Balancing (ELB) distributes incoming traffic across multiple targets
for high availability and fault tolerance.

Application Load Balancer (ALB):
- Layer 7 (Application) routing
- Path-based routing (/images, /api)
- Host-based routing (domain routing)
- Hostname and header-based routing
- Best for: Microservices, REST APIs, web applications
- Supports: HTTP/HTTPS, WebSocket

Network Load Balancer (NLB):
- Layer 4 (Transport) ultra-high performance
- Millions of requests per second
- Extremely low latency (<100 microseconds)
- Support for static IPs and elastic IPs
- Best for: Gaming, IoT, non-HTTP protocols, extreme performance
- Supports: TCP, UDP, TLS

Gateway Load Balancer (GWLB):
- Layer 3 (Network) for third-party appliances
- Scales virtual appliances (firewalls, IDS/IPS)
- Best for: Deep packet inspection, network security
- Preserves source/destination IP

Classic Load Balancer (CLB):
- Legacy, Layer 4 and 7 support
- Connection pooling, sticky sessions
- Not recommended for new applications
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/AWS interview Q&A Asked in MNC</sub>

## 740. What are EBS volumes and their types?

```text
EBS (Elastic Block Store) provides persistent block-level storage for EC2
instances.

Volume Types:

General Purpose (gp3/gp2):
- Balanced performance/cost
- Up to 16,000 IOPS, 1,000 MB/s throughput (gp3)
- Use: Web servers, development, small databases

Provisioned IOPS (io1/io2):
- High-performance databases
- Up to 64,000 IOPS (io1) or 256,000 IOPS (io2)
- Highest cost, maximum durability (io2)
- Use: Databases, transaction-heavy workloads

Throughput Optimized (st1):
- High throughput sequential access
- Up to 500 MB/s
- Use: Hadoop, log processing, data warehouses

Cold HDD (sc1):
- Infrequent access, throughput
- Up to 250 MB/s
- Lowest cost
- Use: Cold storage, backups

Previous Generation (standard):
- Legacy, deprecated
- Not recommended for new deployments

AWS Interview Q&A For Top MNCs                                                      16

Configuration:
- Size: 1GB to 64TB
- IOPS: Provisioned or auto-scaled
- Encryption: Default or AWS managed
- Snapshots: Point-in-time backups
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; aws/AWS-2</sub>

## 741. How do you design a highly available application on AWS?

```text
Strategies for High Availability:

1. Multi-AZ Deployment:
- Distribute resources across at least 2 AZs
- Automatically handled: RDS Multi-AZ, Aurora, ALB
- Application-level: EC2 in ASG across AZs

2. Load Balancing:
- ALB/NLB distributes traffic
- Health checks detect unhealthy instances
- Automatic rerouting on failure

3. Auto Scaling:
- Maintain desired capacity
- Replace unhealthy instances
- Scale based on demand

4. Database Redundancy:
- RDS Multi-AZ (synchronous standby)

AWS Interview Q&A For Top MNCs                                35

- Read replicas for read scaling
- Aurora (3-way replication across AZs)

5. Data Backup:
- Automated snapshots
- Cross-region backup copies
- Point-in-time recovery

6. Monitoring & Alerts:
- CloudWatch metrics
- Custom alarms
- SNS notifications
- Automatic recovery triggers

Example Architecture:
- Application Load Balancer across 2 AZs
- EC2 instances in ASG across 2 AZs
- RDS Multi-AZ
- S3 with cross-region replication
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 742. What is Amazon DynamoDB and when should you use it?

```text
DynamoDB is a fully managed NoSQL database service.

Characteristics:
- Key-value and document store
- Millisecond latency
- Fully managed (no servers)
- Automatic scaling
- High availability (3-way replication)
- On-demand or provisioned billing

When to Use DynamoDB:
- High-concurrency reads/writes
- Predictable scaling needs
- Flexible schema
- Session data, real-time analytics
- IoT applications, gaming leaderboards
- Mobile backends

AWS Interview Q&A For Top MNCs                                                                32

When NOT to Use:
- Complex joins (use RDS)
- Complex queries (use RDS)
- Transactional integrity across tables (use RDS)
- SQL requirements

DynamoDB Consistency Models:

Eventual Consistency (Default):
- Lower latency
- Lower cost
- Data eventually consistent (within milliseconds)
- Suitable for most use cases

Strong Consistency:
- Always fresh data
- Higher latency/cost
- Use when: Immediate consistency required
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 743. How do you encrypt data in S3?

```text
Server-Side Encryption (SSE):

SSE-S3 (Default):
- AWS manages encryption keys
- 256-bit AES encryption
- No key management overhead

AWS Interview Q&A For Top MNCs                                            17

- Lowest cost
- Transparent to application

SSE-KMS:
- User manages keys via AWS KMS
- Allows key rotation
- Enables audit logging (CloudTrail)
- Slightly higher cost
- Use when: Key control required, compliance

SSE-C:
- Customer provides encryption key
- AWS stores encrypted data only
- Customer manages key lifecycle
- Use when: External key management required

Client-Side Encryption:
- Encrypt before uploading to S3
- Application responsible for encryption/decryption
- Maximum control
- Use when: End-to-end encryption required

Enabling Encryption:
1. Default encryption via bucket settings
2. Per-object encryption via request headers
3. Bucket policy enforcement
4. IAM policies restricting unencrypted uploads

4. NETWORKING AND VPC
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; aws/AWS-2</sub>

## 744. What is AWS CloudFormation?

```text
CloudFormation is Infrastructure as Code service for AWS resources.

Benefits:
- Declarative infrastructure definition
- Version control
- Repeatable deployments
- Stack rollback on failure
- Change sets preview changes
- Drift detection

Template Structure:

   { "AWSTemplateFormatVersion": "2010-09-09", "Description": "Web applicat
   ion template", "Parameters": { "InstanceType": { "Type": "String", "Def
   ault": "t3.micro" } }, "Resources": { "EC2Instance": { "Type": "AWS::EC
   2::Instance", "Properties": { "ImageId": "ami-12345678", "Instance
   Type": { "Ref": "InstanceType" } } } }, "Outputs": { "InstanceId": {
   "Value": { "Ref": "EC2Instance" } } }}

AWS Interview Q&A For Top MNCs                                               39

Stack Operations:
- Create: Deploy new resources
- Update: Modify existing resources
- Delete: Remove resources and stack
- Drift Detection: Compare actual vs. expected

8. SERVERLESS COMPUTING
```

<sub>Source: 300 aws questions; adavance interview questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops interview; quetions </sub>

## 745. What is Amazon EC2, and what are the key instance types?

```text
EC2 (Elastic Compute Cloud) provides scalable virtual servers. Key instance
types:

General Purpose (T, M families):
- Balanced compute, memory, and networking
- Use: Web servers, small databases, development environments
- Examples: t3.micro, m5.large

Compute Optimized (C family):
- High-performance processors
- Use: Batch processing, media transcoding, high-traffic APIs
- Examples: c5.xlarge, c5.2xlarge

Memory Optimized (R, X families):
- Large in-memory caches and databases
- Use: In-memory databases, real-time analytics, SAP workloads
- Examples: r5.xlarge, x1.32xlarge

Storage Optimized (I, H, D families):
- High sequential read/write access
- Use: NoSQL databases, data warehousing, Elasticsearch
- Examples: i3.2xlarge, h1.8xlarge

Accelerated Computing (P, G, F families):
- GPU, FPGA, TPU support
- Use: Machine learning, graphics rendering, video processing
- Examples: p3.2xlarge (GPU), f1.2xlarge (FPGA)
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 746. What are S3 lifecycle policies and how do you configure them?

```text
Lifecycle Policies automate object transitions and deletions to optimize storage
costs.

Transition Rules:
- Move objects to cheaper storage classes over time
- Example: Standard → Standard-IA after 30 days → Glacier after 90 days
- Objects must meet minimum storage period requirements

Expiration Rules:
- Delete objects after specified days
- Example: Delete incomplete multipart uploads after 7 days
- Example: Delete versions older than 90 days (with versioning)

Configuration Example (JSON):

{ "Rules": [ { "Id": "Archive Rule", "Status": "Enabled", "Prefix": "log

s/", "Transitions": [ {                         "Days": 30,  "StorageClass": "STANDAR

D_IA" }, {                          "Days": 90,       "StorageClass": "GLACIER" }

], "Expiration": { "Days": 365 } } ]}

Benefits:
- Automatic cost optimization
- Compliance with retention policies
- Reduced management overhead
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 747. What is Amazon ECS?

```text
ECS (Elastic Container Service) manages Docker containers at scale.

AWS Interview Q&A For Top MNCs                                             43

Components:
- Container Definition: Docker image, CPU, memory, port mappings
- Task Definition: Container blueprint (can run multiple containers)
- Service: Long-running task management with load balancing
- Cluster: Group of resources running tasks

Launch Types:

EC2 Launch Type:
- Manages EC2 instances
- Full control
- Cost-effective for continuous workloads
- More operational overhead

Fargate Launch Type:
- Serverless containers
- No EC2 management
- Pay per container
- Easier operations
- Good for: Variable workloads, startup environments

Task Placement Strategies:
- Spread (across instances)
- Binpack (minimize instances)
- Random

Deployment Strategies:
- Rolling update
- Blue/Green deployment
- Canary deployment
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 748. What is AWS WAF and how does it protect applications?

```text
AWS WAF (Web Application Firewall) protects web applications from common
web exploits.

How It Works:
- Monitors HTTP/HTTPS requests
- Applies rules to allow/block traffic
- Integrates with CloudFront, ALB, API Gateway
- Real-time metrics and logging

Rule Types:

Managed Rules:
- AWS-provided rule sets
- Common Vulnerabilities (OWASP top 10)
- No management overhead

Custom Rules:
- Define specific conditions
- IP addresses, headers, URIs, body content
- Rate limiting (DDoS protection)
- Geo-blocking

Protection Against:
- SQL Injection
- Cross-Site Scripting (XSS)
- DDoS attacks

AWS Interview Q&A For Top MNCs                                            29

- Malicious bots
- Brute force attacks

Configuration:
1. Create WAF ACL
2. Add rules (managed or custom)
3. Assign to CloudFront, ALB, or API Gateway
4. Monitor via CloudWatch
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 749. Explain the difference between EC2 and Lambda for a use case.

```text
Scenario: Video thumbnail generation on image upload

Lambda Approach:
- S3 upload triggers Lambda function
- Function generates thumbnail in /tmp
- Uploads result to S3
- No servers to manage
- Cost: ~$0.20 per 1 million requests (assuming 1GB-sec memory)
- Cold start latency: 1-3 seconds

EC2 Approach:
- EC2 instance listening for S3 events
- Processes thumbnails
- Minimum: $20/month (t3.micro)
- Scales via Auto Scaling Group
- Full control but operational overhead

Best for Lambda:
- Unpredictable, sporadic workloads
- Short-duration tasks (<15 minutes)

AWS Interview Q&A For Top MNCs                                   12

- Event-driven workflows
- Budget-sensitive, variable traffic

Best for EC2:
- Long-running processes
- Continuous workloads
- Need for full OS access
- Complex dependencies

3. STORAGE SERVICES (S3, EBS, EFS)
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 750. What is Amazon S3 and its key features?

```text
Amazon S3 (Simple Storage Service) is object storage for storing and retrieving
unlimited data.

Key Features:
- Scalability: Unlimited storage capacity
- Durability: 99.999999999% (11 nines)
- Availability: 99.99% (standard)
- Accessibility: HTTP/HTTPS from anywhere
- Versioning: Multiple object versions in same bucket
- Lifecycle policies: Automatic transition/deletion
- Server-side encryption: SSE-S3, SSE-KMS, SSE-C
- Static website hosting: Host static websites
- Event notifications: Trigger Lambda/SNS/SQS on uploads
- Cross-region replication: Replicate to other regions
- Transfer acceleration: CloudFront-backed uploads

Components:
- Bucket: Container (namespace is global)
- Key: Object identifier within bucket
- Object: Data + metadata
- Region: Geographic location for bucket
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 751. What is Amazon CloudWatch?

```text
CloudWatch monitors AWS resources and applications.

AWS Interview Q&A For Top MNCs                          45

Components:

Metrics:
- Time-series data from resources
- 1-minute to 1-hour granularity
- Custom metrics available
- 15 months retention

Logs:
- Application and system logs
- Centralized log storage
- Log groups and streams
- Retention policies
- CloudWatch Logs Insights (SQL-like queries)

Alarms:
- Threshold-based triggers
- Send notifications (SNS, EC2 action)
- Auto Scaling triggers
- State: OK, ALARM, INSUFFICIENT_DATA

Events (EventBridge):
- Real-time event processing
- Route to targets (Lambda, SNS, Kinesis)
- Schedule-based (cron)
- Resource-based (EC2 state change)

Dashboards:
- Visualize metrics
- Multiple metric types
- Real-time updates
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 752. Describe the AWS Global Infrastructure.

```text
The AWS Global Infrastructure consists of:

Regions: 33 geographic regions worldwide, each containing multiple AZs.
Regions are completely independent.

Availability Zones: Within each region, typically 3-4 AZs providing isolated data
centers with independent infrastructure.

Edge Locations: Over 500 edge locations and 15 regional caches used by
CloudFront (content delivery network) to serve content with low latency.

AWS Direct Connect Locations: Locations where you can establish dedicated
network connections between your on-premises infrastructure and AWS.

This global infrastructure enables customers to deploy applications closer to
users for lower latency, comply with data residency requirements, and design
highly available systems.
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 753. How do you estimate AWS costs?

```text
Cost Estimation Tools:
 1. AWS Simple Calculator:

AWS Interview Q&A For Top MNCs                          53

          Add services and configuration

          Instant cost estimates

          Scenario comparison

 2. AWS Pricing Calculator:

          More detailed estimates

          Save configurations

          Multiple scenarios

 3. Cost Explorer:

          Historical actual costs

          Forecasts based on usage

Cost Components by Service:

EC2:
- Instance type and size
- Running hours
- Data transfer
- Elastic IPs
- Load Balancer

S3:
- Storage amount
- Request volume
- Data transfer
- Cross-region replication

RDS:
- Instance type
- Running hours
- Storage
- I/O operations

Estimation Process:
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 754. What is AWS API Gateway?

```text
API Gateway manages REST and WebSocket APIs.

Features:
- RESTful and WebSocket APIs
- Request/response transformation
- Authorization (IAM, API keys, Cognito)
- Rate limiting and throttling
- CORS support
- Request validation
- Caching
- CloudWatch integration
- API versioning

Integration Types:
- Lambda (serverless)
- HTTP endpoint
- AWS service
- VPC link
- Mock (testing)

AWS Interview Q&A For Top MNCs                 41

Authorization Methods:
- AWS IAM
- API keys
- Cognito user pools
- Custom authorizers (Lambda)
- OIDC
- OAuth 2.0

Stages:
- dev, test, prod
- Independent configurations
- Stage variables

Example Use Case:

   Client → API Gateway (REST)
         ↓

      Lambda Function
         ↓
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 755. What is Amazon RDS and which database engines are supported?

```text
RDS (Relational Database Service) is a managed relational database service.

Supported Engines:
- MySQL
- PostgreSQL
- MariaDB
- Oracle Database
- Microsoft SQL Server
- Amazon Aurora (MySQL/PostgreSQL compatible)

Benefits:
- Automated backups (automated snapshots)
- Automatic failover (Multi-AZ)
- Software patching
- Hardware scaling
- Read replicas for read scaling
- Encryption at rest and in transit

Multi-AZ Deployment:
- Synchronous replication to standby
- Automatic failover (typically 1-2 minutes)
- Same database endpoint
- Higher availability, higher cost

Read Replicas:
- Asynchronous replication
- Read-heavy workload scaling
- Cross-region replicas possible
- Can be promoted to standalone DB
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 756. What is Amazon Redshift?

```text
Redshift is a data warehouse service for large-scale analytics.

Characteristics:
- Columnar storage (compressed)
- Massive parallel processing (MPP)
- Suitable for gigabytes to petabytes
- SQL-based queries
- Much faster than traditional warehouses
- Cost-effective for infrequent queries (Spectrum)

Architecture:
- Leader node (coordination)
- Compute nodes (data storage/processing)
- Distributed queries

Use Cases:
- Business intelligence
- Data analysis
- Historical data analysis
- Time-series data analysis

vs. Other Services:
- vs. RDS: Large-scale analytics vs. transactional
- vs. Athena: Persistent data warehouse vs. ad-hoc queries
- vs. Elasticsearch: BI vs. full-text search
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 757. What is the AWS Shared Responsibility Model?

```text
The Shared Responsibility Model divides security responsibilities between AWS
and the customer:

AWS Responsibilities (Security OF the Cloud):
- Physical infrastructure security
- Network infrastructure
- Virtualization layer
- Host operating systems
- Service components

Customer Responsibilities (Security IN the Cloud):
- Application data
- Access management (IAM policies)
- Operating system configuration
- Network and firewall configuration
- Client-side encryption
- Application security

The balance shifts based on service type: with IaaS (EC2), customers manage
more; with PaaS (Elastic Beanstalk), AWS manages more; with SaaS (Amazon
Chime), AWS manages almost everything.
```

<sub>Source: 100devopsinterview; 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 758. What is Amazon EFS and when should you use it?

```text
EFS (Elastic File System) is managed NFS file storage for EC2 instances.

Characteristics:
- Mountable across multiple EC2 instances
- Automatic scaling
- POSIX-compliant
- Performance modes: General (default), Max IO
- Throughput modes: Bursting (default), Provisioned

Benefits:
- Shared storage across instances
- Eliminates need for NAS appliances
- Highly available and durable
- Automatic backups available

vs. EBS:
- EBS: Single-instance block storage
- EFS: Multi-instance file storage

Use Cases:
- Shared application data
- Collaborative environments
- Content management systems
- Machine learning training data
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 759. What are indexes in DynamoDB?

```text
Indexes enable querying on non-key attributes.

Local Secondary Indexes (LSI):
- Same partition key as table
- Different sort key
- Maximum 10GB per partition key value
- Strong consistency option
- Created at table creation only

Global Secondary Indexes (GSI):
- Any partition and sort key
- No size limits per partition
- Eventually consistent only
- Can be added/removed anytime
- Separate throughput provisioning

Use Cases:
- Query by different attributes
- Different sort orders

AWS Interview Q&A For Top MNCs                      33

- Performance optimization
- Access patterns
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 760. What is AWS CodePipeline?

```text
CodePipeline automates application release processes.

Stages:

Source:
- Code repository (CodeCommit, GitHub, S3)
- Triggers on code changes
- Branch-based workflows

Build:
- CodeBuild compiles and tests code
- Docker image creation
- Security scanning

Deploy:
- CodeDeploy to EC2/on-premises
- CloudFormation for infrastructure
- Elastic Beanstalk for applications
- ECS/EKS for containers

Stages Can Include:
- Manual approval
- Lambda functions
- Third-party integrations
- Notifications
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 761. Identify Bottleneck:

```text
- CPU utilization (high query overhead)
- Memory (insufficient buffer pool)
- Disk I/O (slow reads/writes)
- Network (insufficient bandwidth)
- Connections (connection pool exhaustion)

Tools:
- CloudWatch metrics: CPU, Memory, Storage, Connections
- RDS Performance Insights
- Enhanced Monitoring
- Query execution plans
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 762. Cost Optimization: Minimizes unnecessary expenses while maximizing

```text
business value. Involves resource optimization, reserved capacity, and waste
elimination.
```

<sub>Source: aws/AWS interview Q&A Asked in MNC</sub>

## 763. While connecting to your instance what are the possible connection issues one might face?

```text
The possible connection errors one might encounter while connecting instances are

        Connection timed out
        User key not recognized by the server
        Host key not found, permission denied
        Unprotected private key file
        Server refused our key or No supported authentication method available
        Error using MindTerm on Safari Browser
        Error using Mac OS X RDP Client

Refer our AWS Tutorials for an extra edge in your interview.

Guru99 Provides FREE ONLINE TUTORIAL on Various courses like

Java          MIS     MongoDB  BigData                        Cassandra

Web Services  SQLite  JSP      Informatica                    Accounting

SAP Training  Python  Excel    ASP Net                        HBase

    Project     Test Management Business Analyst Ethical Hacking  PMP
Management

Live Project    SoapUI         Photoshop  Manual Testing Mobile Testing

Data Warehouse  R Tutorial     Tableau    DevOps                  AWS

Jenkins         Agile Testing  RPA        JUnit                     Software
                                                                  Engineering

Selenium        CCNA           AngularJS  NodeJS                  PLSQL
```

<sub>Source: aws/AWS Interview Questions & Answers; aws/top-15-aws-interview-questions</sub>

## 764. Mention what are the key components of AWS?

```text
The key components of AWS are

        Route 53: A DNS web service
        Simple E-mail Service: It allows sending e-mail using RESTFUL API call or via regular SMTP
        Identity and Access Management: It provides enhanced security and identity management
        for your AWS account
        Simple Storage Device or (S3): It is a storage device and the most widely used AWS service
        Elastic Compute Cloud (EC2): It provides on-demand computing resources for hosting
        applications. It is very useful in case of unpredictable workloads
        Elastic Block Store (EBS): It provides persistent storage volumes that attach to EC2 to allow
        you to persist data past the lifespan of a single EC2
        CloudWatch: To monitor AWS resources, It allows administrators to view and collect key
        Also, one can set a notification alarm in case of trouble.
```

<sub>Source: aws/250awsinterview; aws/AWS-2; aws/top-15-aws-interview-questions</sub>

## 765. Mention what is the diﬀerence between Amazon S3 and EC2?

```text
The diﬀerence between EC2 and Amazon S3 is that

EC2                                   S3

• It is a cloud web service used for  • It is a data storage system
hosting your application              where any amount of data can be
                                      stored

• It is like a huge computer          • It has a REST interface and
machine which can run either          uses secure HMAC-SHA1
Linux or Windows and can handle       authentication keys
application like PHP, Python,
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 766. Explain can you vertically scale an Amazon instance? How?

```text
Yes, you can vertically scale on Amazon instance. For that

        Spin up a new larger instance than the one you are currently running
        Pause that instance and detach the root webs volume from the server and discard
        Then stop your live instance and detach its root volume
        Note the unique device ID and attach that root volume to your new server
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 767. Mention what is the relation between an instance and AMI?

```text
From a single AMI, you can launch multiple types of instances. An instance type deﬁnes the hardware
of the host computer used for your instance. Each instance type provides diﬀerent compute and
memory capabilities. Once you launch an instance, it looks like a traditional host, and we can interact
with it as we would with any computer.
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 768. Explain how the buﬀer is used in Amazon web services?

```text
The buﬀer is used to make the system more robust to manage traﬃc or load by synchronizing
diﬀerent component. Usually, components receive and process the requests in an unbalanced way,
With the help of buﬀer, the components will be balanced and will work at the same speed to provide
faster services.
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 769. What does an AMI include?

```text
An AMI includes the following things

        A template for the root volume for the instance
        Launch permissions decide which AWS accounts can avail the AMI to launch instances
        A block device mapping that determines the volumes to attach to the instance when it is
        launched
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 770. Explain what is T2 instances?

```text
T2 instances are designed to provide moderate baseline performance and the capability to burst to
higher performance as required by workload.
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 771. How many buckets can you create in AWS by default?

```text
By default, you can create upto 100 buckets in each of your AWS accounts.
```

<sub>Source: aws/top-15-aws-interview-questions</sub>

## 772. If no alarms trigger, shift remaining 90% to green

```text
5. Old blue tasks remain running for the termination wait time (default 1 hour) for instant

          rollback

a Key Takeaways — AWS DevOps
 rm • CodePipeline orchestrates; CodeBuild builds; CodeDeploy deploys — understand each
   Ve component
 d • CDK synthesizes to CloudFormation, giving you programmatic power with
   in CloudFormation safety
 rv • ECS Blue/Green with CodeDeploy enables zero-downtime deployments with automatic
   A rollback
 by • Always use Secrets Manager for credentials — never environment variables in task
   Prepared definitions

CHAPTER 5: GITHUB ACTIONS

Introduction to GitHub Actions

GitHub Actions is GitHub's native CI/CD platform. Launched in 2019, it became dominant
extremely quickly because of its deep integration with GitHub, massive community marketplace
of pre-built actions, and generous free tier. If your code is on GitHub, GitHub Actions is often the
simplest, most integrated choice.

a Q20. [Beginner] What is a GitHub Actions workflow, and explain its key
Verm components.

Answer:

ind A GitHub Actions workflow is an automated process defined in a YAML file stored
rv in .github/workflows/. It runs on GitHub-managed virtual machines (or your own self-hosted
by A runners) in response to events like code pushes, pull requests, or scheduled timers.

The five core components:

 red 1. Events (triggers) — what starts the workflow
 pa 2. Jobs — groups of steps that run on the same machine
 re 3. Steps — individual tasks within a job
 P 4. Actions — reusable units (from Marketplace or custom)

     5. Runners — the machines where jobs execute

Complete example — a full CI/CD workflow:

          # .github/workflows/ci-cd.yml           Page 15P5aogfe271545 of 274
          name: CI/CD Pipeline
          # EVENTS: This workflow triggers on...
          on:

             push:
                branches: [main, develop]

pull_request:

branches: [main]

schedule:

- cron: '0 2 * * *' # Nightly at 2 AM UTC

# Environment variables available to all jobs

env:

PYTHON_VERSION: '3.11'

ECR_REPOSITORY: my-app

jobs:

# JOB 1: Run tests

test:

name: Run Tests

a # RUNNER: GitHub-hosted Ubuntu runner
m runs-on: ubuntu-latest
er # Run tests against multiple Python versions
V strategy:
 d matrix:

  in python-version: ['3.10', '3.11', '3.12']
v steps:
 Ar # STEP 1: Check out the repository
 y - name: Checkout code

  b uses: actions/checkout@v4
 d # STEP 2: Set up Python (using a Marketplace Action)
 re - name: Set up Python ${{ matrix.python-version }}
  a uses: actions/setup-python@v5
  p with:

   Pre python-version: ${{ matrix.python-version }}

         cache: 'pip' # Cache pip dependencies

       # STEP 3: Install dependencies

       - name: Install dependencies

       run: |

       python -m pip install --upgrade pip

       pip install -r requirements.txt

       pip install pytest pytest-cov flake8

       # STEP 4: Lint

       - name: Lint with flake8

       run: flake8 src/ --max-line-length=120

                    # STEP 5: Run tests with coverage    Page 15P6aogfe271546 of 274

- name: Run tests

run: pytest tests/ --cov=src --cov-report=xml --cov-fail-under=80

# STEP 6: Upload coverage report

- name: Upload coverage to Codecov

uses: codecov/codecov-action@v4

with:

        token: ${{ secrets.CODECOV_TOKEN }}

# JOB 2: Build and push Docker image (only on main branch)

build:

name: Build Docker Image

runs-on: ubuntu-latest

needs: test # Wait for test job to pass

a if: github.ref == 'refs/heads/main'
m outputs:
 er image-tag: ${{ steps.meta.outputs.tags }}
V steps:
 d - name: Checkout code

  in uses: actions/checkout@v4
 v - name: Configure AWS credentials
  Ar uses: aws-actions/configure-aws-credentials@v4
  y with:

   b aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
   d aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
   re aws-region: ap-south-1
 a - name: Login to Amazon ECR
  p id: login-ecr
  Pre uses: aws-actions/amazon-ecr-login@v2

   - name: Extract metadata (tags, labels) for Docker

id: meta

uses: docker/metadata-action@v5

with:

        images: ${{ steps.login-ecr.outputs.registry }}/${{

env.ECR_REPOSITORY }}

        tags: |

        type=sha,prefix=sha-

        type=ref,event=branch

        type=semver,pattern={{version}}

                    - name: Build and push Docker image      Page 15P7aogfe271547 of 274

             uses: docker/build-push-action@v5
             with:

                context: .
                push: true
                tags: ${{ steps.meta.outputs.tags }}
                cache-from: type=gha
                cache-to: type=gha,mode=max
   # JOB 3: Deploy to staging
   deploy-staging:
      name: Deploy to Staging
      runs-on: ubuntu-latest
      needs: build

  a environment: staging
  m steps:
   er - name: Deploy to ECS Staging

    V uses: aws-actions/amazon-ecs-deploy-task-definition@v1
    d with:
     in task-definition: task-definition-staging.json
     v service: my-app-staging
     Ar cluster: staging-cluster
     by wait-for-service-stability: true
d Explaining key syntax:
 are • needs: test — job dependency; build only runs if test succeeds
 ep • ${{ secrets.AWS_ACCESS_KEY_ID }} — accessing encrypted secrets stored in GitHub
   Pr Settings

     • ${{ matrix.python-version }} — accessing matrix variables for parallel test runs
     • uses: actions/checkout@v4 — using a community action from the Marketplace
     • outputs: — passing data between jobs

Q21. [Intermediate] How do you secure secrets and manage environments

in GitHub Actions?

Answer:

GitHub Actions has a layered secrets management system. Understanding the difference between
repository secrets, environment secrets, and organization secrets is important for enterprise
setups.

Levels of secrets:

Organization Secrets      → Available to all repos in the organization
Repository Secrets        → Available to all workflows in one repo
Environment Secrets       → Available only to jobs targeting a specific
environment

Setting up environment protection rules (critical for production):          a
Verm In GitHub: Settings → Environments → New environment → production
     • Required reviewers: at least 2 senior engineers

 d • Wait timer: 5 minutes (gives time to cancel if something looks wrong)
 vin • Deployment branches: main only
by Ar Using environment secrets in a workflow:
jobs:

 ed deploy-production:
  ar runs-on: ubuntu-latest
  p environment: production # Triggers protection rules
  re steps:
   P - name: Deploy

env:

DATABASE_URL: ${{ secrets.DATABASE_URL }} # Environment secret

API_KEY: ${{ secrets.API_KEY }}  # Environment secret

run: ./deploy.sh

Using OIDC for AWS authentication (best practice — no long-lived keys):

Instead of storing AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY as secrets, use OIDC to let
GitHub Actions assume an IAM role directly. This eliminates static credentials entirely.

jobs:

deploy:

runs-on: ubuntu-latest

permissions:

       id-token: write # Required for OIDC

       contents: read

steps:

       - name: Configure AWS credentials via OIDC

       uses: aws-actions/configure-aws-credentials@v4

       with:

           role-to-assume:

arn:aws:iam::123456789012:role/GitHubActionsDeployRole  a

                role-session-name: GitHubActions-${{ github.run_id }}

     rm aws-region: ap-south-1
     e # No access key or secret key needed!
   V - name: Deploy to AWS
    d run: aws ecs update-service --cluster prod --service my-app
rvin The IAM trust policy for OIDC:
by A {
"Version": "2012-10-17",

ed "Statement": [
 ar {
  p "Effect": "Allow",
  re "Principal": {

   P "Federated": "arn:aws:iam::123456789012:oidc-

provider/token.actions.githubusercontent.com"

       },

       "Action": "sts:AssumeRoleWithWebIdentity",

       "Condition": {

       "StringEquals": {

           "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"

       },

       "StringLike": {

           "token.actions.githubusercontent.com:sub": "repo:myorg/my-

app:environment:production"

             }
         }
      }
   ]
}

This policy only allows the production environment of myorg/my-app to assume this role — not
any other repo or environment.
```

<sub>Source: devops interview</sub>

## 773. How do you implement zero-downtime deployments on ECS Fargate with a production traffic cutover strategy?

```text
Page 15P0aogfe271540 of 274

Zero-downtime deployments on ECS Fargate require a combination of rolling updates, health
checks, and ALB target group management. The gold standard is Blue/Green deployment using
CodeDeploy with ECS, which provides atomic traffic shifting with instant rollback capability.

Architecture:

Internet → ALB (port 443)

        |

   [Listener Rules]

        |

+---------+---------+

|                         |                   a

Blue TG (v1.0)

  rm |
e ECS Tasks (old)
                          Green TG (v1.1)
                                   |

                          ECS Tasks (new)
ind V CodeDeploy AppSpec for ECS Blue/Green:
rv # appspec.yaml
A version: 0.0
by Resources:

   - TargetService:

   ed Type: AWS::ECS::Service
   ar Properties:
    p TaskDefinition: <TASK_DEFINITION>
    re LoadBalancerInfo:

     P ContainerName: "app"

        ContainerPort: 8080

        PlatformVersion: "LATEST"

Hooks:

- BeforeAllowTraffic: "LambdaFunctionToValidateBeforeTrafficShift"

- AfterAllowTraffic: "LambdaFunctionToValidateAfterTrafficShift"

Lambda validation hook:

          import boto3                           Page 15P1aogfe271541 of 274

import json
def lambda_handler(event, context):

      """
      Called by CodeDeploy before shifting traffic.
      We run smoke tests against the new task version.
      """
      codedeploy = boto3.client('codedeploy')
      deployment_id = event['DeploymentId']
      lifecycle_event_hook_execution_id = event['LifecycleEventHookExecutionId']
      try:

             # Run smoke tests against the replacement task set
             # CodeDeploy provides a test listener on a different port

    a test_endpoint = "http://internal-alb.company.internal:8081/health"
    m import urllib.request
    er response = urllib.request.urlopen(test_endpoint, timeout=10)
    V data = json.loads(response.read())
    d if response.status == 200 and data.get('status') == 'healthy':

      in status = 'Succeeded'
    v else:

      Ar status = 'Failed'
  y except Exception as e:

    b print(f"Smoke test failed: {e}")
    d status = 'Failed'
  re # Report status back to CodeDeploy
  a codedeploy.put_lifecycle_event_hook_execution_status(
    p deploymentId=deployment_id,
    Pre lifecycleEventHookExecutionId=lifecycle_event_hook_execution_id,

             status=status
      )

Traffic shifting strategies in CodeDeploy:

# Terraform: CodeDeploy deployment group with canary strategy

resource "aws_codedeploy_deployment_group" "ecs_dg" {

app_name                  = aws_codedeploy_app.ecs_app.name

deployment_group_name = "my-app-production"

service_role_arn          = aws_iam_role.codedeploy_role.arn

deployment_config_name = "CodeDeployDefault.ECSCanary10Percent5Minutes"

# Other options:

# CodeDeployDefault.ECSLinear10PercentEvery1Minutes

# CodeDeployDefault.ECSAllAtOnce

# CodeDeployDefault.ECSCanary10Percent5Minutes

ecs_service {

   cluster_name = aws_ecs_cluster.main.name

   service_name = aws_ecs_service.app.name

}

deployment_style {

   deployment_option = "WITH_TRAFFIC_CONTROL"

   deployment_type = "BLUE_GREEN"

a }
m load_balancer_info {
 er target_group_pair_info {

  V prod_traffic_route {
   d listener_arns = [aws_alb_listener.https.arn]
  in }
  v test_traffic_route {
   Ar listener_arns = [aws_alb_listener.test.arn] # Port 8080
  y }
  b target_group {
   d name = aws_alb_target_group.blue.name
  re }
  a target_group {
   p name = aws_alb_target_group.green.name
  Pre }

   }

}

# Automatically rollback on CloudWatch alarm

auto_rollback_configuration {

   enabled = true

   events = ["DEPLOYMENT_FAILURE", "DEPLOYMENT_STOP_ON_ALARM"]

}

alarm_configuration {

   alarms = [aws_cloudwatch_metric_alarm.error_rate.name]

   enabled = true

             }                                                  Page 15P3aogfe271543 of 274

}

The ECSCanary10Percent5Minutes strategy explained:

     1. Deploy new tasks to the green target group
     2. Shift 10% of production traffic to green
     3. Wait 5 minutes — monitor error rates and latency
```

<sub>Source: devops interview</sub>

## 774. How do you design a multi-region active-active deployment on AWS?

```text
Multi-region active-active means users in every region are served by their local infrastructure

simultaneously — it's not failover, it's parallel serving. This is the highest complexity in cloud

architecture.                                                          a

m Architecture overview:
                   Ver Route 53 (Latency-based routing)
                   d /
               in ap-south-1 (Mumbai)                 \

               rv ─────────────────              us-east-1 (Virginia)

               A ALB                             ─────────────────────

               y │                               ALB

               b EKS Cluster                     │

               d │                               EKS Cluster

               re RDS Aurora                     │

               a └──── Global Cluster ──────────┘RDS Aurora

               Pr │ep (Replication)

                                                 │

               ElastiCache                       ElastiCache

               (Region-local)                    (Region-local)

Key components:
1. Route 53 Latency-Based Routing:

          resource "aws_route53_record" "api" {                           Page 25P0aogfe272540 of 274
             zone_id = var.hosted_zone_id
             name = "api.myapp.com"

   type = "A"

   # Mumbai record

   set_identifier = "ap-south-1"

   latency_routing_policy {

      region = "ap-south-1"

   }

   alias {

      name                   = aws_alb.mumbai.dns_name

      zone_id                = aws_alb.mumbai.zone_id

      evaluate_target_health = true

   }

a resource "aws_route53_record" "api_us" {}

   m zone_id = var.hosted_zone_id
   er name = "api.myapp.com"
   V type = "A"
   d set_identifier = "us-east-1"
   in latency_routing_policy {
      v region = "us-east-1"
   Ar }
   y alias {
      b name
                             = aws_alb.virginia.dns_name
      d zone_id
      re evaluate_target_health = true= aws_alb.virginia.zone_id

   a }
Prep }
2. Aurora Global Database:

resource "aws_rds_global_cluster" "main" {

   global_cluster_identifier = "my-app-global"

   engine                    = "aurora-postgresql"

   engine_version            = "15.4"

   database_name             = "myapp"

   storage_encrypted         = true

}

# Primary cluster (writes go here)

resource "aws_rds_cluster" "primary" {

   provider               = aws.ap_south_1

   cluster_identifier     = "my-app-primary"

   engine                 = "aurora-postgresql"

   global_cluster_identifier = aws_rds_global_cluster.main.id

   master_username        = "admin"

   manage_master_user_password = true # Secrets Manager managed

}

# Secondary cluster (reads served locally, < 1 second lag)

resource "aws_rds_cluster" "secondary" {

   provider               = aws.us_east_1

   cluster_identifier     = "my-app-secondary"
   a engine
                          = "aurora-postgresql"
   m global_cluster_identifier = aws_rds_global_cluster.main.id
   er # No master credentials — it replicates from primary
V }
ind 3. Application design considerations for active-active:
 Arv • Write routing: All writes must go to the primary region (or use conflict-free data types
   by — CRDTs)
   •  Session affinity: User sessions must be stored in a shared store (DynamoDB Global
   •
   •  d Tables, not local Redis) or be stateless (JWT tokens)
      re Idempotency: All write operations must be idempotent — re-processing a request due
      pa to network retry should not cause duplicate data
      Pre Eventual consistency: Accept that reads in the secondary region might be slightly
      behind the primary (typically < 1 second with Aurora Global)
```

<sub>Source: devops interview</sub>

## 775. What is AWS ECS vs EKS?

```text
a ECS (Elastic Container Service): AWS-native orchestrator, simpler to operate, tightly integrated

with AWS services. EKS (Elastic Kubernetes Service): Managed Kubernetes, industry-standard API,

rm more complex but portable. Choose ECS for simplicity, EKS for Kubernetes compatibility.
Ve Q158. What is AWS Fargate?
ind A serverless compute engine for ECS and EKS. No EC2 instances to manage — you define
rv CPU/memory per task and pay per second of usage.
by A Q159. What is an ECS Task Definition?
d A blueprint for running a container in ECS — defines Docker image, CPU, memory, IAM role,
re environment variables, port mappings, and logging configuration.
Prepa Q160. What is the difference between ECS Task Role and Execution Role?

Execution Role: used by ECS agent to pull images from ECR and write logs to CloudWatch. Task
Role: assumed by the application container to access AWS services (S3, DynamoDB, etc.).
```

<sub>Source: 300 aws questions; devops interview</sub>

## 776. What is AWS SAM (Serverless Application Model)?

```text
An extension of CloudFormation with simplified syntax for Lambda functions, API Gateway,

a DynamoDB tables, and other serverless resources. Uses sam deploy for deployment.
m Q165. What is AWS CDK?
Ver Cloud Development Kit — define AWS infrastructure using Python, TypeScript, Java, or C#. CDK
d synthesizes to CloudFormation templates. Provides high-level constructs that encode best
in practices.
Arv Q166. What is AWS Systems Manager Parameter Store?
by A service for storing configuration data and secrets as key-value pairs. Supports plain strings and
d SecureString (KMS-encrypted). Cheaper than Secrets Manager but fewer features.
are Q167. What is AWS Secrets Manager?
Prep A secrets management service with automatic rotation, cross-account access, and fine-grained

IAM policies. More expensive than Parameter Store but supports native rotation for RDS,
Redshift, and DocumentDB.
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops interview</sub>

## 777. What is a NAT Gateway?

```text
Allows EC2 instances in private subnets to initiate outbound internet connections (for updates,

a API calls) while blocking unsolicited inbound connections from the internet.
m Q172. What is a Security Group vs NACL?
Ver Security Group: stateful, instance-level firewall (return traffic automatically allowed). NACL
d (Network ACL): stateless, subnet-level firewall (return traffic must be explicitly allowed). Use both
in in defense-in-depth.
Arv Q173. What is AWS CloudWatch?
by A monitoring service for collecting metrics, logs, and events. Supports dashboards, alarms,
d anomaly detection, and log insights queries. The default observability service for all AWS services.
are Q174. What is a CloudWatch Alarm?
Prep Monitors a metric and performs actions when it crosses a threshold — send SNS notification,

trigger Auto Scaling, or invoke Lambda.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; 300 aws questions; all devops interview; aws/250awsinterview; aws/AWS-2; devops interview; devops over all/1785088563664</sub>

## 778. What is AWS CloudTrail?

```text
a Records every API call made in your AWS account — who did what, when, and from where. Used

for security auditing, incident investigation, and compliance.

erm Q179. What is AWS Auto Scaling?
d V Automatically adjusts the number of EC2 instances or ECS tasks based on demand. Types: Target
in Tracking (maintain a metric), Step Scaling (scale by increments), Scheduled Scaling.
Arv Q180. What is an Application Load Balancer (ALB)?
by Operates at Layer 7 (HTTP/HTTPS). Supports host-based and path-based routing, WebSockets,
d HTTP/2, and redirects. Use for microservices and container-based applications.
are Q181. What is a Network Load Balancer (NLB)?
Prep Operates at Layer 4 (TCP/UDP). Handles millions of requests per second with ultra-low latency.

Use for non-HTTP protocols, static IPs, and latency-sensitive applications.
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS Interview Questions & Answers; aws/AWS interview Q&A Asked in MNC; devops interview</sub>

## 779. What is AWS Elastic Beanstalk?

```text
a A PaaS service that handles infrastructure provisioning, load balancing, auto scaling, and

monitoring for web applications. You upload code; Beanstalk manages the rest. Good for simple

rm apps.
Ve Q194. What is AWS Lightsail?
ind A simplified cloud platform for small workloads — virtual servers, databases, containers, and CDN
rv with predictable pricing. Targeted at developers who don't need full AWS complexity.
by A Q195. What is AWS Cost Explorer?
d A visualization tool for analyzing AWS spending over time, identifying cost drivers, and
re forecasting future costs. Supports filtering by service, tag, account, and region.
Prepa Q196. What is an AWS Budget alert?

Sends notifications (email/SNS) when actual or forecasted costs exceed a defined threshold.
Essential for preventing bill surprises.
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops interview</sub>

## 780. What is DynamoDB's partition key?

```text
Verm The primary attribute used to distribute data across partitions. Poor partition key choice (e.g.,

using date/status with low cardinality) causes "hot partitions" — all traffic goes to one partition,

d causing throttling.
rvin Q549. What is Redis Sentinel vs Redis Cluster?
by A Sentinel: high availability for a single Redis instance — automatic failover but no horizontal

scaling. Cluster: horizontally shards data across multiple nodes — both HA and scalability.

red Q550. What is pg_dump and how do you automate database backups?
epa pg_dump -h $DB_HOST -U $DB_USER -d mydb -Fc > backup-$(date +%Y%m%d).dump
Pr # Upload to S3

aws s3 cp backup-$(date +%Y%m%d).dump s3://my-backups/postgres/
# Automate as Kubernetes CronJob:
# schedule: "0 2 * * *" # Daily at 2 AM

FINAL SECTION: SCENARIO-BASED &
```

<sub>Source: devops interview</sub>

## 781. What is AWS CodeBuild?

```text
a A fully managed build service that compiles code, runs tests, and produces artifacts. No server
m management required. Charges per build minute.
er Q153. What is AWS CodeDeploy?
d V A deployment service that automates application deployments to EC2, Lambda, or ECS. Supports
vin rolling, blue/green, and in-place deployment strategies.
by Ar Q154. What is AWS CodePipeline?

An orchestration service that automates the steps from code commit to production. Connects

ed source (GitHub), build (CodeBuild), and deploy (CodeDeploy/ECS) stages.
par Q155. What is AWS ECR (Elastic Container Registry)?
Pre A managed Docker container registry. Integrates natively with ECS and EKS. Supports

vulnerability scanning, image lifecycle policies, and cross-account access.
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops interview</sub>

## 782. What is an AWS Lambda function?

```text
a A serverless compute service that runs code in response to events without provisioning servers.
m Executes in 15 minutes maximum. Used for data processing, API backends, and event-driven
er automation.
d V Q187. What is EventBridge?
vin A serverless event bus that connects AWS services, SaaS applications, and custom applications.
Ar Replaces CloudWatch Events with more features including schema registry and cross-account
by events.
d Q188. What is AWS Step Functions?
are A serverless workflow orchestration service for coordinating Lambda functions and AWS services
Prep into complex workflows. Supports sequential, parallel, conditional, and retry logic.
```

<sub>Source: devops interview</sub>

## 783. What is the copy module vs synchronize?

```text
red copy transfers files via SSH — suitable for small files. synchronize uses rsync — much faster for
pa large files or directories. synchronize requires rsync on both ends.
Pre Q355. What is a dynamic inventory in Ansible?

An inventory script or plugin that queries external sources (AWS, GCP, Azure, Terraform state) to
build the host list dynamically. AWS EC2 plugin: amazon.aws.aws_ec2.
```

<sub>Source: devops interview</sub>

## 784. What is RDS IAM authentication?

```text
Authenticate to RDS using IAM tokens instead of database passwords. The application
calls generate-db-auth-token and uses the token as the password — tokens expire in 15
minutes.

                                  a
```

<sub>Source: devops interview</sub>

## 785. What is AWS S3 versioning?

```text
Keeps multiple versions of an object. Protects against accidental deletion and overwrites.

          Required for S3-backed Terraform state to enable recovery from corruption.  Page 36Poafg2e7346 of 274
```

<sub>Source: devops interview</sub>

## 786. What is AWS CodeCommit?

```text
A fully managed private Git repository service. Secure, highly available, and integrated with IAM
for access control. It's being deprecated — AWS announced end of new customer onboarding in
2024.
```

<sub>Source: devops interview</sub>

## 787. What is an Amazon SQS queue?

```text
Simple Queue Service — fully managed message queue. Decouples producers and consumers.
Supports standard queues (at-least-once delivery) and FIFO queues (exactly-once, ordered).
```

<sub>Source: devops interview</sub>

## 788. What is the principle of least privilege in AWS?

```text
Granting only the minimum permissions required for a task. IAM policies should be specific about
actions, resources, and conditions. Avoid * wildcards in production policies.
```

<sub>Source: devops interview</sub>

## 789. What is S3 bucket policy vs ACL?

```text
Bucket policy: JSON-based resource policy for fine-grained access control. ACL: legacy, object-
level access. Use bucket policies — ACLs are deprecated for most use cases.
```

<sub>Source: devops interview</sub>

## 790. What is the ECS (Elastic Common Schema)?

```text
A standardized field naming convention for logs and events across all Elastic products. Fields
like @timestamp, host.name, service.name, event.type are defined and shared.
```

<sub>Source: devops interview</sub>

## 791. What is AWS Compute Optimizer?

```text
Recommends optimal instance types for EC2, Lambda, ECS, EBS, and Auto Scaling groups based
on historical utilization data. Typically identifies 20-30% cost savings.
```

<sub>Source: devops interview</sub>

## 792. What is AWS Route 53?

```text
AWS's DNS service. Supports routing policies: Simple, Weighted (A/B testing), Latency-based
(serve from nearest region), Failover (active-passive), Geolocation.
```

<sub>Source: devops interview; devops over all/Ace Your DevOps Interview</sub>

## 793. What is CloudFormation Change Sets?

```text
A preview of the changes CloudFormation will make before applying them. Like terraform plan.
Shows which resources will be added, modified, or deleted.
```

<sub>Source: devops interview</sub>

## 794. What is AWS SNS?

```text
Simple Notification Service — managed pub/sub messaging. Publishers send to a topic;
subscribers (email, SMS, Lambda, SQS, HTTP) receive notifications.
```

<sub>Source: devops interview</sub>

## 795. What is CloudWatch Logs Insights?

```text
A query language for analyzing logs stored in CloudWatch Logs.

fields @timestamp, @message
| filter @message like /ERROR/
| stats count() by bin(5m)
```

<sub>Source: devops interview</sub>

## 796. What is a CloudFormation Stack?

```text
A collection of AWS resources created and managed together from a CloudFormation template.
A stack can be created, updated, or deleted as a unit.
```

<sub>Source: devops interview; devops over all/1785088617045</sub>

## 797. Can you explain a cloud migration project you have worked on?

```text
A typical lift-and-shift migration: (1) Assess — inventory on-prem servers using AWS Migration Hub
or discovery agents. (2) Plan — map each server to target AWS service (VM → EC2, on-prem DB → RDS). (3)
Migrate — use AWS Application Migration Service (MGN) for server replication, AWS DMS for databases. (4)
Test — validate functionality in AWS while on-prem is still live. (5) Cutover — schedule DNS/traffic switch in a
maintenance window. (6) Optimise — right-size instances, add auto scaling, adopt managed services.
```

<sub>Source: devops interview1</sub>

## 798. What is the difference between EC2 and Lambda?

```text
EC2 (Elastic Compute Cloud) is a virtual machine — you provision it, manage the OS, install
software, and pay for uptime (by the hour/second). You have full control. Lambda is serverless — you upload a
function, AWS manages all infrastructure. Lambda runs only when triggered (HTTP request, S3 event, SQS
message) and you pay per invocation. Use EC2 for long-running, stateful, or complex workloads. Use Lambda
for event-driven, short-lived tasks (under 15 min) where auto-scaling and zero-management matter.
```

<sub>Source: devops interview1</sub>

## 799. What is IAM, and why is it important?

```text
IAM (Identity and Access Management) controls who can do what in your AWS account. It manages
Users (humans), Groups (collection of users), Roles (assumed by services/EC2/Lambda), and Policies (JSON
documents defining permissions). IAM is critical for security: it enforces least-privilege access, enables MFA,
provides audit trails via CloudTrail, and prevents unauthorized access to resources. Never use the root account
for daily operations — always use IAM users/roles.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) ; devops interview1</sub>

## 800. What is auto-scaling in AWS?

```text
Automatically adjusting the number of instances based on demand.

7. Monitoring & Logging (Prometheus, Grafana, ELK Stack)
```

<sub>Source: devops over all/1785088617045</sub>

## 801. How does Kubernetes compare to AWS Lambda?

```text
o Kubernetes runs containerized apps, whereas Lambda is event-driven and serverless.
```

<sub>Source: devops over all/1785088617045</sub>

## 802. What is an AWS IAM role?

```text
A set of permissions for AWS services to access resources securely.
```

<sub>Source: devops over all/1785088617045</sub>

## 803. What are the core AWS services for DevOps?

```text
Compute: EC2, Lambda, ECS, EKS.
Storage: S3, EBS, EFS.
Networking: VPC, Route 53, ALB/NLB.
CI/CD: CodeBuild, CodeDeploy, CodePipeline.
Monitoring: CloudWatch, X-Ray.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 804. How does AWS support DevOps culture?

```text
Automation tools: CodePipeline, CloudFormation, Lambda.
     Scalability with ASG, ECS/EKS.

✅ AWS section complete.

SECTION 8: Security & Networking in DevOps
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 805. What is an Auto Scaling Group (ASG)?

```text
Automatically adjusts EC2 instances based on demand.
Works with Load Balancer for HA.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 806. How do you secure S3 buckets?

```text
Disable public access, enable bucket policies, encrypt objects (SSE-S3, SSE-
KMS).
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 807. What is the difference between RDS and DynamoDB?

```text
RDS: Relational database (MySQL, PostgreSQL).
DynamoDB: NoSQL, key-value.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 808. What is CloudFormation?

```text
AWS IaC service for deploying resources using YAML/JSON templates.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 809. Difference between ECS and EKS?

```text
ECS: AWS-managed container orchestration.
EKS: Kubernetes on AWS.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 810. How do you implement CI/CD in AWS?

```text
Use CodePipeline (or Jenkins on EC2) + CodeBuild + CodeDeploy.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 811. How do you implement high availability in AWS?

```text
Deploy across multiple AZs.
Use Load Balancer + Auto Scaling.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 812. How do you implement disaster recovery in AWS?

```text
Backup to S3, Cross-region replication, Multi-AZ RDS.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 813. How do you handle secrets in AWS?

```text
Use Secrets Manager or SSM Parameter Store.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 814. How do you monitor AWS resources?

```text
CloudWatch Metrics, Logs, Alarms.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 815. AWS CLI Installation on Ubuntu: ○ Official Link: AWS CLI Installation

```text
Commands: curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" unzip awscliv2.zip sudo ./aws/install
3. Kubectl Installation on Ubuntu: Commands: curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
Step-by-Step Configuration Guide with AWS EC2 Instance 1. Main Terraform Configuration: main.tf:

Terraform Configuration Example:  terraform { required_providers {
aws = { source = "hashicorp/aws" version = "~> 4.16" } } required_version = ">= 1.2.0" }

provider "aws" { region = "us-west-2" }

resource "aws_instance" "app_server" {

ami

= "ami-08d70e59c07c61a3a"

instance_type = "t2.micro"

tags = { Name = var.instance_name } }

2. Input Variables: variables.tf: Example: hcl  variable "instance_name" { description = "Value of the Name tag for the EC2 instance" type = string default = "ExampleAppServerInstance" }
3. Output Values: outputs.tf: Example: hcl  output "instance_id" { description = "ID of the EC2 instance" value = aws_instance.app_server.id }
output "instance_public_ip" { description = "Public IP address of the EC2 instance" value = aws_instance.app_server.public_ip }
4. Running the Configuration:

Initialize Terraform: terraform init
Apply the Configuration: terraform apply
● Confirm by typing yes when prompted.
Inspect Output Values: terraform output
Destroy the Infrastructure: terraform destroy

Terraform Advanced Configuration Use Cases 1. Provider Configuration: provider "aws" { region = "us-west-2" }

2. Resource Creation:

resource "aws_instance" "example" {

ami

= "ami-0c55b159cbfafe1f0"

instance_type = "t2.micro"

tags = {

Name = "ExampleInstance"

}

}
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 816. Automating AWS S3 Operations

```text
● Upload and download files using boto3: python import boto3 s3 = boto3.client('s3')

# Upload a file s3.upload_file('local_file.txt', 'bucket_name', 's3_file.txt') # Download a file s3.download_file('bucket_name', 's3_file.txt', 'local_file.txt')
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 817. Serverless Applications with AWS Lambda

```text
● Deploying a simple AWS Lambda function:
python
import json
def lambda_handler(event, context): return { 'statusCode': 200, 'body': json.dumps('Hello from Lambda!') }
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 818. Cloud (AWS/Azure/GCP)

```text
Cloud providers are core to DevOps. These are frequently used commands for
provisioning and management.

Command                                               Description

aws configure                                         Setup AWS CLI

aws s3 ls                                             List S3 buckets

aws ec2 describe-instances                            Show EC2s

aws eks update-kubeconfig --name cluster              Connect to EKS

az login                                              Azure login

az group list                                         Show resource groups

Command                                         Description

az aks get-credentials --name cluster           Connect to AKS

gcloud auth login                               Google login

gcloud compute instances list                   List instances

gcloud container clusters get-credentials my-cluster Connect to GKE
```

<sub>Source: devops over all/DevOps Cheat Sheet </sub>

## 819. CronJob

```text
yaml
apiVersion: batch/v1
kind: CronJob
metadata:
 name: my-cronjob
spec:
 schedule: "*/5 * * * *"

 jobTemplate:
   spec:

    template:
      spec:
       containers:

         - name: my-cron
          image: busybox
          command: ["echo", "Hello from CronJob"]
       restartPolicy: OnFailure

5. Cloud Services
   ● AWS

EC2 (Elastic Compute Cloud)
   ● aws ec2 describe-instances – List all instances
   ● aws ec2 start-instances --instance-ids <id> – Start an instance
   ● aws ec2 stop-instances --instance-ids <id> – Stop an instance
   ● aws ec2 terminate-instances --instance-ids <id> – Terminate an instance
   ● aws ec2 create-key-pair --key-name <name> – Create a key pair
   ● aws ec2 describe-security-groups – List security groups

S3 (Simple Storage Service)
   ● aws s3 ls – List buckets

   ● aws s3 mb s3://<bucket> – Create a bucket
   ● aws s3 cp <file> s3://<bucket>/ – Upload a file
   ● aws s3 rm s3://<bucket>/<file> – Delete a file
   ● aws s3 rb s3://<bucket> --force – Delete a bucket
   ● aws s3 sync <local-dir> s3://<bucket>/ – Sync local and S3

IAM (Identity and Access Management)

   ● aws iam list-users – List IAM users
   ● aws iam create-user --user-name <name> – Create a user
   ● aws iam attach-user-policy --user-name <name> --policy-arn <policy> –

       Attach a policy
   ● aws iam list-roles – List IAM roles
   ● aws iam create-role --role-name <name> --assume-role-policy-document

       file://policy.json – Create a role
   ● aws iam list-policies – List policies

VPC (Virtual Private Cloud)

   ● aws ec2 describe-vpcs – List VPCs
   ● aws ec2 create-vpc --cidr-block <CIDR> – Create a VPC
   ● aws ec2 delete-vpc --vpc-id <id> – Delete a VPC
   ● aws ec2 create-subnet --vpc-id <id> --cidr-block <CIDR> – Create a subnet
   ● aws ec2 describe-security-groups – List security groups
   ● aws ec2 describe-internet-gateways – List internet gateways

Lambda (Serverless Computing)

   ● aws lambda list-functions – List all Lambda functions
   ● aws lambda create-function --function-name <name> --runtime <runtime>

       --role <role> --handler <handler> – Create a function

   ● aws lambda update-function-code --function-name <name> --zip-file
       fileb://<file>.zip – Update function code

   ● aws lambda delete-function --function-name <name> – Delete a function
   ● aws lambda invoke --function-name <name> output.json – Invoke a function

Amazon EKS (Elastic Kubernetes Service)
   ● aws eks list-clusters – List EKS clusters
   ● aws eks describe-cluster --name my-cluster – Describe an EKS cluster
   ● aws eks create-cluster --name my-cluster --role-arn
       arn:aws:iam::account-id:role/EKSRole --resources-vpc-config
       subnetIds=subnet-xxxxxxx,securityGroupIds=sg-xxxxxxx – Create an EKS
       cluster
   ● aws eks update-kubeconfig --name my-cluster – Configure kubectl to use the
       EKS cluster
   ● kubectl get nodes – Check worker nodes
   ● kubectl get pods -A – List running pods

Amazon ECS (Elastic Container Service)

   ● aws ecs list-clusters – List ECS clusters
   ● aws ecs list-services --cluster my-cluster – List ECS services
   ● aws ecs describe-services --cluster my-cluster --services my-service –

       Describe an ECS service

AWS CloudFormation

   ● aws cloudformation list-stacks – List all stacks
   ● aws cloudformation create-stack --stack-name my-stack --template-body

       file://template.yml – Create a stack

CI/CD (CodePipeline, CodeBuild, CodeDeploy)

AWS CodePipeline
   ● aws codepipeline list-pipelines – List all pipelines
   ● aws codepipeline start-pipeline-execution --name my-pipeline – Start a
       pipeline execution

AWS CodeBuild
   ● aws codebuild list-projects – List all CodeBuild projects
   ● aws codebuild start-build --project-name my-project – Start a build

AWS CodeDeploy
   ● aws deploy list-applications – List all CodeDeploy applications
   ● aws deploy create-deployment --application-name MyApp
       --deployment-group-name MyDeploymentGroup --s3-location
       bucket=my-bucket,key=app.zip,bundleType=zip – Deploy an application

Security & Compliance
   ● aws cloudtrail describe-trails – List CloudTrail logs
   ● aws secretsmanager list-secrets – List all secrets
   ● aws secretsmanager get-secret-value --secret-id my-secret – Retrieve a secret

Monitoring & Logging (CloudWatch)
   ● aws cloudwatch list-metrics – List available metrics
   ● aws cloudwatch put-metric-alarm --alarm-name cpu-high --metric-name
       CPUUtilization --namespace AWS/EC2 --statistic Average --period 300
       --threshold 80 --comparison-operator GreaterThanThreshold --dimensions

       Name=InstanceId,Value=i-xxxxxxxxxx --evaluation-periods 2
       --alarm-actions arn:aws:sns:region:account-id:my-topic – Create a
       CloudWatch alarm
   ● aws logs describe-log-groups – List all log groups
   ● aws logs get-log-events --log-group-name my-log-group --log-stream-name
       my-log-stream – Retrieve log events

Networking (VPC, ELB, Route 53)
Amazon VPC

   ● aws ec2 describe-vpcs – List all VPCs
   ● aws ec2 describe-subnets – List all subnets
Elastic Load Balancer (ELB)
   ● aws elbv2 describe-load-balancers – List all load balancers
Amazon Route 53
   ● aws route53 list-hosted-zones – List hosted zones

Amazon ECR (Elastic Container Registry)
   ● aws ecr get-login-password | docker login --username AWS --password-stdin
       <aws_account_id>.dkr.ecr.<region>.amazonaws.com – Authenticate Docker
       with ECR
   ● aws ecr list-repositories – List all ECR repositories

AWS Systems Manager (SSM)
   ● aws ssm describe-instances – List managed instances

   ● aws ssm send-command --document-name "AWS-RunShellScript" --targets
       "Key=instanceIds,Values=i-xxxxxxxxxx" --parameters commands="sudo apt
       update" – Run a command on an EC2 instance

AWS Auto Scaling

   ● aws autoscaling describe-auto-scaling-groups – List Auto Scaling groups
   ● aws autoscaling update-auto-scaling-group --auto-scaling-group-name

       my-asg --desired-capacity 3 – Update the desired capacity
   ● aws autoscaling set-desired-capacity --auto-scaling-group-name my-asg

       --desired-capacity 2 – Manually scale an Auto Scaling group

AWS Elastic Beanstalk

   ● aws elasticbeanstalk describe-environments – List all environments
   ● aws elasticbeanstalk create-application --application-name my-app – Create

       an application
   ● aws elasticbeanstalk update-environment --environment-name my-env

       --version-label new-version – Deploy a new version

AWS Step Functions

   ● aws stepfunctions list-state-machines – List all state machines
   ● aws stepfunctions start-execution --state-machine-arn

       arn:aws:states:region:account-id:stateMachine:MyStateMachine – Start a
       state machine execution
   ● aws stepfunctions describe-execution --execution-arn
       arn:aws:states:region:account-id:execution:MyStateMachine:MyExecution –
       Get execution details

AWS Glue (ETL Service)
   ● aws glue get-databases – List all Glue databases
   ● aws glue get-tables --database-name my-database – List all tables in a
       database
   ● aws glue start-job-run --job-name my-glue-job – Start a Glue job

AWS SNS (Simple Notification Service)
   ● aws sns list-topics – List all SNS topics
   ● aws sns publish --topic-arn arn:aws:sns:region:account-id:MyTopic
       --message "Test Message" – Publish a message to an SNS topic

AWS SQS (Simple Queue Service)
   ● aws sqs list-queues – List all SQS queues
   ● aws sqs send-message --queue-url
       https://sqs.region.amazonaws.com/account-id/my-queue --message-body
       "Hello World" – Send a message

AWS Outposts(Managed on-prem cloud/On-premises AWS)
# List and Describe Outposts
aws outposts list-outposts # List all AWS Outposts
aws outposts get-outpost --outpost-id <outpost-id> # Get details of a specific
Outpost
aws outposts get-outpost-instance-types --outpost-id <outpost-id> # List instance
types in an Outpost

# Manage Outpost Resources

aws outposts list-sites # List all Outpost sites
aws outposts list-orders # List Outpost orders
aws outposts list-outpost-instances --outpost-id <outpost-id> # List EC2 instances
in an Outpost

# Deploy and Configure Outposts
aws outposts create-order --line-items "[{\"catalogItemId\": \"item-id\",
\"quantity\": 1}]" --outpost-id <outpost-id> # Order an Outpost
aws outposts update-outpost --outpost-id <outpost-id> --name <new-name> #
Update Outpost configuration

# Networking and Storage on Outposts
aws outposts list-outpost-network-devices --outpost-id <outpost-id> # List
network devices in an Outpost
aws s3 ls --outpost-id <outpost-id> # List S3 buckets on an Outpost
aws s3 mb s3://<bucket-name> --outpost-id <outpost-id> # Create an S3 bucket in
Outpost

# Deploy EC2 Instances in Outposts
aws ec2 run-instances --image-id <ami-id> --instance-type <type> --subnet-id
<outpost-subnet-id> # Launch an EC2 instance in Outpost

# Automate Outpost Deployments with CloudFormation

aws cloudformation deploy --template-file outpost-config.yml --stack-name
my-outpost-stack # Deploy Outpost resources using CloudFormation

# Monitor Outposts with CloudWatch
aws cloudwatch list-metrics --namespace AWS/Outposts # List Outpost-related
CloudWatch metrics
aws cloudwatch get-metric-data --metric-name CPUUtilization --namespace
AWS/Outposts # Monitor CPU usage of Outpost instances

# Integrate Outposts with CI/CD
aws codepipeline list-pipelines # List all CI/CD pipelines
aws codepipeline start-pipeline-execution --name <pipeline-name> # Start a
deployment pipeline for Outposts
aws codebuild start-build --project-name <build-project> # Start a build process
for Outposts workloads
aws deploy create-deployment --application-name <app-name>
--deployment-group-name <group-name> --s3-location
bucket=<bucket-name>,key=<app.zip>,bundleType=zip # Deploy an application
to an Outpost

# Security and Compliance for Outposts
aws iam create-role --role-name <role-name> --assume-role-policy-document
file://policy.json # Create an IAM role for Outpost management
aws secretsmanager list-secrets # List stored secrets for Outposts

aws secretsmanager get-secret-value --secret-id <secret-name> # Retrieve a stored
secret

aws cloudtrail describe-trails # List AWS CloudTrail logs for security auditing

aws guardduty list-findings # Detect security threats related to Outposts

# Delete or Deactivate an Outpost

aws outposts delete-outpost --outpost-id <outpost-id> # Delete an Outpost (must
be empty)

aws outposts cancel-order --order-id <order-id> # Cancel an Outpost order before
delivery

   ● Azure

Azure Cheat Sheet

1. Azure Virtual Machines (VMs)

   ● az vm create --resource-group <rg> --name <vm-name> --image <image>
       → Create a VM

   ● az vm list -o table
       → List all VMs

   ● az vm stop --name <vm-name> --resource-group <rg>
       → Stop a VM

   ● az vm start --name <vm-name> --resource-group <rg>
       → Start a VM

   ● az vm delete --name <vm-name> --resource-group <rg>
       → Delete a VM

   ● az vm resize --name <vm-name> --resource-group <rg> --size <vm-size>
       → Resize a VM

   ● az vm show --name <vm-name> --resource-group <rg>
       → Show VM details

   ● az vm open-port --port <port-number> --name <vm-name> --resource-group
       <rg>
       → Open a port on a VM

2. Azure Storage

   ● az storage account create --name <storage-name> --resource-group <rg>
       --location <region>
       → Create a storage account

   ● az storage container create --name <container-name> --account-name
       <storage-name>
       → Create a blob container

   ● az storage blob upload --file <file-path> --container-name <container-name>
       --account-name <storage-name>
       → Upload a file to Blob Storage

   ● az storage blob list --container-name <container-name> --account-name
       <storage-name>
       → List blobs in a container

   ● az storage account delete --name <storage-name> --resource-group <rg>
       → Delete 
...
```

<sub>Source: Kubernetes/kubernetsinterview; devops over all/DevOps Cheat Sheet-3</sub>

## 820. Job Management and Scheduling

```text
● bg: Send a job to the background.
       ./script.sh & # Run a script in the background
   ● fg: Bring a background job to the foreground.
       fg %1 # Bring job 1 to the foreground

   ● at: Schedule a command to run once at a specified time.
       echo "echo Hello, DevOps" | at now + 2 minutes # Run in 2 minutes

2. Shell scripting

1. Automating Server Provisioning (AWS EC2 Launch)
#!/bin/bash

# Variables
INSTANCE_TYPE="t2.micro"
AMI_ID="ami-0abcdef1234567890" # Replace with the correct AMI ID

KEY_NAME="my-key-pair" # Replace with your key pair name
SECURITY_GROUP="sg-0abc1234def567890" # Replace with your security
group ID
SUBNET_ID="subnet-0abc1234def567890" # Replace with your subnet ID
REGION="us-west-2" # Replace with your AWS region

# Launch EC2 instance
aws ec2 run-instances --image-id $AMI_ID --count 1 --instance-type
$INSTANCE_TYPE \
--key-name $KEY_NAME --security-group-ids $SECURITY_GROUP --subnet-id
$SUBNET_ID --region $REGION

echo "EC2 instance launched successfully!"

2. System Monitoring (CPU Usage Alert)

#!/bin/bash

# Threshold for CPU usage
CPU_THRESHOLD=80

# Get the current CPU usage
CPU_USAGE=$(top -bn1 | grep "Cpu(s)" | sed "s/.*, *\([0-9.]*\)%* id.*/\1/" | awk
'{print 100 - $1}')

# Check if CPU usage exceeds threshold
if (( $(echo "$CPU_USAGE > $CPU_THRESHOLD" | bc -l) )); then
 echo "Alert: CPU usage is above $CPU_THRESHOLD%. Current usage is
fi

3. Backup Automation (MySQL Backup)
#!/bin/bash
# Variables
DB_USER="root"
DB_PASSWORD="password"
DB_NAME="my_database"
BACKUP_DIR="/backup"
DATE=$(date +%F)

# Create backup directory if it doesn't exist
mkdir -p $BACKUP_DIR

# Backup command
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME >
$BACKUP_DIR/backup_$DATE.sql

# Optional: Compress the backup
gzip $BACKUP_DIR/backup_$DATE.sql

echo "Backup completed successfully!"

4. Log Rotation and Cleanup
#!/bin/bash

# Variables
LOG_DIR="/var/log/myapp"
ARCHIVE_DIR="/var/log/myapp/archive"
DAYS_TO_KEEP=30

# Create archive directory if it doesn't exist
mkdir -p $ARCHIVE_DIR

# Find and compress logs older than 7 days
find $LOG_DIR -type f -name "*.log" -mtime +7 -exec gzip {} \; -exec mv {}
$ARCHIVE_DIR \;

# Delete logs older than 30 days
find $ARCHIVE_DIR -type f -name "*.log.gz" -mtime +$DAYS_TO_KEEP -exec
rm {} \;

echo "Log rotation and cleanup completed!"

5. CI/CD Pipeline Automation (Trigger Jenkins Job)
#!/bin/bash

# Jenkins details
JENKINS_URL="http://jenkins.example.com"
JOB_NAME="my-pipeline-job"
USER="your-username"
API_TOKEN="your-api-token"

# Trigger Jenkins job
curl -X POST "$JENKINS_URL/job/$JOB_NAME/build" --user
"$USER:$API_TOKEN"

echo "Jenkins job triggered successfully!"

6. Deployment Automation (Kubernetes Deployment)
#!/bin/bash

# Variables
NAMESPACE="default"
DEPLOYMENT_NAME="my-app"

IMAGE="my-app:v1.0"

# Deploy to Kubernetes
kubectl set image deployment/$DEPLOYMENT_NAME
$DEPLOYMENT_NAME=$IMAGE --namespace=$NAMESPACE

echo "Deployment updated to version $IMAGE!"

7. Infrastructure as Code (Terraform Apply)

#!/bin/bash

# Variables
TF_DIR="/path/to/terraform/config"

# Navigate to Terraform directory
cd $TF_DIR

# Run terraform apply
terraform apply -auto-approve

echo "Terraform apply completed successfully!"

8. Database Management (PostgreSQL Schema Migration)
bash

#!/bin/bash

# Variables
DB_USER="postgres"
DB_PASSWORD="password"
DB_NAME="my_database"
MIGRATION_FILE="/path/to/migration.sql"

# Run schema migration
PGPASSWORD=$DB_PASSWORD psql -U $DB_USER -d $DB_NAME -f
$MIGRATION_FILE

echo "Database schema migration completed!"

9. User Management (Add User to Group)
#!/bin/bash

# Variables
USER_NAME="newuser"
GROUP_NAME="devops"

# Add user to group
usermod -aG $GROUP_NAME $USER_NAME

echo "User $USER_NAME added to group $GROUP_NAME!"

10. Security Audits (Check for Open Ports)

#!/bin/bash

# Check for open ports
OPEN_PORTS=$(netstat -tuln)

# Check if any ports are open (excluding localhost)

if [[ $OPEN_PORTS =~ "0.0.0.0" || $OPEN_PORTS =~ "127.0.0.1" ]]; then
 echo "Security Alert: Open ports detected!"
else
 echo "No open ports detected."
Fi

11. Performance Tuning
This script clears memory caches and restarts services to free up system resources.

#!/bin/bash
# Clear memory caches to free up resources
sync; echo 3 > /proc/sys/vm/drop_caches
# Restart services to free up resources
systemctl restart nginx
systemctl restart apache2

12. Automated Testing

This script runs automated tests using a testing framework like pytest for Python or
JUnit for Java.

#!/bin/bash
# Run unit tests using pytest (Python example)
pytest tests/

# Or, run JUnit tests (Java example)
mvn test

13. Scaling Infrastructure
This script automatically scales EC2 instances in an Auto Scaling group based on
CPU usage.

#!/bin/bash
# Check CPU usage and scale EC2 instances
CPU_USAGE=$(aws cloudwatch get-metric-statistics --namespace AWS/EC2
--metric-name CPUUtilization --dimensions
Name=InstanceId,Value=i-1234567890abcdef0 --statistics Average --period 300
--start-time $(date -d '5 minutes ago' --utc +%FT%TZ) --end-time $(date --utc
+%FT%TZ) --query 'Datapoints[0].Average' --output text)

if (( $(echo "$CPU_USAGE > 80" | bc -l) )); then

 aws autoscaling update-auto-scaling-group --auto-scaling-group-name
my-auto-scaling-group --desired-capacity 3
fi

14. Environment Setup
This script sets environment variables for different environments (development,
staging, production).

#!/bin/bash
# Set environment variables for different stages
if [ "$1" == "production" ]; then
 export DB_HOST="prod-db.example.com"
 export API_KEY="prod-api-key"
elif [ "$1" == "staging" ]; then
 export DB_HOST="staging-db.example.com"
 export API_KEY="staging-api-key"
else
 export DB_HOST="dev-db.example.com"
 export API_KEY="dev-api-key"
fi

15. Error Handling and Alerts
This script checks logs for errors and sends a Slack notification if an error is found.

#!/bin/bash
# Check logs for error messages and send Slack notification
if grep -i "error" /var/log/myapp.log; then
 curl -X POST -H 'Content-type: application/json' --data '{"text":"Error found in
logs!"}' https://hooks.slack.com/services/your/webhook/url
fi

16. Automated Software Installation and Updates
This script installs Docker if it's not already installed on the system.
#!/bin/bash

# Install Docker
if ! command -v docker &> /dev/null; then
 curl -fsSL https://get.docker.com -o get-docker.sh
 sudo sh get-docker.sh
fi

17. Configuration Management
This script updates configuration files (like nginx.conf) across multiple servers.
#!/bin/bash

# Update nginx configuration across all servers
scp nginx.conf user@server:/etc/nginx/nginx.conf
ssh user@server "systemctl restart nginx"

18. Health Check Automation
This script checks the health of multiple web servers by making HTTP requests.
#!/bin/bash
# Check if web servers are running
for server in "server1" "server2" "server3"; do
 curl -s --head http://$server | head -n 1 | grep "HTTP/1.1 200 OK" > /dev/null
 if [ $? -ne 0 ]; then

   echo "$server is down"
 else
   echo "$server is up"

 fi
done

19. Automated Cleanup of Temporary Files
This script removes files older than 30 days from the /tmp directory to free up disk
space.

#!/bin/bash

# Remove files older than 30 days in /tmp
find /tmp -type f -mtime +30 -exec rm -f {} \;

20. Environment Variable Management
This script sets environment variables from a .env file.

#!/bin/bash

# Set environment variables from a .env file
export $(grep -v '^#' .env | xargs)

21. Server Reboot Automation
This script automatically reboots the server during off-hours (between 2 AM and 4
AM).

#!/bin/bash
# Reboot server during off-hours
if [ $(date +%H) -ge 2 ] && [ $(date +%H) -lt 4 ]; then
 sudo reboot
fi

22. SSL Certificate Renewal
This script renews SSL certificates using certbot and reloads the web server.

#!/bin/bash
# Renew SSL certificates using certbot
certbot renew
systemctl reload nginx

23. Automatic Scaling of Containers
This script checks the CPU usage of a Docker container and scales it based on
usage.
#!/bin/bash

# Check CPU usage of a Docker container and scale if necessary
CPU_USAGE=$(docker stats --no-stream --format "{{.CPUPerc}}" my-container |
sed 's/%//')
if (( $(echo "$CPU_USAGE > 80" | bc -l) )); then
 docker-compose scale my-container=3
fi

24. Backup Verification
This script verifies the integrity of backup files and reports any corrupted ones.
#!/bin/bash

# Verify backup files integrity
for backup in /backups/*.tar.gz; do
 if ! tar -tzf $backup > /dev/null 2>&1; then

   echo "Backup $backup is corrupted"
 else

   echo "Backup $backup is valid"
 fi
done

25. Automated Server Cleanup
This script removes unused Docker images, containers, and volumes to save disk
space.
#!/bin/bash

# Remove unused Docker images, containers, and volumes
docker system prune -af

26. Version Control Operations
This script pulls the latest changes from a Git repository and creates a release tag.
#!/bin/bash

# Pull latest changes from Git repository and create a release tag
git pull origin main
git tag -a v$(date +%Y%m%d%H%M%S) -m "Release $(date)"
git push origin --tags

27. Application Deployment Rollback
This script reverts to the previous Docker container image if a deployment fails.
#!/bin/bash

# Rollback to the previous Docker container image if deployment fails
if [ $? -ne 0 ]; then
 docker-compose down
 docker-compose pull my-app:previous
 docker-compose up -d
fi

28. Automated Log Collection
This script collects logs from multiple servers and uploads them to an S3 bucket.
#!/bin/bash

# Collect logs and upload them to an S3 bucket
tar -czf /tmp/logs.tar.gz /var/log/*

aws s3 cp /tmp/logs.tar.gz s3://my-log-bucket/logs/$(date
+%Y%m%d%H%M%S).tar.gz

29. Security Patch Management
This script checks for available security patches and applies them automatically.

#!/bin/bash
# Check and apply security patches
sudo apt-get update
sudo apt-get upgrade -y --only-upgrade

30. Custom Monitoring Scripts
This script checks if a database service is running and restarts it if necessary.

#!/bin/bash
# Check if a database service is running and restart it if necessary
if ! systemctl is-active --quiet mysql; then
 systemctl restart mysql
 echo "MySQL service was down and has been restarted"

else
 echo "MySQL service is running"
fi

31. DNS Configuration Automation (Route 53)
#!/bin/bash

# Variables
ZONE_ID="your-hosted-zone-id"
DOMAIN_NAME="your-domain.com"
NEW_IP="your-new-ip-address"

# Update Route 53 DNS record
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID
--change-batch '{
 "Changes": [

   {
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "'$DOMAIN_NAME'",
      "Type": "A",

      "TTL": 60,
      "ResourceRecords": [
       {

         "Value": "'$NEW_IP'"
       }
      ]
    }
   }
 ]
}'
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 821. DNS Configuration Automation (Route 53)

```text
Introduction: This script automates the process of updating DNS records in AWS
Route 53 when the IP address of a server changes. It ensures that DNS records are
updated dynamically when new servers are provisioned.

#!/bin/bash
# Variables
ZONE_ID="your-hosted-zone-id"
DOMAIN_NAME="your-domain.com"
NEW_IP="your-new-ip-address"

# Update Route 53 DNS record
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID
--change-batch '{
 "Changes": [

   {
    "Action": "UPSERT",
    "ResourceRecordSet": {

      "Name": "'$DOMAIN_NAME'",
      "Type": "A",
      "TTL": 60,
      "ResourceRecords": [
       {

         "Value": "'$NEW_IP'"
       }
      ]
    }
   }
 ]
}'
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 822. CloudFormation Stack Creation with boto3

```text
● Creating an AWS CloudFormation stack:

    python

    import boto3

    cloudformation = boto3.client('cloudformation')

    with open('template.yaml', 'r') as template_file:
       template_body = template_file.read()

    response = cloudformation.create_stack(
       StackName='MyStack',
       TemplateBody=template_body,
       Parameters=[
          {
             'ParameterKey': 'InstanceType',
             'ParameterValue': 't2.micro'
          },
       ],
       TimeoutInMinutes=5,
       Capabilities=['CAPABILITY_NAMED_IAM'],

    )
    print(response)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 823. Using moto for Mocking AWS Services in Tests

```text
● Mocking AWS S3 for unit testing:
    python

    import boto3
    from moto import mock_s3

    @mock_s3
    def test_s3_upload():

       s3 = boto3.client('s3', region_name='us-east-1')
       s3.create_bucket(Bucket='my-bucket')
       s3.upload_file('file.txt', 'my-bucket', 'file.txt')
       # Test logic here
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 824. Automating EC2 Instance Management

```text
● Starting and stopping EC2 instances:

   python

   import boto3
   ec2 = boto3.resource('ec2')
   # Start an instance
   instance = ec2.Instance('instance_id')
   instance.start()
   # Stop an instance
   instance.stop()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 825. SQS vs Kafka

```text
• SQS: Managed, simple queue, at-least-once delivery.
• Kafka: High throughput, streaming, topic-based.

  Use SQS for decoupling, Kafka for event streams.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 826. AWS Cost Optimization

```text
• Rightsize EC2s using CloudWatch metrics
• Use Spot Instances and Savings Plans
• Apply lifecycle policies for S3

  Enable cost explorer alerts.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 827. How do you use Docker with AWS ECS?

```text
○ Push images to ECR, then deploy them in ECS
    tasks.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 828. Scenario: Deploying to Multiple Clouds (AWS s Azure)

```text
Problem: Need a unified pipeline for hybrid cloud deployments.
Answer:

    • Parameterization: Let users select cloud providers via parameters.
    • Shared Libraries: Abstract cloud-specific logic into reusable functions.
Pipeline Snippet:
stage('Deploy') {
 steps {
  script {
   if (params.CLOUD == 'aws') {
    aws.deploy()
   } else if (params.CLOUD == 'azure') {
    azure.deploy()
   }
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 829. How do you integrate Jenkins with AWS for serverless deployments?

```text
• Use the AWS SDK, AWS CLI, or Pipeline: AWS Steps Plugin.
    • Example: Deploy a Lambda function using SAM:
stage('Deploy Lambda') {
 steps {
  withAWS(region: 'us-east-1', credentials: 'aws-cred') {
   sh 'sam build'
   sh 'sam deploy --stack-name my-stack --capabilities CAPABILITY_IAM'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 830. How do you integrate Jenkins with serverless architectures (e.g., AWS Lambda)?

```text
• Use the AWS CLI or Serverless Framework in pipeline steps.
    • Deploy Lambda functions via SAM/CDK.
Pipeline Snippet:
stage('Deploy Lambda') {
 steps {
  withAWS(region: 'us-east-1', credentials: 'aws-cred') {
   sh 'sam build'
   sh 'sam deploy --guided'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 831. Integrations Q: How would you integrate Jenkins with AWS?

```text
withAWS(region: 'us-east-1', credentials: 'aws-creds') {
 s3Upload(file: 'app.jar', bucket: 'my-bucket')
}

    • For ECS/EKS deployments:
sh 'aws ecs update-service --cluster my-cluster --service my-service --force-new-
deployment'
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 832. What is a lambda statement?

```text
Provide an example.
              Ans.A lambda statement is used to create new function objects and then return
              them at runtime.

              Example: my_func = lambda x:x**2

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 2

              Above example creates a function called my_func that returns the square of the
              argument passed.
```

<sub>Source: python/python interviwe questions</sub>

## 833. AWS CLI

```text
Cloud operations for day-to-day work and live incidents

aws s3 ls s3://bucket-name              BASIC
aws ec2 describe-instances
                                       List objects in an S3 bucket
                                       List EC2 instances and their metadata

                                       INTERMEDIATE

aws logs tail /ecs/my-service --follow Live-stream CloudWatch logs for a service

aws ecs update-service --cluster prod  Force a fresh deployment without a new image tag
--service api --force-new-deployment

aws sts assume-role --role-arn <arn>   EXPERT
--role-session-name debug
                                       Temporary cross-account access during an incident
aws cloudtrail lookup-events           Security audit trail for a specific IAM identity
--lookup-attributes AttributeKey=User
name,AttributeValue=<user>             Configure kubectl access to an EKS cluster via assumed role

aws eks update-kubeconfig --name
prod-cluster --role-arn <arn>

Muhammad Tayyab · DevOps                                                                            Page 8

REAL-TIME DEVOPS COMMANDS                                                    PRODUCTION REFERENCE
```

<sub>Source: real time devops commands</sub>

## 834. What if AWS API rate limits are hit during deployment?

```text
Throttling nightmarel Terraform retries a few times but then fails. Resources already
 created stay live, leaving you with a half-baked deployment. Optimize batch sizes

                                          and handle retries smartly!

                           How to handle AWS API rate limits during
                                        Terraform deployment?

       Optimize Batch Sizes                  Smart Retry Handling

  Reduces the likelihood of hitting API   Ensures that retries are managed
rate limits by spreading requests more   effectively to minimize deployment

                        evenly                            disruptions.

                                                                                  Jaswindder Kummar

                                                                                              Director of Cloud Strategy DevOps
                                                                                                                               & Security
```

<sub>Source: scenario-based questions</sub>

## 835. What if you exceed AWS service quotas during deployment?

```text
Quota exceeded! Terraform marks resources as failed, leaving your
      deployment incomplete. Pre-check quotas before large deployments!

                    How to handle exceeding AWS service quotas
                               during Terraform deployment?

Pre Check Quotas        Request Quotas Increase          Adjust Deployment

Ensures quotas are not     Seeks approval to increase   Modifies the deployment to
 exceeded, preventing          quotas, allowing larger    stay within quota limits.
                                      deployments            ensuring completion
   deployment issues

                                                                             Jaswindder Kummar

                                                                                       Director of Cloud Strategy DevOps
                                                                                                                        & Security
```

<sub>Source: scenario-based questions</sub>

## 836. How do you ensure high availability and disaster recovery in cloud infrastructure?

```text
Category: Technical — Cloud Architecture / HA & DR
HA and DR require design-time decisions, not afterthoughts. My approach:

- Multi-AZ deployments: Spread compute, databases, and load balancers across availability
zones.
- RDS Multi-AZ / Azure SQL Geo-Replication: Automatic failover for databases.
- S3 Cross-Region Replication / Azure Geo-Redundant Storage for critical data.
- Define RPO (Recovery Point Objective) and RTO (Recovery Time Objective) upfront.
- Chaos engineering: Periodically run Game Days to test failover procedures.

Key Terraform snippet for multi-AZ AKS:

            resource "azurerm_kubernetes_cluster_node_pool" "system" {

zones = ["1", "2", "3"] # Spread across AZs
node_count = 3
vm_size = "Standard_D4s_v3"
}

Real-Time Example: Designed HA architecture for a supply chain visibility platform on AWS:
Multi-AZ EKS, RDS PostgreSQL Multi-AZ, S3 with CRR to DR region, and Route53 health
checks with failover routing. During an actual AZ outage (US-EAST-1B failure), the system
automatically failed over within 90 seconds — zero manual intervention.
```

<sub>Source: top20devopsquestions</sub>

## 837. BEHAVIORAL: Tell me about a time you led a critical infrastructure

```text
migration.

Category: Behavioral — Leadership / STAR Format
Situation: Our company needed to migrate a monolithic application from on-premise VMware to
AWS within 3 months to avoid a $500K data center renewal cost.

Task: I was assigned as the migration lead — responsible for infrastructure design, execution
plan, risk mitigation, and team coordination (5 engineers).

Action: I started with a 2-week discovery phase using AWS Application Discovery Service to
map all 45 servers and dependencies. I designed a phased lift-and-shift approach using AWS
MGN (Application Migration Service), followed by re-platforming to containers in Phase 2. I set
up a parallel environment in AWS, ran dark-launch testing for 3 weeks, and created a runbook
for each service migration with rollback steps.

Result: Completed migration 2 weeks ahead of schedule. Zero production incidents during
cutover. Phase 2 re-platforming to EKS reduced compute costs by 45%. The migration saved
$470K in year 1 and became a template for 2 more migrations across the organization.
```

<sub>Source: top20devopsquestions</sub>

## 838. How do you design and implement IAM and cloud security best practices?

```text
Category: Technical — Cloud Security / IAM

I follow the principle of least privilege religiously. My security framework:

- AWS: IAM roles per service (never shared). SCPs at org level. CloudTrail + GuardDuty +
Security Hub enabled across all accounts.
- Azure: RBAC with custom roles. Managed Identities for service-to-service auth. Azure Policy
for compliance enforcement.
- Network: Private endpoints for all PaaS services. NSGs/Security Groups with deny-all default.
WAF in front of public endpoints.
- Secrets: Never in code or env vars — always Key Vault / Secrets Manager with IAM-based
access.
- Scanning: tfsec and checkov in CI to catch misconfigs before deploy.

Real-Time Example: Led a cloud security hardening project for an Azure environment before a
PCI-DSS audit. Implemented Azure Policy (deny public IPs for VMs), enabled Defender for
Cloud, and added checkov to all IaC pipelines. Reduced CIS benchmark failures from 147 to 3
in 6 weeks. Passed audit with zero major findings.
```

<sub>Source: top20devopsquestions</sub>

## 839. Check CloudTrail / Azure Activity Log — what was deployed or changed in the last 24 hours?

```text
3. Look for runaway autoscaling, forgotten large instances, data transfer charges, or NAT
Gateway overuse.
4. Set up Cost Anomaly Detection (AWS) or Budget Alerts (Azure) for next time.

Python — detect new large instances launched in last 24h:

            import boto3
            from datetime import datetime, timedelta, timezone

ec2 = boto3.client('ec2')
response = ec2.describe_instances(Filters=[
{'Name': 'launch-time', 'Values': [(datetime.now(timezone.utc)-
timedelta(days=1)).strftime('%Y-%m-%dT*')]}
])
for r in response['Reservations']:
for i in r['Instances']:
print(i['InstanceId'], i['InstanceType'], i['LaunchTime'])

Real-Time Example: A developer spun up a p3.16xlarge GPU instance ($24/hour) for a test and
forgot about it over a long weekend. My cost anomaly alert fired within 4 hours. The instance
was stopped within 5 hours of launch, saving $2,800.
```

<sub>Source: top20devopsquestions</sub>

## 840. How do you implement cloud cost optimization in AWS or Azure?

```text
Category: Technical — Cloud / Cost Optimization
Cost optimization is a continuous practice. My framework:

- Right-sizing: Analyze CloudWatch/Azure Monitor metrics to downsize over-provisioned
instances.
- Reserved Instances / Savings Plans: Automate RI recommendations using Cost Explorer
APIs.
- Auto-scaling: HPA/KEDA for Kubernetes; ASGs for EC2; Azure VMSS for VMs.
- Idle resource cleanup: Python + boto3/azure-sdk scripts to detect and schedule deletion.
- S3/Blob lifecycle policies: Move old data to cheaper tiers automatically.

Real-Time Example: At a logistics company, I ran a 3-month cost optimization initiative. I
identified 40 unattached EBS volumes (Python script), converted 15 dev environments to spot
instances, and set up S3 Intelligent-Tiering. Total savings: $28,000/month — a 35% reduction.
Presented the findings in a FinOps dashboard on Grafana.
```

<sub>Source: top20devopsquestions</sub>

