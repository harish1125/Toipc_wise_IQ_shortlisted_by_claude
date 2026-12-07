# Terraform Interview Questions

224 unique questions (duplicates across source PDFs removed).

---

## 1. How do you handle secrets in Terraform code?

```text
Never hardcode secrets in .tf files or commit them to version control. Use variables marked `sensitive = true`,
pull values from a secrets manager (Vault, AWS Secrets Manager) via data sources at runtime, and ensure state
files (which may contain sensitive values) are stored encrypted with restricted access.
```

<sub>Source: 100devopsinterview</sub>

## 2. What is state drift and how do you handle it?

```text
Drift happens when real infrastructure changes outside of Terraform (manual console edits, other tools). Run
`terraform plan` to detect drift, then either `terraform apply` to bring infra back in line with code, or `terraform
import`/update code to reflect the manual change as the new source of truth.
```

<sub>Source: 100devopsinterview</sub>

## 3. Explain Terraform modules and why you'd use them.

```text
Modules are reusable, self-contained groups of resources with defined inputs/outputs, similar to functions in
programming. They let you standardize infrastructure patterns (e.g., a 'VPC module' or 'AKS cluster module')
and reuse them across projects and environments.
```

<sub>Source: 100devopsinterview</sub>

## 4. Explain the purpose of terraform.tfstate locking.

```text
Locking prevents two people or pipeline runs from applying changes simultaneously, which could corrupt state
or cause conflicting resource modifications. Remote backends like S3+DynamoDB or Terraform Cloud handle
this automatically during plan/apply operations.
```

<sub>Source: 100devopsinterview</sub>

## 5. What is the difference between terraform plan and terraform apply?

```text
`plan` shows a preview of what changes will be made (create/update/destroy) without touching infrastructure —
used for review. `apply` executes those changes against real infrastructure, and by default re-runs a plan first for
confirmation.
```

<sub>Source: 100devopsinterview</sub>

## 6. How do you manage Terraform state in a team environment?

```text
Use a remote backend (S3 + DynamoDB for locking, Azure Storage with state locking, or Terraform Cloud) so
state is shared and locked to prevent concurrent writes, rather than relying on local state files that cause
conflicts and drift.
```

<sub>Source: 100devopsinterview</sub>

## 7. If you want to add an existing resource to the Terraform state file?

```text
Use the command:

terraform import <resource_address> <resource_id>
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 8. Explain Terraform workflow.

```text
• init downloads providers
        • plan shows changes
        • apply executes changes
   terraform init
   terraform plan
   terraform apply
```

<sub>Source: 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3</sub>

## 9. A Terraform apply failed. What next?

```text
PAGE 7

Terraform Apply Failure Troubleshooting Checklist

1. Examine the Error Message

   terraform apply

    • ✅ Identify the type of error:
             o Syntax / configuration error
             o Provider / API error
             o Resource conflict
             o Permission / IAM issue
             o Quota or limit exceeded

2. Check Terraform Plan

   terraform plan

    • ✅ Review what Terraform intends to create/change
    • ✅ Detect misconfigurations or missing variables
3. Validate Configuration

   terraform validate

    • ✅ Ensures Terraform files are syntactically correct and structurally valid
4. Review Variable Values

    • Ensure all required variables are provided:

     terraform plan -var 'variable_name=value'

    • ✅ Check terraform.tfvars and environment variables
5. Inspect State File

   terraform show
   terraform state list

    • ✅ Look for corrupted or out-of-sync state
    • ✅ Ensure resources are tracked correctly
6. Check Dependencies

    • ✅ Ensure dependent resources exist and are correctly referenced
    • ✅ Look for resource conflicts or missing modules

NAVEEN R

7. Refresh State

   terraform refresh
   terraform apply

    • ✅ Sync Terraform state with real infrastructure
8. Check Provider / API Limits

    • ✅ Ensure your user/service account has proper IAM permissions
    • ✅ Verify quotas or limits aren’t exceeded
9. Resolve Lock File Conflicts
    • ✅ Terraform may lock state for concurrency safety

     terraform force-unlock <LOCK_ID>

10. Apply in Small Steps
    • ✅ Apply modules incrementally to isolate failing resources
    • ✅ Use:

     terraform apply -target=<resource_name>

11. Enable Debug Logging

     TF_LOG=DEBUG terraform apply

    • ✅ Inspect detailed logs for API failures or resource errors
12. Rollback / Cleanup Partial Resources

     terraform destroy -target=<resource_name>

    • ✅ Avoid leaving orphaned resources incurring cost
```

<sub>Source: 2/devops-interview-part-04</sub>

## 10. Inspect and Repair State

```text
terraform state list
 terraform state show <resource>

• ✅ Identify problematic resources
• ✅ Remove corrupt resources if necessary:

 terraform state rm <resource>

• ✅ Re-import resources to state if needed:

 terraform import <resource> <id>
```

<sub>Source: 2/devops-interview-part-04</sub>

## 11. Use Infrastructure as Code

```text
• ✅ Manage infrastructure via Terraform, CloudFormation, or ARM templates
• ✅ Store IaC in versioned Git repositories
• ✅ Enables rapid recreation of environments during recovery
```

<sub>Source: 2/devops-interview-part-04</sub>

## 12. Validate Terraform Configuration

```text
terraform validate
     terraform plan

    • ✅ Ensure configuration matches restored state

NAVEEN R  PAGE 22

    • ✅ Check for drift between state and actual infrastructure
```

<sub>Source: 2/devops-interview-part-04</sub>

## 13. Backup Current State File

```text
cp terraform.tfstate terraform.tfstate.backup

 • ✅ Always create a manual backup before attempting recovery
 • ✅ For remote backends, download a copy to a safe location
```

<sub>Source: 2/devops-interview-part-04</sub>

## 14. Restore Previous Working State

```text
cp terraform.tfstate.previous terraform.tfstate

 • ✅ Use terraform state push if using remote backends
 • ✅ Ensure restored state matches the expected infrastructure
```

<sub>Source: 2/devops-interview-part-04</sub>

## 15. Enable State Locking & Versioning

```text
• ✅ Use remote backends with state locking
• ✅ Enable versioning to allow easy rollback
```

<sub>Source: 2/devops-interview-part-04</sub>

## 16. Your Terraform state file is corrupted. What can you do?

```text
Terraform State Corruption Recovery Checklist
```

<sub>Source: 2/devops-interview-part-04</sub>

## 17. Explain drift detection in IaC.

```text
Configuration drift occurs when manually applied changes cause resources to
 differ from their IaC-defined state. Drift detection identifies these discrepancies.
 CloudFormation: Stack Detect Drift shows drifted resources and property-level
 differences. Terraform: terraform plan shows differences between state and actual
 resources. AWS Config continuously monitors and alerts on configuration changes.
 Best practices to prevent drift: block console access via SCPs (Service Control Policies),
 enforce all changes via pull requests, use Config Rules to auto-remediate drift, and run
 drift detection nightly with alerts to the operations team.
```

<sub>Source: 300 aws questions</sub>

## 18. What is Terraform remote state and why is it important?

```text
By default, Terraform stores state locally — problematic for teams (conflicts, loss).

Remote state stores the tfstate file in a shared location. AWS setup: S3 bucket for state

storage + DynamoDB table for state locking. Configure in backend block: backend "s3" {

bucket="my-tfstate",   key="prod/terraform.tfstate",          region="us-east-1",

dynamodb_table="terraform-locks" }. Benefits: team collaboration, state locking

(prevents concurrent apply), state history (S3 versioning), secure access via IAM.

