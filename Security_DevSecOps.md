# Security & DevSecOps Interview Questions

75 unique questions (duplicates across source PDFs removed).

---

## 1. What is SAST vs DAST?

```text
SAST (Static Application Security Testing) analyzes source code for vulnerabilities without executing it, run
early in CI. DAST (Dynamic Application Security Testing) tests a running application from the outside,
simulating real attacks — run later against a deployed staging environment.
```

<sub>Source: 100devopsinterview</sub>

## 2. What is the principle of 'shift-left security'?

```text
It means integrating security checks earlier in the development lifecycle — static analysis, dependency
scanning, and secret detection run at commit/PR time rather than only pre-production — catching
vulnerabilities cheaply before they reach production.
```

<sub>Source: 100devopsinterview</sub>

## 3. What is the difference between an AWS Security Group and a NACL?

```text
A Security Group is a stateful, instance-level firewall — return traffic is automatically allowed. A Network
ACL is a stateless, subnet-level firewall where you must explicitly allow both inbound and outbound rules,
evaluated in rule-number order.
```

<sub>Source: 100devopsinterview</sub>

## 4. What is MFA?

```text
Multi-Factor Authentication adds a second authentication layer (TOTP app, U2F key) in addition
to password/access key. It prevents unauthorized access even if credentials are leaked.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 5. You see a CVE in image scan via Trivy/SonarQube. What actions do you take?

```text
Docker Image CVE Remediation Checklist

1. Analyze the CVE

    • ✅ Identify CVE ID and severity (Critical, High, Medium, Low)
    • ✅ Note affected package/library and version
    • ✅ Review CVSS score and security advisory

2. Verify Exposure

    • ✅ Determine if the vulnerable component is actually used in the application
    • ✅ Prioritize CVEs based on:

             o Network exposure
             o Privilege level
             o Runtime usage

3. Check for Fixes / Updates

    • ✅ Look for upgraded versions of the package that resolve the CVE
    • ✅ Check official base image updates

4. Update the Docker Image

    • ✅ Update base image or package in your Dockerfile:

     FROM ubuntu:latest
     RUN apt-get update && apt-get upgrade -y <vulnerable-package>

    • ✅ Rebuild the image:

     docker build -t <image-name>:<tag> .

    • ✅ Rescan the image to ensure CVE is resolved:

     trivy image <image-name>:<tag>

5. Mitigation if Fix Not Available

    • ✅ Apply workarounds or configuration changes to reduce risk
    • ✅ Restrict access to vulnerable components via network policies
    • ✅ Use runtime security policies (AppArmor, seccomp, PodSecurityPolicies)

6. Document and Communicate

    • ✅ Record:
             o CVE ID

NAVEEN R                                                                        PAGE 11

             o Severity
             o Remediation steps taken
    • ✅ Notify security/compliance teams for critical vulnerabilities

7. Retest and Verify

    • ✅ Rescan the rebuilt image to confirm the CVE is gone
    • ✅ Validate CI/CD pipeline blocks vulnerable images from deployment

8. Continuous Monitoring

    • ✅ Integrate regular Trivy or other image scans in your CI/CD pipeline
    • ✅ Subscribe to CVE notifications for base images and libraries
    • ✅ Track and patch new vulnerabilities in future maintenance cycles

✅ Tip:

    • Critical CVEs in production should trigger immediate patching.
    • Medium or low-severity CVEs can be tracked for the next maintenance window.
```

<sub>Source: 2/devops-interview-part-04</sub>

## 6. Team needs to access secrets securely. How do you manage it?

```text
Here’s a structured approach to manage secrets securely for a team, especially in cloud-native and
DevOps environments:

1. Use a Secret Management Tool

    • ✅ Use dedicated secret management solutions rather than storing secrets in code or Git:
             o HashiCorp Vault
             o AWS Secrets Manager

    • ✅ Ensure secrets are encrypted at rest and in transit
```

<sub>Source: 2/devops-interview-part-04</sub>

## 7. What is compliance as code?

```text
Akhilesh Chaudhari  Page 33  TechShiksha

 Ans: Compliance as code encodes regulatory requirements (SOC 2, HIPAA, PCI-DSS,
 GDPR) as automated checks that run continuously. AWS implementation: Config Rules
 (detect non-compliant resources), Config Conformance Packs (bundle rules for
 compliance frameworks), Security Hub Standards (automated checks against CIS,
 PCI-DSS), and SCPs (preventive controls). Infrastructure is checked in CI/CD pipelines
 using tools like cfn-nag (CloudFormation security linting), Checkov (IaC scanning for
 Terraform/CloudFormation), and tfsec. Non-compliant resources trigger EventBridge
 rules for automatic remediation or ServiceNow tickets for manual review. Compliance
 dashboards in Security Hub show posture over time.
```

<sub>Source: 300 aws questions</sub>

## 8. What is DevSecOps?

```text
DevSecOps integrates security into every phase of DevOps — shifting security left
 and making it everyone's responsibility. Practices: SAST (Static Application Security
 Testing — CodeGuru Reviewer, SonarQube scan code in CI), DAST (Dynamic
 Application Security Testing — OWASP ZAP against running application in staging), SCA
 (Software Composition Analysis — Snyk, OWASP Dependency-Check for vulnerable
 libraries), IaC Scanning (Checkov, cfn-nag for CloudFormation, tfsec for Terraform),
 Container Scanning (ECR Image Scanning, Trivy), Secrets Detection (git-secrets,
 truffleHog in pre-commit hooks). Security gates in CodePipeline fail builds on critical
 findings.
