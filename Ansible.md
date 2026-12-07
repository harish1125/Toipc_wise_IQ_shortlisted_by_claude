# Ansible Interview Questions

68 unique questions (duplicates across source PDFs removed).

---

## 1. What's the difference between Terraform and Ansible?

```text
Terraform is declarative infrastructure provisioning — it creates and manages the lifecycle of cloud resources.
Ansible is primarily configuration management/orchestration — installing software, changing config on
existing servers. Many teams use Terraform to provision infra and Ansible to configure it.
```

<sub>Source: 100devopsinterview</sub>

## 2. What is Ansible and how does it differ from Terraform in your workflow?

```text
ible is agentless configuration management that connects over SSH to configure existing servers —
  installing packages, managing files, and running tasks idempotently via YAML playbooks. In practice,
  Terraform provisions the infrastructure and Ansible configures the software on top of it.
```

<sub>Source: 100devopsinterview</sub>

## 3. What is an Ansible playbook and how is idempotency achieved in it?

```text
A playbook is a YAML file defining a series of tasks to run against target hosts. Idempotency comes from
Ansible modules checking current state before acting — e.g., the `package` module only installs if the package
is absent, so re-running the playbook doesn't reinstall or error out.
```

<sub>Source: 100devopsinterview</sub>

## 4. What does idempotency mean in the context of infrastructure automation, and why does it matter?

```text
An idempotent operation produces the same end state no matter how many times it's run. It matters because
pipelines and playbooks often re-run after partial failures — idempotency ensures re-running doesn't create
duplicate resources or break existing state.
```

<sub>Source: 100devopsinterview</sub>

## 5. Install Nginx on 10 servers using Ansible?

```text
Use inventory + playbook:

hosts: web
tasks:

   - name: Install nginx
       apt: name=nginx state=present
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 6. Explain Ansible structure.

```text
Folder structure:

inventories/
roles/
playbooks/
group_vars/
host_vars/
ansible.cfg
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 7. What is a playbook?

```text
A YAML file that defines tasks, modules, and roles to execute
automation.
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 8. Ansible - Install Nginx

```text
---
- name: Install Nginx

   hosts: all
   become: yes

   tasks:
       - name: Install nginx
          apt:
              name: nginx
              state: present
```

<sub>Source: 2/DevOps Interview Scripts</sub>

## 9. Inventory Infrastructure and Dependencies

```text
• ✅ List all infrastructure components: VMs, containers, databases, storage, networking
• ✅ Document service dependencies and critical paths
• ✅ Identify single points of failure
```

<sub>Source: 2/devops-interview-part-04</sub>

## 10. How do you use Ansible for provisioning and configuration

```text
management?

Answer: To use Ansible for provisioning and configuration management:
- Install Ansible: Set up Ansible on a control machine.

- Create inventory file: Define the target hosts in an inventory file.

- Write playbooks: Create YAML-based playbooks that define tasks to be executed
on the target hosts.

- Run playbooks: Use the ansible-playbook command to execute playbooks and
apply configurations to the target hosts.

- Automate tasks: Automate repetitive tasks such as software installation,
configuration updates, and system maintenance using Ansible modules.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 11. How do you use Ansible for configuration management?

```text
To use Ansible for configuration management:

• Install Ansible: Set up Ansible on a control machine.

• Create inventory file: Define the target hosts in an inventory file.

• Write playbooks: Create YAML-based playbooks that define tasks to be executed on
    the target hosts.

• Run playbooks: Use the ansible-playbook command to execute playbooks and
    apply configurations to the target hosts.

• Automate tasks: Automate repetitive tasks such as software installation,
    configuration updates, and system maintenance using Ansible modules.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 12. How do you use Ansible Vault for managing secrets?

```text
Ansible Vault is a feature that allows you to encrypt and securely
manage sensitive data (e.g., passwords, keys) in Ansible playbooks. To use
Ansible Vault:

- Encrypt files: Use the ansible-vault encrypt command to encrypt
sensitive files.

- Edit encrypted files: Use the ansible-vault edit command to modify
encrypted files.

- Decrypt files: Use the ansible-vault decrypt command to decrypt files.
- Run playbooks: Use the --ask-vault-pass option with ansible-playbook to
provide the vault password and run playbooks with encrypted data.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 13. How do you use Chef for configuration management?

```text
To use Chef for configuration management: - Install Chef: Set up the
Chef server, workstation, and nodes. - Write cookbooks: Create cookbooks
that contain recipes, which define the desired state of the system. - Upload
cookbooks: Use knife to upload cookbooks to the Chef server. - Apply
configurations: Use the Chef client on nodes to pull configurations from the
Chef server and apply them. - Automate tasks: Automate system
configuration, software installation, and service management using Chef
recipes.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 14. Explain the concept of idempotency in configuration

```text
management.

Answer: Idempotency in configuration management means that applying the
same configuration multiple times will produce the same result. Idempotent
operations ensure that configurations are consistently applied without causing
unintended changes or duplications. Tools like Ansible, Puppet, and Chef are
designed to be idempotent, allowing for reliable and repeatable configuration
management.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 15. Explain the concept of idempotency in configuration management.