Workspaces allow separate state per environment using one configuration.
```

<sub>Source: 300 aws questions</sub>

## 19. Explain Terraform modules.

```text
Modules are reusable Terraform configurations — packages of resources that can
 be called with different inputs. A module has inputs (variables), outputs, and resources.
 Example: a VPC module accepts cidr_block and environment variables, creates VPC,
 subnets, route tables, and outputs vpc_id and subnet_ids. Call it: module "vpc" { source
 = "./modules/vpc", cidr_block = "10.0.0.0/16" }. Public modules are available in the
 Terraform Registry (e.g., terraform-aws-modules/vpc/aws). Modules promote DRY
 (Don't Repeat Yourself) principles and organizational standards.
```

<sub>Source: 300 aws questions; Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops interview1; devops over all/Ace Your DevOps Interview</sub>

## 20. How do you use Terraform for multi-cloud deployments?

```text
To use Terraform for multi-cloud deployments:

- Define providers: Configure multiple cloud providers (e.g., AWS, Azure,
Google Cloud) in the Terraform configuration.

- Write infrastructure code: Define the infrastructure resources for each
provider in .tf files.

- Initialize Terraform: Run terraform init to initialize the working directory
and download provider plugins.

- Plan and apply changes: Use terraform plan to generate an execution
plan and terraform apply to provision resources across multiple clouds.
- Manage infrastructure: Use Terraform commands to update, scale, or
destroy infrastructure resources in a consistent manner across different cloud
providers.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 21. How do you use Terraform for infrastructure provisioning?

```text
To use Terraform for infrastructure provisioning:

• Write configuration files: Create .tf files to define the desired state of your
    infrastructure using the Terraform language.

• Initialize Terraform: Run terraform init to initialize the working directory and
    download provider plugins.

• Plan infrastructure changes: Use terraform plan to generate and review an
    execution plan for the desired changes.

• Apply changes: Execute terraform apply to provision the defined infrastructure.

• Manage infrastructure: Use Terraform commands to update, scale, or destroy
    infrastructure as needed.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 22. What is Infrastructure as Code (IaC), and how does it differ from traditional infrastructure management?

```text
Infrastructure as Code (IaC) is the practice of managing and
         provisioning computing infrastructure through machine-readable
         configuration files, rather than physical hardware configuration or interactive
         configuration tools. Unlike traditional infrastructure management, IaC allows
         for automated and consistent deployment of infrastructure, making it easier to
         scale and manage environments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 23. Explain the role of Terraform in DevOps.

```text
Terraform is an open-source Infrastructure as Code (IaC) tool that
         allows users to define and provision data center infrastructure using a high-
         level configuration language. It supports multiple cloud providers and
         automates the process of infrastructure setup, ensuring consistent and
         repeatable deployments.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 24. 50 Production-Level DevOps Scenario Q&A | Muhammad Tayyab | linkedin.com/in/mtayyabsattar A 'terraform apply' is hanging for 20 minutes on a resource that normally takes seconds. What do you do?

```text
Check the cloud provider's console/API directly for the resource's actual status — it may
be stuck waiting on a dependency (e.g. an RDS instance in a modify state) — and check
Terraform's provider logs (TF_LOG=debug) for what API call it's actually blocked on
before deciding whether to cancel.
```

<sub>Source: 50 real time production</sub>

## 25. Your Terraform state file got out of sync with real infrastructure (someone made a manual console change). How do you fix it?

```text
Run 'terraform plan' to see the drift, then either import the manually-created resource
with 'terraform import' if it should be managed, or update the manual change to match
code if it was a mistake. Going forward, restrict console access for resources under
Terraform management.
```

<sub>Source: 50 real time production</sub>

## 26. A teammate ran 'terraform apply' and it deleted a production resource nobody intended to remove. How do you prevent this?

```text
Enforce mandatory 'terraform plan' review in CI/PR before any apply, use remote state
with locking (S3 + DynamoDB) to avoid concurrent conflicting changes, add lifecycle {
prevent_destroy = true } on critical resources, and restrict who can run apply directly
against production.
```

<sub>Source: 50 real time production</sub>

## 27. How do you manage secrets (like DB passwords) that Terraform needs, without putting them in plain text in your .tf files or state?

```text
Pull secrets at apply time from a secrets manager (AWS Secrets Manager/Vault data
source) rather than hardcoding them, mark sensitive variables with sensitive = true, and
store state in an encrypted backend since Terraform state itself can contain secret
values in plain text.
```

<sub>Source: 50 real time production</sub>

## 28. How do you structure Terraform for multiple environments (dev/staging/prod) safely?

```text
Use separate state files per environment (via workspaces or separate backend keys),
share reusable logic through modules, and keep environment-specific values in
separate .tfvars files so a mistake in dev config can never accidentally apply to prod.
```

<sub>Source: 50 real time production</sub>

## 29. Can you explain the “infrastructure as code” (IaC) concept?

```text
As the name indicates, IaC mainly relies on perceiving infrastructure in the same way
as any code which is why it is commonly referred to as “programmable
infrastructure”. It simply provides means to define and manage the IT infrastructure
by using configuration files.

                                                                                                 DevOps Interview Questions

This concept came into prominence because of the limitations associated with the
traditional way of managing the infrastructure. Traditionally, the infrastructure was
managed manually and the dedicated people had to set up the servers physically.
Only a er this step was done, the application would have been deployed. Manual
configuration and setup were constantly prone to human errors and inconsistencies.

This also involved increased cost in hiring and managing multiple people ranging
from network engineers to hardware technicians to manage the infrastructural tasks.
The major problem with the traditional approach was decreased scalability and
application availability which impacted the speed of request processing. Manual
configurations were also time-consuming and in case the application had a sudden
spike in user usage, the administrators would desperately work on keeping the
system available for a large load. This would impact the application availability.

IaC solved all the above problems. IaC can be implemented in 2 approaches:

      Imperative approach: This approach “gives orders” and defines a sequence of
      instructions that can help the system in reaching the final output.
      Declarative approach: This approach “declares” the desired outcome first based
      on which the infrastructure is built to reach the final result.
```

<sub>Source: 300 devops ; Important DevOps Interview Questions; devops interview1; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview; devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 30. What are the best practices for infrastructure automation using Terraform?

```text
• Use remote state with locking (S3+DynamoDB, Azure Storage, Terraform Cloud) —
      never rely on local state files in a team setting.

• Separate state per environment/blast radius (e.g., per environment or per logical
      stack — network, platform, app) rather than one giant monolithic state file, to limit the
      impact of mistakes and reduce plan/apply time.

• Use modules for reusable, versioned building blocks; pin module versions rather than
      tracking a branch.

• Pin provider and Terraform versions (required_providers,
      required_version) for reproducibility.

• Never hardcode secrets — pull from a secret manager (Vault, AWS Secrets Manager,
      Azure Key Vault) or environment variables, and mark sensitive outputs/variables with
      sensitive = true.

• Always review terraform plan output (ideally posted automatically in a PR)
      before apply; use CI/CD (Atlantis, Terraform Cloud, GitHub Actions) to enforce plan-
      then-approve-then-apply workflows rather than applying from laptops.

• Use workspaces or directory-per-environment consistently — pick one pattern and
      stick to it.

• Enforce policy-as-code (Sentinel, OPA/Conftest, or checkov/tfsec static scanning)
      to catch non-compliant resources (public S3 buckets, open security groups) before
      apply.

• Keep configuration DRY but explicit — favor clarity over overly clever dynamic
      blocks/loops that are hard to reason about.

• Tag/label everything for cost allocation and ownership tracking.
• Avoid terraform destroy/broad refactors on shared state without a plan

      review, and use -target sparingly (it’s a troubleshooting tool, not a workflow).
• Regularly run terraform plan on a schedule (drift detection) so

      manual/console changes are caught rather than silently diverging from code.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 31. How can Terraform be used to extract or manage infrastructure data in Azure and AWS?

```text
• Managing (provisioning) infrastructure: Terraform uses the azurerm provider
      (Azure) and aws provider (AWS) to declaratively define resources — VNets/VPCs,
      subnets, VMs/EC2 instances, AKS/EKS clusters, storage accounts/S3 buckets,
      IAM/RBAC roles — in .tf files. terraform plan shows the diff against real
      infrastructure, and terraform apply reconciles it.

• Extracting/reading existing data without managing it, via data sources (data
      "aws_vpc" "main" {}, data "azurerm_resource_group" "rg" {}), which
      query the provider API read-only and expose attributes (IDs, IPs, ARNs) for use
      elsewhere in the configuration — useful for referencing resources created outside
      Terraform (shared VPCs, existing resource groups).

• Importing existing resources into Terraform’s state with terraform import (or
      the newer declarative import block in Terraform ≥1.5), so infrastructure created
      manually or by another tool becomes Terraform-managed going forward.

• State inspection: terraform state list, terraform state show
      <resource>, and terraform show -json let you extract the current known
      configuration of every managed resource programmatically (useful for audits,
      dashboards, or feeding data into other tools).

• Remote state backends: storing state in Azure Storage (with blob leasing for
      locking) or AWS S3 + DynamoDB (for locking) lets multiple pipelines/teams read
      shared infrastructure outputs (terraform output) as inputs to other stacks — a
      common pattern for multi-layer environments (network stack → compute stack → app
      stack).

• Terraform Cloud/Enterprise or Atlantis add remote execution, policy-as-code
      (Sentinel/OPA), and a queryable API over all of the above for governance at scale.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 32. What is the purpose of the terraform workspace command?

```text
The terraform workspace command is used to create, select, and manage multiple
workspaces, allowing different states to be associated with the same configuration.

Example:

terraform workspace new dev
terraform workspace select dev

96. **How do you manage secrets

in Terraform?**

Secrets can be managed using environment variables, secure secret management services (e.g.,
AWS Secrets Manager), or Terraform's sensitive attribute.

Example:

resource "aws_secretsmanager_secret" "example" {

   name          = "example"

   description = "An example secret"

}

resource "aws_secretsmanager_secret_version" "example" {

   secret_id     = aws_secretsmanager_secret.example.id

   secret_string = jsonencode({

   username = "example_user"

   password = "example_password"

   })

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 33. What is the difference between count and for_each in Terraform?

```text
count is used to create multiple instances of a resource, while for_each is used to iterate over a
map or set of values to create multiple instances.

Example (count):

resource "aws_instance" "example" {

   count             =3

   ami               = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

}

Example (for_each):

resource "aws_instance" "example" {

   for_each          = toset(["instance1", "instance2"])

   ami               = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

   tags = {

      Name = each.key

   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops interview; devops over all/Ace Your DevOps Interview</sub>

## 34. What are dynamic blocks in Terraform?

```text
Dynamic blocks in Terraform are used to generate multiple nested blocks within a resource or
module based on dynamic content.

Example:

resource "aws_security_group" "example" {

name      = "example-sg"

description = "Example security group"

dynamic "ingress" {
   for_each = var.ingress_rules
   content {
       from_port = ingress.value.from_port

         to_port   = ingress.value.to_port

         protocol = ingress.value.protocol

         cidr_blocks = ingress.value.cidr_blocks

      }

   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 35. How does Terraform manage dependencies?

```text
Terraform uses a dependency graph to manage dependencies between resources. It
automatically understands the order of operations needed based on resource dependencies.

Example:

resource "aws_instance" "web" {

   ami          = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

   subnet_id    = aws_subnet.example.id

}

resource "aws_subnet" "example" {

   vpc_id       = aws_vpc.example.id

   cidr_block   = "10.0.1.0/24"

}

resource "aws_vpc" "example" {
   cidr_block = "10.0.0.0/16"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 36. How do you use loops in Terraform?

```text
Loops in Terraform can be implemented using the count and for_each meta-arguments, as
well as the for expression in variable assignments.

Example:

variable "instance_names" {
   type = list(string)
   default = ["instance1", "instance2"]

}

resource "

aws_instance" "example" {

   for_each          = toset(var.instance_names)

   ami               = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

   tags = {

      Name = each.key

   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 37. What is the difference between local and remote backends in Terraform?

```text
Local backends store the state file on the local filesystem, while remote backends store the state
file in a remote storage service (e.g., S3, Consul).

Example (local backend):

terraform {
   backend "local" {
       path = "terraform.tfstate"
   }

}
Example (remote backend):

terraform {
   backend "s3" {
       bucket = "my-terraform-state"
       key = "global/s3/terraform.tfstate"
       region = "us-west-2"
   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 38. How do you reference data sources in Terraform?

```text
Data sources are referenced using the data block and can be used to fetch information about
existing infrastructure or services.

Example:

data "aws_ami" "example" {

   most_recent = true

   owners  = ["amazon"]

   filter {

       name = "name"
       values = ["amzn-ami-hvm-*"]
   }
}

resource "aws_instance" "example" {

   ami             = data.aws_ami.example.id

   instance_type = "t2.micro"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 39. How do you define and use maps in Terraform?

```text
Maps in Terraform are defined using the map type and can be used to store key-value pairs. They
are accessed using the key.

Example:

variable "ami_ids" {
   type = map(string)
   default = {
       us-east-1 = "ami-0c55b159cbfafe1f0"
       us-west-2 = "ami-0d5eff06f840b45e9"
   }

}

resource "aws_instance" "example" {

   ami    = var.ami_ids[var.region]

   instance_type = "t2.micro"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 40. How do you use conditional expressions in Terraform?

```text
Conditional expressions in Terraform are used to assign values based on conditions using the
ternary operator condition ? true_value : false_value.

Example:

variable "environment" {
   default = "dev"

}

resource "aws_instance" "example" {

   ami               = "ami-0c55b159cbfafe1f0"

   instance_type = var.environment == "prod" ? "t2.large" : "t2.micro"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 41. What are locals in Terraform and how do you use them?

```text
Locals in Terraform are used to define local values that can be reused within a module. They help
avoid repetition and make configurations more readable.

Example:

locals {

   instance_type = "t2.micro"

   ami_id        = "ami-0c55b159cbfafe1f0"

}

resource "aws_instance" "example" {

   ami           = local.ami_id

   instance_type = local.instance_type

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 42. How can you secure the state file in Terraform?

```text
State files can be secured by storing them in remote backends with proper access controls and
encryption, such as AWS S3 with server-side encryption and access control policies.

Example:

terraform {
   backend "s3" {
       bucket = "my-terraform-state"
       key = "global/s3/terraform.tfstate"
       region = "us-west-2"
       encrypt = true
   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 43. What are lifecycle blocks in Terraform?

```text
lifecycle blocks in Terraform are used to customize the lifecycle of a resource, such as creating
before destroying, ignoring changes, and preventing deletion.

Example:

resource "aws_instance" "example" {

   ami       = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

   lifecycle {
       create_before_destroy = true

   }
}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 44. What are provisioners in Terraform?

```text
Provisioners are used to execute scripts or commands on a local or remote machine as part of
the resource lifecycle.

Example:

resource "aws_instance" "example" {

   ami        = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

   provisioner "local-exec" {
       command = "echo ${self.public_ip} > ip_address.txt"

   }
}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 45. What is the difference between Terraform and other IaC tools like

```text
ible, Puppet, and Chef?

Terraform focuses on infrastructure provisioning, is declarative, and uses HCL. Tools like Ansible,
Puppet, and Chef focus on configuration management and are procedural.

Example:

resource "aws_instance" "example" {

   ami          = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 46. What are the main features of Terraform?

```text
Terraform's main features include Infrastructure as Code (IaC), execution plans, resource graphs,
change automation, and state management.

Example:

terraform {
   backend "s3" {
       bucket = "my-terraform-state"
       key = "global/s3/terraform.tfstate"
       region = "us-west-2"
   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 47. What is the difference between terraform output and output values in configuration?

```text
terraform output is a command that displays the output values of a Terraform configuration,
while output values in configuration are defined using the output block.

Example (command):

terraform output
Example (configuration):

output "instance_id" {
   value = aws_instance.example.id

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 48. What are Terraform Cloud and Terraform Enterprise?

```text
Terraform Cloud and Terraform Enterprise are commercial versions of Terraform that provide
collaboration, governance, and automation features.

Example:

terraform {
   backend "remote" {

       organization = "my-org"
       workspaces {

          name = "my-workspace"
       }
   }
}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 49. What is remote state and how do you configure it in Terraform?

```text
Remote state allows Terraform to store the state file in a remote storage backend, enabling team
collaboration and secure storage.

Example:

terraform {
   backend "s3" {
       bucket = "my-terraform-state"
       key = "global/s3/terraform.tfstate"
       region = "us-west-2"
   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 50. How do you use a Terraform backend?

```text
A backend is configured using the terraform block in the configuration file, specifying the
backend type and its configuration.

Example:

terraform {
   backend "s3" {
       bucket = "my-terraform-state"
       key = "global/s3/terraform.tfstate"
       region = "us-west-2"
   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops over all/Ace Your DevOps Interview</sub>

## 51. How do you handle provider dependencies in Terraform?

```text
Provider dependencies in Terraform are managed using the required_providers block in
the terraform block, specifying the version constraints.

Example:

terraform {
   required_providers {
       aws = {
          source = "hashicorp/aws"
          version = "~> 3.0"
       }
   }

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 52. How do you ignore changes to a resource attribute in Terraform?

```text
Changes to a resource attribute can be ignored using the ignore_changes argument in
a lifecycle block.

Example:

resource "aws_instance" "example" {

ami       = "ami-0c55b159cbfafe1f0"

instance_type = "t2.micro"

   lifecycle {
       ignore_changes = [ami]

   }
}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 53. What is a count parameter in Terraform?

```text
The count parameter in Terraform is used to create multiple instances of a resource based on a
specified number.

Example:

resource "aws_instance" "example" {

   count             =3

   ami               = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 54. How do you manage module versioning in Terraform?

```text
Module versioning in Terraform can be managed using the version argument in
the source attribute of a module block, typically in combination with a registry.

Example:

module "vpc" {
   source = "terraform-aws-modules/vpc/aws"
   version = "2.0.0"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 55. What is the Terraform Registry?

```text
The Terraform Registry is a public repository of Terraform modules and providers that can be
used to discover and use pre-built modules and providers.

Example:

module "vpc" {
   source = "terraform-aws-modules/vpc/aws"
   version = "2.0.0"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops interview</sub>

## 56. What are output values in Terraform and how are they used?

```text
Output values are used to extract information from the resources and make it accessible after
the apply phase. They can be used to output resource attributes.

Example:

output "instance_id" {
   value = aws_instance.example.id

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 57. How do you debug Terraform configurations?

```text
Debugging Terraform configurations can be done using the TF_LOG environment variable to set
the log level and the terraform console command to interact with the configuration.

Example:

export TF_LOG=DEBUG
terraform apply
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 58. Why is it important to manage the state file in Terraform?

```text
Managing the state file is crucial because it ensures consistency between the infrastructure's real
state and the configuration. It also enables features like change detection and planning.

Example:

terraform init
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 59. How do you import existing resources into Terraform?

```text
Existing resources can be imported using the terraform import command, which maps the
existing resource to a Terraform resource in the state file.

Example:

terraform import aws_instance.example i-1234567890abcdef0
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 60. How do you use output values across different modules in Terraform?

```text
Output values from one module can be referenced in another module by using the module's
output attributes.

Example:

module "vpc" {
   source = "./modules/vpc"

}

output "vpc_id" {
   value = module.vpc.vpc_id

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 61. How do you rename a resource in the state file?

```text
A resource can be renamed in the state file using the terraform state mv command, which
moves the state of a resource to a new address.

Example:

terraform state mv aws_instance.old_name aws_instance.new_name
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 62. What is the terraform import command used for?

```text
terraform import is used to import existing infrastructure into Terraform's state file, mapping
it to resources defined in the configuration.

Example:
terraform import aws_instance.example i-1234567890abcdef0
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 63. What is the purpose of the terraform state mv command?

```text
terraform state mv moves a resource in the state file to a new address, useful for renaming
resources without recreating them.

Example:

terraform state mv aws_instance.old_name aws_instance.new_name
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 64. How do you manage different environments (e.g., dev, prod) in Terraform?

```text
Different environments can be managed using workspaces or separate directories with different
variable files and state files.

Example:

terraform workspace new dev
terraform workspace new prod
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 65. What is the terraform apply command used for?

```text
terraform apply applies the changes required to reach the desired state of the configuration.
It executes the plan created by terraform plan.

Example:

terraform apply
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 66. How can you format Terraform configuration files?

```text
Terraform configuration files can be formatted using the terraform fmt command, which
formats the files according to the

Terraform style guide.

Example:
terraform fmt
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 67. What does the terraform plan command do?

```text
terraform plan creates an execution plan, showing what actions Terraform will take to achieve
the desired state defined in the configuration.

Example:

terraform plan
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 68. How do you use a lock file in Terraform?

```text
A lock file (.terraform.lock.hcl) is used to lock provider versions, ensuring consistency in
provider versions across different environments.

Example:

terraform init
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 69. What is the terraform destroy command used for?

```text
terraform destroy is used to destroy the infrastructure managed by Terraform. It removes all
the resources defined in the configuration.

Example:

terraform destroy
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 70. How do you generate and view a resource graph in Terraform?

```text
A resource graph can be generated using the terraform graph command and can be viewed
using tools like Graphviz.

Example:

terraform graph | dot -Tpng > graph.png
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 71. How do you perform a dry run in Terraform?

```text
A dry run in Terraform can be performed using the terraform plan command, which shows
the execution plan without making any changes.

Example:

terraform plan
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 72. What is the purpose of the terraform validate command?

```text
terraform validate is used to validate the syntax and configuration of the Terraform files
without creating any resources.

Example:

terraform validate
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 73. What is the terraform fmt command used for?

```text
terraform fmt formats the configuration files

to follow the Terraform style guide, making the code consistent and readable.

Example:

terraform fmt
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 74. How do you structure Terraform code for multiple environments?

```text
To test

Do you understand modular architecture?
Can you separate environments properly?
Do you know reusability best practices?

Response  @ Dr. Venkata Ramana

Reusable modules (VPC, EKS, RDS, IAM)
Separate folders per environment (dev/stage/prod)
Use terraform.tfvars for environment-specific values
Backend configuration separated per environment
Avoid overusing workspaces for strict production isolation

Use Case (Project Example)

In my project, we created reusable modules for various resources like VPC, EKS, IAM etc., and maintained
separate folders for dev and prod. This helped us deploy identical infrastructure with different
configurations while ensuring production isolation. It also reduced code duplication across environments.

  @ Dr. Venkata Ramana
```

<sub>Source: Terraform/5 Terraform Scenarios Every DevOps Engineer Must Know</sub>

## 75. What happens if someone manually changes infrastructure outside Terraform?

```text
To test

     Do you understand infrastructure drift?
     Can you detect and reconcile drift?
     Do you enforce IaC discipline?

Response  @ Dr. Venkata Ramana

Terraform detects drift during terraform plan
Use terraform refresh to sync state
Restrict manual console changes using IAM policies
Review plan output carefully before apply
Implement drift detection in CI/CD pipeline

Use Case (Project Example) (be prepared for multiple scenarios at high level)

In one instance, a security group rule was manually modified in the AWS console. During the next pipeline
run, terraform plan detected the drift, and we reconciled it through code. Post that, we restricted
console-level changes using IAM policies to enforce IaC discipline.

 @ Dr. Venkata Ramana
```

<sub>Source: Terraform/5 Terraform Scenarios Every DevOps Engineer Must Know</sub>

## 76. How do you safely deploy Terraform changes in production?

```text
@ Dr. Venkata Ramana

To test

Do you follow change management practices?
Have you integrated Terraform with CI/CD?
Do you understand controlled apply workflows?

Response  @ Dr. Venkata Ramana

      PR-based workflow for all changes
      Run terraform fmt and validate in pipeline
      Execute terraform plan in CI and review output
      Manual approval before terraform apply
      Restrict apply access to pipeline role only

Use Case (Project Example)

In our CI/CD pipeline, every Terraform change went through a pull request with terraform plan output
shared for review. Apply was executed only after manual approval and restricted to a dedicated IAM role.
This prevented accidental production changes and ensured controlled releases.
```

<sub>Source: Terraform/5 Terraform Scenarios Every DevOps Engineer Must Know</sub>

## 77. How do you manage Terraform state in production?

```text
To test

Do you understand remote backends?
Do you know state locking?
Have you handled state corruption?

Response  @ Dr. Venkata Ramana

Remote backend (majority firms store in S3 bucket)
State locking using DynamoDB
Versioning enabled on bucket
Separate state per environment (dev/stage/prod)
Access control using IAM

additionally, never commit .tfstate to Git

Use Case (Project Example)

In my project, we stored Terraform state in an S3 backend with DynamoDB locking to prevent concurrent modifications
during deployments. Versioning helped us recover the state when a pipeline run partially failed. We maintained separate
state files for dev and prod to ensure strict environment isolation.

  @ Dr. Venkata Ramana
```

<sub>Source: Terraform/5 Terraform Scenarios Every DevOps Engineer Must Know</sub>

## 78. How do you handle secrets in Terraform?

```text
To test

Do you understand security best practices?
Have you worked with secret managers?
Do you know how Terraform exposes sensitive
data?

Response  @ Dr. Venkata Ramana

Never hardcode secrets in .tf files
Use AWS Secrets Manager or SSM Parameter Store
Mark variables as sensitive = true
Avoid exposing secrets in outputs
Restrict access to state file (since it may store
secrets)

Use Case (Project Example)

In our production setup, database credentials were stored in AWS Secrets Manager and fetched using
data blocks in Terraform. We restricted state file access via IAM and avoided outputting any sensitive
values. This ensured secure secret handling during automated deployments.

 @ Dr. Venkata Ramana
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/5 Terraform Scenarios Every DevOps Engineer Must Know; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 79. State Management

```text
Manage and troubleshoot Terraform state.
    • terraform state list – List resources in state
    • terraform state show <resource> – Show resource details
    • terraform state pull – Download state from backend
    • terraform state push – Upload state to backend
    • terraform state mv <old> <new> – Move resource in state
    • terraform state rm <resource> – Remove resource from state
    • terraform state replace-provider <old> <new> – Replace provider
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet; devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 80. Planning

```text
Preview infrastructure changes before applying.
    • terraform plan – Generate execution plan
    • terraform plan -out=tfplan – Save plan to file
    • terraform plan -var="key=value" – Pass variables at runtime
    • terraform plan -var-file=vars.tfvars – Use variable file
    • terraform plan -target=resource.name – Plan specific resource

    • terraform plan -destroy – Preview destroy plan
    • terraform plan -refresh=false – Skip state refresh
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 81. Validation & Formatting

```text
Ensure configuration quality and consistency.
    • terraform validate – Validate configuration files
    • terraform validate -json – Validation output in JSON
    • terraform fmt – Format Terraform files
    • terraform fmt -recursive – Format files recursively
    • terraform fmt -check – Check formatting without modifying
    • terraform fmt -diff – Show formatting differences
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 82. Initialization

```text
Prepare the working directory and backend.
    • terraform init – Initialize Terraform working directory
    • terraform init -upgrade – Upgrade providers & modules
    • terraform init -reconfigure – Reconfigure backend settings
    • terraform init -backend=false – Initialize without backend
    • terraform init -migrate-state – Migrate state to a new backend
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 83. Apply

```text
Provision or update infrastructure.
    • terraform apply – Apply infrastructure changes
    • terraform apply tfplan – Apply saved plan
    • terraform apply -auto-approve – Skip confirmation
    • terraform apply -var-file=vars.tfvars – Apply with variables
    • terraform apply -target=resource.name – Apply specific resource
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 84. Workspaces

```text
Manage multiple environments (dev, stage, prod).
    • terraform workspace list – List workspaces
    • terraform workspace show – Show current workspace
    • terraform workspace new <name> – Create workspace
    • terraform workspace select <name> – Switch workspace
    • terraform workspace delete <name> – Delete workspace
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 85. Outputs

```text
Access output values from Terraform.
    • terraform output – Show all outputs

    • terraform output <name> – Show specific output
    • terraform output -json – Output in JSON format
    • terraform output -raw <name> – Display raw value
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 86. Providers & Modules

```text
Handle providers and reusable modules.
    • terraform providers – List required providers
    • terraform providers mirror <dir> – Mirror providers locally
    • terraform get – Download modules
    • terraform get -update – Update modules
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 87. Destroy

```text
Remove managed infrastructure safely.
    • terraform destroy – Destroy all resources
    • terraform destroy -auto-approve – Destroy without confirmation
    • terraform destroy -target=resource.name – Destroy specific resource
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 88. Terraform – Basics

```text
Core commands to understand Terraform installation and usage.
    • terraform version – Display installed Terraform version
    • terraform help – Show general help
    • terraform -help – List all available Terraform commands
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 89. Debugging & Logs

```text
Troubleshoot Terraform operations.
    • TF_LOG=TRACE terraform apply – Enable trace-level logs
    • TF_LOG=DEBUG terraform plan – Enable debug logs
    • TF_LOG_PATH=terraform.log terraform apply – Save logs to file
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 90. Refresh & Show

```text
Sync and inspect Terraform state.
    • terraform refresh – Update state from real infrastructure

    • terraform show – Display state or plan details
    • terraform show -json – Output details in JSON
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 91. Advanced / Rare Commands

```text
Used in special scenarios.
    • terraform taint <resource> – Mark resource for recreation
    • terraform untaint <resource> – Remove taint
    • terraform test – Run Terraform tests (new feature)
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 92. Cleanup (Manual)

```text
Local cleanup operations.
    • rm -rf .terraform – Remove Terraform cache
    • rm terraform.tfstate – Delete local state file
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 93. Import

```text
Bring existing infrastructure under Terraform management.
    • terraform import <resource> <id> – Import existing resource
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 94. Variables & Console

```text
Debug and test expressions interactively.
    • terraform console – Open interactive Terraform console
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 95. Lock & Recovery

```text
Handle state lock issues.
    • terraform force-unlock <LOCK_ID> – Force unlock state
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 96. Graph

```text
Visualize resource dependencies.
    • terraform graph – Generate dependency graph
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 97. Terraform Workflow (One-Line Summary)

```text
init → validate → plan → apply → state → destroy
```

<sub>Source: Terraform/Terraform Commands Cheat Sheet</sub>

## 98. If using VS code open terminal with path of the folder that has these files and in Linux terminal go to that folder.

```text
2. Run terraform init to initialize our formation. It will
      create a hidden folder “.terraform” and a file
      “.terraform.lock.hcl” which is created by HashiCorp and
      we are not supposed to do anything with it.

3. Run terraform fmt to format the documents in correct
   format (not needed every time).

4. Run terraform validate to check for validation of our
   configuration files if they are correctly configured then
   “Success” message will appear.

5. Run terraform plan and it will show the creation plan of
   the infrastructure.

6. Run terraform apply to create the infrastructure. If we use
   only terraform apply then it will prompt to enter a value
   as “yes” to proceed and to avoid that we can use
   terraform apply –auto-approve.

➢ As can be seen the creation plan is shown again, it shows
   “4 to add” then prompts to enter “yes” and at the end
   “Apply complete” with “4 resources added”.

➢ The output is also visible as “instance id” and “Its public
   IP”.

➢ The resources like key-pair and instance can be seen on
   AWS console.

➢ We asked to save the key pair locally so it is also saved in
   the same directory with the same name “terraform-key”.

➢ The other important thing is “terraform.tfstate” file is also
   created and if we run terraform apply again the it will
   check this file and if there are no changes then it will just
   refresh the resources.

➢ Let’s destroy these resources using terraform destroy –
   auto-approve.

   ➢ Plan will show “4 to destroy”, all those will be destroyed
      and “Destroy Complete” message will be displayed.

   ➢ Check AWS Console of EC2 instance and that instance
      will be terminated.

   ➢ Similarly, the key pair will disappear from console as well
      as local folder.

   ➢ Another important change that can be seen is, the
      “terraform.tfstate” file does not have the content that was
      there when apply was done but that information is saved
      in “terraform.tfstate.backup” file.

In this way, we covered basics of Terraform and also
performed a simple practical to create an instance, key-pair for
that and saved it to the local folder.
Terraform is a very powerful tool for Infrastructure creation
and its cloud version is used to maintain the version control
and avoid explicit usage of credentials in local machine.

                                       •••
```

<sub>Source: Terraform/Terraform Interview Q&A; Terraform/Terraform Interview Questions Answer; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 99. Resource block

```text
resource "aws_instance" "my_ec2" {

   • “aws_instance” is the Terraform resource type. It
      represents an EC2 instance in AWS.

   • “my_ec2” is the Terraform local name for this
      resource.

   • It’s how you refer to this EC2 instance elsewhere in
      your code.

Example: aws_instance.my_ec2.public_ip to get the public
IP.

   • Inside the Block:

b. ami    = var.ami

   • AMI ID used to boot the instance.
   • This comes from a variable so you can reuse the

      config with different images.

c. instance_type = var.instance_type

• EC2 instance size like t2.micro, t3.medium, etc.

d. key_name  = aws_key_pair.terraform_key.key_name

• Tells EC2 what key pair to use for SSH.
• Refers to the aws_key_pair resource we created

   (terraform_key).

e. tags = {

   Name = "TerraformEC2"

}

      • Tag helps identify the instance in the AWS Console.
✓ my_ec2, generated_key, terraform_key etc. are all local

   variables declared for resources created so that they can
   be referenced in other blocks.
✓ Every time you define a resource block, this local name
   needs to be mentioned.
```

<sub>Source: Terraform/Terraform Interview Q&A; Terraform/Terraform Interview Questions Answer</sub>

## 100. Variable

```text
➢ In variable block we mention variable block with word
   “variable” and name of the variable in quotes.

➢ The details of variable are written in “{}” and the
   attributes declared are type of variable such as string, int,
   etc, description of the variable and if needed then default
   value too.

➢ If any value is not mentioned for the variable in tfvars file
   then this default value is used.

3. tfvars:

➢ As mentioned earlier the values of type mentioned in
   variable are declared here. For example, we have put both
   ami ID and instance type in string format.

   4. Output:

   ➢ In this block we are defining the output we want with the
      name we want it to be shown.

   ➢ Value attribute parses the values using the default
      resource block names and local names of them.

   ➢ Using this an output appears on the console once the
      infrastructure is created.

Let’s use terraform to create the infrastructure from scratch:
```

<sub>Source: Terraform/Terraform Interview Q&A; Terraform/Terraform Interview Questions Answer</sub>

## 101. What is the purpose of the terraform init command?

```text
• terraform init:
           o Initializes a Terraform working directory by downloading
               and installing the necessary providers and modules.
           o Functions:
                   • Plugin Installation: Downloads provider plugins required
                       for the configuration.
                   • Backend Initialization: Sets up the backend for
                       state storage.
                   • Module Installation: Downloads modules from sources
                       like GitHub or the Terraform Registry.
           o When to Run:
                   • First time setting up a configuration.
                   • After adding or changing providers or modules.
                   • After cloning a repository containing
                       Terraform configurations.

How does Terraform handle resource dependencies?

Answer:

   • Implicit Dependencies:

         o Terraform automatically determines resource dependencies
            by analyzing references in configurations.

resource "aws_instance" "example" {

   ami   = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

   subnet_id = aws_subnet.example.id

}

resource "aws_subnet" "example" {
 vpc_id = aws_vpc.example.id
 cidr_block = "10.0.1.0/24"
}
Here, the aws_instance depends on aws_subnet because of the subnet_id
reference.

   • Explicit Dependencies:
           o Use depends_on when a dependency isn’t detected

automatically. resource "null_resource" "example" {
 depends_on = [aws_instance.example]
}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 102. What is Terraform Cloud, and how does it differ from Terraform

```text
CLI? Answer:

   • Terraform Cloud:
           o A managed service for Terraform with state management,
               team collaboration, and remote execution.
           o Features include VCS integration, notifications, and workspaces.

   • Terraform CLI:
           o Runs Terraform commands locally.
           o Requires manual management of state files and
               collaboration tools.

Conclusion

Mastering Terraform is crucial for professionals aiming to excel in cloud and
DevOps roles. This collection of interview questions provides a well-rounded
view of Terraform's capabilities, from basic configurations and state
management to advanced features like dynamic blocks, modules, and zero-
downtime deployments. By familiarizing yourself with these topics, you will not
only enhance your Terraform expertise but also be better prepared to tackle
real-world infrastructure challenges. Terraform’s growing adoption across
industries underscores the importance of honing these skills for a successful
career in DevOps and cloud engineering.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 103. How do you manage multiple environments (e.g., development, staging, production) in Terraform?

```text
• Workspaces:
               o Use Terraform workspaces to maintain separate state files
                   within the same configuration for different environments.
               o Example:

terraform workspace new development terraform
   workspace select development
       • Directory Structure:
               o Organize configurations into separate directories for
                   each environment, each with its own state.
               o Example:
   ├── environments
      ├── dev
      ├── staging
      └── prod
       • Variable Files:
               o Use different .tfvars files for each environment to
                   parameterize configurations.
               o Example:
   terraform apply -var-file="dev.tfvars"
       • Backend Configuration:

           o Use different backend configurations to store state files
               separately for each environment.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 104. How do you handle secrets or sensitive data in

```text
Terraform? Answer:

   • Sensitive Variables:
           o Mark variables as sensitive to prevent them from being
               displayed in logs.

variable "db_password" {
 type = string
 sensitive = true
}

   • Avoid Hardcoding:
           o Do not store secrets in code or version control.
           o Use environment variables or prompt for input.

   • Use Vault or Secret Management Services:
           o Integrate with tools like HashiCorp Vault to fetch secrets
               at runtime.

   • Secure State Storage:
           o Use encrypted remote backends to store state files securely.

   • Example of Fetching a Secret from
data "vVaauultlt_:generic_secret" "db_password" {
 path = "secret/data/db_password"
}

resource "aws_db_instance" "example" {
 password = data.vault_generic_secret.db_password.data["password"]
 # Other configurations
}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 105. What are Terraform variables, and how do you use

```text
them? Answer:

   • Terraform Variables:

        o Input Variables: Parameters for Terraform modules,
           making configurations flexible and reusable.

variable "instance_type" {

   type = string

   default = "t2.micro"

   description = "EC2 instance type"

}

        o Usage:

resource "aws_instance" "web" {

   ami  = "ami-0c55b159cbfafe1f0"

   instance_type = var.instance_type

}

   • Setting Variables:

           o Environment Variables: export TF_VAR_instance_type="t2.small"
           o Command-Line Flags: terraform apply

               - var="instance_type=t2.small"
           o Variable Files: Create .tfvars files and pass them with -var-file flag.
   • Output Variables:
           o Used to expose values to the user or other
configurations. output "instance_ip" {
 value = aws_instance.web.public_ip
}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 106. Limitations and Best Practices o What are the limitations of Terraform?

```text
o How can you ensure best practices while working with Terraform?

  Introduction

Terraform, developed by HashiCorp, is one of the most popular Infrastructure as
   Code (IaC) tools, enabling developers and operations teams to define,
   provision, and manage infrastructure efficiently. With its declarative
   configuration language (HCL) and multi-cloud compatibility, Terraform has

become a go-to tool for automating infrastructure management. This document
   compiles 50 Terraform interview questions and answers, covering
   fundamental concepts, advanced features, and practical use cases. It serves as
   a comprehensive guide for professionals preparing for Terraform interviews
   or looking to strengthen their understanding of the tool.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 107. What is the purpose of the terraform taint command?

```text
• terraform taint:
           o Marks a resource as needing to be destroyed and recreated
               during the next terraform apply.
   • Example:

terraform taint aws_instance.example
   • Use Case:
           o When a resource is in an inconsistent state or needs to be
               updated due to external changes.

What is the difference between terraform destroy and terraform apply -
destroy?
Answer:

   • terraform destroy:
           o Deletes all the resources defined in the current state file.

bash
terraform destroy

   • terraform apply -destroy:
           o Combines terraform plan and terraform destroy into
               one command, showing a plan before destruction.

terraform apply -destroy
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 108. What is state in Terraform, and why is it

```text
important? Answer:

   • Terraform State: A persistent data store that maps Terraform
       configurations to real-world resources. It's typically stored in a
       file named terraform.tfstate.

   • Importance:

           o Mapping: Keeps track of resource IDs and metadata,
               enabling Terraform to manage resources effectively.

           o Planning and Execution: Allows Terraform to generate
               accurate execution plans by knowing the current state of
               resources.

               o Collaboration: When stored remotely (e.g., in AWS S3 or
               Terraform Cloud), it enables team collaboration by sharing the state.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 109. What are Terraform modules, and how do you create a reusable

```text
module? Answer:

   • Terraform Modules:

           o A way to encapsulate resources for reuse.

   • Steps to Create a Module:

           o Structure:

├── main.tf

├── variables.tf

├── outputs.tf

           o Module Definition:

# main.tf

resource "aws_instance" "example" {

   ami     = var.ami

   instance_type = var.instance_type

}

# variables.tf
variable "ami" {}
variable "instance_type" {
 default = "t2.micro"

}

# outputs.tf

output "instance_id" {

   value = aws_instance.example.id

}

        o Use the Module:

module "example_instance" {

   source = "./path/to/module"

   ami  = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.small"

}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 110. How can you import existing infrastructure into

```text
Terraform? Answer:

   • Step 1: Write Resource Configuration
           o Define the resource in your .tf files without any parameters
               that Terraform can't infer.

resource "aws_instance" "existing" {
 # Configuration will be populated after import

}
   • Step 2: Run Import Command

           o Use terraform import to map the existing resource to
               the Terraform resource.

bash

Copy code

terraform import aws_instance.existing i-0abcdef1234567890

   • Step 3: Refresh and Update Configuration

           o Run terraform plan to see differences and update
               the configuration to match the actual settings.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 111. Explain the difference between Terraform modules and resources. Answer:

```text
• Resources:
           o Basic building blocks in Terraform.

        o Represent infrastructure objects like virtual networks, compute
        instances, or databases.

        o Example:

resource "aws_instance" "web_server" {

   ami  = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

}

   • Modules:

        o Containers for multiple resources that are used together.

        o Promote code reuse and organization.

        o Can be shared and versioned.

        o Example of using a module:

module "vpc" {

   source = "terraform-aws-modules/vpc/aws"

   version = "2.77.0"

 name = "my-vpc"
 cidr = "10.0.0.0/16"
}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 112. How do you manage remote state in

```text
Terraform? Answer:
Remote state is used to share the state file among team members and secure it.

       • Example Using AWS S3:

terraform {

   backend "s3" {

      bucket = "my-terraform-state"

      key    = "global/s3/terraform.tfstate"

      region = "us-west-2"

      encrypt = true

      dynamodb_table = "terraform-lock-table"

   }

}

      • Features:

           o Storage: Stores the state in a remote backend like S3, Azure
              Blob, or Terraform Cloud.

           o Locking: Prevents concurrent changes using mechanisms
              like DynamoDB tables.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 113. What is a Terraform provider, and how do you use it?

```text
• Terraform Provider:
           o A plugin that interacts with APIs of cloud platforms and
               services (e.g., AWS, Azure, Google Cloud).
           o Providers define resources and data sources for a service.

   • Usage:
           o Declaration:

provider "aws" {
 region = "us-west-2"
}

           o Version Pinning:
provider "aws" {
 version = "~> 3.0"
 region = "us-west-2"
}

           o Multiple Providers:
                   • You can configure multiple providers to manage
                       resources across different platforms.
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops interview; devops over all/Ace Your DevOps Interview</sub>

## 114. What is the difference between count and for_each in

```text
Terraform? Answer:

   • count:
           o Creates multiple resources by a specified

number. resource "aws_instance" "example" {
 count = 3
 instance_type = "t2.micro"

   ami  = "ami-0c55b159cbfafe1f0"

}

        o Accessed using count.index.

      • for_each:

        o Creates resources based on a map or a set.

resource "aws_instance" "example" {

   for_each = {

      server1 = "t2.micro"

      server2 = "t2.small"

   }

   instance_type = each.value

   ami  = "ami-0c55b159cbfafe1f0"

}

        o Accessed using each.key and each.value.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 115. How do you manage shared modules in

```text
Terraform? Answer:

      • Options:
              o Module Registry: Use Terraform Module

  Registry. module "vpc" {
source = "terraform-aws-modules/vpc/aws"

   version = "2.77.0"
  }

              o Git Repository: Source modules from Git.
  module "example" {

    source = "git::https://github.com/user/repo.git//module-path"
  }

              o Local Directory: Store modules
  locally. module "local_module" {

           o Example:
provider "aws" {
 region = "us-west-2"
}
 source = "./path/to/module"

}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 116. What are the limitations of

```text
Terraform? Answer:

      • State Management:
             o The state file must be managed carefully to avoid conflicts
                 or corruption.

      • No Native Rollback:

             o Terraform does not have built-in rollback functionality.

      • Lack of Procedural Logic:

             o Terraform is declarative and does not support complex
                 procedural logic.

      • Limited Provider Support:

             o New or niche providers may not be supported.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 117. How do you debug errors in

```text
Terraform? Answer:

   • Debugging Steps:
           o Enable Debug Logs: Set the TF_LOG environment variable.

bash
Copy code
export TF_LOG=DEBUG
terraform apply

           o Log Output File: Redirect logs to a file for detailed
review. export TF_LOG_PATH="terraform.log"

           o Validate Configurations: Use terraform validate to check for
               syntax errors.

           o Plan Execution: Run terraform plan to identify issues in
               execution plans.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 118. How does Terraform manage resource Alifnescwycelre:s?

```text
• Resource Lifecycle Meta-Arguments:

     o create_before_destroy: Ensures a new resource is created
        before deleting the old one.

     o prevent_destroy: Prevents accidental resource deletion.

     o ignore_changes: Ignores changes to specific attributes.

• Example:

resource "aws_instance" "example" {

ami  = "ami-0c55b159cbfafe1f0"

instance_type = "t2.micro"

 lifecycle {
  create_before_destroy = true
  prevent_destroy = true
  ignore_changes = [tags]
 }
}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 119. What are Terraform backends, and why are they important?

```text
• Backends:
           o Define where Terraform stores the state file (local or remote).
           o Support features like remote state storage, locking,
               and collaboration.

   • Example: S3 Backend
terraform {
 backend "s3" {

  bucket = "my-terraform-state"
  key = "path/to/statefile"
  region = "us-west-2"
 }
}
   • Importance:

           o Enable secure, shared state management.
           o Prevent state corruption in team environments.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 120. How do you roll back changes in Terraform if something goes wrong?

```text
• Options for Rollback:
           o State Restoration: Restore a previous state backup if state
               file corruption occurs.

cp terraform.tfstate.backup terraform.tfstate

           o Revert Code Changes: Revert to a previous commit in version
               control and reapply:

git checkout <commit-id>

terraform apply

           o Manual Correction: Edit configurations and use terraform plan
               to apply corrective changes.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 121. What is the difference between provider and provisioner in

```text
Terraform? Answer:

   • Provider:
           o Integrates with APIs to manage infrastructure (e.g., AWS,
               Azure, GCP).

              o Example:
  provider "aws" {
   region = "us-west-2"
  }

      • Provisioner:
              o Executes scripts or commands on resources during creation
                  or destruction.
              o Example:

  provisioner "remote-exec"
  {
   inline = ["sudo apt-get update"]
  }
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 122. Explain the difference between local-exec and remote-exec provisioners. Answer:

```text
• local-exec:
           o Executes commands on the machine running

Terraform. resource "null_resource" "example" {
 provisioner "local-exec" {
  command = "echo 'Hello, World!'"
 }
}

   • remote-exec:
           o Executes commands on a remote resource (e.g., an EC2

instance). resource "aws_instance" "example" {
 provisioner "remote-exec" {
  inline = [

    "sudo apt-get update",
    "sudo apt-get install -y nginx"
  ]
 }
}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 123. How does Terraform handle concurrent operations in a team environment?

```text
• State Locking:
           o Terraform uses state locking to prevent simultaneous changes
               to the state file.
           o Remote backends like S3 with DynamoDB for locking ensure
               safe operations.

   • Handling Lock Issues:
terraform force-unlock <LOCK_ID>

   • Terraform Cloud:
           o Offers remote state management with built-in locking
               and collaboration features.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 124. How do you handle Terraform state file locking in a remote

```text
backend? Answer:

      • Using AWS S3 with DynamoDB Lock Table:

           o Add DynamoDB as a locking mechanism for the state

file. terraform {

   backend "s3" {

      bucket = "my-terraform-state"

      key     = "terraform.tfstate"

      region = "us-west-2"

      dynamodb_table = "terraform-lock-table"

   }

}

      • Why?

           o Prevents concurrent state modifications in team environments.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 125. How can you manage secrets securely in

```text
Terraform? Answer:

   • Options:
           1. Environment Variables:

export TF_VAR_db_password="secure_password"
           2. Secret Management Tools: Use HashiCorp Vault, AWS
               Secrets Manager, or Azure Key Vault.

data "vault_generic_secret" "example" {

 path = "secret/data/db_password"
}

           3. Sensitive Variables:
variable "db_password" {
 type = string
 sensitive = true
}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 126. How can you secure sensitive outputs in

```text
Terraform? Answer:

   • Sensitive Outputs:
           o Mark outputs as sensitive to hide them in the Terraform
               CLI output.

output "db_password" {
 value = aws_secretsmanager_secret.example.secret_string
 sensitive = true
}

   • Best Practices:
           o Store secrets in a secure vault like HashiCorp Vault.
           o Use remote state with encryption for storing state files.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 127. How does Terraform handle zero-downtime

```text
deployments? Answer:

• Strategies:

     o Use create_before_destroy in the lifecycle

block. resource "aws_instance" "example" {

ami  = "ami-0c55b159cbfafe1f0"

instance_type = "t2.micro"

 lifecycle {
  create_before_destroy = true
 }
}

           o Leverage external tools like Terraform Enterprise or third-
               party orchestration for canary deployments.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 128. What are Terraform data sources, and how are they used?

```text
• Data Sources:
           o Allow you to fetch existing information or resources from
               a provider.

   • Example:
data "aws_ami" "example" {
 most_recent = true
 owners = ["self"]

   filter {
    name = "name"

  values = ["my-ami-*"]
 }
}

resource "aws_instance" "example" {

   ami  = data.aws_ami.example.id

   instance_type = "t2.micro"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 129. How does Terraform handle versioning for configurations and providers?

```text
• Provider Versioning:
           o Use the required_providers block to specify provider

versions. terraform {
 required_providers {
  aws = {

    source = "hashicorp/aws"
    version = "~> 3.0"
  }
 }
}
   • Terraform Versioning:

           o Specify the required Terraform version in the
configuration. terraform {
 required_version = ">= 1.1.0"

}
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 130. What is the purpose of the terraform state command?

```text
• Purpose:

}
           o Manage Terraform's state file.

   • Common Commands:
           o List Resources:

terraform state list
           o Show Resource Details:

terraform state show <resource_name>
           o Move Resources:

terraform state mv old_resource new_resource
           o Remove Resources:

terraform state rm <resource_name>
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 131. What is drift detection in Terraform, and how do you handle

```text
drift? Answer:

   • Drift Detection:

           o Drift occurs when resources are modified outside
               Terraform, causing the actual state to differ from the state
               file.

   • How to Handle Drift:
           o Run terraform plan to detect changes.

           o Apply the plan to reconcile the

drift: terraform apply
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 132. What are Terraform local values, and how are they used?

```text
• Local Values:
           o Temporary variables to simplify complex expressions.
   • Example:

locals {
 instance_count = length(var.instance_types)
 ami_id = "ami-0c55b159cbfafe1f0"
}

resource "aws_instance" "example" {

   count = local.instance_count

   ami  = local.ami_id

   instance_type = var.instance_types[count.index]

}
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 133. How do you use a backend configuration in

```text
Terraform? Answer:

   • Backend Configuration:

             o Defines where Terraform stores state.
      • Example Using AWS S3:

terraform {

   backend "s3" {

      bucket = "my-terraform-state"

      key    = "global/s3/terraform.tfstate"

      region = "us-west-2"

   }

}

      • Initializing Backend:

terraform init
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 134. What is the purpose of terraform workspace, and when would you use it?

```text
• Purpose:
           o Manage multiple instances of state files for different
               environments or teams.

   • Commands:
           o List Workspaces:

terraform workspace list
           o Create a Workspace:

terraform workspace new development
           o Switch Workspaces:

terraform workspace select production
```

<sub>Source: 100devopsinterview; Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops interview</sub>

## 135. How does Terraform support conditional resource

```text
creation? Answer:

   • Using count:

        o Set count to 0 to skip creating a

resource. resource "aws_instance" "example" {

   count = var.create_instance ? 1 : 0

   ami  = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

}

   • Using for_each:

        o Create resources based on conditions in a map or list.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 136. What is the terraform apply command, and how does it differ from terraform plan?

```text
• terraform plan:

        o Shows the changes Terraform will make to your
            infrastructure without actually applying them.

        o Use for review and approval.

• terraform apply:

        o Executes the changes proposed in the plan, creating, modifying,
            or destroying resources as necessary.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 137. What is the purpose of the terraform output command?

```text
• Purpose:

           o Displays the values of outputs defined in the configuration after a
           successful apply.
   • Usage:
terraform output
   • Access Specific Output:
terraform output instance_ip
   • Sensitive Outputs:
           o If marked sensitive, outputs won’t be displayed in plain text.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 138. What is the difference between terraform validate and terraform plan?

```text
• terraform validate:
        o Checks the syntax and correctness of the configuration files.
        o Does not interact with providers or the state.

• terraform plan:
        o Simulates infrastructure changes by interacting with the
            provider and state.
        o Generates an execution plan.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 139. What is the purpose of the terraform refresh command?

```text
• Purpose:
           o Updates the state file with the latest real-world infrastructure
               data without applying any changes.

   • Usage:
terraform refresh

   • Common Use Case:
           o To detect and update drift between the configuration and
               actual infrastructure.
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 140. Can you explain Terraform provider version constraints?

```text
• Purpose:
           o Ensures the correct version of a provider is used.

   • Examples:
           o Exact Version:

provider "aws" {
 version = "= 3.5.0"
}

           o Range:
provider "aws" {
 version = "~> 3.0"
}

   • Why?
           o Prevents breaking changes when updating providers.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 141. Can Terraform handle circular dependencies?

```text
• Circular Dependencies:
        o Terraform detects and reports circular dependencies during a
            plan or apply operation.

• Solution:
        o Refactor configurations to remove circular dependencies.
        o Use depends_on to explicitly define dependencies.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 142. What is terraform fmt, and why is it important?

```text
• terraform fmt:
           o Formats Terraform configuration files to ensure consistent style.
           o Run it in the directory containing .tf

files: terraform fmt
   • Importance:
           o Improves readability and standardizes configuration files.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 143. What is the purpose of the terraform console command?

```text
• Purpose:
           o Opens an interactive shell to experiment with
               Terraform expressions.

   • Usage Example:
terraform console
> length([1, 2, 3])

   • Use Case:
           o Debugging and testing expressions without applying changes.
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 144. Resource Management o What are Terraform backends, and why are they important?

```text
o What is the purpose of the terraform output command?

o What are resource taints in Terraform, and how do you
    manually taint a resource?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 145. Run the import command

```text
terraform import aws_instance.example i-0abcdef1234567890

   • Limitations:
           o Only updates the state file, not the configuration.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 146. Introduction to Terraform o What is Terraform and what are its main features?

```text
o Can you explain the difference between Terraform and other
    configuration management tools like Ansible, Puppet, or
    Chef?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 147. Advanced Features o How does Terraform handle resource dependencies?

```text
o What is drift detection in Terraform, and how do you handle drift?

o How do you use a backend configuration in Terraform?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 148. Lifecycle Management

```text
o How does Terraform manage resource lifecycles?
o What is the purpose of the terraform taint command?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 149. State Management o What is state in Terraform, and why is it important?

```text
o How do you manage multiple environments (e.g.,
    development, staging, production) in Terraform?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 150. Provisioners

```text
o Explain the difference between local-exec and remote-

    exec provisioners.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 151. Initialization and Planning o What is the purpose of the terraform init command?

```text
o How does Terraform handle concurrent operations in a
    team environment?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 152. Providers and Modules o What is a Terraform provider, and how do you use it?

```text
o Explain the difference between Terraform modules and resources.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 153. Remote State Management o How do you manage remote state in Terraform?

```text
o How does Terraform state file locking work in remote backends?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 154. Variables and Outputs o What are Terraform variables, and how do you use them?

```text
o How do you handle secrets or sensitive data in Terraform?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 155. Dynamic Blocks and Conditional Logic o What are Terraform dynamic blocks, and how are they used?

```text
o How does Terraform support conditional resource creation?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 156. Shared Modules

```text
o How do you manage shared modules in Terraform?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 157. Formatting and Debugging o What is terraform fmt, and why is it important?

```text
o How do you debug errors in Terraform?
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 158. What is a null resource in terraform ?

```text
A null_resource in Terraform is a special resource that doesn’t manage

any real infrastructure but allows you to run provisioners or scripts during

the apply phase.

•••••• What Is null_resource?

The null_resource is part of the HashiCorp null provider and is used when
you want to execute actions (like scripts or commands) that aren’t directly tied to
a specific infrastructure resource.

It supports the standard resource lifecycle (create, update, destroy) but doesn’t
create any actual cloud resource. Instead, it’s often used with provisioners like
local-exec or remote-exec.

⚙️ Key Use Cases

    ● Running scripts after provisioning (e.g., bootstrap tasks)
    ● Triggering actions based on changes in input variables
    ● Orchestrating workflows that depend on resource outputs
    ● Workarounds when no native Terraform resource exists

•••••• Example: Run a Local Script After EC2 Creation

None

resource "aws_instance" "web" {

   ami  = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

}

resource "null_resource" "post_provision" {
   provisioner "local-exec" {
       command = "echo EC2 instance ${aws_instance.web.id}

created!"
   }

       triggers = {
           instance_id = aws_instance.web.id

       }
    }

    ● The triggers block ensures the null_resource is recreated if the EC2
        instance changes.

    ● The local-exec provisioner runs a shell command after the EC2
        instance is created.

•••••• triggers Explained

The triggers argument is a map of arbitrary values. When any value changes,
the null_resource is replaced. This is how you control when the provisioner
re-runs.

      None

    triggers = {
       timestamp = timestamp()

    }

This forces the resource to run every time you apply.

What is a data Block in terraform ?How to pass existing data in terraform ?

Ans :
“In Terraform, a data block is used to fetch and reference existing infrastructure
or external information without creating new resources. You pass existing data
using provider-specific data sources.”

•••••• What Is a data Block in Terraform?

A data block allows you to query existing resources or external metadata so
you can use them in your Terraform configuration. It’s read-only and doesn’t
modify infrastructure.

Use cases include:

    ● Referencing an existing AMI, VPC, subnet, or security group
    ● Fetching secrets from AWS Secrets Manager or Azure Key Vault
    ● Reading files, templates, or external APIs

•••••• Syntax Example: Fetch Existing AWS AMI

None

data "aws_ami" "ubuntu" {

most_recent = true

owners  = ["099720109477"] # Canonical

   filter {

       name = "name"

       values =
["ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server
-*"]

   }

}

resource "aws_instance" "web" {

   ami  = data.aws_ami.ubuntu.id

   instance_type = "t2.micro"

}

    ● The data.aws_ami.ubuntu.id references the existing AMI.
    ● No new AMI is created—Terraform just reads its metadata.

•••••• Example: Fetch Secret from AWS Secrets Manager

      None

    data "aws_secretsmanager_secret_version" "db_password"
    {

       secret_id = "prod/db_password"
    }

output "db_password" {

   value =
data.aws_secretsmanager_secret_version.db_password.secr
et_string

}

•••••• Example: Read External File

      None

    data "template_file" "init_script" {
       template = file("${path.module}/init.sh")

    }

    resource "aws_instance" "web" {
       user_data = data.template_file.init_script.rendered

    }

What will happen in the background if we pass terraform init ?

Ans :
When you run terraform init, Terraform initializes your working directory by
downloading provider plugins, setting up the backend, and preparing modules.
It’s the first step before any plan or apply.

What Happens Behind the Scenes with terraform init
Here’s a breakdown of the key background operations:

••••••1. Plugin Installation

    ● Downloads required provider plugins (e.g., AWS, Azure, GCP) from the
        Terraform Registry or other sources.

    ● Stores them in the .terraform/plugins directory.
    ● Ensures compatibility with your Terraform version.

️2. Backend Initialization

    ● Configures the state backend (e.g., local, S3, Azure Blob, GCS).
    ● If using remote backends, it may prompt for credentials or lock the state.
    ● Validates backend settings and prepares for state storage.

••••••3. Module Initialization

    ● Downloads any external modules referenced in your configuration.
    ● Stores them in .terraform/modules.
    ● Ensures version constraints are respected.

••••••4. Validation and Setup

    ● Checks for syntax errors in your .tf files.
    ● Prepares the directory for future commands like terraform plan and

        terraform apply.

••••••5. Cleanup and Reinitialization

    ● If re-run, it cleans up and reinitializes plugins/modules safely.
    ● Useful when switching providers, updating modules, or changing backend

        configs.

•••••• Example Output

      Shell

    Initializing the backend...
    Initializing provider plugins...
    - Finding hashicorp/aws versions matching ">= 3.0.0"...
    - Installing hashicorp/aws v5.0.0...
    Terraform has been successfully initialized!

✅ Best Practices

    ● Run terraform init after cloning a repo or modifying backend/module
        settings.

    ● Safe to run multiple times—it won’t overwrite your state.
    ● Use terraform init -upgrade to refresh plugins and modules.

What will happen in the background if we apply the terraform plan command ?

Ans :

“When you run a terraform plan, Terraform creates an execution plan by
comparing your configuration files to the current state of your infrastructure. It
shows what will change, without making any actual changes”.

•••••• What Happens Behind the Scenes with terraform plan

Here’s a detailed breakdown of the background operations:

••••••1. Load Configuration

    ● Terraform reads all .tf files in your working directory.
    ● It parses variables, providers, modules, and resource definitions.

••••••2. Initialize Providers

    ● Loads provider plugins (e.g., AWS, Azure, GCP) from .terraform directory.
    ● Validates provider versions and credentials.

••••••3. Read Current State

    ● Loads the current state from the backend (local or remote like S3, GCS, etc.).
    ● If remote, it may lock the state file to prevent concurrent changes.

••••••4. Query Real Infrastructure

    ● Contacts cloud providers to fetch the actual state of resources.
    ● Ensures Terraform’s state file is in sync with reality (detects drift).

••••••5. Compare Desired vs Actual State

    ● Compares your configuration (.tf files) with the current state.
    ● Identifies additions (+), changes (~), and deletions (-).

••••••6. Generate Execution Plan

    ● Outputs a detailed plan showing what will happen if you run terraform apply.
    ● No changes are made—this is a dry run.

Example Output:

      Shell

    ~ aws_instance.web
           instance_type: "t2.micro" => "t3.micro"

Why terraform plan Is Critical

    ● Prevents surprises: You see what will change before it happens.
    ● Detects drift: Highlights manual changes made outside Terraform.
    ● Validates logic: Ensures your configuration is syntactically and semantically

         correct.
    ● Supports CI/CD: Often used in pipelines to gate deployments.

•••••• Pro Tips

    ● Use terraform plan -out=tfplan to save the plan for later use with
         terraform apply tfplan.

    ● Use terraform plan -var-file="prod.tfvars" for environment-specific
         planning.

    ● Combine with terraform validate for full pre-deployment checks.

•••••• What Is the Terraform Lockfile?

Ans :
The Terraform lockfile (.terraform.lock.hcl) is a dependency tracking file that
ensures consistent provider versions across environments. It prevents
unexpected upgrades or mismatches.

•••••• What Is the Terraform Lockfile?

    ● Filename: .terraform.lock.hcl
    ● Purpose: Records exact versions and checksums of provider plugins used in

         your configuration.
    ● Scope: Ensures reproducibility across teams, CI/CD pipelines, and

         environments.

Why It Matters:

    ● Prevents breaking changes from provider updates
    ● Ensures consistent behavior across machines
    ● Supports secure checksum validation of downloaded plugins

•••••• Example Lockfile Snippet

None

provider "registry.terraform.io/hashicorp/aws" {

   version     = "5.0.0"

   constraints = ">= 3.0.0"

   hashes = [

      "h1:abc123...",

      "zh:xyz456..."

   ]

}

•••••• How to Unlock or Update the Lockfile

You don’t “unlock” it like a state lock—you regenerate or update it:

✅ To Refresh Provider Versions:

      Shell

    terraform init -upgrade

    ● Re-downloads latest allowed versions based on constraints
    ● Updates .terraform.lock.hcl with new checksums

•••••• To Delete and Recreate:

      Shell

    rm .terraform.lock.hcl

    terraform init

    ● Removes the lockfile and reinitializes it from scratch

•••••• To Manually Edit:

    ● You can edit the file, but it’s not recommended—use terraform init
         -upgrade instead.

Best Practices

    ● Commit the lockfile to version control (especially in teams)
    ● Use version constraints in required_providers to control upgrades
    ● Regenerate lockfile only when you intend to upgrade providers

Write Sample terraform code to create an ec2 instance ?
Write a Sample terraform code to create VPC & Subnet creation ?
Write a Sample terraform code to create an S3 bucket that enables s3 versioning?

What are Terraform basic commands ?
Terraform init
Terraform validate
Terraform plan
Terraform apply
Terraform destroy

                     Terraform

What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool created by
HashiCorp. It lets you define cloud and on-prem infrastructure
using declarative configuration files.

Terraform Installation:
Visit official installation documentation and follow the steps.
https://developer.hashicorp.com/terraform/install

Basic Components of Terraform:

   1. Providers:
          a. Providers are plugins that allow Terraform to
             interact with external APIs — like AWS, Azure,
             Google Cloud, or even DNS providers.
          b. They define what kind of infrastructure you can
             create/manage and how Terraform talks to those
             services.
          Example:

               provider "aws" {
                  region = "us-east-1"

               }

          c. This tells Terraform: “I want to create/manage AWS
             resources in us-east-1.”

   2. Resources:
         a. Resources are the actual infrastructure components
             you want to create/manage — EC2 instances, S3
             buckets, VPCs, databases, etc.
         b. Resources define what infrastructure you want.

   Example:

   resource "aws_instance" "my_server" {

             ami  = "ami-12345678"

             instance_type = "t2.micro"

   }

General Folder Structure:

terraform-ec2/

│

├── main.tf       # Main config

├── variables.tf # Input variables

├── outputs.tf    # Output values

├── terraform.tfvars # Values for variables

├──modules        # Folder for reusable resource files

   ├── ec2        # resource file

   ├── vpc

   1. main.tf:
      a. The primary Terraform configuration file where you
         define your provider, resources, modules, and any
         other configs.
      b. It’s often the starting point for a Terraform project,
         main entry for your infrastructure definitions.

   2. variables.tf:

a. File where you declare variables that your Terraform
   configuration will use.

b. Variables allow you to parameterize your configs for
   flexibility.

Example:

variable "region" {

   description = "AWS region to deploy"

   type     = string

   default  = "us-east-1"

}

variable "instance_type" {

   description = "EC2 instance type"

   type     = string

}

3. outputs.tf:
...
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops interview</sub>

## 159. What is a state file in Terraform?

```text
A state file is a file that Terraform uses to keep track of the current state of
the infrastructure. It maps the resources defined in the configuration to the
real-world resources.
Example: terraform show

Managing the state file is crucial because it ensures consistency between the
infrastructure's real state and the configuration. It also enables features like
change detection and planning. Example: terraform init
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops over all/1785088617045</sub>

## 160. How do you manage different environments (e.g., dev, uat ,sit, Pre-prod,prod) in Terraform?

```text
Different environments can be managed using workspaces or separate
directories with different variable files and state files.
Example:

              terraform workspace new dev
              terraform workspace new prod
```

<sub>Source: Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 161. What is a Tf backend in Terraform?

```text
A backend in Terraform defines where and how state is loaded and stored.
It can be local or remote (e.g., S3).
```

<sub>Source: Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 162. How do you manage secrets in Terraform?

```text
Secrets can be managed using environment variables, secure secret management services (e.g.,
AWS Secrets Manager), or Terraform's sensitive attribute.

Example:

resource "aws_secretsmanager_secret" "example" {

name            = "example"

description = "An example secret"

}

resource "aws_secretsmanager_secret_version" "example" {

   secret_id  = aws_secretsmanager_secret.example.id

   secret_string = jsonencode({

   username = "example_user"

   password = "example_password"

   })

}

                     Terraform

What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool created by
HashiCorp. It lets you define cloud and on-prem infrastructure
using declarative configuration files.

Terraform Installation:
Visit official installation documentation and follow the steps.
https://developer.hashicorp.com/terraform/install

Basic Components of Terraform:

   1. Providers:
          a. Providers are plugins that allow Terraform to
             interact with external APIs — like AWS, Azure,
             Google Cloud, or even DNS providers.
          b. They define what kind of infrastructure you can
             create/manage and how Terraform talks to those
             services.
          Example:

               provider "aws" {
                  region = "us-east-1"

               }

          c. This tells Terraform: “I want to create/manage AWS
             resources in us-east-1.”

   2. Resources:
         a. Resources are the actual infrastructure components
             you want to create/manage — EC2 instances, S3
             buckets, VPCs, databases, etc.
         b. Resources define what infrastructure you want.

   Example:

   resource "aws_instance" "my_server" {

             ami  = "ami-12345678"

             instance_type = "t2.micro"

   }

General Folder Structure:

terraform-ec2/

│

├── main.tf       # Main config

├── variables.tf # Input variables

├── outputs.tf    # Output values

├── terraform.tfvars # Values for variables

├──modules        # Folder for reusable resource files

   ├── ec2        # resource file

   ├── vpc

   1. main.tf:
      a. The primary Terraform configuration file where you
         define your provider, resources, modules, and any
         other configs.
      b. It’s often the starting point for a Terraform project,
         main entry for your infrastructure definitions.

   2. variables.tf:

a. File where you declare variables that your Terraform
   configuration will use.

b. Variables allow you to parameterize your configs for
   flexibility.

Example:

variable "region" {

   description = "AWS region to deploy"

   type     = string

   default  = "us-east-1"

}

variable "instance_type" {

   description = "EC2 instance type"

   type     = string

}

3. outputs.tf:
      a. File where you define outputs — values Terraform
          will print/display after apply.
      b. Outputs let you easily extract useful info like
          instance IPs, resource IDs, or URLs.

Example:

output "instance_id" {

   value = aws_instance.my_server.id

}

output "instance_public_ip" {
   value = aws_instance.my_server.public_ip

}

4. terraform.tfvars:
      a. A file to store input variable values.
      b. To keep variables (like region, instance type, AMI ID)
          separate from the code, making your configs reusable
          and easier to maintain.

      Example:

           region = "us-east-1"

           instance_type = "t2.micro"

           ami = "ami-12345678"

5. Modules:
      a. Modules are containers for multiple resources that
          are used together. Think of them like reusable
          building blocks or templates.
      b. They help you organize code, re-use infrastructure
          patterns, and keep your configurations clean.

   Example:

          Instead of writing all resources inline, you can create
          a vpc module and call it in your main config.

           module "vpc" {

              source = "./modules/vpc"

              cidr_block = "10.0.0.0/16"

           }

          The module folder “./modules/vpc” contains a set of
          resources related to a VPC.

6. terraform.tfstate:
      a. A file (usually terraform.tfstate) that keeps track of
          the current state of your infrastructure managed by
          Terraform.

          b. Terraform uses this state file to know what exists,
             what changed, and what to update. Without it,
             Terraform would not know what infrastructure it
             controls.

          c. Important:
             ▪ The state file contains resource IDs, metadata, and
                 other info.
             ▪ Should be protected (don’t commit to public
                 repos).
             ▪ Can be stored remotely (S3, Terraform Cloud) for
                 team collaboration.

Terraform commands:

   Command Description

                   Initializes a Terraform working directory:
terraform init downloads provider plugins and sets up

                   backend.

terraform Validates the Terraform configuration files for
 validate syntax errors and correctness.

terraform  fmt  Formats Terraform code to      a  canonical style
                (auto-indent, spacing, etc.).

terraform       Creates an execution plan, showing what
   plan         changes Terraform will make without applying
                them.

terraform       Applies the changes required to reach the
  apply         desired state of the configuration
                (creates/updates).

Command Description

terraform  Destroys all resources managed by the current
 destroy   Terraform configuration (tears down
           infrastructure).

terraform Shows the current state or a saved plan in a
  show human-readable format.

terraform  Displays the output values defined in your
 output    configuration (useful for getting instance IPs,
           etc).

terraform Commands to interact with the Terraform state
   state file (list, show, rm, mv resources).

terraform Imports existing infrastructure into your
 import Terraform state to manage it going forward.

terraform Manages multiple workspaces (like different
workspace environments — dev, prod).

As terraform is creating infrastructures using AWS or any other
cloud service, it needs credentials to use our account and there
are multiple ways to do so. For AWS services we need “access
key” and “secret key” which can be generated from AWS
Console.

How to provide credentials to Terraform AWS provider?

A. Environment Variables (Recommended)

Set credentials in your shell environment:

       export AWS_ACCESS_KEY_ID="your-access-key-id"
       export AWS_SECRET_ACCESS_KEY="your-secret-access-key"

       export AWS_SESSION_TOKEN="your-session-token"
       # only if using temporary credentials

Terraform automatically picks these up when running
terraform apply or terraform plan.

B. Shared Credentials File (~/.aws/credentials)

If you use AWS CLI, you probably have credentials stored here:

       [default]
       aws_access_key_id = your-access-key-id
       aws_secret_access_key = your-secret-access-key

Terraform can use this file automatically if no explicit
credentials are provided.

C. Explicitly in Terraform config (not recommended for
security reasons)

You can specify credentials directly in the provider block, but
this is not recommended because you risk leaking secrets:

provider "aws" {

   region  = "us-east-1"

   access_key = "your-access-key-id"

   secret_key = "your-secret-access-key"

}

D. Assume Role
If you want to assume a role (e.g., in cross-account scenarios):

provider "aws" {
   region = "us-east-1"
   assume_role {

      role_arn = "arn:aws:iam::123456789012:role/myrole"
   }
}

Note: Terraform resource or provider blocks can be copied
from terraform registry and used directly with customization.

Practical: Launch an AWS ec2 instance in ap-south-1 region
We will not use credentials explicitly so add access key and
secret key to environment variables or command palette if
using VS Code.
I am using VS Code for the practical.
Steps:

   ➢ Check if terraform is installed.
      terraform -v

   ➢ Create a folder structure like:

       terraform-ec2/
       ├── main.tf
       ├── variables.tf
       ├── terraform.tfvars
       ├── outputs.tf

   ➢ Open main.tf and enter provider block:

       provider "aws" {
           region = var.region

       }

   ➢ Resource block to create an ec2 instance:

resource "aws_instance" "my_ec2" {

   ami       = var.ami

   instance_type = var.instance_type

   key_name  = aws_key_pair.terraform_key.key_name

   tags = {

      Name = "TerraformEC2"

   }

}

➢ Generate a new SSH key pair locally:

resource "tls_private_key" "generated_key" {

   algorithm = "RSA"

   rsa_bits = 4096

}

➢ Create an AWS key pair using the public key:

resource "aws_key_pair" "terraform_key" {

   key_name = "terraform-key" # This will be
created in AWS

   public_key
=tls_private_key.generated_key.public_key_openssh

}

➢ Save the private key to a local file (so you can SSH into the
   instance)

resource "local_file" "private_key_pem" {

   content =
tls_private_key.generated_key.private_key_pem

   filename           = "terraform-key.pem"

   file_permission    = "0400"

}

➢ Save main.tf and open variables.tf to mention the
   variables.

➢ Enter variables.

variable "region" {

   description = "AWS region to deploy resources in"

   type     = string

   default  = "ap-south-1"

}

variable "ami" {

   description = "AMI ID for the EC2 instance"

   type     = string

}

variable "instance_type" {

   description = "EC2 instance type"

   type     = string

   default  = "t2.micro"

}

➢ Save it and open terraform.tfvars.
➢ Enter ami-id for A. Linux or ubuntu instance from AMI

   Catalog of ap-south-1 region and keep instance type as
   t2.micro to use free-tier resources.

ami         = "ami-03bb6d83c60fc5f7c"

instance_type = "t2.micro"

➢ Save it and open outputs.tf, it will have blocks to show
   instance id and public ip address on successful creation.

output "instance_public_ip" {

   description = "Public IP of the EC2 instance"

   value  = aws_instance.my_ec2.public_ip

}

output "instance_id" {

   description = "ID of the created EC2 instance"

   value  = aws_instance.my_ec2.id

}

Before applying terraform commands lets breakdown the file
contents to know what’s happening:

1. Resource block:

   a. resource "aws_instance" "my_ec2" {

   • “aws_instance” is the Terraform resource type. It
      represents an EC2 instance in AWS.

   • “my_ec2” is the Terraform local name for this
      resource.

   • It’s how you refer to this EC2 instance elsewhere in
      your code.

Example: aws_instance.my_ec2.public_ip to get the public
IP.

   • Inside the Block:

b. ami    = var.ami

   • AMI ID used to boot the instance.
   • This comes from a variable so you can reuse the

      config with different images.

c. instance_type = var.instance_type

• EC2 instance size like t2.micro, t3.medium, etc.

d. key_name  = aws_key_pair.terraform_key.key_name

• Tells EC2 what key pair to use for SSH.
• Refers to the aws_key_pair resource we created

   (terraform_key).

e. tags = {

   Name = "TerraformEC2"

}

      • Tag helps identify the instance in the AWS Console.
✓ my_ec2, generated_key, terraform_key etc. are all local

   variables declared for resources created so that they can
   be referenced in other blocks.
✓ Every time you define a resource block, this local name
   needs to be mentioned.

2. Variable:

➢ In variable block we mention variable block with word
   “variable” and name of the variable in quotes.

➢ The details of variable are written in “{}” and the
   attributes declared are type of variable such as string, int,
   etc, description of the variable and if needed then default
   value too.

➢ If any value is not mentioned for the variable in tfvars file
   then this default value is used.

3. tfvars:

➢ As mentioned
...
```

<sub>Source: Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops interview1; devops over all/Ace Your DevOps Interview</sub>

## 163. State Locking: Enable state locking to prevent conflicts in concurrent operations.

```text
3. Access Controls: Limit access to the state file to authorized users and services.
 4. Automated Backups: Set up automated backups to prevent data loss.
 5. Environment Separation: Maintain separate state files for each environment or utilize

     Terraform workspaces to manage multiple state files.

Terraform Scenario based Interview Questions                                                    5

Your team is adopting a multicloud strategy and you need to manage resources
on both AWS and Azure using terraform so how do you structure your
terraform code to handle this?

Terraform is cloud agnostic.

 1. Set up provider configurations for both AWS and Azure in separate blocks.

provider "aws" {
   region = var.aws_region

}

provider "azurerm" {

   features {}

   subscription_id = var.azure_subscription_id

   client_id    = var.azure_client_id

   client_secret = var.azure_client_secret

   tenant_id    = var.azure_tenant_id

}

2. Create Terraform code with separate modules for AWS and Azure resources.

Terraform Scenario based Interview Questions                                   6

There are some bash scripts that you want to run after creating your resources
with terraform so how would you achieve this

You can execute scripts using the local-exec and remote-exec provisioners.

# Execute remote Bash script after resource creation

provisioner "remote-exec" {

   inline = [

      "chmod +x /path/to/your/remote/script.sh", # Ensure script is executa

ble

      "/path/to/your/remote/script.sh",       # Execute remote script

   ]

   connection {

      # Configure connection details such as host, username, and private key

      type       = "ssh"

      user       = "your-ssh-user"

      private_key = file("/path/to/your/private-key.pem")

      host       = aws_instance.example.public_ip

   }

}

In this configuration, the remote-exec provisioner executes Bash commands on a remote machine via
SSH. You need to provide the necessary connection details such as the SSH user, private key, and
host. The inline script ( script.sh ) is executed on the remote machine after the resource creation.

https://youtu.be/gXl2FUBXI90

Reference: https://developer.hashicorp.com/terraform/language/resources/provisioners/syntax

Terraform Scenario based Interview Questions                                                          7

Your company is looking ways to enable HA. How can you perform blue-green
deployments using Terraform?

     Blue-Green Deployments in Terraform:
          Concept: Involves creating two identical environments: blue and green.

          Implementation: Terraform facilitates this by defining two sets of infrastructure resources
          with slight variations.
          Example: Different AWS Auto Scaling Groups or Azure Virtual Machine Scale Sets for blue
          and green environments.

          Deployment Process:

            1. Provisioning: Create the new environment (green) alongside the existing one (blue).
            2. Testing: Validate the green environment to ensure it functions correctly.

            3. Traffic Switching: Update the load balancer or DNS records to route traffic from blue to
                green.

Reference: https://developer.hashicorp.com/terraform/tutorials/aws/blue-green-canary-tests-
deployments

Terraform Scenario based Interview Questions                                                             8

Your company wants to automate Terraform through CICD pipelines. How can
you integrate Terraform with CI/CD pipelines?

Terraform can be integrated with CI/CD pipelines to automate the deployment and management of
infrastructure. Here's the typical process:

     Commit the Terraform configurations to a version control system (e.g., Git).
     Set up a CI/CD pipeline that monitors changes to the Terraform code repository.
     In the pipeline, execute Terraform commands such as init, validate, and plan to ensure the
     configurations are valid and generate an execution plan.
     Use Terraform's apply command to create or modify infrastructure based on the approved
     changes.
     Optionally, leverage infrastructure testing and verification tools to validate the deployed
     infrastructure.
     Finally, trigger additional pipeline stages for application deployment, testing, and release.

    https://youtu.be/oqOzM_WBqZc

Describe how you can use Terraform with infrastructure deployment tools like
Ansible or Chef.

Terraform can be used in conjunction with infrastructure deployment tools like Ansible or Chef to
manage infrastructure provisioning and configuration. Ansible or Chef can handle tasks such as
installing software, configuring servers, and managing services, while Terraform focuses on
infrastructure provisioning and orchestration.

By combining Terraform with these tools, you can achieve a comprehensive infrastructure
automation solution.

Terraform Scenario based Interview Questions                                                        9

https://youtu.be/BXPsMuinvf4

Your infrastructure contains database passwords and other sensitive
information. How can you manage secrets and sensitive data in Terraform?

Managing secrets and sensitive data in Terraform require careful consideration to ensure security.
Best practices include:

     Never Hardcode secrets in your Terraform code

     Storing secrets outside of version-controlled files, using tools like HashiCorp Vault or cloud-
     specific secret management services.

     Utilizing Terraform input variables or environment variables to pass sensitive values securely
     during runtime.

By following these practices, you can protect sensitive information and minimize the risk of
exposing secrets unintentionally.

Terraform Scenario based Interview Questions                                                          10

You have a RDS Database and EC2 instance. EC2 should be created before
RDS, How can you specify dependencies between resources in Terraform?

In Terraform, you can specify dependencies between resources using the depends_on attribute
within resource blocks. By including this attribute, you define an explicit ordering of resource
creation and ensure that one resource is created before another. This helps manage dependencies
when one resource relies on the existence or configuration of another resource.

Reference:

    https://youtu.be/nHJX9EJy5JE

Terraform Scenario based Interview Questions                                                      11

You have 20 servers created through Terraform but you want to delete one of
them. Is it possible to destroy a single resource out of multiple resources using
Terraform?

Yes, it is possible. We can use the terraform destroy -target command followed by the resource
type and name to destroy a specific resource.
Here's an example:

   terraform destroy -target=aws_instance.my_instance

In this example, only the AWS instance named my_instance would be destroyed, leaving other
resources managed by Terraform intact.

Reference: https://developer.hashicorp.com/terraform/tutorials/state/resource-targeting#destroy-
your-infrastructure

What are the advantages of using Terraform's "count" feature over resource
duplication?

Using Terraform's " count " feature provides advantages over resource duplication by allowing you
to dynamically create multiple instances of a resource based on a given condition or variable. With
"count," you can define a resource block with a count value that evaluates an expression, such as a
variable or a conditional statement. This reduces code duplication and enables more efficient
resource management and scalability.
Reference: https://developer.hashicorp.com/terraform/language/meta-arguments/count

Terraform Scenario based Interview Questions                                                         12

https://youtu.be/6LbXPPEeKXg

What is Terraform's "module registry," and how can you leverage it?

Terraform's "module registry" is a central repository for sharing and discovering Terraform
modules. The module registry allows users to publish their modules, which are reusable and
shareable components of Terraform configurations.
By leveraging the module registry, you can easily discover existing modules that address your
infrastructure needs, reducing duplication of effort. You can reference modules in your Terraform
code using their registry URL and version.

Registry: https://registry.terraform.io/browse/modules

How can you implement automated testing for Terraform code?

Automated testing for Terraform code can be implemented using different tools such as Terratest
or tflint. These tools allow you to write test cases and execute them against your Terraform
codebase.
Automated testing :

     Validates correctness of infrastructure changes
     Detects issues early

Terraform Scenario based Interview Questions                                                       13

     Ensures desired state matches actual state
     Involves:

          Creating test fixtures
          Defining test scenarios
          Executing Terraform operations
          Asserting expected outcomes

Tools:
 1. Unit Testing: Validate individual modules with terraform-compliance or terratest .
 2. Integration Testing: Use Terratest or Kitchen-Terraform for real/simulated environment tests.
 3. Linting: Ensure code quality with TFLint or Checkov .
 4. Static Analysis: Detect security issues using tfsec .
 5. CI Integration: Automate testing in CI pipelines (Jenkins, GitLab CI, GitHub Actions).
 6. Mocking: Simulate dependencies with Mockery or Terratest Mocking .
 7. Parameterized Testing: Test various scenarios with different input parameters.
 8. Environment Management: Manage environments with Terraform Workspaces or Terraform

     Cloud/Enterprise .

Reference: https://medium.com/contino-engineering/terraform-infrastructure-as-code-testing-
best-practice-unit-tests-bdd-end-to-end-scenario-c30d5a6921d

You are taskeds with migrating your existing infrastructure from terraform
version 1.7 to version 1.8 so what kind of considerations and steps would you
take?

When upgrading Terraform versions:

     Review the upgrade guide to understand changes, deprecations, and new features.

Terraform Scenario based Interview Questions                                                       14

     Update configuration files to match new syntax and handle deprecated features.
     Address any breaking changes introduced in the new Terraform version.
     Ensure thorough testing in a non-production environment before applying changes in
     production.
     Document any changes and provide training to team members as needed.
Ensure you meet the minimum requirements, update your CI/CD pipelines, and backup your state
files before starting the migration process.
https://developer.hashicorp.com/terraform/language/upgrade-guides

  Terraform Interview Questions video:

Terraform Scenario Based Interview Questions and Answers | DevOps Interview
Terraform interview questions | Terraform Real time interview questions and answers for
devops engineer | Terraform aws devops interview for freshers and experienced
In this devops video we will look at most asked Terraform interview questions along with

     https://youtu.be/8oNbpS2gcx4

  AWS Interview Questions:

AWS Interview Questions and Answers 2024
AWS cloud Interview Questions | AWS devops interview questions and answers |
AWS Scenario based interview questions
In this devops video we cover important aws interview questions with answers to

     https://youtu.be/ULiPYBLcCiw

  DevOps Interview Questions:

DevOps Interview Questions and Answers for Freshers and Experienced in 2024
DevOps interviews questions and Answers | DevOps interview questions for fresher |
DevOps interview questions for experienced
Are you Fresher or experienced DevOps engineer preparing for DevOps Interviews in

     https://youtu.be/GX6fOvaS0Xs

                  What should I cover Nex
...
```

<sub>Source: Terraform_scenerios_based_questions</sub>

## 164. Write Terraform configuration for the resources you want to manage.

```text
2. Run terraform import command for each resource, specifying the resource type and its unique

     identifier in AWS.
For example:

   terraform import aws_instance.example i-1234567890abcdef0

Repeat this process for each resource you want to manage with Terraform.

Reference: https://developer.hashicorp.com/terraform/cli/commands/import

Terraform Scenario based Interview Questions                                                     2

You have multiple environments - dev, stage, prod for your application and you
want to use the same code for all of these environment. How can you do that?

 1. Terraform Modules: Code templates for infrastructure components. You define them once, and
     then you can use them with different configurations for various environments by passing in
     different parameters.

1. Terraform Workspaces: Provide a way to manage separate states for the same set of
    configuration files. Each workspace maintains its own state, allowing you to work on different
    environments concurrently without interfering with each other.

Reference: https://getbetterdevops.io/terraform-create-infrastructure-in-multiple-environments/

Terraform Scenario based Interview Questions                                                        3

What is the Terraform state file, and why is it important?

The Terraform state file is a JSON or binary file that stores the current state of the managed
infrastructure.

State file is like a blueprint that stores information about the infrastructure you manage.

It's crucial because it helps Terraform understand what's already set up and what changes need to
be made. By comparing the desired setup with the current one in the state file, Terraform can make
accurate updates to your infrastructure.

Jr DevOps Engineer accidently deleted the state file, what steps should we
take to resolve this?

Answer: If the state file is lost

Terraform Scenario based Interview Questions                                                        4

 1. Recover Backup: If available, restore the state file from a recent backup.
 2. Recreate State: If no backup exists, manually reconstruct the state by inspecting existing

     infrastructure and using terraform import for missing resources.
 3. Review and Prevent: Analyze the incident, implement preventive measures, and educate team

     members on best practices to avoid similar incidents in the future.
Reference: https://medium.com/version-1/recovering-from-a-deleted-terraform-state-file-
5e030c88aae0

What are some best practices to manage terraform state file?

 1. Remote Storage: Store the state file remotely (e.g., AWS S3) for safety, collaboration and
     version control.
```

<sub>Source: Terraform_scenerios_based_questions</sub>

## 165. Can you explain the difference between Terraform and Ansible?

```text
Terraform focuses on provisioning and managing infrastructure lifecycle end to end -- create, modify, delete -- using
declarative HCL configuration across cloud providers. Ansible is primarily a configuration management tool,
automating software deployment and configuration on servers that already exist, using procedural YAML playbooks,
and it doesn't manage infrastructure provisioning the way Terraform does.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 166. How do you manage cloud infrastructure with Terraform?

```text
I define infrastructure in .tf configuration files describing the desired resource state, run terraform init to set up the
working directory and download providers, terraform plan to preview exactly what will change, and terraform apply to
provision it. Updates are just changing the config and running apply again, and terraform destroy tears resources
down cleanly when they're no longer needed.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 167. How do you handle versioning in Infrastructure as Code?

```text
I store all IaC files in Git, use meaningful commit messages and tags to mark meaningful changes and versions, use
release branches or tags to manage configuration differences across environments, and integrate that versioned IaC
with CI/CD pipelines so testing, deployment, and rollback are automated based on the versioned configuration rather
than manual application.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 168. What is Infrastructure as Code (IaC) in Azure DevOps?

```text
IaC in Azure DevOps means defining and provisioning Azure resources programmatically using ARM templates,
Terraform, or Azure Bicep instead of manual portal clicks, giving versioning, repeatability, and easier long-term
infrastructure management.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 169. What is Infrastructure as Code (IaC), and what AWS services support it?

```text
Infrastructure as Code is the practice of managing infrastructure through
machine-readable files rather than manual processes. Benefits include:
 Version control and tracking changes
 Reproducible deployments
 Reduced manual errors
 Faster provisioning
 Disaster recovery capability

AWS IaC Services:
- AWS CloudFormation: Declarative JSON/YAML templates for AWS resources
- AWS CDK Programmatic IaC using Python, Java, TypeScript, etc.

AWS Interview Q&A For Top MNCs                                              5

- AWS Terraform: Third-party tool with AWS provider support
- AWS SAM Serverless Application Model): Simplified CloudFormation for
serverless applications

2. EC2 AND COMPUTE SERVICES
```

<sub>Source: 300 aws questions; aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 170. DevOps and Infrastructure as Code

```text
1. FUNDAMENTAL AWS CONCEPTS
```

<sub>Source: aws/AWS interview Q&A Asked in MNC</sub>

## 171. How do you handle Terraform state management and prevent state corruption in a team environment?

```text
Terraform state is the file that maps your configuration to real-world resources. Corrupting or

a losing this file is one of the most painful experiences in infrastructure management.
m Remote state with S3 + DynamoDB locking:
Ver # Setting up the S3 backend (done once)
d terraform {
   in backend "s3" {
   v bucket
   Ar key
                          = "company-terraform-state"

                          = "services/api/production/terraform.tfstate"
   y region
                          = "ap-south-1"
   b encrypt
                          = true
   d kms_key_id
   re # DynamoDB table for state locking
                          = "arn:aws:kms:ap-south-1:123456789:key/abc123"

   a # Prevents two people from running terraform apply simultaneously
   p dynamodb_table = "terraform-state-locks"
   Pre }
}

Creating the S3 bucket and DynamoDB table (bootstrap):

# bootstrap/main.tf — run this ONCE manually before using remote state
resource "aws_s3_bucket" "terraform_state" {

   bucket = "company-terraform-state"
}
resource "aws_s3_bucket_versioning" "terraform_state" {

   bucket = aws_s3_bucket.terraform_state.id

   versioning_configuration {

      status = "Enabled" # Enables recovery from accidental state changes

   }

}

resource "aws_s3_bucket_server_side_encryption_configuration"

"terraform_state" {

   bucket = aws_s3_bucket.terraform_state.id

   rule {

      apply_server_side_encryption_by_default {

         sse_algorithm     = "aws:kms"

         kms_master_key_id = aws_kms_key.terraform.arn

   a }}

m }
er resource "aws_s3_bucket_public_access_block" "terraform_state" {
   V bucket
                              = aws_s3_bucket.terraform_state.id
   d block_public_acls
   in block_public_policy     = true

   v ignore_public_acls
                              = true
   Ar restrict_public_buckets = true
                              = true

y }
b resource "aws_dynamodb_table" "terraform_locks" {
   d name
   re billing_mode = "PAY_PER_REQUEST"
                  = "terraform-state-locks"

   a hash_key
   p attribute {
                  = "LockID"
      Pre name = "LockID"
      type = "S"

   }

}

Handling state operations safely:

# Import existing resources into Terraform state
# (for resources created outside Terraform)
terraform import aws_s3_bucket.my_bucket my-existing-bucket-name
# Move resources in state (after refactoring)

terraform state mv aws_instance.web aws_instance.web_server

# Remove resource from state WITHOUT deleting it

# (useful when you want Terraform to "forget" about a resource)

terraform state rm aws_instance.temp_test_server

# List all resources in state

terraform state list

# Show detailed state for a specific resource

terraform state show aws_instance.web_server

# Pull remote state to local

terraform state pull > state-backup.json

# Force-unlock state (if a previous run died mid-way and left a lock)

terraform force-unlock LOCK_ID                                   a

m CI/CD pipeline with Terraform:
Ver # .github/workflows/terraform.yml
d name: Terraform CI/CD
in on:
 rv pull_request:

  A paths: ['terraform/**']
 by push:
      branches: [main]

  d paths: ['terraform/**']
re jobs:
 a terraform-plan:

  ep runs-on: ubuntu-latest
  Pr permissions:

id-token: write

contents: read

pull-requests: write

steps:

- uses: actions/checkout@v4

- uses: hashicorp/setup-terraform@v3

with:

terraform_version: 1.7.0

- name: Configure AWS via OIDC

uses: aws-actions/configure-aws-credentials@v4

with:

role-to-assume: arn:aws:iam::123456789:role/TerraformPlanRole

aws-region: ap-south-1

- name: Terraform Init

working-directory: terraform/environments/prod

run: terraform init

- name: Terraform Format Check

run: terraform fmt -check -recursive

- name: Terraform Validate

working-directory: terraform/environments/prod

run: terraform validate

- name: Terraform Plan

 a id: plan
 m working-directory: terraform/environments/prod
 er run: terraform plan -no-color -out=tfplan
 V continue-on-error: true
d - name: Comment Plan on PR
 in uses: actions/github-script@v7
 v if: github.event_name == 'pull_request'
 Ar with:
  y script: |

   b const output = `#### Terraform Plan ••••••
   d \`\`\`
   re ${{ steps.plan.outputs.stdout }}
   a \`\`\``;
   ep github.rest.issues.createComment({
    Pr issue_number: context.issue.number,

             owner: context.repo.owner,

        repo: context.repo.repo,

        body: output

        })

terraform-apply:

runs-on: ubuntu-latest

needs: terraform-plan

if: github.ref == 'refs/heads/main' && github.event_name == 'push'

environment: production # Requires manual approval

steps:

                    - uses: actions/checkout@v4     Page 21P8aogfe272148 of 274

- uses: hashicorp/setup-terraform@v3

- name: Configure AWS via OIDC

uses: aws-actions/configure-aws-credentials@v4

with:

      role-to-assume: arn:aws:iam::123456789:role/TerraformApplyRole #

Higher permissions

      aws-region: ap-south-1

- run: terraform init

working-directory: terraform/environments/prod

- name: Terraform Apply

working-directory: terraform/environments/prod

run: terraform apply -auto-approve tfplan       a

Key Takeaways — Terraform                  Verm

     • Always use remote state (S3 + DynamoDB lock) — never commit terraform.tfstate to

   d Git
 vin • Use modules to avoid code duplication across environments
 r • Separate plan and apply roles — plan needs read-only permissions; apply needs write

   A permissions
 by • terraform plan -out=tfplan saves the exact plan so apply executes what was reviewed
 d • Use lifecycle { prevent_destroy = true } on critical resources like databases to

   re prevent accidental deletion
Prepa Common Pitfalls — Terraform

• Committing state files to Git — contains sensitive data and causes concurrent-access

corruption

• Not pinning provider versions — a provider update can break your configuration

• Using terraform apply without a saved plan — the actual change might differ from

what you reviewed

• Not using modules — leads to massive copy-paste across environments that drift over

time

• Forgetting ignore_changes on autoscaling desired_count — Terraform resets it every

apply

CHAPTER 11: AZURE DEVOPS

Introduction to Azure DevOps

Azure DevOps is Microsoft's end-to-end DevOps platform. It includes Azure Boards (project

management), Azure Repos (Git hosting), Azure Pipelines (CI/CD), Azure Artifacts (package

registry), and Azure Test Plans. It's deeply integrated with the Microsoft ecosystem and widely

used in enterprise environments, especially those running .NET workloads or using Azure cloud.

a Q40. [Beginner] What is Azure DevOps, and what are its main components?
rm Answer:
Ve Azure DevOps is a suite of development services that together cover the full software
ind development lifecycle:
rv Service
by A Azure Boards                                                Equivalent
             Purpose                                             Jira
             Agile project management, work items, sprints

d Azure Pipelines CI/CD automation
Azure Repos  Git repository hosting                              GitHub/GitLab
                                                                 Jenkins/GitHub Actions
re Azure Artifacts Package registry (NuGet, npm, Maven, Docker)  Nexus/JFrog Artifactory
pa Azure Test Plans Manual and exploratory testing               TestRail
Pre Azure Pipelines is the most commonly used component in DevOps interviews. It supports:

• YAML-based pipelines (pipeline as code)
• Classic pipelines (GUI-based, legacy)
• Multi-stage pipelines
• Environments with approval gates
• Integration with GitHub, Bitbucket, and Azure Repos

Q41. [Intermediate] Write a production-grade Azure Pipeline YAML for a

        .NET application deployment to AKS.                      Page 22P0aogfe272240 of 274

Answer:

# azure-pipelines.yml

trigger:

branches:

     include:

     - main

     - release/*

paths:

     exclude:

     - docs/**

     - README.md                                      a

pr:rm branches:

     e include:
     V - main
d variables:
   in - group: production-secrets
rv - name: dockerfilePath
                                      # Variable group from Azure Key Vault link

     A value: '$(Build.SourcesDirectory)/Dockerfile'
by - name: imageRepository
   value: 'my-dotnet-api'

d - name: containerRegistry
 re value: 'mycompanyacr.azurecr.io'
a - name: tag
 ep value: '$(Build.BuildId)'
Pr - name: k8sNamespace
     value: 'production'

stages:

   # ---- STAGE 1: Build and Test ----

- stage: BuildAndTest

     displayName: 'Build and Test'

     jobs:

     - job: Build

         displayName: 'Build .NET Application'

         pool:

            vmImage: 'ubuntu-latest'

steps:

- task: UseDotNet@2

displayName: 'Use .NET 8 SDK'

inputs:

packageType: 'sdk'

version: '8.0.x'

- task: DotNetCoreCLI@2

displayName: 'Restore NuGet packages'

inputs:

command: 'restore'

projects: '**/*.csproj'

                       feedsToUse: 'select'

       a vstsFeed: '$(System.TeamProjectId)/my-artifacts-feed'
     m - task: DotNetCoreCLI@2
      er displayName: 'Build'
      V inputs:

       d command: 'build'
       in projects: '**/*.csproj'
       v arguments: '--no-restore --configuration Release'
     Ar - task: DotNetCoreCLI@2
      y displayName: 'Run Unit Tests'
      b inputs:
       d command: 'test'
       re projects: '**/*Tests.csproj'
       a arguments: '--no-build --configuration Release --collect:"XPlat
p Code Coverage" --results-directory $(Agent.TempDirectory)'
     Pre - task: PublishCodeCoverageResults@2

                   displayName: 'Publish Code Coverage'

inputs:

summaryFileLocation:

'$(Agent.TempDirectory)/**/coverage.cobertura.xml'

- task: DotNetCoreCLI@2

displayName: 'Publish Application'

inputs:

command: 'publish'

publishWebProjects: true

arguments: '--no-build --configuration Release --output

          $(Build.ArtifactStagingDirectory)/app'    Page 22P2aogfe272242 of 274

       - task: PublishBuildArtifacts@1

       displayName: 'Publish Build Artifacts'

       inputs:

       PathtoPublish: '$(Build.ArtifactStagingDirectory)'

       ArtifactName: 'drop'

# ---- STAGE 2: Build Docker Image ----

- stage: DockerBuild

displayName: 'Build Docker Image'

dependsOn: BuildAndTest

condition: succeeded()

jobs:

         - job: DockerBuild                    # Service

    a pool:
     m vmImage: 'ubuntu-latest'
    er steps:
     V - task: Docker@2
      d displayName: 'Build and Push to ACR'
      in inputs:

       v command: 'buildAndPush'
       Ar repository: '$(imageRepository)'
       y dockerfile: '$(dockerfilePath)'
       b containerRegistry: 'my-acr-service-connection'
d connection in Azure DevOps
       re tags: |
        a $(tag)
        p latest
 Pre # ---- STAGE 3: Deploy to Staging ----
- stage: DeployStaging

displayName: 'Deploy to Staging'

dependsOn: DockerBuild

condition: succeeded()

jobs:

- deployment: DeployToStaging

displayName: 'Deploy to AKS Staging'

pool:

       vmImage: 'ubuntu-latest'

environment: 'staging' # Environment with optional approval gates

                       strategy:                           Page 22P3aogfe272243 of 274

runOnce:

            deploy:

            steps:

            - task: KubernetesManifest@1

            displayName: 'Deploy to Kubernetes'

            inputs:

                     action: 'deploy'

                     connectionType: 'azureResourceManager'

                     azureSubscriptionConnection: 'my-azure-subscription'

                     azureResourceGroup: 'my-rg'

                     kubernetesCluster: 'my-aks-cluster'

                                 namespace: 'staging'

          a manifests: |
            m kubernetes/deployment.yaml
            er kubernetes/service.yaml
          V containers:
d '$(containerRegistry)/$(imageRepository):$(tag)'
 in # ---- STAGE 4: Deploy to Production ----
 v - stage:
...
```

<sub>Source: devops interview</sub>

## 172. What is terraform-docs?

```text
A tool that automatically generates documentation for Terraform modules from variables,
outputs, and providers.

                                  a

terraform-docs markdown . > README.md

Verm Q390. What is infracost?
ind A CLI tool that estimates the cost of Terraform changes before applying them. Integrates with
v CI/CD to show cost impact on every PR.
by Ar Q391. What is Sentinel in Terraform Cloud/Enterprise?

A policy-as-code framework that enforces governance policies on Terraform runs — preventing

ed non-compliant infrastructure from being created.
par Q392. What is terraform apply -target?
Pre Applies changes only to a specific resource and its dependencies. Use cautiously — can cause

state drift if dependencies aren't considered.

terraform apply -target=aws_instance.web_server
```

<sub>Source: devops interview</sub>

## 173. What is the moved block in Terraform?

```text
Refactors resource addresses in state without recreating resources.

moved {

from = aws_instance.web                                              a
to = module.servers.aws_instance.web
}

Verm Q396. What is Atlantis?
ind An open-source Terraform pull request automation tool. Runs terraform plan on PR open
v and terraform apply on PR merge. Provides PR comments with plan output.
by Ar Q397. What is aws_caller_identity data source?
Returns the AWS account ID, ARN, and user ID of the caller.

ared data "aws_caller_identity" "current" {}
Prep output "account_id" { value = data.aws_caller_identity.current.account_id }
```

<sub>Source: devops interview</sub>

## 174. What is terraform show?

```text
Verma
Displays human-readable output of a state file or plan file.

d terraform show
in terraform show tfplan
                          # Current state
                           # Saved plan details
by Arv Q402. What is the one() function in Terraform?
Converts a list with 0 or 1 elements to either null or a single value. Used to safely handle optional

d data sources.
are Q403. What is a Terraform backend?
Prep Defines where and how state is stored and operations are performed. Backends: S3, GCS, Azure
Blob (remote state), Terraform Cloud, local (default). Remote backends enable team

collaboration.
```

<sub>Source: devops interview</sub>

## 175. What is lifecycle { ignore_changes = [] }?

```text
Tells Terraform to ignore changes to specific attributes. Common use: ignore_changes =

[desired_count] for ECS services managed by autoscaling.   a

m Q379. What are Terraform local values?
Ver Named expressions that can be reused within a module.
ind locals {
v common_tags = {
Ar Environment = var.environment
y ManagedBy = "Terraform"
b Team
= "platform"
d }
re }
Prepa Q380. What is a Terraform module source?
Where a module is loaded from: local path (./modules/vpc), Terraform Registry

(hashicorp/vpc/aws), Git (git::https://github.com/org/modules.git//vpc?ref=v1.2.0).
```

<sub>Source: devops interview</sub>

## 176. What is a Terraform data source?

```text
vind data "aws_ami" "ubuntu" {
Reads existing infrastructure information without managing it.

r most_recent = true
A owners
by filter {
= ["099720109477"] # Canonical

      name = "name"

  ed values = ["ubuntu/images/hvm-ssd/ubuntu-*-22.04-amd64-server-*"]
 r }
pa }
Pre Q369. What is terraform output?

Displays output values defined in outputs.tf. Used to extract resource attributes (IP addresses,
ARNs) after apply.

terraform output instance_public_ip
terraform output -json # Machine-readable format
```

<sub>Source: devops interview</sub>

## 177. What is terraform console?

```text
Verm

An interactive REPL for evaluating Terraform expressions. Useful for testing complex functions

d and expressions before using them in code.
rvin Q385. What is the templatefile() function?
by A Renders a template file with variable substitution.
d user_data = templatefile("${path.module}/user_data.sh.tpl", {
 re app_name = var.app_name
 a db_host = aws_db_instance.main.endpoint
Prep })
```

<sub>Source: devops interview</sub>

## 178. What is terraform fmt?

```text
red Formats Terraform files to the canonical style. Run terraform fmt -check in CI to enforce
pa formatting.
Pre Q375. What is the depends_on meta-argument?

Explicitly declares a dependency between resources that Terraform can't infer automatically.

resource "aws_ecs_service" "app" {
   depends_on = [aws_alb_listener.http]

}
```

<sub>Source: devops interview</sub>

## 179. What is terraform.tfvars?

```text
A file that automatically populates variable values. Avoid committing this file if it contains
                                                                    a
sensitive values. Use terraform.tfvars.example as a template.   Verm
```

<sub>Source: devops interview</sub>

## 180. What is terraform import?

```text
Brings existing infrastructure under Terraform management without recreating it.

terraform import aws_s3_bucket.my_bucket my-existing-bucket

Note: import only updates state — you still need to write the matching HCL configuration.
```

<sub>Source: devops interview</sub>

## 181. What is Terraform's precondition and postcondition?

```text
Validation checks on resource attributes.

lifecycle {

precondition {

   condition              = var.instance_type != "t2.micro" || var.environment ==

"dev"

   error_message = "t2.micro is only allowed in dev environment"

}

}
```

<sub>Source: devops interview</sub>

## 182. What is checkov for Terraform?

```text
A static analysis tool that scans Terraform, CloudFormation, and Kubernetes manifests for security
misconfigurations and compliance violations.

checkov -d terraform/ --framework terraform
```

<sub>Source: devops interview</sub>

## 183. What is Terragrunt?

```text
A thin wrapper around Terraform that adds DRY configurations, remote state management, and
module dependency management. Used in large multi-account, multi-region setups.
```

<sub>Source: devops interview</sub>

## 184. What is terraform state mv?

```text
Moves a resource within state — used when refactoring (renaming resources, moving into

modules) without recreating infrastructure.                      a
```

<sub>Source: devops interview</sub>

## 185. What is terraform state pull?

```text
Downloads and outputs the current state from the remote backend. Useful for inspection or
manual editing.

terraform state pull > current-state.json
```

<sub>Source: devops interview</sub>

## 186. What is terraform providers lock?

```text
Creates or updates .terraform.lock.hcl — a lock file for provider versions and checksums.
Ensures reproducible builds across machines.
```

<sub>Source: devops interview</sub>

## 187. What is terraform taint?

```text
(Deprecated in favor of -replace flag) Marks a resource for recreation on next apply.

terraform apply -replace="aws_instance.web"
```

<sub>Source: devops interview</sub>

## 188. What is terraform refresh?

```text
Updates the state file to match the real-world infrastructure by querying the provider APIs.
Detects drift without making changes.
```

<sub>Source: devops interview</sub>

## 189. What is toset(), tolist(), tomap() in Terraform?

```text
Type conversion functions. toset() converts a list to a set (removes duplicates). Used
with for_each which requires a set or map.
```

<sub>Source: devops interview</sub>

## 190. What is terraform graph?

```text
Generates a visual dependency graph in DOT format.

terraform graph | dot -Tsvg > graph.svg
```

<sub>Source: devops interview</sub>

## 191. How do you handle Terraform state file conflicts?

```text
Enable remote state with locking: store state in S3 and use a DynamoDB table for state locking.
When one person runs 'terraform apply', DynamoDB acquires a lock — others see 'Error: state is locked' until
the lock is released. This prevents concurrent applies that cause conflicts. If a lock gets stuck (e.g., after a
crash), use 'terraform force-unlock ' to release it manually. Never allow two team members to apply from local
state simultaneously.

                    DevOps Interview Preparation Guide | Linux • Git • CI/CD • Docker • Kubernetes • AWS • Terraform
```

<sub>Source: devops interview1</sub>

## 192. What is Terraform State, and why is it important?

```text
Terraform State is a JSON file (terraform.tfstate) that tracks the current state of all resources
Terraform manages. It maps your configuration to real-world resources. Terraform uses it to calculate the diff
(plan) between desired and actual state. Without state, Terraform cannot know what already exists. Always
store state remotely (S3 + DynamoDB for locking) — never in version control. State enables team collaboration
and prevents duplicate resource creation.
```

<sub>Source: 100devopsinterview; 2/DevOps Interview Q_A; 2/Devops Interview Handbook-3; devops interview1; devops over all/Ace Your DevOps Interview</sub>

## 193. What is drift detection in Terraform?

```text
o Detecting changes in infrastructure that are not in the Terraform state.

12. Kubernetes Advanced Topics
```

<sub>Source: devops over all/1785088617045</sub>

## 194. What are the best practices for Terraform state management?

```text
o Store state in remote backends (S3, Azure Blob).
o Use state locking to prevent conflicts.
```

<sub>Source: devops over all/1785088617045</sub>

## 195. How does GitOps differ from traditional IaC?

```text
o GitOps enforces version-controlled infrastructure and automatic reconciliation.
```

<sub>Source: devops over all/1785088617045</sub>

## 196. What is a Terraform module?

```text
o A reusable, parameterized collection of Terraform configurations.
```

<sub>Source: devops over all/1785088617045</sub>

## 197. How do you ensure team collaboration in Terraform?

```text
Use remote backend with locking (e.g., S3 + DynamoDB).
     Use Terraform Cloud/Enterprise for governance.

✅ Terraform section done.

SECTION 5: Configuration Management (Ansible, Chef, Puppet)
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 198. Explain Terraform architecture.

```text
Core: Reads config and manages lifecycle.
Providers: Plugins for cloud platforms.
State File: Stores infrastructure state for tracking changes.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 199. What is Terraform and why is it popular?

```text
Open-source IaC tool by HashiCorp.
Uses HCL (HashiCorp Configuration Language).
Multi-cloud support (AWS, Azure, GCP).
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 200. Explain terraform init, plan, apply, destroy.

```text
init – Initialize working directory.
plan – Show execution plan.
apply – Apply changes.
destroy – Delete resources.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 201. How do you handle drift in Terraform?

```text
Use terraform plan to detect differences between real infrastructure and
state file.
Run terraform apply to fix.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 202. Explain depends_on in Terraform.

```text
Forces explicit resource dependency.
Useful when implicit dependencies are not enough.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 203. How do you upgrade Terraform version safely?

```text
Use terraform version to check.
Run terraform 0.x upgrade command if major changes.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 204. Terraform Execution

```text
● Executing Terraform commands with subprocess: python import subprocess # Initialize Terraform subprocess.run(['terraform', 'init']) # Apply configuration subprocess.run(['terraform', 'apply', '-auto-approve'])
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 205. Infrastructure as Code (Terraform/Ansible)

```text
IaC automates infrastructure provisioning. These commands are used daily for
reproducible infra.

Command                         Description

terraform init                  Initialize Terraform

terraform plan                  Preview infra changes

terraform apply                 Apply changes

terraform destroy               Tear down infra

ansible-playbook play.yml       Run playbook

ansible all -m ping             Test connection

ansible-vault encrypt file.yml  Encrypt secrets

ansible-vault decrypt file.yml  Decrypt secrets

Command                              Description
packer build image.json              Build machine image
vagrant up                           Start Vagrant VM
```

<sub>Source: devops over all/DevOps Cheat Sheet </sub>

## 206. Modules

```text
module "vpc" {
 source = "terraform-aws-modules/vpc/aws"
 name = "my-vpc"
 cidr = "10.0.0.0/16"

   azs     = ["us-west-2a", "us-west-2b"]

   public_subnets = ["10.0.1.0/24", "10.0.2.0/24"]

   private_subnets = ["10.0.3.0/24", "10.0.4.0/24"]

}

Terraform Commands Cheat Sheet

   ● terraform init: Initializes the Terraform configuration.
   ● terraform fmt: Formats configuration files.
   ● terraform validate: Validates the configuration files.
   ● terraform plan: Previews changes to be applied.
   ● terraform apply: Applies the changes to reach the desired state.

   ● terraform destroy: Destroys the infrastructure and removes it from the
       state.

   ● terraform show: Displays the current state of resources.
   ● terraform state list: Lists resources in the current state.
   ● terraform taint <resource>: Marks a resource for recreation.
   ● terraform import <resource> <resource_id>: Imports existing resources

       into Terraform.
   ● terraform providers: Lists the providers used in the configuration.

Terraform Best Practices

   ● Use Version Control to manage your Terraform code.
   ● Break your code into Modules for reusability.
   ● Use Remote State (e.g., AWS S3, Terraform Cloud) to store state files.
   ● Always run terraform plan before terraform apply.
   ● Use terraform fmt & terraform validate to ensure code correctness.
   ● Avoid hardcoding secrets; use environment variables or secret management

       tools.
   ● Keep configurations modular and well-documented.

   ● CloudFormation (stacks, templates)

1. CloudFormation Concepts

   ● Stack → A group of AWS resources defined in a template.
   ● Template → /JSON file defining resources and configurations.
   ● StackSet → Deploys stacks across multiple accounts and regions.
   ● Change Set → Previews updates before applying changes.
   ● Rollback → Automatic stack rollback if an error occurs.
   ● Drift Detection → Identifies manual changes made outside

       CloudFormation.

2. CloudFormation Template Example

AWSTemplateFormatVersion: "2010-09-09"
Description: "Basic AWS CloudFormation Example"
Resources:
 MyBucket:

   Type: "AWS::S3::Bucket"
 MyEC2Instance:
   Type: "AWS::EC2::Instance"
   Properties:

    InstanceType: "t2.micro"
    ImageId: "ami-0abcdef1234567890"
Outputs:
 InstanceID:
   Description: "The Instance ID"
   Value: !Ref MyEC2Instance

3. CloudFormation CLI Commands
Stack Operations
aws cloudformation create-stack --stack-name my-stack --template-body
file://template.
aws cloudformation update-stack --stack-name my-stack --template-body
file://template.

aws cloudformation delete-stack --stack-name my-stack

Viewing Stack Details
aws cloudformation describe-stacks --stack-name my-stack
aws cloudformation list-stack-resources --stack-name my-stack
aws cloudformation describe-stack-events --stack-name my-stack

Change Set (Preview Changes)
aws cloudformation create-change-set --stack-name my-stack --template-body
file://template. --change-set-name my-change-set
aws cloudformation describe-change-set --stack-name my-stack --change-set-name
my-change-set
aws cloudformation execute-change-set --stack-name my-stack --change-set-name
my-change-set

Drift Detection
aws cloudformation detect-stack-drift --stack-name my-stack
aws cloudformation describe-stack-drift-detection-status --stack-name my-stack

4. CloudFormation Best Practices

✅ Use Parameters for Flexibility

Define parameters to make templates reusable:
Parameters:
 InstanceType:

   Type: String
   Default: "t2.micro"
   AllowedValues: ["t2.micro", "t2.small", "t2.medium"]

✅ Use Mappings for Region-Specific Configurations

Mappings:
 RegionMap:
   us-east-1:

    AMI: "ami-12345678"
   us-west-1:

    AMI: "ami-87654321"

✅ Use Conditions for Conditional Resource Creation

Conditions:
 IsProd: !Equals [!Ref "Environment", "prod"]
Resources:

 MyDatabase:
   Type: "AWS::RDS::DBInstance"
   Condition: IsProd

✅ Use Outputs to Export Values

Outputs:
 S3BucketName:
   Description: "Name of the created S3 bucket"
   Value: !Ref MyBucket
   Export:

    Name: MyBucketExport

✅ Use Nested Stacks for Large Templates

Break large stacks into smaller, reusable nested stacks.

5. CloudFormation Troubleshooting
   ● Stack creation fails: Check describe-stack-events for error details.
   ● Parameter validation error: Ensure correct parameter types and values.
   ● Rollback triggered: Check logs and describe-stack-events to debug.
   ● Resources stuck in DELETE_FAILED: Manually delete dependencies
       before retrying.
   ● Template validation error: Use aws cloudformation validate-template
       --template-body file://template to validate the template.

4. Containerization & Orchestration

   ● Docker (build, run, volumes, networks, compose)

Basic Commands

   ● docker ps – List running containers
   ● docker ps -a – List all containers
   ● docker info – Get Docker configuration
   ● docker version – Get Docker version

Image Commands

   ● docker build -t <image>:<tag> . – Build an image from a Dockerfile
   ● docker login <repository> – Authenticate with a remote repository
   ● docker push <image>:<tag> – Push an image to a repository
   ● docker pull <image>:<tag> – Pull an image from a repository
   ● docker images – List locally available images
   ● docker create <image>:<tag> – Create a container from an image
   ● docker rmi <image> – Delete an image
   ● docker save <image> – Save an image as a tarball
   ● docker search <image> – Search for an image in a repository

Container Commands

   ● docker inspect <container> – View container details
   ● docker stats <container> – Display live resource usage
   ● docker logs <container> – View container logs
   ● docker run <container> – Run a container
   ● docker kill <container> – Force stop a running container
   ● docker start <container> – Start a stopped container
   ● docker stop <container> – Gracefully stop a running container
   ● docker restart <container> – Restart a container
   ● docker rm <container> – Remove a container
   ● docker port <container> – Show port mappings
   ● docker pause <container> – Suspend container processes
   ● docker unpause <container> – Resume container processes

Network Commands

   ● docker network ls – List networks
   ● docker network inspect <network> – View network details
   ● docker network create <network> – Create a network
   ● docker network rm <network> – Delete a network
   ● docker network connect <network> <container> – Connect a container to a

       network
   ● docker network disconnect <network> <container> – Disconnect a container

       from a network

Volume Commands

   ● docker volume ls – List volumes
   ● docker volume inspect <volume> – View volume details
   ● docker volume create <volume> – Create a volume
   ● docker volume rm <volume> – Delete a volume

Copy & Execution Commands

   ● docker cp <container>:<source_path> <dest_path> – Copy from container to
       host

   ● docker cp <source_path> <container>:<dest_path> – Copy from host to
       container

   ● docker exec -ti <container> <command> – Run a command inside a running
       container

Dockerfile Commands

   ● FROM <image>:<tag> – Base image for the container
   ● COPY <source> <destination> – Copy files/directories
   ● ADD <source> <destination> – Copy files & extract archives
   ● CMD ["command", "arg1"] – Default command executed in container
   ● ENTRYPOINT ["command", "arg1"] – Container’s main command
   ● LABEL key=value – Add metadata
   ● ENV key=value – Set environment variables
   ● EXPOSE <port> – Declare exposed ports
   ● RUN <command> – Run command during image build
   ● WORKDIR <path> – Set working directory

System & Diagnostics

   ● docker system df – Show Docker disk usage
   ● docker system info – Display system details
   ● docker diff <container> – Show modified files in a container
   ● docker top <container> – Show running processes inside a container

General Best Practices for Dockerfiles:

   1. Minimize Layers: Combine RUN, COPY, and ADD commands to reduce
       layers and image size.

   2. Use Specific Versions: Always specify versions for base images (e.g.,
       FROM python:3.9-slim).

   3. .dockerignore: Use .dockerignore to exclude unnecessary files (e.g., .git,
       node_modules).

   4. Multi-Stage Builds: Separate the build process and runtime environment to
       optimize image size.

   5. Non-root User: Always create and use a non-root user for security.
   6. Leverage Docker Cache: Copy dependencies first, so Docker can cache

       them for faster builds.

Dockerfile Examples with different Programming language

1. Python (Flask/Django)

dockerfile

FROM python:3.9-slim AS base

WORKDIR /app

# Install dependencies

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# Copy the app files

COPY . .

EXPOSE 5000
# Run as a non-root user
RUN useradd -m appuser
USER appuser
CMD ["python", "app.py"]

Best Practices:
   ● --no-cache-dir to prevent caching Python packages.
   ● Copy requirements.txt first to leverage Docker cache.
   ● Use a non-root user (appuser).

2. Node.js
dockerfile
FROM node:16-alpine AS build
WORKDIR /app
# Install dependencies
COPY package.json package-lock.json ./
RUN npm install --production
# Copy the app code
COPY . .
EXPOSE 3000
# Run as a non-root user
RUN addgroup --system app && adduser --system --ingroup app app
USER app

CMD ["node", "app.js"]

Best Practices:
   ● Use --production to avoid installing devDependencies.
   ● Multi-stage builds for optimized images.
   ● Use a non-root user (app).

3. Java (Spring Boot)
dockerfile
FROM openjdk:17-jdk-slim AS build
WORKDIR /app
# Copy the jar file
COPY target/myapp.jar myapp.jar
EXPOSE 8080
# Run as a non-root user
RUN addgroup --system app && adduser --system --ingroup app app
USER app
CMD ["java", "-jar", "myapp.jar"]

Best Practices:
   ● Multi-stage builds for separating build and runtime.
   ● Use -jdk-slim for smaller images.
   ● Non-root user (app).

4. Ruby on Rails

dockerfile
FROM ruby:3.0-alpine
# Install dependencies
RUN apk add --no-cache build-base
WORKDIR /app
# Install Ruby gems
COPY Gemfile Gemfile.lock ./
RUN bundle install --without development test
# Copy the app code
COPY . .
EXPOSE 3000
# Run as a non-root user
RUN addgroup --system app && adduser --system --ingroup app app
USER app
CMD ["rails", "server", "-b", "0.0.0.0"]

Best Practices:
   ● Install dependencies in one RUN statement.
   ● Avoid devDependencies in production.
   ● Use non-root user (app).

5. Go
dockerfile
FROM golang:1.16-alpine AS build

WORKDIR /app
# Copy and install dependencies
COPY go.mod go.sum ./
RUN go mod tidy
# Copy the app code and build
COPY . .
RUN go build -o myapp .
# Use a minimal base image for running
FROM alpine:latest
WORKDIR /app
# Copy the binary
COPY --from=build /app/myapp .
EXPOSE 8080
# Run as a non-root user
RUN addgroup --system app && adduser --system --ingroup app app
USER app
CMD ["./myapp"]

Best Practices:
   ● Multi-stage build to separate build and runtime.
   ● alpine for smaller runtime images.
   ● Non-root user (app).
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 207. Running the Configuration

```text
Initialize Terraform:
terraform init
Apply the Configuration:
terraform apply

   ● Confirm by typing yes when prompted.
Inspect Output Values:
terraform output
Destroy the Infrastructure:
terraform destroy

Terraform Advanced Configuration Use Cases
1. Provider Configuration:
provider "aws" {
 region = "us-west-2"
}

2. Resource Creation:

resource "aws_instance" "example" {

   ami       = "ami-0c55b159cbfafe1f0"

   instance_type = "t2.micro"

   tags = {

      Name = "ExampleInstance"

   }

}

3. Variable Management:
variable "region" {
 default = "us-west-2"
}

provider "aws" {
 region = var.region
}
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 208. Terraform Failures / State Lock

```text
• Partial infrastructure creation if apply fails midway.
• Use terraform state list and terraform refresh .
• State lock prevents parallel runs overwriting infrastructure.

  Backend (S3 + DynamoDB) recommended for remote state locking.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 209. State file accidentally deleted.

```text
212.  Two engineers run apply simultaneously.
213.  Resource exists but not in state.
214.  Apply fails halfway.
215.  Drift detected in production.
216.  Terraform destroys critical resource accidentally.

217.  Backend unavailable.
218.  Azure Storage backend corrupted.
219.  Terraform upgrade breaks modules.
220.  Large infrastructure takes 45 minutes to apply.
```

<sub>Source: docker/Docker</sub>

## 210. Terraform: Error acquiring state lock

```text
DESCRIPTION  Terraform cannot acquire the state lock because another operation holds it.
ROOT CAUSE
             Terraform uses state locking (DynamoDB for S3 backend) to prevent concurrent
CAUSE        modifications; an existing lock blocks new operations.
SOLUTION
             Previous Terraform run crashed without releasing lock, or concurrent apply.

                 • Check lock info: terraform force-unlock <lock-id>
                 • Verify no concurrent run is active
                 • Check DynamoDB table for stale lock entry
                 • Use -lock=false only in emergencies
```

<sub>Source: linux_troubleshoot</sub>

## 211. Terraform

```text
Infrastructure as code, including the commands nobody tells juniors about

terraform init / plan / apply         BASIC
terraform fmt && terraform validate
                                     Standard workflow: initialize, preview, apply changes
                                     Format and sanity-check configuration files

terraform state list                 INTERMEDIATE

terraform import aws_instance.web         List every resource tracked in the current state
i-0123456789                              Bring an existing resource under Terraform management

terraform workspace new staging           Create an isolated state workspace per environment

terraform state mv aws_instance.old  EXPERT
aws_instance.new
                                     Refactor resource addresses without destroying infra
terraform force-unlock <lock-id>
                                     Release a stuck state lock (coordinate with the team first)
terraform plan -target=module.eks    Scoped plan for large infrastructure changes
-out=eks.plan
                                     Visualize resource dependency graph
terraform graph | dot -Tsvg >
graph.svg

Muhammad Tayyab · DevOps                                                                          Page 7

REAL-TIME DEVOPS COMMANDS                                                     PRODUCTION REFERENCE
```

<sub>Source: 300 aws questions; Terraform/200_Terraform_Interview_Questions_and_Answers; Terraform/Terraform Interview Questions; Terraform/Terraform Interview Questions & Answers ; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup; devops over all/1785088617045; real time devops commands</sub>

## 212. What if Terraform plan shows no changes, but someone manually

```text
modified infra?

   Invisible drift detected! Terraform won't notice external changes unless you run
terraform refresh. Future applies might overwrite manual updates without warning.

                                   Always detect drift before applying!

                                Terraform Drift Detection Process

                            Detect Invisible Drift

                                   Identify extermal changes. not
                                   recognized by Terraform

                            Run Terraform Refresh

                                   Execute command to update
                                   Terralformis state

                            Update Terraform State

                                   Modify state to reflect cument
                                   infrastructure

                            Apply Changes

                                   implement updates to the
                                   infrastructure

                            Prevent Overwrite

                                   Ensure manual changes
                                   are not lost

                                                                             Jaswindder Kummar

                                                                                        Director of Cloud Strategy DevOps
                                                                                                                        & Security
```

<sub>Source: scenario-based questions</sub>

## 213. What if you remove a resource from your Terraform config?

```text
Terraform sees it as unwanted! On the next apply. Terraform will destroy it unless
you manually remove it from the state [terraform state rm). Use prevent destroy to

                                         avoid accidental deletions!

               Terraform Drift Detection Process                                                                                    Repost

Manual Infra Change

An infrastructure component is
modified manually

Terraform Apply Detection

Terraform detects the manual
change during the apply process

State Update

Terraform updates its state to
reflect the cument infrastructure

Plan Execution

Terraform executes the plan to
apply changes

Resource Marked for Destruction

The manually changed resource
is marked for destruction

Prevent Destruction Applied

The prevent, destroy argument is
applied to safeguard the resource

Resource Preservation

The resource is praeserved and
not destroyed.

                                                                             Jaswindder Kummar

                                                                                        Director of Cloud Strategy DevOps
                                                                                                                        & Security
```

<sub>Source: scenario-based questions</sub>

## 214. What if a Terraform apply fails halfway?

```text
Partially deployed chaos! Successfully created resources stay live, but failed ones
  remain in a tainted state. Terraform will retry the failed ones on the next apply.
                                Know how to handle tainted resources!

                                  Handling Tainted Resources in
                                                 Terraform

                                            Resource Creation

                                                        Resources are created
                                                           successfully or fail

Retry on Next Apply            Tainted State

Terraform retises tailed          Failed resources
resources on the ned apply  enter a tainted state

                                                                                  Jaswindder Kummar

                                                                                               Director of Cloud Strategy DevOps
                                                                                                                               & Security
```

<sub>Source: scenario-based questions</sub>

## 215. What if two engineers run terraform apply at the same time?

```text
State fille clashi Without proper locking, Terraform risks state corruption, leading to
             unpredictable infrastructure drift. Use remote state with locking!

                             How to manage Terraform state files
                                        to prevent corruption?

Use Remote State with             Use Local State without
            Locking                          Locking

Ensures state file integrity and   Risk of state corruption and
  prevents corruption during         infrastructure drift due to
      simultaneous applies.            simultaneous applies.

                                                                                 Jaswindder Kummar

                                                                                             Director of Cloud Strategy DevOps
                                                                                                                             & Security
```

<sub>Source: scenario-based questions</sub>

## 216. What if your Terraform state file is deleted?

```text
Disaster mode on! Terraform loses track of its deployments and tries
 to rebuild everything from scratch—risking conflicts and duplicate
                    resources. Always back up your state file!

Terraform State File Deletion Consequences

      Lack of        Incomplete                Resource
     Backups        Deployments                Conflicts

    No recovery of   Potential service  Duplicate infrastructure
deployed resources         outages                 creation

                                                                                  Jaswindder Kummar

                                                                                              Director of Cloud Strategy DevOps
                                                                                                                              & Security
```

<sub>Source: scenario-based questions</sub>

## 217. What if a provider API changes between Terraform versions?

```text
Version mismatch headaches! Unexpected failures, resource
              re-creations, or broken configs might occur. Always test
                           updates in a staging environment first!

                    Managing Terraform Version Mismatches

Unexpected     Resource    Broken             Staging
   Failures  Re-creations  Configs  Environment Testing

                                                                               Jaswindder Kummar

                                                                                           Director of Cloud Strategy DevOps
                                                                                                                           & Security
```

<sub>Source: scenario-based questions</sub>

## 218. What if your Terraform modules have circular dependencies?

```text
Infinite loop of doom! Terraform refuses to proceed, throwing
        dependency cycle errors. Refactor your modules and break cycles!

Breaking Terraform Dependency Cycles

Validate    Identify Circular
Changes       Dependencies

Break       Refactor
Dependency  Modules
Cycles

                                                                               Jaswindder Kummar

                                                                                          Director of Cloud Strategy DevOps
                                                                                                                           & Security
```

<sub>Source: scenario-based questions</sub>

## 219. What if you lose access to the remote backend storing your Terraform state?

```text
Loss of access can lead to a complete inability to manage your
     infrastructure. Ensure you have proper access controls and backup

                         strategies in place to avoid this scenario.
```

<sub>Source: scenario-based questions</sub>

## 220. How do you stay current with DevOps tools and cloud trends?

```text
Category: Behavioral / Cultural Fit
- Daily: Follow AWS/Azure/HashiCorp release notes, CNCF newsletter, and DevOps Weekly.
- Learning: Certifications in AWS Solutions Architect, CKA (Certified Kubernetes Administrator),
and HashiCorp Terraform Associate.
- Practice: I maintain a personal GitHub lab repository where I experiment with new tools
(recently: OpenTofu, Argo CD GitOps, Karpenter for node provisioning).

- Community: I contribute to open-source Terraform modules and attend local DevOps meetups.
- At work: I run internal 'DevOps Friday' tech talks — 30-minute sessions where the team shares
new tools or post-incident learnings.

Example: I recently migrated our team from Terraform Cloud to Atlantis + GitHub Actions for
plan/apply workflows — a tool I learned about from the CNCF Slack community. This gave us
better audit trails, cost $0 vs $300/month for Terraform Cloud, and integrated seamlessly with
our existing GitHub-based workflow.

SECTION 2: TRICKY QUESTIONS & HOW TO HANDLE THEM

T1. "You have 8.5 years experience but you don't seem to know X deeply."

Category: Handling Tough Questions
Stay calm. Acknowledge it honestly, then pivot to strength and learning attitude.

"You're right — I haven't used X in production, but I have strong foundational knowledge of it
and have worked with Y which solves similar problems. Given my track record of picking up
tools quickly, I'm confident I can get productive with X within 2-3 weeks. I've already started
exploring it — [mention what you've done]."

T2. "Terraform vs Pulumi — why should we use Terraform?"

Category: Tool Comparison
Don't be a zealot — show balanced thinking:

"Both have merits. Terraform has the largest ecosystem, mature state management, and is the
industry standard for multi-cloud IaC. Pulumi is excellent for teams that want to use general-
purpose languages like Python or TypeScript. I would always let team skill and project
requirements drive the tool decision."

T3. "What's the biggest mistake you've made in your DevOps career?"

Category: Self-Awareness
Be honest, show self-awareness and learning:

"Early in my career, I ran terraform apply in the wrong environment — staging config in
production — due to a missing env check. It caused a 20-minute partial outage. From that
incident, I implemented environment-tagged state backends, branch-based pipeline triggers,
and mandatory plan review steps. I now always have 2 safeguards before any apply in
production. That mistake made me design much more defensively."

T4. "How do you handle a situation where management asks for a shortcut that
compromises security?"

Category: Integrity / Business Awareness
"I'd present the risk clearly — in business terms, not just technical ones. For example: 'If we skip
encryption, we risk a breach that could cost $X in fines and $Y in customer trust.' I'd propose a
risk-adjusted alternative that meets the timeline while preserving security essentials. If still
overruled, I'd ensure the risk is documented and accepted in writing. I've never compromised on
security posture without documented, conscious risk acceptance."

T5. "Where do you see yourself in 5 years?"

Category: Career Goals
"I see myself growing into a Principal DevOps Engineer or Cloud Architect role — designing
infrastructure strategies at an organizational level, mentoring teams, and driving platform
engineering initiatives. I'm looking for an environment where I can grow toward that goal while
delivering real impact."

SECTION 3: QUESTIONS TO ASK THE INTERVIEWER

About the Role & Team
- What does the current infrastructure setup look like — what's the ratio of AWS vs Azure usage
today?
- How large is the DevOps/platform team, and how is it structured (centralized platform vs
embedded)?
- What are the biggest infrastructure or DevOps pain points the team is trying to solve in the
next 6 months?

About Technology & Practices
- What's the current state of your Terraform adoption — are you fully on IaC or still in transition?
- How do you handle Terraform state management at scale — do you use Terraform Cloud,
Atlantis, or self-hosted?
- What's your current Kubernetes setup — EKS, AKS, or self-managed? What's the cluster
count and scale?
- How mature is your observability stack — are you using a centralized monitoring platform?

About Culture & Growth
- How does the team approach blameless post-mortems and continuous improvement?
- What does the on-call rotation look like, and how are incidents managed?
- What does a successful first 90 days look like for someone in this role?
- Are there opportunities to contribute to open-source or internal developer tooling initiatives?
```

<sub>Source: top20devopsquestions</sub>

## 221. How do you manage multi-environment (dev/staging/prod) infrastructure in Terraform?

```text
Category: Technical — Terraform / Environments
I use two approaches depending on team size and complexity:

- Directory-based separation: Separate terraform/ directories per environment with shared
modules. Best for environments with significantly different configs.
- Terraform Workspaces: Single codebase, multiple state files. Best for environments with
identical structure but different sizing.

Environment-specific variable files:

            # environments/prod/terraform.tfvars

environment = "prod"
aks_node_count = 10
aks_node_size = "Standard_D4s_v3"
enable_ha = true

            # environments/dev/terraform.tfvars

environment = "dev"
aks_node_count = 2
aks_node_size = "Standard_B2s"
enable_ha = false

In GitHub Actions, the environment is determined by branch:
- name: Terraform Apply

               run: terraform apply -var-file=environments/BRANCH_NAME/terraform.tfvars -
            auto-approve

Real-Time Example: Managed 4 environments for a logistics platform on Azure using directory-
based Terraform. Each environment shared 12 reusable modules. Production had stricter NSG
rules, Private Endpoints enforced via Azure Policy, and geo-redundant storage — all handled
via tfvars overrides.
```

<sub>Source: top20devopsquestions</sub>

## 222. How do you structure Terraform code for large-scale cloud infrastructure?

```text
Category: Technical — IaC / Terraform
I follow a modular, environment-separated Terraform structure using workspaces or directory-
based separation. I always store state remotely in S3/Azure Blob with state locking via
DynamoDB/Azure Table Storage.

Typical directory structure:   # VPC, subnets, NSGs
                               # EC2, AKS, EKS
            terraform/         # S3, Azure Storage
            ├── modules/
            │ ├── networking/  # IAM, DNS, shared resources
            │ ├── compute/
            │ └── storage/
            ├── environments/
            │ ├── dev/
            │ ├── staging/
            │ └── prod/
            └── global/

Key practices:
- Use remote backend with state locking
- Enforce Terraform fmt, validate, and tfsec in CI pipeline
- Use terraform.tfvars per environment; never hardcode secrets
- Tag all resources consistently (Owner, Env, CostCenter)

Real-Time Example: At my previous company (supply chain domain), I built a Terraform module
library for Azure that provisioned AKS clusters, Azure Container Registry, Key Vault, and
Application Gateway. This reduced new environment setup from 3 days to 28 minutes and was
reused across 6 product teams.
```

<sub>Source: top20devopsquestions</sub>

## 223. How do you handle Terraform state management and state drift in production?

```text
Category: Technical — Terraform / State Management

State management is critical in production Terraform environments. My approach:

- Remote state in S3 (with versioning) + DynamoDB state locking for AWS
- Azure: azurerm backend with Azure Blob Storage + lease-based locking
- Run terraform plan in CI for every PR to catch drift early
- Use terraform refresh and then plan -detailed-exitcode in scheduled pipelines to detect drift

Detecting and fixing drift:

            # Detect drift
            terraform plan -detailed-exitcode # exit code 2 = drift detected

            # Import manually created resources back into state
            terraform import azurerm_resource_group.rg
            /subscriptions/xxx/resourceGroups/my-rg

            # Remove orphaned state entries
            terraform state rm azurerm_storage_account.old_account

Real-Time Example: In production, a team manually created an Azure NSG rule during an
incident. The next Terraform apply would have deleted it. I had a scheduled GitHub Actions job
running terraform plan every 6 hours, which caught the drift within hours. We imported the rule
into state and codified it, preventing outage.
```

<sub>Source: top20devopsquestions</sub>

## 224. SCENARIO: Terraform plan shows resources will be destroyed in prod. How do you handle it?

```text
Category: Scenario-Based — Terraform / Risk Management
This is a critical situation. My response:

- NEVER run terraform apply blindly when destroy actions appear in plan.
- Understand WHY: Is it intended? Is it a state drift? Is it a resource rename?
- Use lifecycle rules to protect critical resources:

            resource "azurerm_postgresql_server" "db" {

lifecycle {
prevent_destroy = true # Blocks accidental destruction
create_before_destroy = true
}
}

- Use targeted apply if only specific resources need updating: terraform apply -
target=azurerm_app_service.web
- In CI pipeline: enforce a manual approval gate on any plan that contains destroy actions.

Real-Time Example: A team member renamed an RDS identifier in Terraform, which showed
destroy+create in the plan — this would have caused data loss. My pipeline's destroy-detection
script flagged it, blocked auto-apply, and sent an alert. We used: terraform state mv
aws_db_instance.old aws_db_instance.new — zero downtime, zero data loss.
```

<sub>Source: top20devopsquestions</sub>