```

<sub>Source: 300 aws questions; 300 devops ; devops interview; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 9. How do you perform a security audit in a DevOps environment?

```text
Performing a security audit involves reviewing and assessing the
    security practices, configurations, and policies in a DevOps environment. Steps
    include:

• Reviewing access controls: Ensure that access permissions follow the principle of least
    privilege.

• Assessing configurations: Check the configuration of systems, applications, and
    network components for vulnerabilities.

• Analyzing logs: Review logs for suspicious activities and signs of security breaches.
• Conducting vulnerability scans: Use automated tools to scan for known vulnerabilities

    in the infrastructure and applications.
• Evaluating compliance: Ensure that the environment complies with relevant security

    standards and regulations.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 10. How do you manage secrets in a DevOps environment?

```text
Managing secrets involves securely storing and accessing sensitive
    information, such as API keys, passwords, and certificates. Best practices
    include:

• Using a secrets management tool: Tools like HashiCorp Vault, AWS Secrets Manager,
    and Azure Key Vault provide secure storage and access control.

• Encrypting secrets: Ensure secrets are encrypted both in transit and at rest.
• Limiting access: Use role-based access control (RBAC) to restrict access to secrets.
• Auditing access: Monitor and audit access to secrets to detect any unauthorized use.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 11. How do you use HashiCorp Vault for secrets management?

```text
To use HashiCorp Vault for secrets management:

- Install Vault: Set up a Vault server and configure storage and authentication
methods.

- Store secrets: Use the Vault CLI, API, or UI to store and manage secrets.
- Access secrets: Authenticate and retrieve secrets using Vault clients or
integrations with applications.

- Audit access: Monitor and audit access to secrets using Vault's audit
logging features.

- Rotate secrets: Automate secret rotation and lifecycle management to
ensure secrets remain secure.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 12. Explain the concept of least privilege and its importance in

```text
DevSecOps.

Answer: The principle of least privilege involves granting users and systems
the minimum level of access necessary to perform their tasks. It is important in
DevSecOps to reduce the risk of unauthorized access and limit the potential
impact of security breaches. Implementing least privilege helps ensure that if
an account is compromised, the attacker has limited access to sensitive
systems and data.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 13. What is threat modeling, and why is it important in DevSecOps?

```text
Threat modeling is the process of identifying, assessing, and
    mitigating potential security threats to a system. It is important in DevSecOps
    because it helps teams understand the security risks associated with their
    applications and infrastructure, allowing them to implement appropriate
    security measures early in the development lifecycle.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 14. Explain the concept of "Shift Left" in DevSecOps.

```text
"Shift Left" refers to the practice of integrating security and testing
         activities early in the software development lifecycle, rather than addressing
         them at the end.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 15. Name some tools used for security in DevOps.

```text
Tools used for security in DevOps include SonarQube, OWASP ZAP,
         Trivy, Snyk, and Clair.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 16. A security scan flags a critical CVE in a base image used across dozens of production services. How do you prioritize the response?

```text
Assess actual exploitability/exposure first (is the vulnerable component even reachable),
patch the highest-exposure, internet-facing services first, automate a base-image
rebuild and redeploy pipeline so the fix propagates everywhere, and add CVE scanning
as a CI gate to catch this earlier next time.
```

<sub>Source: 50 real time production</sub>

## 17. Security Incidents

```text
• Why it happens: Exposed IAM roles, open ports, unpatched images.
• How to fix: Follow least privilege IAM, patch regularly, scan images, enforce network

   policies.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 18. What are the important points to consider before selecting cloud computing?

```text
Cloud computing is a very good option for an organization to scale and outsource its software/hardware needs. But before selecting a cloud
provider it is important to consider following points:

         I. Security : One of the most important points is security of the data. We should ask the cloud provider about the options to keep
              data secure in cloud during transit and at rest.

        II. Data Integrity : Another important point is to maintain the integrity of data in cloud. It is essential to keep data accurate and
              complete in cloud environment.

       III. Data Loss : In a cloud environment, there are chances of data loss. So we should know the provisions to minimize the data loss. It
              can be done by keeping backup of data in cloud. Also there should be reliable data recovery options in case of data loss.

       IV. Compliance : While using a cloud environment one must be aware of the rules and regulations that have to be followed to use the
              cloud. There compliance issues with storing data of a user in an external provider’s location/servers.

        V. Business Continuity : In case of any disaster, it is important to create business continuity plans so that we can provide
              uninterrupted service to our end users.

       VI. Availability : Another important point is the availability of data and services in a cloud-computing environment. It is very important
              to provide high availability for a good customer experience.

      VII. Storage Cost : Since data is stored in cloud, it may be very cheap to store the data. But the real cost can come in transfer of data
              when we have to pay by bandwidth usage. So storage cost of data in cloud should also include the access cost of data transfer.

       VIII. Computing Cost : One of the highest costs of cloud is computing cost. It can be very high cost with the increase of scale. So
                cloud computing options should be wisely considered in conjunction with computing cost charged for them.