```text
Idempotency in configuration management means that applying the
    same configuration multiple times will produce the same result. Idempotent
    operations ensure that configurations are consistently applied without causing
    unintended changes or duplications. Tools like Ansible, Puppet, and Chef are
    designed to be idempotent, allowing for reliable and repeatable configuration
    management.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 16. How does Puppet ensure configuration consistency?

```text
Puppet uses a declarative language to define the desired state of
         system configurations. It then applies these configurations across multiple
         machines, ensuring consistency and compliance with the defined state.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 17. What is Configuration Management in DevOps?

```text
Configuration Management involves managing and automating the
         configuration of systems and software to ensure consistency and improve
         deployment efficiency.
```

<sub>Source: 300 devops ; devops over all/1785088617045; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 18. Name some popular Configuration Management tools.

```text
Popular Configuration Management tools include Ansible, Puppet,
         Chef, and SaltStack.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 19. Automation and Configuration Management

```text
ible
• ansible – Automation tool for configuration management
Page | 12

o ansible all -m ping – Ping all hosts defined in the inventory
o ansible-playbook playbook.yml – Run an Ansible playbook
o ansible -m command -a 'command' <host> – Run a single command on a target host
o ansible-playbook --check playbook.yml – Dry-run a playbook to see what would change
o ansible-playbook --limit <host> playbook.yml – Run a playbook on a specific host or group
o ansible-playbook --extra-vars "key=value" – Pass extra variables to a playbook
Terraform
• terraform – Infrastructure as code tool for provisioning and managing cloud resources o terraform init – Initialize a working directory for Terraform configuration o terraform plan – Show an execution plan (preview of what changes will be made) o terraform apply – Apply the changes described in a Terraform configuration o terraform destroy – Destroy infrastructure created by Terraform o terraform validate – Validate the configuration files o terraform show – Show the current state of the infrastructure
Puppet
• puppet – Configuration management tool o puppet apply <manifest.pp> – Apply a Puppet manifest locally o puppet agent --test – Test the Puppet agent (can be used to run a one-off run)
Page | 13

o puppet resource – Show the current state of resources (files, services, etc.)
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; linux/Linux command </sub>

## 20. Tell me something about Ansible work in DevOps

```text
It is a DevOps open-source automation tool which helps in modernizing the
development and deployment process of applications in faster manner. It has gained
popularity due to simplicity in understanding, using, and adopting it which largely
helped people across the globe to work in a collaborative manner.

                                     DevOps Interview Questions

         Ansible     Developers      Operations   QA
         Challenges
                     Developers      Operations   Quality
         Need        tend to focus   team would   Assurance team
                     a lot of time   require      would require
                     on tooling      uniform      to keep track of
                     rather than     technology   what has been
                     delivering the  that can be  changed in the
                     results.        used by      feature and
                                     diﬀerent     when it has
                     Developers      skillset     been changed.
                     need to         groups
                     respond to      easily.      Quality
                     new                          Assurance team
                     features/bugs   Operation    need to focus
                     and scale the   team need a  on reducing
                     eﬀorts based    central      human error
                     on the          governing    risk as much as
                     demand.         tool to      possible for
                                     monitor      bug-free
                                     diﬀerent     product.
                                     systems and
                                     its
                                     workloads.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 21. How does Ansible work?

```text
ible has two types of servers categorized as:

      Controlling machines
      Nodes
For this to work, Ansible is installed on controlling machine using which the nodes
are managed by means of using SSH. The location of the nodes would be specified
and configured in the inventories of the controlling machine.
Ansible does not require any installations on the remote node servers due its nature
of being agentless. Hence, no background process needs to be executed while
managing any remote nodes.
Ansible can manage lots of nodes from a single controlling system my making use of
Ansible Playbooks through SSH connection. Playbooks are of the YAML format and
are capable to perform multiple tasks.
```

<sub>Source: 300 devops ; Important DevOps Interview Questions; devops interview; devops over all/1785088617045; devops over all/300+ Devops scenario</sub>

## 22. What is configuration management?

```text
DevOps Interview Questions

Configuration management (CM) is basically a practice of systematic handling of the
changes in such a way that system does not lose its integrity over a period of time.
This involves certain policies, techniques, procedures, and tools for evaluating
change proposals, managing them, and tracking their progress along with
maintaining appropriate documentation for the same.
CM helps in providing administrative and technical directions to the design and
development of the appreciation.
The following diagram gives a brief idea about what CM is all about:
```

<sub>Source: Important DevOps Interview Questions; devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 23. What is the importance of having configuration management in DevOps?

```text
Configuration management (CM) helps the team in the automation of time-
consuming and tedious tasks thereby enhancing the organization’s performance and
agility.

                                                                                                 DevOps Interview Questions

It also helps in bringing consistency and improving the product development process
by employing means of design streamlining, extensive documentation, control, and
change implementation during various phases/releases of the project.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 24. What are the key configuration management tools used in DevOps?

```text
• Ansible — agentless, YAML/playbook-based, push model over SSH; very popular for
         both app configuration and orchestration (including Kubernetes-based operators, as
         noted in Q7).

   • Puppet — agent-based, declarative DSL, pull model with a central master; strong in
         large, long-lived enterprise fleets.

   • Chef — agent-based, Ruby DSL (“recipes”/“cookbooks”), pull model.
   • SaltStack (Salt) — agent or agentless, fast pub/sub-based push model, good for large-

         scale real-time orchestration.
   • Terraform — infrastructure provisioning rather than in-OS configuration, but often

         used alongside the above (Terraform provisions the VM/cluster, Ansible configures
         what runs inside it).
   • Kubernetes-native equivalents: Helm (templated app config), Kustomize (overlay-
         based config), and Operators (self-configuring/self-healing application-specific
         automation) fill the same “declare desired state, converge automatically” role inside a
         cluster.

Selection generally comes down to: agentless vs agent-based, push vs pull, and how tightly it
needs to integrate with existing infrastructure-as-code and CI/CD.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 25. Can you explain the difference between Terraform and other configuration management tools like Ansible, Puppet, or Chef?

```text
• Purpose:

        o Terraform: Primarily an infrastructure provisioning tool. It
            focuses on creating, updating, and versioning infrastructure
            safely and efficiently.

        o Ansible/Puppet/Chef: Primarily configuration management
            tools. They are used to install and manage software on existing
            servers.

• Approach:

        o Terraform: Declarative. You describe the desired state,
            and Terraform figures out how to achieve it.

        o Ansible/Puppet/Chef: Can be both declarative and
            procedural, depending on how you write your configurations
            or playbooks.

• Infrastructure Lifecycle:

        o Terraform: Manages the entire lifecycle of infrastructure,
            including creation, scaling, and destruction.

        o Ansible/Puppet/Chef: Manages the software and settings
            on already provisioned infrastructure.
```

<sub>Source: Terraform/Terraform Interview Questions; Terraform/Terraform_Interview_Questions_Combined; Terraform/Terraform_Interview_Questions_Combined_NoDuplicates; Terraform/Terraform_Interview_Questions_Combined_backup</sub>

## 26. What is the architecture of Puppet?

```text
Puppet is Open Source software. It is based on Client-server architecture. It is a Model Driven system. The client is also
called Agent. And server is called Master.

It has following architectural components:

         I. Configuration Language : Puppet provides a language that is used to configure Resources. We have to
               specify what Action has to be applied to which Resource.

                   The Action has three items for each Resource: type, title and list of attributes of a resource. Puppet code is
                   written in Manifests files.

        II. Resource Abstraction : We can create Resource Abstraction in Puppet so that we can configure resources
               on different platforms. Puppet agent uses a Facter for passing the information of an environment to Puppet
               server. In Facter we have information about IP, hostname, OS etc of the environment.

       III. Transaction : In Puppet, Agent sends Facter to Master server. Master sends back the catalog to Client.
               Agent applies any configuration changes to system. Once all changes are applied, the result is sent to Server.
```

<sub>Source: adavance interview questions; quetions </sub>

## 27. What are the main use cases of Puppet Enterprise?

```text
We can use Puppet Enterprise for following scenarios:
         I. Node Management : We can manage a large number of nodes with Puppet.
        II. Code Management : With Puppet we can define Infrastructure as code. We can review, deploy, and test the
               environment configuration for Development, Testing and Production environments.

       III. Reporting & Visualization : Puppet provides Graphical tools to visualize and see the exact status of
               infrastructure configuration.

       IV. Provisioning Automation : With Puppet we can automate deployment and creation of new servers and
               resources. So users and business can get their infrastructure requirements completed very fast with Puppet.

        V. Orchestration : For a large Cluster of nodes, we can orchestrate the complete process by using Puppet. It
               can follow the order in which we want to deploy the infrastructure environments.

       VI. Automation of Configuration : With Configuration automation, the chances of manual errors are reduced.
               The process becomes more reliable with this.
```

<sub>Source: adavance interview questions; quetions </sub>

## 28. What is the architecture of Chef?

```text
Chef is composed of many components like Chef Server, Client etc. Some of the main components in Chef are as follows:

         I. Client : These are the nodes or individual users that communicate with Chef server.
        II. Chef Manage : This is the web console that is used for interacting with Chef Server.
       III. Load Balancer : All the Chef server API requests are routed through Load Balancer. It is implemented in

               Nginx.
       IV. Bookshelf : This is the component that stores cookbooks. All the cookbooks are stored in a repository. It is

               separate storage from the Chef server.
        V. PostgreSQL : This is the data repository for Chef server.
       VI. Chef Server : This is the hub for configuration data. All the cookbooks and policies are stored in it. It can

               scale to the size of any enterprise.
```

<sub>Source: adavance interview questions; quetions </sub>

## 29. What are the main use cases of Ansible?

```text
Some of the popular use cases of Ansible are as follows:
         I. App Deployment : With Ansible, we can deploy apps in a reliable and repeatable way.
        II. Configuration Management : Ansible supports the automation of configuration management across multiple
               environments.

       III. Continuous Delivery : We can release updates with zero downtime with Ansible.
       IV. Security : We can implement complex security policies with Ansible.
        V. Compliance : Ansible helps in verifying and organization’s systems in comparison with the rules and

               regulations.
       VI. Provisioning : We can provide new systems and resources to other users with Ansible.
       VII. Orchestration : Ansible can be used in orchestration of complex deployment in a simple way.
```

<sub>Source: adavance interview questions; quetions </sub>

## 30. What are the main benefits of Ansible?

```text
ible is a powerful tool for IT Automation for large scale and complex deployments. It increases the productivity of team.

Some of the main benefits of Ansible are as follows:
         I. Productivity : It helps in delivering and deploying with speed. It increases productivity in an organization.
        II. Automation : Ansible provides very good options for automation. With automation, people can focus on
               delivering smart solutions.

       III. Large-scale : Ansible can be used in small as well as very large-scale organizations.
       IV. Simple DevOps : With Ansible, we can write automation in a human-readable language. This simplifies the

               task of DevOps.