```

<sub>Source: adavance interview questions; quetions </sub>

## 19. Do you think Regulations and Legal Compliance is an important aspect of Cloud Computing?

```text
Yes, in Cloud Computing we are using resources that are owned by the Cloud provider. Due to this our data resides on the servers that can be
shared by other users of Cloud.

There are regulations and laws for handling user data. We have to ensure that these regulations are met while selecting and implementing a Cloud
computing strategy.

Similarly, if we are in a contract with a client to provide certain Service Level Agreement (SLA) performance, we have to implement the cloud
solution in such a way that there is no breach of SLA agreement due to Cloud provider’s failures.

For security there are laws that have to be followed irrespective of Cloud or Co-located Data center. This is in the interest of our end-customer as
well as for the benefit of business continuity.

With Cloud computing architecture we have to do due diligence in selecting Security and Encryption options in Cloud.
```

<sub>Source: adavance interview questions; quetions </sub>

## 20. What are the different areas of Security Management in cloud?

```text
Different areas of Security management in cloud are as follows:

         I. Identity Management : This aspect creates different level of users, roles and their credentials to access the services in cloud.
        II. Access Control : In this area, we create multiple levels of permissions and access areas that can be given to a user or role for

              accessing a service in cloud environment.

       III. Authentication : In this area, we check the credentials of a user and confirmthat it is the correct user. Generally this is done by
              user password and multi-factor authentication like-verification by a one-time use code on cell phone.

       IV. Authorization : In this aspect, we check for the permissions that are given to a user or role. If a user is authorized to access a
              service, they are allowed to use it in the cloud environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 21. What are the important things to care about in Security in a cloud environment?

```text
In a cloud-computing environment, security is one of the most important aspects.

With growing concern of hacking, every organization wants to make its software system and data secure. Since in a cloud computing environment,
Software and hardware is not on the premises of an organization, it becomes more important to implement the best security practices.

Organizations have to keep their Data most secure during the transfer between two locations. Also they have to keep data secure when it is stored
at a location. Hackers can hack into application or they can get an unauthorized copy of the data. So it becomes important to encrypt the data
during transit as well as during rest to protect it from unwanted hackers.
```

<sub>Source: adavance interview questions; quetions </sub>

## 22. What is Multi-factor authentication?

```text
In security implementation, we use Multi-factor authentication (MFA). In MFA, a user is authenticated by multiple means
before giving access to a resource or service. It is different from simple user/password based authentication.
The most popular implementation of MFA is Two-factor authentication. In most of the organizations, we use
username/password and an RSA token as two factors for authentication.
With MFA, the system becomes more secure and it cannot be easily hacked.
```

<sub>Source: adavance interview questions; quetions </sub>

## 23. What tools have you used to scan for vulnerabilities?

```text
OWASP Dependency-Check for known vulnerabilities in third-party libraries against the NVD database, SonarQube
for static code analysis catching code smells, vulnerabilities, and bugs, Trivy for scanning container images,
filesystems, and Git repositories, Aqua Security or Clair for container image scanning, Snyk for open-source library
and Docker image vulnerabilities integrated directly into CI/CD, Checkmarx for SAST on source code, and checkov
or terrascan specifically for scanning Terraform IaC for misconfigurations. Wiring all of these into the pipeline is what
actually gives a genuine shift-left security posture, catching issues from code through deployment.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 24. How do you integrate security into the DevOps lifecycle (DevSecOps)?

```text
During planning, security requirements and threat modeling are considered up front. During coding, secure coding
practices and code analysis catch issues early. During build, automated static analysis runs in CI. During test,
vulnerability scanning covers the application and infrastructure. At deploy, IaC scanners check for misconfigurations.
And in operation, continuous monitoring and alerting catch anomalies, with automated incident detection closing the
loop.

          KEY POINTS TO MENTION
          • Plan → code → build → test → deploy → operate → monitor, security embedded at every stage
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 25. What are the advantages of using Trivy?

```text
Simple to install and use, fast scanning, comprehensive coverage across multiple artifact types -- images,
filesystems, Git repos -- a continuously updated vulnerability database, and easy integration into CI/CD for
automated, repeatable security checks.

          KEY POINTS TO MENTION
          • Simplicity, speed, comprehensive coverage, continuous updates, easy CI/CD integration
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 26. How do Symmetric and Asymmetric Encryption support DevOps?

```text
Symmetric encryption uses one shared key and is fast, which is why it's used for bulk data encryption once a
connection is established. Asymmetric encryption uses a public/private key pair and is slower but solves the
key-exchange problem securely -- both work together in protocols like TLS and SSH, which I rely on constantly for
securing data in transit.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 27. How does Trivy work?

```text
It analyzes the image to identify its OS packages and language dependencies, checks those against its vulnerability
database, and generates a report detailing findings -- severity, description, remediation guidance.

          KEY POINTS TO MENTION
          • Image analysis → vulnerability database check → detailed report
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 28. What are the security features in Nexus Repository Manager?

```text
User authentication support for LDAP and Crowd, role-based access control for who can access or modify
repositories, SSL support for secure communication, and audit logs tracking user actions for security and compliance
purposes.

                 How can you monitor the health and performance of Nexus Repository
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 29. How do Security Groups work in AWS?