```

<sub>Source: adavance interview questions; quetions </sub>

## 31. What are the main benefits of Chef?

```text
Chef is an automation tool for keeping infrastructure as code. It has many benefits. Some of these are as follows:

         I. Cloud Deployment : We can use Chef to performautomated deployment in Cloud environment.

        II. Multi-cloud support : With Chef we can even use multiple cloud providers for our infrastructure.

       III. Hybrid Deployment : Chef supports both Cloud based as well as datacenter-based infrastructure.

       IV. High Availability : With Chef automation, we can create high availability environment. In case of hardware
               failure, Chef can maintain or start new servers in automated way to maintain highly available environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 32. What is a Recipe in Chef?

```text
In any organization, Recipe is the most fundamental configuration element.
It is written in Ruby language. It is a collection of resources defined by using patterns.

A Recipe is stored in a Cookbook and it may have dependency on other Recipe.

We can tag Recipe to create some kind of grouping.

We have to add a Recipe in run-list before using it by chef-client.

It always maintains the execution order specified in run-list.
```

<sub>Source: adavance interview questions; quetions </sub>

## 33. What is Puppet?

```text
Puppet Enterprise is a DevOps software platform that is used for automation of infrastructure operations. It runs on Unix as

well as on Windows.

We can define system configuration by using Puppet’s language or Ruby DSL.

The system configuration described in Puppet’s language can be distributed to a target system by using REST API calls.
```

<sub>Source: adavance interview questions; quetions </sub>

## 34. What challenges have you faced with configuration management tools?

```text
Complexity managing large-scale infrastructure and dependencies as playbooks or recipes grow, consistency across
different environments with varying OS versions or package dependencies, scalability as infrastructure grows or
changes, securely handling sensitive credentials within the tool, and integrating with existing systems already in the
organization's ecosystem. Addressing these comes down to modular design, thorough testing, and careful planning
rather than any single fix.

   1 CLOUD COMPUTING: AWS
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 35. What is Ansible Tower / AWX?

```text
a

A web-based UI, REST API, and task engine for Ansible. Provides role-based access, job

rm scheduling, credential management, and real-time output. AWX is the open-source upstream of
Ve Red Hat Ansible Tower.
d Q348. What is an Ansible collection?
rvin A distribution format for packaging roles, modules, plugins, and playbooks together. The modern
by A way to share Ansible content, replacing standalone roles.

ansible-galaxy collection install amazon.aws

ared Q349. What is ansible-pull?
Prep An inverted approach where the managed node pulls and runs playbooks from a Git repository.

Used for self-configuring nodes (IoT, auto-scaling instances).
```

<sub>Source: devops interview</sub>

## 36. What is an Ansible Galaxy?

```text
ind A community hub for sharing and downloading Ansible roles and collections. ansible-galaxy
v install geerlingguy.nginx installs a community role for Nginx configuration.
by Ar Q339. What is ansible-lint?
A linting tool that checks Ansible playbooks and roles for style issues, best practices violations,

ed and common mistakes. Run in CI pipelines before applying playbooks.
par Q340. What is check_mode in Ansible?
Pre Dry-run mode (--check). Ansible reports what changes would be made without actually making

them. Combine with --diff to see exact file differences.
```

<sub>Source: devops interview</sub>

## 37. What is ansible-doc?

```text
Verma
Built-in documentation tool for Ansible modules.

d ansible-doc service
in ansible-doc -l
                          # Full documentation for the service module
                          # List all available modules
by Arv Q360. What is the uri module in Ansible?
Makes HTTP requests from managed hosts. Used for health checks, API calls, webhook triggers.

red - uri:
  a url: http://localhost:8080/health
  ep status_code: 200
 Pr retries: 5

delay: 10
```

<sub>Source: devops interview</sub>

## 38. What is Ansible facts?

```text
a

System information automatically collected at playbook start: OS type, IP addresses, CPU count,

rm memory, disk partitions. Available as ansible_* variables. Disable with gather_facts: false for
Ve faster runs.
d Q353. What is notify and handler relationship?
rvin A task with notify triggers a named handler at the end of the play (once, even if notified
by A multiple times). Handlers run only when their task actually made a change.
```

<sub>Source: devops interview; devops over all/Ace Your DevOps Interview</sub>

## 39. What is Ansible block?

```text
Groups related tasks for error handling. Supports rescue (run on block failure)
and always (always run).

block:

- name: Deploy application

command: ./deploy.sh

rescue:

- name: Rollback

command: ./rollback.sh

always:                                                                                   a

- name: Send notification                                          Verm
   slack: msg="Deploy completed"
```

<sub>Source: devops interview</sub>

## 40. What is the register directive in Ansible?

```text
Captures the output of a task into a variable for use in subsequent tasks.

          - command: cat /etc/app/version                                                    Page 64Poafg2e7644 of 274
             register: app_version

          - debug: msg="Running version {{ app_version.stdout }}"
```

<sub>Source: devops interview</sub>

## 41. What is serial in Ansible?

```text
Controls how many hosts are processed at once in a play. serial: 1 processes hosts one at a
time — useful for rolling deployments with zero downtime.

          - hosts: web_servers                                           Page 66Poafg2e7646 of 274