```text
Security Groups are stateful, instance-level virtual firewalls -- I define allow rules for inbound and outbound traffic,
and because they're stateful, a response to an allowed inbound request is automatically permitted outbound without
needing a matching explicit rule.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 30. What is the difference between Trivy and other vulnerability scanners?

```text
Trivy stands out for ease of use with minimal setup, comprehensive coverage of both OS packages and application
dependencies in one tool, fast lightweight performance suited to CI/CD, and a frequently updated vulnerability
database that keeps results current.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 31. What is an Application Security Group (ASG)?

```text
ASGs let me group VMs logically for simplified NSG rule management -- instead of writing rules against individual
IPs, I can write a rule against an application tier's ASG and add or remove VMs from that group without touching the
NSG rules themselves.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 32. What types of vulnerabilities can Trivy detect?

```text
OS package vulnerabilities across distributions like Ubuntu or Alpine, language-specific vulnerabilities in npm,
Python, or Ruby dependencies, misconfigurations in infrastructure-as-code files, and known vulnerabilities in
third-party libraries.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 33. How can you install Trivy?

```text
On macOS, brew install aquasecurity/trivy/trivy. Alternatively, download the release binary directly with wget and
move it to /usr/local/bin, or run it as a Docker image if you'd rather not install anything locally.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 34. How can you suppress specific vulnerabilities in Trivy?

```text
trivyignore file lists CVE identifiers to exclude from results, one per line -- useful for documented, reviewed
exceptions rather than genuinely ignoring real risk.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 35. Can Trivy scan local file systems and Git repositories?

```text
Yes -- trivy fs scans a local directory, and trivy repo scans a Git repository directly, both against the same
vulnerability database used for image scans.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 36. How can you run a basic scan with Trivy?

```text
trivy image scans a Docker image -- for example, trivy image nginx:latest scans the latest official nginx image for
known vulnerabilities.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 37. What is the difference between security groups and network access control list?

```text
Security Groups                                  Network access control list

Can control the access at the instance level     Can control access at the subnet level

Can add rules for “allow” only                   Can add rules for both “allow” and “deny”

Evaluates all rules before allowing the traffic  Rules are processed in order number when
                                                 allowing traffic.

Can assign unlimited number of security groups Can assign upto 5 security groups.

Statefull filtering                              Stateless filtering
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 38. What are security groups?

```text
Security groups acts as a firewall that contains the traffic for one or more instances. You can
associate one or more security groups to your instances when you launch then. You can add rules to
each security group that allow traffic to and from its associated instances. You can modify the rules of
a security group at any time, the new rules are automatically and immediately applied to all the
instances that are associated with the security group
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 39. An created a key in the oregon region to encrypt of my data in North Virginia region for security purposes. I added to two users to the key and the external AWS accounts. I wanted to

```text
encrypt an the object in S3, so when I was tried, then key that I just created is not listed.What
could be reason&solution?

Answer:The Key should be working in the same region.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 40. You have an EC2 instance that has an unencrypted volume. You want to create another encrypted volume from this unencrypted volume. Which of the following steps can achieve this?

```text
Just simply create a copy of the unencrypted volume, you will have the option to encrypt the
volume.
Create a snapshot of the unencrypted volume and then while creating a volume from the
snapshot you can encrypt it
Create a snapshot of the unencrypted volume (applying encryption parameters), copy the
snapshot and create a volume from the copied snapshot
This is not possible, once a volume is unencrypted, there is no way to create an encrypted
volume from this
Ans: Create a snapshot of the unencrypted volume (applying encryption parameters), copy
the snapshot and create a volume from the copied snapshot
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 41. You have chosen a windows instance with Classic and you want to make some change to the security group. How will these changes be effective?

```text
Security group rules cannot be changed
Changes are automatically applied to windows instances
Changes will be effective after rebooting the instance in that security group
Changes will be effective after 24-hours
Ans: Changes are automatically applied to windows instances
```

<sub>Source: aws/250awsinterview; aws/AWS Interview Questions & Answers; aws/AWS-2</sub>

## 42. Which of the following is not a Part of Security groups?

```text
List of Protocols
B. List of Users
C. Ports
D. IP Address
The answer is: B
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 43. You are going to launched one instance with security group. While configuring security group, what are the things you have to select?

```text
Protocol and type
Port
Source
All of the above
Ans: Source
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 44. Security Group is a subnet level of security

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 45. Explain the principle of least privilege.

```text
AWS Interview Q&A For Top MNCs                                            25

Principle of Least Privilege grants minimum necessary permissions for a task.

Application:
- Users/roles: Only required permissions
- Services: Specific resources, not wildcards
- Conditions: IP restrictions, time-based access
- Regular audits: Remove unnecessary permissions

Example - Least Privilege for EC2 Service Role:

   { "Version": "2012-10-17", "Statement": [ { "Effect": "Allow", "Action":
   ["s3:GetObject"], "Resource": "arn:aws:s3:::app-bucket/data/*" }, {
   "Effect": "Allow", "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
   "Resource": "arn:aws:logs:us-east-1:123456789:log-group:/aws/ec2/app:*"
   } ]}

Benefits:
- Reduced blast radius on compromise
- Improved security posture
- Compliance with regulations
- Audit trail clarity
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC; devops over all/Ace Your DevOps Interview</sub>

## 46. Disk Encryption

```text
cryptsetup luksFormat /dev/sdX
```

<sub>Source: cloud_computing/comands</sub>

## 47. What is SAST (Static Application Security Testing)?

```text
a

m Analyzes source code without executing it. Tools: SonarQube, Semgrep, CodeQL, Bandit (Python),
Ver Gosec (Go). Catches SQL injection, hardcoded secrets, insecure deserialization.
d Q458. What is DAST (Dynamic Application Security Testing)?
vin Tests a running application by simulating attacks. Tools: OWASP ZAP, Burp Suite. Discovers
Ar vulnerabilities that only appear at runtime (XSS, authentication issues).
by Q459. What is SCA (Software Composition Analysis)?
ed Identifies vulnerabilities in open-source dependencies. Tools: Snyk, OWASP Dependency Check,
ar Trivy --security-checks vuln. Critical for Log4Shell-type vulnerabilities.
Prep Q460. What is a CVE?

Common Vulnerabilities and Exposures — a public database of known security vulnerabilities,
each with a unique ID (e.g., CVE-2021-44228 for Log4Shell) and severity score (CVSS).
```

<sub>Source: devops interview</sub>

## 48. What is Aqua Security?

```text
a

m An enterprise container security platform covering image scanning, runtime protection, secrets
Ver management, and Kubernetes network policies.
d Q472. What is conftest?
vin A tool for writing tests for configuration files (Kubernetes manifests, Terraform, Dockerfile) using
by Ar Open Policy Agent (OPA) Rego policies.
conftest test deployment.yaml

red Q473. What is terrascan?
epa A static code analyzer for IaC (Terraform, CloudFormation, Kubernetes) that detects security
Pr vulnerabilities and compliance violations.
```

<sub>Source: devops interview</sub>

## 49. What is OWASP ZAP?

```text
Zed Attack Proxy — a free, open-source DAST tool for finding security vulnerabilities in web

applications. Can be run in CI pipelines in headless mode.    a

rm docker run -t owasp/zap2docker-stable zap-baseline.py -t
Ve https://staging.myapp.com
d Q509. What is Chaos Monkey?
rvin Netflix's tool that randomly terminates production instances to test system resilience. The original
by A chaos engineering tool. Modern alternatives: Chaos Mesh, Litmus Chaos (Kubernetes-native).
```

<sub>Source: devops interview</sub>

## 50. What is falco?

```text
red A runtime security tool for Kubernetes. Detects anomalous behavior at runtime: unexpected
a processes, unauthorized file system writes, network connections from unexpected containers.
Prep Q467. What is a Software Bill of Materials (SBOM)?

A formal list of all components, dependencies, and their versions in a software artifact. Generated
by tools like Syft, CycloneDX. Increasingly required for supply chain security compliance.
```

<sub>Source: devops interview</sub>

## 51. What is software supply chain security?

```text
Securing the entire software delivery pipeline from source code to production. Covers: signed
commits, signed images, SBOM generation, dependency scanning, and SLSA (Supply-chain Levels
for Software Artifacts) compliance.

                                  a
```

<sub>Source: devops interview</sub>

## 52. What is the OWASP Top 10?

```text
The 10 most critical web application security risks: Broken Access Control, Cryptographic Failures,
Injection, Insecure Design, Security Misconfiguration, Vulnerable Components, Authentication
Failures, Integrity Failures, Security Logging Failures, SSRF.
```

<sub>Source: devops interview</sub>

## 53. What is Elasticsearch security (formerly X-Pack)?

```text
a Built-in security features: TLS encryption, user authentication, role-based access control, audit
by Arvind Verm logging, field-level security, and document-level security.

        Prepared

SECTION 9: ANSIBLE (30 Questions)
```

<sub>Source: devops interview</sub>

## 54. What is Snyk?

```text
A developer security platform that finds and fixes vulnerabilities in code, open-source
dependencies, containers, and IaC. Integrates natively with GitHub, GitLab, Jenkins, and IDEs.
```

<sub>Source: devops interview</sub>

## 55. What is the difference between Security Groups and NACLs?

```text
Security Groups (SGs): stateful firewall at the instance/ENI level. If you allow inbound traffic, the
return traffic is automatically allowed. Rules are 'allow only' — no explicit deny. Applied to EC2, RDS, Lambda
in VPC. NACLs (Network Access Control Lists): stateless firewall at the subnet level. Inbound and outbound
rules are evaluated independently. Supports both allow and deny rules, processed in order by rule number.
Use NACLs as a second layer of defence to block specific IP ranges at subnet level.
```

<sub>Source: 2/DevOps Shack _ AWS DevOps Interview Mastery; 300 aws questions; aws/AWS Interview Guide (Practical + Scenario Based) ; devops interview1</sub>

## 56. What are secrets management tools?

```text
HashiCorp Vault, AWS Secrets Manager, Kubernetes Secrets.
9. SRE & Reliability Engineering
```

<sub>Source: devops over all/1785088617045</sub>

## 57. What is a Zero Trust security model?

```text
o A model where no one is trusted by default, requiring strict identity verification.
```

<sub>Source: devops over all/1785088617045</sub>

## 58. What is OWASP?

```text
Open Web Application Security Project – provides security guidelines.
```

<sub>Source: devops over all/1785088617045</sub>

## 59. What is a DAST tool?

```text
o Dynamic Application Security Testing (e.g., OWASP ZAP, Burp Suite).
```

<sub>Source: devops over all/1785088617045</sub>

## 60. What is Shift-Left Security?

```text
Incorporating security early in the software development lifecycle.
```

<sub>Source: devops over all/1785088617045</sub>

## 61. What is a SAST tool?

```text
o Static Application Security Testing (e.g., SonarQube, Snyk).
```

<sub>Source: devops over all/1785088617045</sub>

## 62. How do you implement DevSecOps in a pipeline?

```text
o Integrate security scanning tools (SAST, DAST) into CI/CD.
```

<sub>Source: devops over all/1785088617045</sub>

## 63. How do you implement least privilege access in DevOps?

```text
o Use IAM roles, RBAC, and enforce MFA.
```

<sub>Source: devops over all/1785088617045</sub>

## 64. Encrypting and Decrypting Data

```text
● Using cryptography to encrypt and decrypt: python from cryptography.fernet import Fernet # Generate a key key = Fernet.generate_key() cipher_suite = Fernet(key) # Encrypt encrypted_text = cipher_suite.encrypt(b'Secret Data') # Decrypt decrypted_text = cipher_suite.decrypt(encrypted_text) print(decrypted_text.decode())
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 65. Security Tools