serial: 25% # Update 25% of servers at a time
```

<sub>Source: devops interview</sub>

## 42. What is connection: local in Ansible?

```text
a Runs tasks on the control node (where Ansible is run) instead of the remote host. Used for
managing local files, calling APIs, or running local commands.  Verm
```

<sub>Source: devops interview</sub>

## 43. What is an Ansible inventory?

```text
A list of hosts (managed nodes) Ansible operates on. Can be static (INI/YAML file) or dynamic
(cloud provider APIs via inventory plugins like aws_ec2).
```

<sub>Source: devops interview</sub>

## 44. What is vars_prompt in Ansible?

```text
Prompts the user for input at playbook runtime. Used for sensitive values you don't want in files
(though Ansible Vault is preferred for secrets).
```

<sub>Source: devops interview</sub>

## 45. What is max_fail_percentage in Ansible?

```text
Sets the maximum percentage of failed hosts before aborting the entire play. Useful for rolling
deployments — stop if too many hosts fail.
```

<sub>Source: devops interview</sub>

## 46. What is tags in Ansible?

```text
Labels attached to plays, roles, or tasks. Allows running only tagged tasks: ansible-playbook
site.yml --tags "deploy,nginx".
```

<sub>Source: devops interview</sub>

## 47. What is become in Ansible?

```text
Privilege escalation — runs tasks as a different user (typically root).

become: true
become_user: root
become_method: sudo
```

<sub>Source: devops interview</sub>

## 48. What are the key DevOps tools?

```text
o CI/CD: Jenkins, GitLab CI, GitHub Actions
               o Containerization: Docker, Podman
               o Orchestration: Kubernetes, OpenShift
               o Monitoring: Prometheus, Grafana
               o Configuration Management: Ansible, Puppet, Chef
               o Version Control: Git

2. Version Control & Git
```

<sub>Source: devops over all/1785088617045</sub>

## 49. How does Ansible differ from Puppet and Chef?

```text
o Ansible: Agentless, YAML-based, push model.
o Puppet: Agent-based, uses Puppet DSL, pull model.
o Chef: Uses Ruby DSL, agent-based.
```

<sub>Source: devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 50. What is a playbook in incident response?

```text
o A detailed action plan for mitigating security or system issues.
```

<sub>Source: devops over all/1785088617045</sub>

## 51. How do you debug Ansible playbooks?

```text
Use -vvvv for verbose mode.
     Use debug module to print variables.

✅ Ansible section complete.

SECTION 6: Monitoring & Logging (Prometheus, Grafana, ELK)
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 52. Explain Ansible architecture.

```text
Control Node: Runs playbooks.
Managed Nodes: Machines being configured.
Inventory: List of hosts.
Modules: Pre-built scripts for tasks.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 53. What is Ansible and why is it popular?

```text
Agentless, uses SSH for communication.
Written in Python, uses YAML playbooks.
Easy to learn, no extra software on nodes.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 54. What is the difference between handlers and tasks in Ansible?

```text
Handlers: Run only when notified (e.g., restart service).
Tasks: Run in order always.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 55. What are Ansible roles?

```text
A way to organize playbooks into reusable components (tasks, vars,
handlers).
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 56. How does Ansible ensure idempotency?

```text
Tasks are written to produce the same result even if executed multiple times.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 57. What is the difference between Ansible ad-hoc commands and playbooks?

```text
Ad-hoc: One-time tasks.
Playbooks: Structured, reusable automation.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 58. What is an Ansible playbook?

```text
A YAML file that defines tasks to execute on target hosts.
```

<sub>Source: devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 59. How do you test Ansible playbooks before running in production?

```text
Use --check flag for dry-run.
Use Molecule for testing.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 60. How do you handle dynamic inventories in Ansible?

```text
Use scripts or cloud inventory plugins (AWS, GCP).
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 61. How do you manage secrets in Ansible?

```text
Use Ansible Vault to encrypt sensitive data:
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 62. How do you scale Ansible for large environments?

```text
Use Ansible Tower/AWX for GUI and RBAC.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 63. Roles (Best Practice) Create a role: ansible-galaxy init my_role