```text
Security must be baked into DevOps. These are must-use tools for secrets and
scanning.

Command                         Description

snyk test                       Scan dependencies

trivy image <image>             Scan Docker image

gitleaks detect                 Detect secrets in Git

checkov -d .                    Scan IaC files

vault kv put secret/db          Store secret in Vault
password=pass

vault kv get secret/db          Retrieve secret

kubectl create secret generic creds Create K8s secret

kubectl describe secret creds   Inspect secret

openssl genrsa -out key.pem 2048 Generate RSA key

certbot certonly --standalone   Get TLS cert
```

<sub>Source: devops over all/DevOps Cheat Sheet </sub>

## 66. Best Practices for Security and Optimization

```text
● Minimize Image Size: Use smaller base images like alpine or slim, and
       multi-stage builds to reduce the final image size.
   ● Use a Non-root User: Always run applications as a non-root user to enhance
       security.

   ● Pin Versions: Avoid using the latest tag for images. Use specific versions to
       ensure predictable builds.

   ● Leverage Caching: Place frequently changing files (e.g., source code) after
       dependencies to take advantage of Docker's build cache.

   ● Avoid ADD Unless Necessary: Use COPY instead of ADD unless you need
       to fetch files from a URL or extract archives.

Docker Compose Commands

   ● docker-compose up: Start all services in the background
   ● docker-compose up -d: Start services in detached mode
   ● docker-compose up --build: Rebuild images before starting services
   ● docker-compose down: Stop and remove containers, networks, volumes
   ● docker-compose down -v: Remove volumes along with containers
   ● docker-compose stop: Stop running containers without removing them
   ● docker-compose start: Restart stopped containers
   ● docker-compose restart: Restart all containers
   ● docker-compose ps: List running containers
   ● docker-compose logs: Show logs from containers
   ● docker-compose logs -f: Follow container logs
   ● docker-compose exec <service> <cmd>: Execute a command inside a

       running container
   ● docker-compose run <service> <cmd>: Run a one-time command inside a

       service
   ● docker-compose config: Validate and view merged configuration
   ● docker-compose version: Show Docker Compose version

Docker Compose (docker-compose.yml) Example

version: '3.8'

services:

 app:

   image: my-app:latest

 container_name: my_app
 ports:

   - "8080:80"
 environment:
   - NODE_ENV=production
 volumes:
   - ./app:/usr/src/app
 depends_on:

   - db

db:
 image: postgres:latest
 container_name: my_db
 restart: always
 environment:
 POSTGRES_USER: user

   POSTGRES_PASSWORD: password
   POSTGRES_DB: mydatabase
 ports:
   - "5432:5432"
 volumes:
   - pgdata:/var/lib/postgresql/data

volumes:
 pgdata:

Key Directives

   ● version: Defines the Compose file format version
   ● services: Defines all application services
   ● image: Specifies the container image
   ● container_name: Names the container explicitly
   ● build: Specifies build context for Dockerfile
   ● ports: Maps container ports to host
   ● volumes: Mounts persistent storage
   ● environment: Passes environment variables
   ● depends_on: Specifies dependencies between services
   ● restart: Defines restart policy (always, unless-stopped, on-failure)

General Docker Compose Structure

version: '3'

services:

service_name:

image: <image-name> # The image to use

build: .       # Path to the Dockerfile if you need to build the image

container_name: <name> # Container name (optional)

ports:

- "<host-port>:<container-port>" # Exposing ports

environment:

- VAR_NAME=value # Set environment variables

volumes:

- <host-path>:<container-path> # Mount volumes for persistent data

depends_on:

- other_service  # Define service dependencies

networks:

- <network-name> # Assign the service to a network

Docker Compose Example Configurations

   1. Python (Flask) + Redis Example:
version: '3'
services:
 web:

   build: ./app
   ports:

    - "5000:5000"
   environment:

    - FLASK_APP=app.py
    - FLASK_ENV=development
   volumes:
    - ./app:/app
   networks:
    - app_network

redis:

   image: "redis:alpine"
   networks:

    - app_network

networks:
 app_network:
   driver: bridge

   2. Node.js (Express) + MongoDB Example:
version: '3'
services:
 app:

   build: ./node-app
   ports:

    - "3000:3000"
   environment:
    - MONGO_URI=mongodb://mongo:27017/mydb
   depends_on:
    - mongo
   networks:

    - backend

 mongo:

   image: mongo:latest
   volumes:
    - mongo_data:/data/db
   networks:

    - backend

networks:
 backend:
   driver: bridge

volumes:
 mongo_data:

   3. Nginx + PHP (Laravel) Example:
version: '3'
services:
 nginx:

   image: nginx:alpine
   volumes:

    - ./nginx.conf:/etc/nginx/nginx.conf
    - ./html:/usr/share/nginx/html
   ports:
    - "8080:80"

   depends_on:
    - php
   networks:
    - frontend

 php:
   image: php:8.0-fpm
   volumes:
    - ./html:/var/www/html
   networks:

    - frontend

networks:
 frontend:
 driver: bridge

Best Practices
   ● Use Versioning: Always specify a version for Docker Compose files (e.g.,
       version: '3')
   ● Define Volumes: Use named volumes for persistent data (e.g., database
       storage)
   ● Environment Variables: Use environment variables for configuration (e.g.,
       database connection strings)
   ● Use depends_on: Ensure proper start order for dependent services
   ● Custom Networks: Use custom networks for better service communication
       management
   ● Avoid latest Tag: Always use specific version tags for predictable builds

Advanced Options
   ● Build Arguments: Pass information during the image build process

build:
 context: .
 args:
   NODE_ENV: production

   ● Health Checks: Add health checks to monitor service status
services:
 web:

   image: my-web-app
   healthcheck:

    test: ["CMD", "curl", "-f", "http://localhost/health"]
    interval: 30s
    retries: 3

   ● Scaling Services: Scale services using the command
docker-compose up --scale web=3

   ● Kubernetes (K8s)
1. Kubernetes Basics

kubectl cluster-info – Display cluster information
kubectl get nodes – List all nodes in the cluster
kubectl get pods – List all pods in the current namespace
kubectl get services – List all services
kubectl get deployments – List all deployments

2. Managing Pods
kubectl run my-pod --image=nginx – Create a pod with Nginx
kubectl delete pod my-pod – Delete a pod
kubectl logs my-pod – View pod logs
kubectl exec -it my-pod -- /bin/sh – Access a pod’s shell

3. Managing Deployments
kubectl create deployment my-deploy --image=nginx – Create a deployment
kubectl scale deployment my-deploy --replicas=3 – Scale deployment to 3 replicas
kubectl rollout status deployment my-deploy – Check rollout status
kubectl rollout undo deployment my-deploy – Rollback to the previous version

4. Managing Services
kubectl expose deployment my-deploy --type=NodePort --port=80 – Expose
deployment as a service
kubectl get svc – List services
kubectl describe svc my-service – Get service details

5. Namespaces

kubectl get ns – List all namespaces
kubectl create namespace dev – Create a new namespace
kubectl delete namespace dev – Delete a namespace

6. ConfigMaps & Secrets
kubectl create configmap my-config --from-literal=key=value – Create a
ConfigMap
kubectl get configmap – List ConfigMaps
kubectl create secret generic my-secret --from-literal=password=12345 – Create a
secret
kubectl get secrets – List secrets

7. Troubleshooting
kubectl get events – View cluster events
kubectl describe pod my-pod – Get detailed pod information
kubectl logs my-pod – View logs of a specific pod
kubectl top pod – Show resource usage of pods

8. Helm (Package Manager for Kubernetes)
helm repo add stable https://charts.helm.sh/stable – Add a Helm repo
helm install my-release stable/nginx – Install a Helm chart
helm list – List installed releases
helm delete my-release – Uninstall a release

Persistent Volumes & Storage

kubectl get pvc – List persistent volume claims
kubectl get pv – List persistent volumes
kubectl describe pvc <pvc> – Describe a persistent volume claim
kubectl delete pvc <pvc> – Delete a persistent volume claim

Autoscaling
kubectl autoscale deployment <deployment> --cpu-percent=50 --min=1 --max=10
– Enable autoscaling
kubectl get hpa – View horizontal pod autoscaler

Kubernetes Debugging
kubectl get events --sort-by=.metadata.creationTimestamp – Show events
kubectl describe pod <pod> – Show pod details
kubectl logs <pod> – Check logs
kubectl exec -it <pod> -- /bin/sh – Access pod shell

Kubernetes YAML Configurations
1. Pod
yaml
apiVersion: v1
kind: Pod
metadata:
name: my-pod
spec:

 containers:
   - name: nginx

    image: nginx:latest
    ports:
      - containerPort: 80

2. Deployment
yaml
apiVersion: apps/v1
kind: Deployment
metadata:
 name: my-deployment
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
      - name: nginx
       image: nginx:latest
       ports:
         - containerPort: 80

3. ReplicaSet
yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
 name: my-replicaset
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
      - name: nginx
       image: nginx:latest

4. Service (ClusterIP, NodePort, LoadBalancer)
ClusterIP (default)
yaml
apiVersion: v1
kind: Service
metadata:
 name: my-service
spec:
 selector:

   app: my-app
 ports:
   - protocol: TCP

    port: 80
    targetPort: 80

NodePort
yaml
apiVersion: v1
kind: Service
metadata:
 name: my-service
spec:
 selector:

   app: my-app
 type: NodePort
 ports:
   - protocol: TCP

    port: 80
    targetPort: 80
    nodePort: 30080

LoadBalancer
yaml
apiVersion: v1
kind: Service
metadata:

 name: my-service
spec:
 selector:

   app: my-app
 type: LoadBalancer
 ports:
   - protocol: TCP

    port: 80
    targetPort: 80

5. ConfigMap
yaml
apiVersion: v1
kind: ConfigMap
metadata:
 name: my-config
data:
 key1: value1
 key2: value2

6. Secret

yaml
apiVersion: v1
kind: Secret
metadata:
 name: my-secret
type: Opaque
data:
 password: cGFzc3dvcmQ= # Base64 encoded value

7. Persistent Volume (PV)
yaml
apiVersion: v1
kind: PersistentVolume
metadata:
 name: my-pv
spec:
capacity:

   storage: 1Gi
 accessModes:
   - ReadWriteOnce
 hostPath:

   path: /mnt/data

8. Persistent Volume Claim (PVC)
yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: my-pvc
spec:
 accessModes:

   - ReadWriteOnce
 resources:
   requests:

    storage: 500Mi
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 67. Container Image Scanning (Using Trivy)

```text
Introduction: This script scans Docker images for known vulnerabilities using
Trivy. It ensures that only secure images are deployed in production.
#!/bin/bash