```text
Use the role in a playbook: - hosts: web roles:
- my_role
● CloudFormation (stacks, templates)
1. CloudFormation Concepts ● Stack → A group of AWS resources defined in a template. ● Template → /JSON file defining resources and configurations. ● StackSet → Deploys stacks across multiple accounts and regions. ● Change Set → Previews updates before applying changes. ● Rollback → Automatic stack rollback if an error occurs. ● Drift Detection → Identifies manual changes made outside CloudFormation.

2. CloudFormation Template Example AWSTemplateFormatVersion: "2010-09-09" Description: "Basic AWS CloudFormation Example" Resources: MyBucket:
Type: "AWS::S3::Bucket" MyEC2Instance: Type: "AWS::EC2::Instance" Properties:
InstanceType: "t2.micro" ImageId: "ami-0abcdef1234567890" Outputs: InstanceID: Description: "The Instance ID" Value: !Ref MyEC2Instance
3. CloudFormation CLI Commands Stack Operations

aws cloudformation create-stack --stack-name my-stack --template-body file://template. aws cloudformation update-stack --stack-name my-stack --template-body file://template. aws cloudformation delete-stack --stack-name my-stack
Viewing Stack Details aws cloudformation describe-stacks --stack-name my-stack aws cloudformation list-stack-resources --stack-name my-stack aws cloudformation describe-stack-events --stack-name my-stack
Change Set (Preview Changes) aws cloudformation create-change-set --stack-name my-stack --template-body file://template. --change-set-name my-change-set aws cloudformation describe-change-set --stack-name my-stack --change-set-name my-change-set aws cloudformation execute-change-set --stack-name my-stack --change-set-name my-change-set
Drift Detection aws cloudformation detect-stack-drift --stack-name my-stack aws cloudformation describe-stack-drift-detection-status --stack-name my-stack

4. CloudFormation Best Practices
✅ Use Parameters for Flexibility
Define parameters to make templates reusable: Parameters: InstanceType:
Type: String Default: "t2.micro" AllowedValues: ["t2.micro", "t2.small", "t2.medium"]
✅ Use Mappings for Region-Specific Configurations
Mappings: RegionMap: us-east-1:
AMI: "ami-12345678" us-west-1: AMI: "ami-87654321"
✅ Use Conditions for Conditional Resource Creation

Conditions: IsProd: !Equals [!Ref "Environment", "prod"] Resources: MyDatabase: Type: "AWS::RDS::DBInstance" Condition: IsProd
✅ Use Outputs to Export Values
Outputs: S3BucketName: Description: "Name of the created S3 bucket" Value: !Ref MyBucket Export:
Name: MyBucketExport
✅ Use Nested Stacks for Large Templates
Break large stacks into smaller, reusable nested stacks.

5. CloudFormation Troubleshooting Issue

Solution

Stack creation fails Check describe-stack-events for error details.

Parameter validation Ensure correct parameter types and values. error

Rollback triggered

Check logs and describe-stack-events to debug.

Resources stuck in DELETE_FAILED

Manually delete dependencies before retrying.

Template validation error

Use aws cloudformation validate-template --template-body file://template..

4. Containerization & Orchestration
● Docker (build, run, volumes, networks, compose)
Basic Commands
● docker ps – List running containers ● docker ps -a – List all containers ● docker info – Get Docker configuration ● docker version – Get Docker version
Image Commands
● docker build -t <image>:<tag> . – Build an image from a Dockerfile ● docker login <repository> – Authenticate with a remote repository ● docker push <image>:<tag> – Push an image to a repository ● docker pull <image>:<tag> – Pull an image from a repository

● docker images – List locally available images ● docker create <image>:<tag> – Create a container from an image ● docker rmi <image> – Delete an image ● docker save <image> – Save an image as a tarball ● docker search <image> – Search for an image in a repository
Container Commands
● docker inspect <container> – View container details ● docker stats <container> – Display live resource usage ● docker logs <container> – View container logs ● docker run <container> – Run a container ● docker kill <container> – Force stop a running container ● docker start <container> – Start a stopped container ● docker stop <container> – Gracefully stop a running container ● docker restart <container> – Restart a container ● docker rm <container> – Remove a container ● docker port <container> – Show port mappings ● docker pause <container> – Suspend container processes ● docker unpause <container> – Resume container processes
Network Commands
● docker network ls – List networks ● docker network inspect <network> – View network details ● docker network create <network> – Create a network ● docker network rm <network> – Delete a network ● docker network connect <network> <container> – Connect a container to a
network ● docker network disconnect <network> <container> – Disconnect a container
from a network
Volume Commands
● docker volume ls – List volumes ● docker volume inspect <volume> – View volume details ● docker volume create <volume> – Create a volume ● docker volume rm <volume> – Delete a volume
Copy & Execution Commands

● docker cp <container>:<source_path> <dest_path> – Copy from container to host
● docker cp <source_path> <container>:<dest_path> – Copy from host to container
● docker exec -ti <container> <command> – Run a command inside a running container
Dockerfile Commands
● FROM <image>:<tag> – Base image for the container ● COPY <source> <destination> – Copy files/directories ● ADD <source> <destination> – Copy files & extract archives ● CMD ["command", "arg1"] – Default command executed in container ● ENTRYPOINT ["command", "arg1"] – Container’s main command ● LABEL key=value – Add metadata ● ENV key=value – Set environment variables ● EXPOSE <port> – Declare exposed ports ● RUN <command> – Run command during image build ● WORKDIR <path> – Set working directory
System & Diagnostics
● docker system df – Show Docker disk usage ● docker system info – Display system details ● docker diff <container> – Show modified files in a container ● docker top <container> – Show running processes inside a container
General Best Practices for Dockerfiles:
1. Minimize Layers: Combine RUN, COPY, and ADD commands to reduce layers and image size.
2. Use Specific Versions: Always specify versions for base images (e.g., FROM python:3.9-slim).
3. .dockerignore: Use .dockerignore to exclude unnecessary files (e.g., .git, node_modules).
4. Multi-Stage Builds: Separate the build process and runtime environment to optimize image size.

5. Non-root User: Always create and use a non-root user for security. 6. Leverage Docker Cache: Copy dependencies first, so Docker can cache
them for faster builds.
Dockerfile Examples with different Programming language 1. Python (Flask/Django) dockerfile FROM python:3.9-slim AS base WORKDIR /app
# Install dependencies COPY requirements.txt . RUN pip install --no-cache-dir -r requirements.txt
# Copy the app files COPY . .
EXPOSE 5000
# Run as a non-root user RUN useradd -m appuser USER appuser
CMD ["python", "app.py"]

Best Practices: ● --no-cache-dir to prevent caching Python packages. ● Copy requirements.txt first to leverage Docker cache. ● Use a non-root user (appuser).
2. Node.js dockerfile FROM node:16-alpine AS build WORKDIR /app
# Install dependencies COPY package.json package-lock.json ./ RUN npm install --production
# Copy the app code COPY . .
EXPOSE 3000
# Run as a non-root user RUN addgroup --system app && adduser --system --ingroup app app USER app

CMD ["node", "app.js"]
Best Practices: ● Use --production to avoid installing devDependencies. ● Multi-stage builds for optimized images. ● Use a non-root user (app).
3. Java (Spring Boot) dockerfile FROM openjdk:17-jdk-slim AS build WORKDIR /app
# Copy the jar file COPY target/myapp.jar myapp.jar
EXPOSE 8080
# Run as a non-root user RUN addgroup --system app && adduser --system --ingroup app app USER app
CMD ["java", "-jar", "myapp.jar"]
Best Practices:

● Multi-stage builds for separating build and runtime. ● Use -jdk-slim for smaller images. ● Non-root user (app).
4. Ruby on Rails dockerfile
FROM ruby:3.0-alpine
# Install dependencies RUN apk add --no-cache build-base
WORKDIR /app
# Install Ruby gems COPY Gemfile Gemfile.lock ./ RUN bundle install --without development test
# Copy the app code COPY . .
EXPOSE 3000
# Run as a non-root user

RUN addgroup --system app && adduser --system --ingroup app app USER app
CMD ["rails", "server", "-b", "0.0.0.0"]
Best Practices: ● Install dependencies in one RUN statement. ● Avoid devDependencies in production. ● Use non-root user (app).
5. Go dockerfile FROM golang:1.16-alpine AS build WORKDIR /app
# Copy and install dependencies COPY go.mod go.sum ./ RUN go mod tidy
# Copy the app code and build COPY . . RUN go build -o myapp .
# Use a minimal base image for running

FROM alpine:latest
WORKDIR /app
# Copy the binary COPY --from=build /app/myapp .
EXPOSE 8080
# Run as a non-root user RUN addgroup --system app && adduser --system --ingroup app app USER app
CMD ["./myapp"]
Best Practices: ● Multi-stage build to separate build and runtime. ● alpine for smaller runtime images. ● Non-root user (app).
6. Angular (Frontend) dockerfile
# Build stage

FROM node:16 AS build
WORKDIR /app
COPY . .
RUN npm install RUN npm run build --prod
# Production stage using nginx FROM nginx:alpine
# Copy build artifacts from the build stage COPY --from=build /app/dist/ /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
Best Practices: ● Multi-stage build: separate build and serving phases. ● Use nginx:alpine for a minimal serving environment. ● Copy only production build files.

7. PHP (Laravel) dockerfile FROM php:8.0-fpm
# Install dependencies RUN apt-get update && apt-get install -y libzip-dev && docker-php-ext-install zip
WORKDIR /var/www/html
# Install Composer COPY --from=composer:latest /usr/bin/composer /usr/bin/composer
# Install PHP dependencies COPY composer.json composer.lock ./ RUN composer install --no-dev --no-scripts
# Copy application files COPY . .
EXPOSE 9000
# Run as a non-root user RUN useradd -ms /bin/ appuser

USER appuser
CMD ["php-fpm"]
Best Practices: ● Use Composer for PHP dependency management. ● Avoid dev dependencies in production (--no-dev). ● Run PHP-FPM as a non-root user.
8. Best Practices for Security and Optimization: ● Minimize Image Size: Use smaller base images like alpine or slim, and multi-stage builds to reduce the final image size. ● Use a Non-root User: Always run applications as a non-root user to enhance security. ● Pin Versions: Avoid using the latest tag for images. Use specific versions to ensure predictable builds. ● Leverage Caching: Place frequently changing files (e.g., source code) after dependencies to take advantage of Docker's build cache. ● Avoid ADD Unless Necessary: Use COPY instead of ADD unless you need to fetch files from a URL or extract archives.
Docker Compose Commands ● docker-compose up: Start all services in the background ● docker-compose up -d: Start services in detached mode ● docker-compose up --build: Rebuild images before starting services ● docker-compose down: Stop and remove containers, networks, volumes ● docker-compose down -v: Remove volumes along with containers ● docker-compose stop: Stop running containers without removing them ● docker-compose start: Restart stopped containers

● docker-compose restart: Restart all containers ● docker-compose ps: List running containers ● docker-compose logs: Show logs from containers ● docker-compose logs -f: Follow container logs ● docker-compose exec <service> <cmd>: Execute a command inside a
running container ● docker-compose run <service> <cmd>: Run a one-time command inside a
service ● docker-compose config: Validate and view merged configuration ● docker-compose version: Show Docker Compose version
Docker Compose (docker-compose.yml) Example
version: '3.8' services: app:
image: my-app:latest container_name: my_app ports: - "8080:80"
...
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 64. Handlers & Notifications - name: Restart Nginx hosts: web become: yes tasks

```text
- name: Install Nginx apt: name: nginx