# Image to scan
IMAGE_NAME="your-docker-image:latest"

# Run Trivy scan
trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE_NAME
if [ $? -eq 1 ]; then
 echo "Vulnerabilities found in image: $IMAGE_NAME"
 exit 1
else
 echo "No vulnerabilities found in image: $IMAGE_NAME"
fi
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 68. Security & Compliance

```text
• SonarQube (code analysis)
• Trivy (container vulnerability scanning)
• OWASP Dependency-Check
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 69. CI/CD Security

```text
• Sign artifacts (cosign, SLSA)
• Use least-privilege IAM roles
• Run SAST and DAST (Trivy, ZAP)

  Pipeline security is part of supply chain security.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 70. Explain how you would implement a secure secret management strategy for

```text
Docker containers deployed in a production environment.

Expected Answer:

    1. Avoid Embedding Secrets in Images: Never hardcode secrets in Dockerfiles or
         images.

    2. Docker Secrets: Use Docker Secrets to securely store and manage secrets. Docker
         Secrets are encrypted at rest and in transit. They are available only to services that are
         granted access.

    3. Environment Variables: Pass secrets as environment variables to containers. However,
         environment variables are not encrypted and can be exposed in certain situations.

    4. Dedicated Secrets Management Solutions: Use dedicated secrets management
         solutions like HashiCorp Vault, AWS Secrets Manager, or Azure Key Vault. These tools
         provide robust security features, including encryption, access control, and audit logging.

    5. Least Privilege: Grant containers only the necessary permissions and access to
         secrets.

    6. Rotation: Regularly rotate secrets to minimize the impact of a potential compromise.
    7. Auditing: Implement auditing to track access to secrets and identify potential security

         breaches.
```