state: present notify: Restart Nginx
handlers: - name: Restart Nginx service:
name: nginx state: restarted
7. Loops & Conditionals Loop over items:   - name: Install multiple packages apt:
name: "{{ item }}" state: present loop: - nginx - curl - git
Conditional execution: - name: Restart service only if Nginx is installed service:

name: nginx state: restarted when: ansible_facts['pkg_mgr'] == 'apt'
8. Roles & Reusability Create a role: Ansible-galaxy init my_role Run a role in a playbook: - hosts: web roles:
- my_role
9. Debugging & Testing Debug a variable:  - debug:
msg: "The value of nginx_version is {{ nginx_version }}"
Check playbook syntax: ansible-playbook myplaybook.yml --syntax-check
Run in dry mode: ansible-playbook myplaybook.yml --check

Ansible Playbook 1. Playbook Structure - name: Example Playbook hosts: all become: yes tasks:
- name: Print a message debug: msg: "Hello, Ansible!"
Run the playbook: ansible-playbook playbook.yml
2. Defining Hosts & Privilege Escalation - name: Install Nginx hosts: web become: yes
Run as a specific user: - name: Install package apt:
name: nginx state: present

become_user: root
3. Tasks & Modules - name: Ensure Nginx is installed hosts: web become: yes tasks:
- name: Install Nginx apt: name: nginx state: present
● Common Modules ○ command: Run shell commands ○ copy: Copy files ○ service: Manage services ○ user: Manage users ○ file: Set file permissions
4. Using Variables Define variables inside the playbook:  vars: package_name: nginx

Use them in tasks: - name: Install {{ package_name }} apt:
name: "{{ package_name }}" state: present
Load external variables from vars.yml: - name: Load Variables include_vars: vars.yml
5. Conditionals - name: Restart Nginx only if installed service:
name: nginx state: restarted when: ansible_facts['pkg_mgr'] == 'apt'
6. Loops - name: Install multiple packages apt:
name: "{{ item }}" state: present loop:

- nginx - git - curl
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 65. Debugging & Testing - name: Debug Variable debug

```text
msg: "The server is running {{ ansible_distribution }}"

Check syntax: ansible-playbook playbook.yml --syntax-check
Dry run: ansible-playbook playbook.yml --check
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 66. Ansible: UNREACHABLE!

```text
DESCRIPTION  Ansible cannot connect to a managed host to execute tasks.
ROOT CAUSE
CAUSE        Ansible uses SSH (by default) to connect to targets; if the connection fails, all
SOLUTION     tasks are marked unreachable.

             SSH not running on target, wrong credentials, firewall blocking, or inventory
             misconfiguration.

                 • Test manually: ssh user@target_host
                 • Check SSH service on target: systemctl status sshd
                 • Verify inventory: ansible-inventory --list
                 • Test ping: ansible <host> -m ping -vvv
                 • Check become settings if sudo is needed

DevOps Shack — Internal Documentation                                                           Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors       2026 Edition

                Section 13: Database Errors (121–130)

Diagram: Database Connection & Replication Topology

┌─────────────────────────────────────────────────────────────────┐

│               DATABASE CLUSTER TOPOLOGY                       │

└─────────────────────────────────────────────────────────────────┘

Application ──► Connection Pool (PgBouncer/ProxySQL)

                     │

             ┌───────────┴───────────┐

             ▼                         ▼

   PRIMARY / Master                    READ Replica(s)

   (writes + reads)     (reads only)

             │                         ▲

             └──── Replication ──────┘

   (binlog/WAL streaming)

Common Errors:
├─ Too many connections ──► Increase max_connections or use pooler
├─ Replication lag ──────► Check replica lag; scale read replicas
├─ Table locked/crashed ──► REPAIR TABLE / InnoDB recovery
└─ Write to replica ─────► Use primary for writes; check app config
```

<sub>Source: linux_troubleshoot</sub>

## 67. Ansible: Error in vault password

```text
DESCRIPTION  Ansible cannot decrypt an Ansible Vault-encrypted variable or file.
ROOT CAUSE
CAUSE        Ansible Vault uses AES-256 encryption; the decryption requires the exact
SOLUTION     password used during encryption.

             Wrong vault password provided, different vault ID used, or encrypted file
             corrupted.

                 • Specify password file: ansible-playbook --vault-password-file=vault.pass
                 • Or: ansible-playbook --ask-vault-pass
                 • Re-encrypt with correct password: ansible-vault rekey vars.yml
                 • Check ANSIBLE_VAULT_PASSWORD_FILE env var
```

<sub>Source: linux_troubleshoot</sub>

## 68. Describe your experience with Ansible for configuration management.

```text
Category: Technical — Configuration Management
I use Ansible for idempotent configuration management, application deployment, and patch
management. I organize playbooks into roles following Ansible Galaxy standards.

Sample role structure and task:

            roles/nginx/tasks/main.yml:

- name: Install nginx
apt:

                   name: nginx

state: present
update_cache: yes
- name: Deploy nginx config from template
template:
src: nginx.conf.j2
dest: /etc/nginx/nginx.conf
notify: Restart nginx
- name: Ensure nginx is started
service:

                   name: nginx

state: started
enabled: yes

Real-Time Example: Used Ansible to manage configuration of 300+ EC2 instances across 4
environments. Replaced manual SSH-based setup with automated role-based provisioning.
Reduced configuration drift incidents to zero and cut onboarding time for new services from 2
days to 2 hours.
```

<sub>Source: top20devopsquestions</sub>