<sub>Source: docker/Docker interview questions ; docker/Docker_Interview_Questions_Combined</sub>

## 71. How do you enforce security compliance in a Docker-based environment?

```text
- Use tools like Docker Bench for Security, Pod
Security Policies (Kubernetes), and apply RBAC for
access control.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 72. How do you scan a running container for security vulnerabilities?

```text
- Use tools like Trivy or Docker Scan.
```

<sub>Source: docker/Docker_Interview_Questions_Combined</sub>

## 73. How do you monitor security threats (e.g., failed login attempts)?

```text
• Security Logs: Monitor $JENKINS_HOME/logs/security.log for brute-force attacks.
    • Fail2Ban: Integrate with OS-level tools to block suspicious IPs.
    • Plugins: Use the SSH Monitoring Plugin to track SSH access to agents.
Example Groovy Script for Security Checks:
import hudson.security.*
def authStrategy = Jenkins.instance.getSecurityStrategy()
if (authStrategy instanceof GlobalMatrixAuthorizationStrategy) {
 println "RBAC is enabled."
} else {
 println "WARNING: Insecure security strategy!"
}

G. How do you ensure logs don’t expose sensitive data (e.g., credentials)?
Answer:

    • Masking: Use withCredentials to inject secrets and auto-mask them in logs.
    • Log Filters: Install the Mask Passwords Plugin to redact sensitive text.
    • Code Reviews: Enforce policies to prevent echo or print of secrets.
Pipeline Example:
withCredentials([string(credentialsId: 'api-key', variable: 'API_KEY')]) {
 sh 'curl -H "Authorization: Bearer $API_KEY" https://api.example.com' // $API_KEY is
masked
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 74. Explain how to integrate Jenkins with HashiCorp Vault for dynamic secrets management.

```text
Use the HashiCorp Vault Plugin:
    1. Configure Vault server details in Jenkins.
    2. Use withVault to fetch secrets dynamically:

stage('Fetch DB Creds') {
 steps {
  withVault(

   configuration: [vaultUrl: 'https://vault.example.com'],
   vaultSecrets: [[path: 'secret/db', secretValues: [
   [vaultKey: 'username', envVar: 'DB_USER'],
    [vaultKey: 'password', envVar: 'DB_PASS']
   ]]]
  ){
   sh 'echo "User: $DB_USER, Pass: $DB_PASS"'
  }
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 75. Your company has terminated a server administrator. What is the first thing as an administrator you should do to enhance the security?

```text
● Change the root password.
```

<sub>Source: linux/linux commands</sub>

