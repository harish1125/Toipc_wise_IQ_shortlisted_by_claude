# Azure Interview Questions

102 unique questions (duplicates across source PDFs removed).

---

## 1. What is the difference between Azure Resource Manager (ARM) templates and Terraform?

```text
ARM templates are Azure-native, JSON-based, and tightly integrated with Azure resource providers with no
third-party dependency. Terraform is cloud-agnostic, uses HCL, and can manage multi-cloud and third-party
resources in one workflow, at the cost of an extra provider abstraction layer.
```

<sub>Source: 100devopsinterview</sub>

## 2. What is difference between Cloud Service “Role Instance VM” and “Cloud Service VM"?

```text
Following table highlights important points about the difference between “Role Instance VM” and “Cloud
Service VM”

Sr. Role Instance VM                     Cloud Service VM

No.

1    This is PaaS offering               This is IaaS offering

2    Changes made to VM settings, data storage Changes made to VM settings, data storage on

     on drives etc. are not persistent.  drives etc. are persistent.

3    VMs provisioned for Role instances have IIS, VMs provisioned have only OS with no

     .Net framework etc. standard pre-requisites addition standard application configured and it

     pre-configured.                     is user’s responsibility.

                                                                                                          Page. 12

Microsoft Azure Interview Questions

4  Vertical scalability is not supported for role VMs can be scaled vertically without any re-

   instance VMs. RE-deployment of entire           deployment or re-creating the VMs.

   application is required for achieving vertical

   scalability.

5  Horizontal scalability configuration is easy    Horizontal scalability configuration is driven by

   and no need to create pre-configured VM in no. of pre-configured VMs.

   advance.

6  Being PaaS based offering, very limited         Being IaaS based offering, user has full control

   control over underlying VMs.                    over VMs.

7  Underlying VMs OS disks are not accessible. Underlying VMs OS, data disks are stored in

                                                   Azure Blob storage and are accessible for user.

8  Being PaaS and less dependency on VM,           Being IaaS, management is entirely user’s

   there is no need to perform backup of these responsibility. So user has to take regular

   VMs.                                            backups of underlying OS and data disks.

9  Pre-configured software templates can’t be Pre-configured software template images

   used and OS option is only limited Windows based VMs can be provisioned supporting

   OS based versions.                              various flavors of Linux and Windows OS

                                                   versions.

10 The use of VMs is limited to only one           Not limited to only running web applications.

   purpose – running and hosting web

   applications and background jobs through

   worker roles.

Deep Dive:

     1. PaaS means you focus only on Application and Data. Rest is taken care by cloud computing
          platform. In case role instance VMs user only deploys its application and rest is managed by
          underlying cloud platform.
          IaaS means you get support only virtualization and after everything is your responsibility.

     2. Changes made to VM are not persistent. For example, if we create a text file on C drive, then if
          cloud service role is recycled due to hardware failure then new VM gets allocated to Role instance
          and earlier save Text file will not be present.
          For example, if we create a text file on C drive, then if hardware failure occurs then new VM gets
          allocated to automatically and earlier saved Text file will be present.

     3. VM provisioned in role instances already have all pre-requisites installed and configured for
          running an application.
          However, in case of IaaS VM we only get VM with OS. Everything after that is user’s responsibility.
          So for running web application in IaaS .NET framework installation, IIS installation etc. will be
          required to be done by user.

     4. Vertical scalability means increasing the capacity of existing VM. For example, if you are running
          your web application on A2 sized VM then to make application run on A4 size, you will need to
          redeploy the application; which will create entirely new VM. The size of role instance VM can’t be
          changed from portal.
          In case of IaaS VM it can be directly changed from Portal and that’s it.

                                                                                            Page. 13

Microsoft Azure Interview Questions

     5. As role instances being PaaS offering and VM management is done by cloud platform, horizontal
          scalability in unlimited and user don’t have to create VMs in advance to support scalability. For
          example, if user is running application on 2 instance and due to heavy demand if he/ she wishes
          to run the same application on 4 instances then it is just matter if changing the instance count on
          Azure portal. Automatically new VMs with IIs and .NET framework will get created as well as the
          application will also be deployed on it and made available for serving the user request and
          everything happen automatically.
          On the other hand, the no. of VM to be scaled horizontally is limited by pre-configured VMs. So if
          user wants to scale the IaaS VM horizontally then he/ she will have to create the VM with same
          configuration in advance and then at runtime it can scale only to no. of VMs created by user in
          advance. This is because VM management is entirely user’s responsibility in IaaS offering.

     6. AS Role instance VMs are not persistent as stated in points 2, you can’t really use it for any other
          work whereas IaaS VM can be used to perform any task, run any standard software along with
          your web site like SQL server and so on.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 3. What is the difference between Storage queue and Service Bus queue?

```text
Below are the important difference between storage queue and service bus queue -

SR. NO. STORAGE QUEUE                       SERVICE BUS QUEUE
                                            FIFO ordering of messages is guaranteed with
1   FIFO ordering is not guaranteed         the help of sessions
                                            Messaging level sessions are supported
2   No session support                      Supports At least once, At most once, Exactly
                                            once delivery models of messages
3   At Least Once delivery model            Supports automatic duplicate detection
                                            Dead letter queue is supported
4   No automatic duplicate detection        Message size is 256KB
                                            Time is live is unlimited
5   No support for dead-lettering           Supports one to one and one to many
                                            message delivery
6   Message size 64 KB                      Transaction is supported
                                            Supports batched receive and batched send
7   Time to leave up to 7 days max          both.
                                            Message receiving behavior can be blocking
8   One to one message delivery             or non-blocking both.

9   No transaction support

10  Batched receive is supported but batch

    send is not supported

11  Message receiving behavior is non-

    blocking

Deep Dive:

Point 1 & 2 -

The storage queue does not provide guarantee about FIFO nature. The order in which messages are
added to queue may not get received in the same order. On the other hand, Service Bus Queue provides
FIFO ordering guarantee if “Message Sessions” are used. If messages are added with SessionID and
receiver receives the messages with same SessionID then an affinity is created and the order in which
messages were added, message will be received as well.

                                                                                                                                    Page. 21

Microsoft Azure Interview Questions

Point 3 – Message Delivery model –

Storage Queue - At Least Once –

Storage Queue has two methods of receiving message from queue. “PeekMessage” and “GetMessage”.
Peek only read the message but it remains in the queue so other receivers can receive it again. So if you
want your message to be processed multiple times then PeekMessage method should be the choice.

When GetMessage is used then received message remain invisible for some default duration for other
receivers. If it is not deleted within that period, then automatically message reappears for other receivers
to consume again. So typically if you want your message to be processed only once then call GetMessage
method and after processing call DeleteMessage method. In this case if any error is encountered during
processing of the message before calling delete message then the message will re-appear in the queue
after default time period of invisibility.

As here we can see using GetMessage and DeleteMessage method combination every message in storage
queue “always gets delivered or received” hence it is termed as “At Least Once” delivery.

Service Bus Queue – At Most Once -

Service bus queue message can be received using ReceiveAndDelete method. This is one way operation
where message is received from service bus queue and immediately marked as complete. If message is
marked for complete then automatically it gets deleted. This is one way operation hence faster and
cheaper as only one transaction charges are applicable. However, if any error is encountered during
processing of message after receiving then, same message is lost as and can’t be received again as it has
been already deleted while receive operation. So if your application can tolerate the no-processing or
missing messages in some cases then ReceiveAndDelete can be used.

As the message receiving attempt is made only once and after that it gets deleted this is referred as “At
Most Once”.

Service Bus Queue – At Least Once -

PeekLock method of receiving message from Service Bus Queue is two stage operation. When PeekLock is
called, the message gets locked and no other receivers can receive it. Once the processing is finished
Complete method can be called on the same message which marks the message for delete operation. In
case an error occurs while processing the message can re-appear again for receive operation after expiry
of lock period. Similarly, if processing of message is required to be done immediately after error, Abandon
method can be called which makes locked message available for consumption immediately. This way
combination of PeekLock and Complete method makes sure that every message is received and
processed always therefore this model is called as “At Least Once”.

Service Bus Queue – Exactly Once -

Service bus queue supports automatic duplicate detection of message based on MessageId. If queue is
created with duplication detection as true then if 2 messages with same MessageId are added to the

                                                                                                                                    Page. 22

Microsoft Azure Interview Questions

queue, one of them automatically will get ignored. So this way we can say Service Bus Queue support
“Exactly once” delivery model if duplicate detection is enabled.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 4. What are the benefits, advantages of cloud computing?

```text
- Scalability
- Agility
- High Availability
- Pay as you go
- Moving from Capex to Opex
- Fault Tolerance
- High Response Time
- High Bandwidth
- Low Latency

Deep dive:
Scalability

It can be termed as an ability of the application to handle growing amount of work without degrading the
performance. Basically system can grow without limits based on demand. Scalability is of 2 types –

     1. Vertical or Scale Up – In this type of scaling configuration we increase the capacity of the existing
          hardware or machine. For example, if you are having a desktop of 4GB RAM and tomorrow you
          increase the RAM of your machine to 16GB then this is nothing but the vertical scaling.

     2. Horizontal or Scale Out – In this type of scaling configuration we increase the count of machines
          without increasing the capacity. For example, if you have a server of 8GB RAM and tomorrow you
          put another server of same RAM and so on. When you do horizontal scaling essentially you
          increase the computing power in parallel so you get better performance. This is horizontal scaling.

Agility

The system is easy to evolve as business changes. This defines a degree to which your application can be
evolved/ changed/ modified depending on the business or requirement changes.

High Availability

Basically this defines how much your application is available for its end users. Customers or users will
always expect zero downtime of the application. High availability means your application can withstand
below common types of downtime scenarios –

     - Hardware failures
     - Application updates
     - Configuration changes
     - OS update restarts
     - Heavy load restarts

                                                                                                                                     Page. 5

Microsoft Azure Interview Questions

Pay as you go

This is the most lucrative benefit of cloud. With cloud you pay only for what you use. If you are not in the
need of resources, you can free them/ de-allocate them and you are not charged for it. The billing is
absolutely “per minute” billing giving you more saving on cost.

Moving from Capex to Opex

This stands for moving from “Capital Expenditure to Operational Expenditure”. Companies today don’t
wish to invest on hardware as hardware is changing at rapid pace. Therefore, instead of investing on
hardware cost which may become obsolete after certain time span they are more interested and willing to
pay operational cost on monthly, yearly basis. This is nothing but the Capex to Opex. As Microsoft Azure
being “Pay as you go” model it becomes easy to move from Capex to Opex.

Fault Tolerance

It is the ability of the system to continue operating in full capacity and fully functional in the event of
failure of some of its components. This simply means, if I have a web application and interacting with
database then if the database is not accessible/down still my web application will be available for users.
This means your application is fault tolerant.
Microsoft Azure applies various replication and redundancy strategies to make azure hosted services and
applications as fault tolerant.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 5. What is Public, Private and Hybrid cloud implementation with respect to Azure?

```text
The short answer for this questions is as below –
Public Cloud – All components of your application/ system are running in Azure only.
Private Cloud – You are running Azure services and features within on-premises data center OR you are
using on premises data center for hosting your system or applications.
Hybrid Cloud – Combination of Public and Private. Some part or components of your application running
on Azure where as some part of your application is running within on premises datacenter.

Deep Dive:

Following diagram represents the essence of Public, Private and Hybrid cloud.

                                                                                                                                     Page. 8

Microsoft Azure Interview Questions

Public Cloud example –
You are running an application of Hospital Management system on Azure Web Apps or Cloud service web
roles and supporting backend database you are using is SQL Azure Database. In this example as all
components of entire system [web app and database] are running on Azure itself this become your public
cloud implementation.
Private Cloud example -
You are running an application of Hospital Management system on VM in your data center within your
organization premises and supporting backend database you are using is SQL server installed on VM in
on premises data center. In this example as all components of entire system [web app and database] are
running on premises itself this become your private cloud implementation.
Similarly, if you use Azure Stack feature, you get all of the azure service running in your private within
premises data center itself. So on this data center if you run your hospital management system if will also
be termed as Private cloud.
Hybrid Cloud example -
You are running an application of Hospital Management system on Azure Web Apps or Cloud service web
roles and supporting backend database you are using is SQL server installed on VM present within on
premises data center. In this example as some of the components are running on Azure and few are
running on premises this becomes Hybrid cloud implementation.

                                                                                                                                     Page. 9

Microsoft Azure Interview Questions

Azure Services - Compute

This section highlights common questions around important azure services -
     1. Cloud services
     2. Azure Web Apps
     3. Azure Virtual Machines
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 6. How to achieve zero downtime in cloud service deployments during upgrades and all hardware failures?

```text
Run at least 2 instances of each role within a cloud service. When we have 2 or more instances running for
a role in cloud service then automatically the deployment gets distributed across different fault and
upgrade domains and achieves almost or near to zero downtime.

Deep Dive:

                                                                                                                                    Page. 11

Microsoft Azure Interview Questions

Fault domain is a physical unit of failure. In simple form when your computer is connected to power
supply and if power supply is down then your computer can not be operational. So computer itself
connected to power supply is a Fault domain.

Definition - So a fault domain is set of hardware components like computers, switches that share single
point of failure.

What is single point of failure – is a part of the system, if it fails, will stop the entire system from
working.

The infrastructure of each Azure data center is divided into multiple sections which are treated as fault
domains. These sections of the infrastructure (which are not necessarily individual servers or server racks)
are designed in such a way that a failure of one fault domain is extremely unlikely to affect any other fault
domain. When you deploy a service, the Azure Fabric Controller automatically locates the roles in at least
two different fault domains so that a failure in one domain will not affect all instances of your service.

This is the reason why Azure recommends you to have 2 instances so that Azure fabric will place your
application role instances in more than one fault domain to avoid failure.

Upgrade Domain -

It is a logical unit of grouping the role instances and it does not exist physically. When we have 2
instances of role running then automatically each of the deployment or instances are treated as different
upgrade domain. So when an upgrade of guest OS, host OS or application update need to be performed
then only one upgrade domain based instances is updated while upgrade domain 2 based instance keep
serving the user’s requests. Once upgrade of first instance is completed then second upgrade domain
based instance gets updated and so on. So at any point of time during upgrade at least one instance is
alive and serving the users request hence you don’t face the downtime of your application.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 7. What is the way to implement Caching/Session Management mechanism in Azure?

```text
Azure Redis Cache is the most commonly used Caching mechanism available as Platform as a Service
(PaaS) in Azure. In the recent announcement, Microsoft mentioned that Azure Managed Cache and In-
Role cache will be retiring on 30th November 2016.

Deep dive:
Earlier Microsoft Azure AppFabric Distributed Cache service was the primary option for Caching
implementations in Azure, however it is now deprecated and no longer recommended.

Redis Cache:
Redis Cache is open source Third Party service provider in Azure and it is available as Platform as a
Service (PaaS). So you don’t have to create VMs or configure any infrastructure components to build and
utilize Redis Cache. Redis Cache is also costly Caching service compare to SQL Server option. Redis Cache
have its own security layer and it is ensured to not get exposed to public networks, hence using Redis
Cache for your Caching related requirements in any apps is safe. Also Redis Cache is scalable and hence
very much viable solution in large enterprise applications. You can implement Redis Cache with design
patterns like Circuit Breaker or Cache-Aside pattern as well.
There are three main offerings/tiers of Redis as:

    1. Basic – Single instance with no SLA
    2. Standard – Two instance with HA (High Availability) SLA

                                                                                                                                    Page. 19

Microsoft Azure Interview Questions

    3. Premium – It is designed for bigger workloads and DR (disaster recovery) with all features of
         Standard tier and high availability SLA

You can also monitor Azure Redis Cache activities. You can also setup Redis Cache instance from
PowerShell like:
New-AzureRmRedisCache -ResourceGroupName myGroup -Name mycache -Location "West US"

Based on your business requirement you can choose any tier for your application. It is highly
recommended to use Redis Cache in Cloud First applications (Purely cloud based) than Hybrid
Workloads/Applications.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 8. What is the best practice for achieving the High availability of applications running on Azure VM having web tier and DB tier?

```text
For achieving high availability in case of Azure IaaS VMs – Availability sets should be used along with at
least 2 instances of VMs and implement this redundancy at every web tier and DB tier.

                                                                                                                                    Page. 14

Microsoft Azure Interview Questions

Deep Dive:

For example, let’s say we want to run asp.net MVC web application along with SQL server DB on Azure
IaaS VM provisioned in cloud service. Then to provide HA for VMs, it is recommended to run web
application database in different server. Then have same web application hosted in 2 different VMs. Both
VMs should be provisioned in the same cloud service and add them to same availability sets. Whenever
Azure platform see 2 VMs part of same availability sets then automatically they are placed in different
“Fault and Update domain”. This way availability sets provides HA configuration for Azure VMs running
web applications. On top of this it is also recommended to configure Load balancer [for the endpoint port
which is used for running web application. usually this is 80 for http or 443 for https].
For database VMs again it is recommended to run them in separate Availability sets than web tier VMs.
Then to keep the data in sync between 2 DB VMs either use Log shipping or mirroring mechanism. Then
on top of this Internal load balancer can be used to provide communication between web tier VMs and
DB tier VMs.
If cost is not the factor, then SQL Server Always On configuration is best and recommended approach for
achieving HA at DB tier VMs.
Following diagram illustrates the above best practice -

                                                                                                                                    Page. 15

Microsoft Azure Interview Questions

Azure Services - Data and Storage

This section highlights Azure storage, SQL azure specific questions.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 9. What is purpose of cloud service configuration file (.cscfg)?

```text
Every cloud service type of project contains .cscfg file and primarily is used for storing –

     - Number of role instances to deploy for each role in cloud service project
     - Thumbprint of certificates used if any
     - And most important, User defined configuration settings

The primary aim or purpose of this file is to allow configuration changes in production environment
without downtime of your application.

Deep Dive:

When you make changes to web configuration file while web application is running and active in IIS, the
App Pool gets restarted, current user sessions are lost. For instance, imagine web application hosted in IIS
as “desktop application”. So if you save web.config file it’s exactly similar to closing the opening the
desktop application again. Therefore, let’s say if we store azure storage connection string in web config
file and after certain days or weeks you regenerated the primary key of storage account for security
reasons, then you need to change it in web config file. However, if you do that, app pool will be restarted
and application downtime may be experienced. Therefore, you may want to store these changing
configuration settings (like azure storage connection string) in a file which is external to application
binaries and deployment package so that change in it will not affect the running application at all. This
can have treated as External Configuration Store Design Pattern and cloud service configuration file is the
implementation of this pattern.

The .cscfg file settings can be modified from the azure portal itself. This means you don’t have to redeploy
the entire application which could have been the case if you have had used web.config file and needed a
change in it. This is the benefit of cloud configuration file over web.config file.

As cloud configuration file is not bound with application no app pool restart scenario happens upon
changes.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 10. On premises application running few windows services, console applications to handle certain tasks. What should be the approach for migration of such applications to Azure?

```text
There are 3 ways by which we can achieve background process migration to Azure –

     1. Azure Virtual Machine
     2. Worker role
     3. Azure Web Jobs

                                                                                                                                    Page. 18

Microsoft Azure Interview Questions

Deep dive:

The obvious way can be –

Azure VM: This is actual VM running in Azure. Current on premises console applications, windows services
can be configured on this VM. Then it can function the way it was functioning on premises. However,
managing the VM will be our onus.

Better way can be –

     a. Worker Role: If current windows service is written in C# [or any other Azure cloud service
          supported programming language] then it can be easily converted into Worker role to do the
          processing. Being PaaS offering we will not have to manage the role instance VM. However, in
          case of Worker role the scheduling part may be tricky (manual implementation) if that is the need
          of background application we are migrating.

     b. Web Jobs: This can run in background plus has scheduling capability as well. Webjobs runs in the
          context of API App service, means runs on the same instance on which web application, API app is
          running. Hence it saves cost as compared to Worker Role and it can scale as per the App Service
          plan in which web app, API app is running.

If we are looking for Micro-service based architecture (loosely couple application in all respect) –

Then, Azure functions is another way of doing it. Although it is not cost effective as webjobs but it follows
“Single Responsibility Principal” providing you true nature of loosely couple applications.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 11. What is IaaS, PaaS and SaaS?

```text
The summary of these terminologies is as follows –
     1. IaaS – Infrastructure as a Service – a set of infrastructure level capabilities such as an operating
          system, network connectivity, etc. that are delivered as pay for use services and can be used to
          Host applications.
          Example, Azure VM, VNET.
     2. PaaS – Platform as a Service – is about abstracting developers from the underlying infrastructure
          to enable applications to quickly be composed. This is specifically for developers who are willing
          to Build applications without worrying about management of hosting environment at all.
          Example, Azure Cloud services, Azure Web Apps, Storage, SQL Azure Database and so on.
     3. SaaS – Software as a Service – applications that are delivered using a service delivery model
          where organizations can simply Consume and use the application. Typically, an organization
          would pay for the use of the application or the application could be monetized through ad
          revenue.
          Example, Office 365, Gmail, Saleforce.com, SharePoint online, CRM online and so on.

Deep Dive:

Following diagram explains important difference between IaaS, PaaS and SaaS.

                                                                                                                                     Page. 7

Microsoft Azure Interview Questions

As you can see from the above diagram, more you go towards right hand side of the graph things that
you manage become lesser and lesser. In SaaS typically you don’t manage anything and just consume. At
the max you can make look and feel or configuration changes but everything rest is managed by
Microsoft Azure for you.
```

<sub>Source: Azure/Azure Interview Preparation ; all devops interview; devops over all/1785088563664</sub>

## 12. What is the difference between SQL Server on Azure VM and Azure SQL

```text
Database?

#  SQL SERVER ON VM                           SQL AZURE DATABASE

1  This is IaaS offering on Azure             This is PaaS offering on Azure. It is also termed as

                                              “Database as a service (DBaaS)”.

2  Access to underlying VM is available.      Access to underlying VM is not available and

                                              everything to be accessed over TDS (Tabular

                                              Data stream) based endpoint.

3  Automated backups, DR and high             DR, Backup and High availability is available

   availability is not available and one needs default.

   to configure it.

4  Eliminates Hardware cost                   Eliminates hardware and administration cost as

                                              well.

5  Distributed transaction or all SQL server  - Distributed transaction is not supported.

   capabilities are supported.                - Additionally there are restrictions on the

                                                         usage of some reserved keywords also.

                                              - Use command not supported.

6  DB mirroring, Log shipping, transaction DB mirroring, Log shipping, transaction

   replication supported.                     replication not supported.

7  SSIS, SSRS, SQL agent is available.        SSIS, SSRS, SQL agent is not available.

                                                                                       Page. 17

Microsoft Azure Interview Questions

Azure Networking – VNET

This section will cater to some example questions where Hybrid implementation is the key focus of Azure
deployment.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 13. What is the difference between Table Storage and SQL Azure Table?

```text
#  TABLE STORAGE                               SQL AZURE TABLE

1  This is NoSQL store on Azure                This is relational store on Azure

2  As NoSQL, the data is stored in Key-Value   The data is stored in Rows and Columns

   pair combination and data is referred as an combination.

   Entity.

3  Schema is not enforced while storing the    Schema is enforces while storing the data. If

   data.                                       schema is violated, then error is thrown.

4  Combination of partition and row key is     User can define various constraints such

   treated as unique for an entity.            primary key, unique key.

5  Can’t have relationship between tables.     We can define relationships between tables

                                               such as foreign key.

6  Being key-value store, we can’t define objects We can created Stored procedures, views,

   such as Stored procedures, Views, functions. functions.

7  General usage is observed for storing       Used widely in transaction based systems.

   diagnostics information, error log

   information.

Deep Dive:

Point no 3 -

We have seen people face difficulties in understanding the statement “Schema is not enforced on table
storage”. Below diagram explains this scenario well –

                                                                                             Page. 16

Microsoft Azure Interview Questions

As you can see above the 3rd record is storing the date time in different format than first 2 records and
this is absolutely accepted in Table storage. This is what we meant by “No Schema enforced on the data”.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 14. What is Azure cloud service?

```text
Azure cloud service is an offering from Azure and specifically designed for hosting web applications,
background processing applications [similar to traditional windows service applications] and Azure IaaS
workloads means Virtual Machines. Cloud Service in Azure is a container under which applications run.
The web application in cloud service is termed as “Web Role” whereas background processing
applications are termed as “Worker Role”.
Every cloud service created from Azure provides you a DNS name such as
“YourCloudServiceName.cloudapp.net”. This DNS name is used for accessing web applications over
internet. An Azure subscription can contain any number cloud services and one cloud service can contain
any number of roles. Each role can run any number of “Instances (virtual machines)” on which actual
application executes.
To develop an application cloud service, roles aware we need Azure SDK. Using Azure SDK one can create
cloud service type of project from tools such as Visual Studio (for .net) or Eclipse (for java).

Deep Dive:

Following diagram shows the overall hierarchy of cloud services.

                                                                                                                                    Page. 10

Microsoft Azure Interview Questions

Important - Cloud services can have roles or standalone VMs running within them. When we deploy web/
worker roles in cloud service is becomes PaaS offering and when we create virtual machines (by using
management portal, PowerShell, CLI, Rest API or Azure SDK) under a cloud service becomes IaaS
offerings.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 15. What is the difference between Azure AD and Windows Server AD?

```text
#  WINDOWS SERVER AD                      AZURE ACTIVE DIRECTORY

1  Windows AD offers 5 core services –    Azure AD provides only one solution – “Identity

   ADCS, ADRMS, ADFS, ADDS, ADLDS.        management throughout the internet”.

2  Designed to operate in corporate network Type of communication is Http or Https and

   where companies have full control over authentication protocols supported are OAuth,

   topology. This exposes services exposed WS-Federation, SAMP-P.

   through various protocols like LDAP,

   Kerberos, DNS, AD replication etc.

3  Operations/ information can be retrieved Azure AD provides Graph API which is REST API.

   from AD are performed through LDAP

   queries.

4  The management of devices are limited to Http and https enables support for any device

   corporate assets.                      that can talk over http/ (s) hence enabling true

                                          Bring Your Own Device (BYOD) scenario.

5  Can’t be integrated with enterprise ready The nature of Azure AD enables to integrate with

   SaaS applications.                     enterprise grade SaaS applications such as

                                          Salesforce, Facebook at work, dropbox and so on.

6  You have access to underlying Domain   No access to underlying servers as this is PaaS

   controller as this is Infra offering.  offering and communication happens using

                                          internet facing endpoints.

                                                                                      Page. 23
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 16. In case of IaaS VMs the underlying OS disk [which may be making up C drive in VM], attached data disk [which may be making other drive than C and D] are .vhd files and those are saved in

```text
Page blob under Azure storage account. So this fact opens up the opportunities of “Image
     mobility”. Means you can take these .vhd files on premise and provision VMs out of it or vice
     versa.
     In case role instance VMs underlying OS disks are managed by azure platform and we don’t
     access to it at all.

8. As role instance VM management is not user’s responsibility there is no need to configure
     backup, anti-virus, OS upgrades etc. traditional managed services task as they are taken care by
     Azure platform only.
     In case Azure IaaS VMs all types of managed services tasks are user’s responsibility as you are the
     owner of that VM.

9. As of today role instance VMs can only have Windows OS flavors to run the web applications. The
     fact that Azure web roles and worker roles can run java based applications, there might be
     requirement of having Linux OS for Java application. As of today such type of scenarios are not
     supported.
     Today you can have any type of OS version and standard software VM provisioned from Azure
     Marketplace for IaaS VMs. Azure provides pre-configure template images through which all
     standard Microsoft stack software such as SharePoint, SQL server, Dynamics AX, CRM VMs images
     are readily available for consumption.

10. This point is self-explanatory.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 17. What is Log Analytics (Operational Management Suite)?

```text
Log Analytics (OMS) (formerly known by “Operational Insights”) in Azure cater all requirements in one
single service and takes care of Log Analytics, Automation, Availability and Security at one single place. It
provides single dashboard which gives all details of Logs, IIS Logs, Storage and other Infrastructure Log
and Capacity planning details. Log Analytics also extend itself to On Premise infrastructure, Amazon
(AWS) workload and Open Stack beside traditional Windows and Linux virtual infrastructure in Azure.
Log Analytics also enables you to generate Power BI data source from which you can build Power BI
visuals for your data. Log Analytics leverages OMS which also gives you Security and Threat
Management related data with all necessary details like Login Information, IP Addresses etc. It is paid
services and comes with 3 different pricing tier as Free, Standard and Premium. It helps you to search
Logs across your infrastructure from a single dashboard and also allows you to export the results as well.
Hence this becomes one single point/dashboard for all your logs of all your infrastructure irrespective
whether it is Windows or Linux or On premise or Azure hosted.

                                                                                                                                    Page. 20
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 18. What is Azure Resource Manager (ARM) and what are benefits of ARM over

```text
Classic services (Cloud Services)

Azure Resource Manager (ARM) is the deployment methodology/strategy to deploy your Azure
components in Azure (IaaS and PaaS components). It acts like container of multiple resources however it
can span across regions and services. It is template driven, declarative and idempotent in nature.

Following are the benefits of using Azure Resource Manager (ARM) over Classic Services (Cloud Services):

You can deploy, manage, and monitor all of the resources for your solution as a group, rather than
handling these resources individually. You can repeatedly deploy your solution throughout the
development lifecycle and have confidence your resources are deployed in a consistent state. You can use
declarative templates to define your deployment. You can define the dependencies between resources so
they are deployed in the correct order.

You can apply access control to all services in your resource group because Role-Based Access Control
(RBAC) is natively integrated into the management platform. You can apply tags to resources to logically
organize all of the resources in your subscription. You can clarify billing for your organization by viewing
the rolled-up costs for the entire group or for a group of resources sharing the same tag.
```

<sub>Source: Azure/Azure Interview Preparation ; all devops interview; devops interview; devops over all/1785088563664</sub>

## 19. What are different types of Azure blobs and difference between them?

```text
Azure storage has two type of blob – Block and Page.

#  BLOCK BLOB                                  PAGE BLOB

1  Block blob is ideal for sequential read, write Page blob is ideal for random read, write

   operations.                                 operations.

2  Block blobs should be natural choice for    Page blob being “sparse” type of storage, is

   storing the various types of files such as  natural choice for storing .VHD files backing the

   office file, pdf, mp3, video, byte array and so Azure Virtual Machines

   on.

3  The data constitutes from various blocks    The data constitutes of various page ranges and

   and each block can have max size of 4MB. each page should be in multiple of 512 bytes.

4  Write made to block blob using PutBlock is Write made to page blob using PutPage is a

   uncommitted and maintained only for 7       direct commit.

   days. User have to call PutBlockList to

   commit the data permanently.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 20. What are the various ways by which an on premises VM can be migrated to Azure?

```text
The best and quick way can be to migrate the associated OS disk and data disks from on premises to
Azure storage, and then provision VM out of it.

For migration of on premises VM, we need to understand what is the virtualization platform used for
hosting the VM. Various virtualization techniques are HyperV, VMWare etc. For creating VM on Azure
requires VHD file only and that can be obtained from HyperV directly. In case VM is hosted on
virtualization platform other than HyperV then we need to first convert the existing VM disks into vhd
format and then can be uploaded to Azure storage. Once the disk files are present on Azure, VM can be
provisioned.

Azure Messaging – Service Bus

This section focusses on important and common questions related to Azure Service bus offering.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 21. What is Microsoft Azure

```text
Cloud computing is the concept and this concept has been implemented by many companies. For
example, Amazon implemented it and named their product as Amazon EC2 or Amazon web services,
Google call it as Google App Engine and so on.
On similar lines Microsoft also created a product based on cloud computing concept and it is called as
“Microsoft Azure”. So MS Azure provides a platform with cloud computing capabilities so that you can get
all the benefits of cloud computing.

Deep Dive:

Here while answering this you can also start with answer to question “what is cloud computing” and then
explain above paragraph.

                                                                                                                                     Page. 6
```

<sub>Source: 300 devops ; Azure/Azure Interview Preparation ; devops over all/300+ Devops scenario</sub>

## 22. What is the option to connect on premises Database in case user is not willing to open up VNET based connectivity?

```text
In such case, a WCF service can be developed and hosted on premises. This WCF service will have CRUD
operations specifically against the on premises database. Then Service bus relay option can be used for
invoking on premises WCF service from Azure hosted web application to access the database. Use of WCF
and service bus relay will avoid the option of VPN connectivity using Azure VNETs offerings.

Azure Migration

This section highlights real world migration interview questions for IaaS or PaaS migration from on
premises to Azure.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 23. What are the other VNET options for achieving connectivity with on premise and azure resources?

```text
Site to Site and express route are other options for achieving cross premises connectivity. Site to site to
specifically use when you have large number of resources to be connected.

In some cases, Site to Site or Point to Site connectivity may introduce network latency as VPN created by
these features work on public infrastructure (Internet) only. To overcome on this situation “Express Route”
option can be taken which offers dedicated Leased Line based offering to overcome on latency issue.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 24. An application front end is hosted on Azure but due to security reasons customer want database to be hosted on-premises within his office building. What are the different ways to handle this connectivity scenario in Azure?

```text
Looking at the requirement of connecting single on premises DB machine to Azure hosted application,
Azure VNET based “Point to Site” can be considered as correct choice in this scenario for Azure to on
premises connectivity. Point to Site is ideal choice for establishing VPN connectivity between on premises
resources and Azure resources where number of resources to be connected is limited.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 25. What are different receive methods can be used for Azure Service Bus Queue?

```text
ed as a part of deep dive section of question no. 12.

Identity in Azure – Azure Active Directory

This section highlights important and common questions around security in Azure that are asked during
interviews.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 26. Why Azure recommends to run at least 2 instances of cloud service roles?

```text
ed as part of Deep Dive section of question no 8.
```

<sub>Source: Azure/Azure Interview Preparation </sub>

## 27. Can you write or describe a Bicep le to deploy an Azure Function with an App Service Plan?

```text
param location string = resourceGroup().location
param functionAppName string
param storageAccountName string

resource storage 'Microsoft.Storage/storageAccounts@2022-09-01' = {
 name: storageAccountName
 location: location
 sku: { name: 'Standard_LRS' }
 kind: 'StorageV2'
 properties: {}

}

resource appPlan 'Microsoft.Web/serverfarms@2022-09-01' = {
 name: '${functionAppName}-plan'
 location: location
 sku: {
   name: 'Y1'
   tier: 'Dynamic'
 }
 properties: {}

}

resource functionApp 'Microsoft.Web/sites@2022-09-01' = {
 name: functionAppName
 location: location
 kind: 'functionapp'
 properties: {
   serverFarmId: appPlan.id
   siteCon g: {
     appSettings: [
      { name: 'AzureWebJobsStorage', value:

storage.properties.primaryEndpoints.blob }
      { name: 'FUNCTIONS_EXTENSION_VERSION', value: '~4' }
      { name: 'FUNCTIONS_WORKER_RUNTIME', value: 'dotnet' }

if if

     ]
   }
 }
}

Use parameter les for different environments.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 28. What’s the difference between ARM, Bicep, and Terraform in Azure?

```text
Which one do you prefer and why?

  Tool  Description            Pros                                            Cons
ARM                                                                    Hard to read,
Bicep   JSON-based native Azure Native support, full Azure feature     verbose

        template     coverage                                          Still Azure-speci c

        DSL (simpli ed) for ARM Easier syntax, better tooling, native
                                          Azure support

lf if if if if if if

Terrafo  Multi-cloud IaC tool  Cloud-agnostic, reusable modules,  Requires provider
rm                             mature ecosystem                   plugin

I prefer:
  • Bicep for native Azure workloads—clean syntax and built-in support.

• Terraform when multi-cloud or advanced modularization is required.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 29. How do you design a highly available and scalable architecture in Azure for a web application?

```text
To design a highly available and scalable Azure architecture:

  • Use Azure Front Door or Application Gateway: Acts as the entry point, provides
         load balancing and web application rewall (WAF).

  • Deploy in multiple regions using Availability Zones to ensure regional failure
         tolerance.

  • Use Azure App Services or AKS (for containers) with autoscaling rules based on
         CPU/memory/requests.

  • Store data in Azure SQL with Geo-Replication or Cosmos DB for multi-region
         reads/writes.

  • Use Azure Traf c Manager or Front Door for failover and routing traf c
         intelligently.

Key Concepts: Load Balancing, Auto-scaling, Geo-redundancy, Multi-region deployments.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 30. What’s your approach to setting up alerts and automated remediation in Azure?

```text
First, I identify critical metrics and logs that indicate system health, such as CPU usage,
error rates, or failed requests.
Then, I create Azure Monitor alerts on those metrics, setting thresholds for warning and
critical levels.
For example, if CPU usage stays above 80% for 5 minutes, an alert triggers.
For automated remediation, I use Azure Automation Runbooks or Logic Apps that get
triggered by alerts to perform corrective actions like scaling out VMs, restarting services, or
clearing caches.
This reduces manual intervention and downtime. I also integrate alerts with communication
tools like Teams or email for immediate visibility.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 31. You get a request to create 100 identical VMs for load testing. How would you automate it?

```text
I would automate this using Infrastructure-as-Code (IaC) tools like Terraform or Azure
Bicep. I’d write a template de ning the VM size, image, network settings, and storage.
Then, I’d use a loop or count parameter to specify the number of VMs 100 in this case, so
all get deployed uniformly.

Alternatively, I could use Azure CLI scripts with a for loop or Azure PowerShell scripts to
create VMs programmatically.
For better management, these VMs would be part of a Virtual Machine Scale Set
(VMSS), which automatically handles scaling and load balancing.
Using VMSS simpli es managing large numbers of identical VMs.

if if if
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 32. How do you monitor application and infrastructure performance in Azure?

```text
To monitor application and infrastructure performance in Azure, I typically use Azure
Monitor. It collects and analyzes telemetry data from both the app and the underlying
infrastructure.

For applications, I use Application Insights, it helps track live performance, exceptions,
request rates, and response times.

For infrastructure, I monitor metrics like CPU, memory, disk I/O, and network traf c on
Azure VMs or services.

if if

I also set up log analytics workspaces to query logs and create custom dashboards.
This gives a holistic view and helps detect performance bottlenecks or failures early.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 33. How do you handle parameterization and environment-speci c deployments in Terraform or Bicep?

```text
• Terraform:

          ◦ Use *.tfvars les per environment (e.g., dev.tfvars, prod.tfvars).

          ◦ Use var.<name> with default values or override via CLI:
                terraform apply -var- le="dev.tfvars"

           ◦ Leverage workspaces for environment isolation.
  • Bicep:

          ◦ Use *.bicepparam les or parameter les in JSON.
           ◦ Deploy using:

                 az deployment group create --template- le main.bicep --parameters
                 @dev.parameters.json
Best Practice: Keep secrets and env values out of templates and use Key Vault + param
 les.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 34. How would you troubleshoot a failed Azure Resource deployment?

```text
1. Check Activity Log: In Azure Portal → Monitor → Activity Log for errors.
 2. Deployment Logs: Go to the resource group → Deployments → View failed

        operations.
 3. Template/Parameter Issues: Validate ARM/Bicep/Terraform syntax and values.
 4. Permissions: Ensure the user/service principal has the right RBAC roles.
 5. Resource Quotas: Check if you're hitting region-based limits (e.g., VM cores).
 6. Region Availability: Make sure that SKUs are available in selected region.

if if if

Best Practice: Use az deployment commands with --debug ag in CLI for detailed logs.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 35. How would you implement blue-green or canary deployments in Azure App Services or AKS?

```text
• In App Services:
           ◦ Use deployment slots (e.g., “staging” and “production”).
           ◦ Deploy to the staging slot → validate → swap slots for zero downtime.
           ◦ For canary, use traf c splitting (e.g., 90% to prod, 10% to staging).

  • In AKS:
           ◦ Blue-Green: Deploy new version to a parallel deployment, then switch
                  service selector.
           ◦ Canary: Use Istio or NGINX Ingress Controller to route partial traf c to
                  new pods.

Best Practice: Automate validations and rollbacks in pipeline after deployment.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 36. What's the difference between Azure VM Availability Sets and Availability Zones?

```text
Feature     Availability Sets                Availability Zones

Scope       Within a single data center Across physically separate zones

Fault       Multiple fault & update          Each zone has independent power, network
Domains     domains

Uptime SLA                           99.95%                                       99.99%

Use Case Legacy VM workloads                 Business-critical apps needing high
                                             resilience

Use Availability Zones for higher fault tolerance across datacenters.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 37. What is Managed Identity, and how does it differ from Service Principal?

```text
Feature               Managed Identity                    Service Principal
Identity Type  Managed by Azure                   Manually created
Secret
Management     No secrets/passwords to manage     Requires manual secret rotation

Use Case       Best for Azure services like VMs,  Used for automation and app-to-Azure
               Functions                          access
Lifecycle      Tied to resource lifecycle         Needs manual cleanup

Best Practice: Use Managed Identity whenever possible—it's more secure and low-
maintenance.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 38. How do you manage secrets in AKS?

```text
• Kubernetes Secrets:
           ◦ Store base64-encoded secrets, mount as env vars or volumes.
           ◦ Not encrypted by default unless encryption-at-rest is enabled.

  • Azure Key Vault + CSI Driver:
           ◦ Mount secrets directly into pods using Key Vault via CSI (Container Storage
                  Interface) driver.
           ◦ Secure, centralized, and supports versioning.

  • Use Managed Identity to grant pod access to Key Vault without storing credentials.
Avoid storing secrets in con g maps or images.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 39. Explain the principle of least privilege in the context of Azure and

```text
DevOps tools.

The Principle of Least Privilege (PoLP) means giving only the access necessary to
perform a task—and nothing more.
In Azure:

  • Don’t give full subscription access if resource group access is enough.
  • Use custom roles if built-in roles are too permissive.
In DevOps tools:
  • Limit pipeline identities to deploy only to required services.
  • Avoid storing secrets in pipelines—use Key Vault or secure stores.
Bene t: Minimizes blast radius if credentials are compromised.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 40. What is Azure Key Vault and how do you use it in CI/CD pipelines securely?

```text
Azure Key Vault is a secure service to store:
  • Secrets (API keys, passwords),
  • Certi cates, and
  • Encryption keys.

Using in CI/CD:
  • Grant pipeline identity (managed identity/service principal) Get/Read access.
  • Use Key Vault secrets in Azure DevOps via Azure Key Vault task or variable
         groups.

  • In GitHub Actions, access secrets via azure/login + azure/keyvault actions
         securely.

Never store secrets directly in YAML or environment variables.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 41. How do you implement role-based access control (RBAC) in Azure?

```text
• RBAC lets you assign roles to users, groups, or service principals with speci c
         permissions.

  • Example: Assign "Reader" role to someone who needs read-only access.

  • Use Azure AD identities and assign roles at different scopes:

           ◦ Subscription
           ◦ Resource Group
           ◦ Resource
Use least privilege: Don’t assign Owner or Contributor unless truly necessary.

if if if if
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 42. How do you secure Azure Storage Account access from public exposure?

```text
1. Disable public access at the storage account level.
  2. Use Private Endpoints to restrict access to a VNet.
  3. Enable rewalls to allow only speci c IPs or VNets.
  4. Use SAS Tokens or Azure AD-based access for secure le access.
  5. Enable soft delete & versioning to recover from accidental deletes.
Always use HTTPS and enable logging for access patterns.
```

<sub>Source: Azure/Azure devops interview guide ; The Ultimate Azure & DevOps Interview Answer Guide</sub>

## 43. Write a Python script that automatically tags all untagged Azure resources in the EngiDock subscription with environment=production and owner=devops-team.

```text
Use the azure-mgmt-resource SDK with Service Principal authentication. The script
     iterates over all resource groups and their resources, checks for missing tags, and applies
     them using the Azure Management API.

   # tag_azure_resources.py — EngiDock resource tagging script
   from azure.identity import DefaultAzureCredential
   from azure.mgmt.resource import ResourceManagementClient
   import logging

   def tag_untagged_resources(subscription_id: str):
         credential = DefaultAzureCredential()
         client = ResourceManagementClient(credential, subscription_id)

         required_tags = {
                "environment": "production",
                "owner": "devops-team",
                "project": "engidock"

         }
         tagged_count = 0

         for resource_group in client.resource_groups.list():
                for resource in client.resources.list_by_resource_group(
                       resource_group.name
                ):
                       existing_tags = resource.tags or {}
                       missing_tags = {
                             k: v for k, v in required_tags.items()
                             if k not in existing_tags
                       }

                       if missing_tags:
                             updated_tags = {**existing_tags, **missing_tags}
                             client.tags.update_at_scope(
                                    resource.id,
                                    {"operation": "Merge", "properties": {"tags": updated_tags}}
                             )
                             logging.info(f"Tagged: {resource.name} with {missing_tags}")
                             tagged_count += 1

         return f"Tagged {tagged_count} resources"

   if __name__ == "__main__":
         result = tag_untagged_resources("your-subscription-id")
         print(result)

•••••• Memory Tip — Inventory Labeling: This script is like a warehouse worker with a label gun. It walks

every shelf (resource group), checks every box (resource), and if a required label is missing, it sticks one
on. DefaultAzureCredential = the worker's employee ID badge.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 44. Write a PowerShell script to create an Azure App Service, deploy the EngiDock app from Azure Container Registry, and configure environment variables — all in one automated script.

```text
PowerShell with Az module is the standard for Windows-based Azure automation. For cross-
     platform, Az PowerShell runs on PowerShell Core (Linux/Mac too). Think of Az commands
     as LEGO commands — each cmdlet does one atomic action.

# deploy-engidock.ps1 — Full App Service deployment script
param(

      [string]$ResourceGroup = "engidock-rg",
      [string]$Location = "eastus",
      [string]$AppName = "engidock-webapp",
      [string]$ImageTag = "latest"
)

# Connect to Azure (uses service principal in CI/CD)
Connect-AzAccount -ServicePrincipal `

      -ApplicationId $env:AZURE_CLIENT_ID `
      -CertificateThumbprint $env:AZURE_CERT `
      -TenantId $env:AZURE_TENANT_ID

# Create Resource Group if it doesn't exist
if (-not (Get-AzResourceGroup -Name $ResourceGroup -ErrorAction SilentlyContinue))
{

      New-AzResourceGroup -Name $ResourceGroup -Location $Location

     Write-Host "✅ Resource group created: $ResourceGroup"

}

# Create App Service Plan
$plan = New-AzAppServicePlan `

      -ResourceGroupName $ResourceGroup `
      -Name "$AppName-plan" `
      -Location $Location `
      -Tier "Standard" -WorkerSize "Small"

# Create Web App with Container
$app = New-AzWebApp `

      -ResourceGroupName $ResourceGroup `
      -Name $AppName `
      -Location $Location `
      -AppServicePlan $plan.Name `
      -ContainerImageName "engidock.azurecr.io/engidock-app:$ImageTag"

# Set App Settings (environment variables)

$appSettings = @{

"FLASK_ENV"                                 = "production"

   "APPLICATIONINSIGHTS_CONNECTION_STRING" = $env:AI_CONNECTION_STRING

   "DB_CONNECTION_STRING"           = $env:DB_CONNECTION_STRING

}

Set-AzWebApp -ResourceGroupName $ResourceGroup `
      -Name $AppName -AppSettings $appSettings

Write-Host "✅ EngiDock deployed to: $($app.DefaultHostName)"

•••••• Memory Tip — Assembly Line Remote Control: PowerShell Az module = a remote control for

Azure. Each New-Az* cmdlet presses a button on the remote. -ErrorAction SilentlyContinue =
"check if already done before pressing the button again" (idempotency).
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 45. What is the difference between ARM Templates and Bicep? EngiDock is starting a new Azure infrastructure project — which should they use and why?

```text
ARM Templates are JSON files that define Azure infrastructure. They work great but JSON is
verbose, hard to read, and doesn't support comments. Bicep is a domain-specific language
(DSL) that compiles down to ARM JSON — think of Bicep as TypeScript and ARM JSON as the
JavaScript it compiles to. Bicep is cleaner, shorter, and easier to maintain.

For EngiDock, I'd choose Bicep for all new projects. It integrates natively with Azure, supports
modules for reusability, has great VS Code extension support, and produces the same result
as ARM JSON after transpilation.

Comparison: ARM Template vs Bicep

SAME RESOURCE (Azure Storage Account):

ARM JSON (30+ lines):

┌─────────────────────────────────────────────────┐

│{                                           │

│ "$schema": "...deploymentTemplate.json#",  │

│ "contentVersion": "1.0.0.0",               │

│ "resources": [{                            │

│   "type": "Microsoft.Storage/storageAccounts", │

│   "apiVersion": "2023-01-01",              │

│   "name": "engidockstorage",               │

│   "location": "[resourceGroup().location]", │

│   "sku": { "name": "Standard_LRS" },       │

│   "kind": "StorageV2"                      │

│ }]                                         │

│}                                           │

└─────────────────────────────────────────────────┘

BICEP (6 lines):

┌─────────────────────────────────────────────────┐

│ resource storage 'Microsoft.Storage/       │

│ storageAccounts@2023-01-01' = {            │

│   name: 'engidockstorage'                  │

│   location: resourceGroup().location       │

│   sku: { name: 'Standard_LRS' }            │

│   kind: 'StorageV2'                        │

│}                                           │

└─────────────────────────────────────────────────┘

Same output. Bicep = 80% less code.

•••••• Memory Tip — Recipe vs Ingredients List: ARM JSON = raw ingredients list with measurements in

grams, millilitres, exact chemical names. Bicep = the same recipe written in plain English for a human
chef. Same dish, easier to cook.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 46. EngiDock's team pushes code to GitHub and wants every merge to main to automatically build the Docker image, run tests, and deploy to Azure App Service. How would you set up the Azure DevOps pipeline?

```text
I would create a YAML-based multi-stage pipeline in Azure DevOps. Think of it like a
     factory assembly line — raw code enters, gets tested, gets packaged, and finally shipped to
     production. Each stage is one station on the line.

Here is how the pipeline is structured for EngiDock:

# azure-pipelines.yml — EngiDock CI/CD Pipeline
trigger:

    branches:
       include:
          - main

variables:
    dockerRegistry: 'engidock.azurecr.io'
    imageName: 'engidock-app'

stages:
    - stage: Build
       jobs:
          - job: BuildAndTest
              pool:
                 vmImage: 'ubuntu-latest'
              steps:
                 - task: UsePythonVersion@0
                    inputs:
                        versionSpec: '3.10'
                 - script: |
                        pip install -r requirements.txt
                        pytest tests/ --junitxml=test-results.xml
                    displayName: 'Run Unit Tests'
                 - task: Docker@2
                    inputs:
                        command: 'buildAndPush'
                        repository: '$(imageName)'
                        containerRegistry: 'ACR-ServiceConnection'
                        tags: '$(Build.BuildId)'

    - stage: Deploy
       dependsOn: Build
       jobs:
          - deployment: DeployToAppService
              environment: 'production'
              strategy:
                 runOnce:
                    deploy:
                        steps:
                           - task: AzureWebApp@1
                              inputs:
                                  azureSubscription: 'EngiDock-ServiceConnection'
                                  appName: 'engidock-webapp'
                                  containers: '$(dockerRegistry)/$(imageName):$(Build.BuildId)'

   •••••• Memory Tip — The Factory Line: trigger = factory whistle (starts the process), Build stage = quality

   check station, Deploy stage = shipping dock. dependsOn means "don't ship until quality check passes."
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 47. How do you deploy a Bicep template in a CI/CD pipeline? Also, what is the difference between Complete and Incremental deployment modes?

```text
Deploy Bicep using Azure CLI in the pipeline with az deployment group create. The --
     mode flag controls how Azure handles existing resources.

     Incremental (default) — Azure only adds/updates resources defined in the template.
     Existing resources NOT in the template are left untouched. Like a painter who only paints
     walls you point to.

     Complete — Azure deletes any resources in the resource group that are NOT in the
     template. Dangerous but ensures the resource group matches the template exactly. Like a
     painter who repaints the entire house and removes anything not in your design.

      # In Azure DevOps pipeline — deploy Bicep
      - task: AzureCLI@2

         displayName: 'Deploy EngiDock Infrastructure'
         inputs:

             azureSubscription: 'EngiDock-ServiceConnection'
             scriptType: 'bash'
             scriptLocation: 'inlineScript'
             inlineScript: |

                az deployment group create \
                   --resource-group engidock-rg \
                   --template-file engidock-infra.bicep \
                   --parameters appName=engidock-webapp environment=prod \
                   --mode Incremental \
                   --what-if # Preview changes before applying

                az deployment group create \
                    --resource-group engidock-rg \
                    --template-file engidock-infra.bicep \
                    --parameters appName=engidock-webapp environment=prod \
                    --mode Incremental

   •••••• Memory Tip — Painter Analogy: Incremental = "paint only the rooms I drew." Complete = "paint

    the entire house AND knock down any rooms not in my drawing." Use Complete only when you want
    100% template-driven infrastructure.

•••••• Section 6: Azure Application Insights
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 48. EngiDock wants to send automated weekly email reminders to students who haven't completed their course. This job runs every Sunday at 9 AM. How would you implement this using Azure Functions?

```text
This is a perfect use case for a Timer Trigger Azure Function. Think of Azure Functions as a
  vending machine — you put in a trigger (coin), it executes the logic (dispenses item), and
  goes back to sleep. You only pay for the execution time, not 24/7 uptime.
  I'd write a Python Azure Function with a Timer Trigger using CRON expression 0 0 9 * * 0
  (every Sunday 9 AM).

   # function_app.py — EngiDock Weekly Reminder Function
   import azure.functions as func
   import logging
   import pyodbc
   from sendgrid import SendGridAPIClient
   app = func.FunctionApp()
   @app.timer_trigger(

          schedule="0 0 9 * * 0", # Every Sunday at 9:00 AM
          arg_name="myTimer",
          run_on_startup=False
   )
   def weekly_reminder(myTimer: func.TimerRequest) -> None:
          logging.info("EngiDock reminder function triggered")

          # Connect to EngiDock Azure SQL and find inactive students
          conn = pyodbc.connect(os.environ['DB_CONNECTION'])
          cursor = conn.cursor()
          cursor.execute("""

                SELECT email, name, course_name
                FROM enrollments
                WHERE last_activity < DATEADD(day, -7, GETDATE())
                AND completed = 0
          """)
          students = cursor.fetchall()

          # Send reminder email via SendGrid
          sg = SendGridAPIClient(os.environ['SENDGRID_KEY'])
          for email, name, course in students:

                sg.send_email(to=email, subject=f"Hey {name}, continue {course}!")

          logging.info(f"Reminders sent to {len(students)} students")

•••••• Memory Tip — Alarm Clock: Azure Functions with Timer Trigger = a smart alarm clock. You set the

 time (CRON), it wakes up, does one task, and goes back to sleep. You don't pay rent for the clock to sit
 there all day.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 49. How do you manage secrets in AKS securely for EngiDock?

```text
The team wants to avoid storing DB passwords in Kubernetes Secrets (which are base64-encoded, not encrypted).
         ANSWER

     Kubernetes Secrets are base64-encoded (easily decoded), not truly encrypted. For
     production, I use the Azure Key Vault Provider for Secrets Store CSI Driver. This mounts
     Azure Key Vault secrets directly as files or environment variables into pods — the secret
     never lives in etcd (Kubernetes storage) as plaintext.

      # SecretProviderClass — maps Key Vault secrets to pod volume
      apiVersion: secrets-store.csi.x-k8s.io/v1
      kind: SecretProviderClass
      metadata:

         name: engidock-keyvault-secrets
      spec:

         provider: azure
         parameters:

             usePodIdentity: "false"
             useVMManagedIdentity: "true"
             keyvaultName: "engidock-keyvault"
             objects: |

                array:
                   -|
                       objectName: db-connection-string
                       objectType: secret

             tenantId: "your-tenant-id"

      # In Pod spec, mount the secret as a volume
      volumes:

         - name: secrets-store
             csi:
                driver: secrets-store.csi.k8s.io
                readOnly: true
                volumeAttributes:
                   secretProviderClass: "engidock-keyvault-secrets"

   •••••• Memory Tip — Safe Deposit Box: Regular K8s Secrets = putting cash under your mattress (anyone

    who breaks in can take it). CSI Driver + Key Vault = bank safe deposit box. The pod checks out the secret
    when it needs it, keeps nothing at home.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 50. EngiDock wants to deploy to staging automatically but needs a manual approval before production goes live. How do you implement this in Azure DevOps?

```text
I use Environments with Approval Gates in Azure DevOps. Go to Pipelines → Environments
   and create two environments: staging and production. On the production environment,
   add an Approval check specifying the approver's email. When the pipeline hits the Deploy-
   to-Production stage, it pauses and sends an email to the approver. Only after they click
   Approve does the deployment proceed.

   In the YAML, you simply reference environment: 'production' — Azure DevOps
   automatically enforces the approval configured on that environment object.

   Pipeline Execution Flow:

      Build ──→ Deploy-Staging ──→ [AUTO: no gate] ──→ Deploy-Production
                                                                                                            ↑

                                                                                               PAUSED HERE

                                                                          •••••• Email sent to: lead@engi
                                                                          ⏳ Waiting for manual appro
                                                                          ✅ Approved → Production de
                                                                          ❌ Rejected → Pipeline fail

                                                                                                      

   •••••• Memory Tip — The Hotel Check-in: Staging is like a hotel lobby — anyone can walk in. Production

   is the VIP floor — you need the manager's key card. Approval gates = the manager's key card check.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 51. Write a Bicep template to deploy EngiDock's App Service with a Standard S1 plan, Application Insights, and link them together.

```text
// engidock-infra.bicep
   param location string = resourceGroup().location
   param appName string = 'engidock-webapp'
   param environment string = 'prod'

   // App Service Plan (the server farm)
   resource appServicePlan 'Microsoft.Web/serverfarms@2023-01-01' = {

      name: '${appName}-plan'
      location: location
      sku: {

          name: 'S1'
          tier: 'Standard'
      }
   }

   // Application Insights for monitoring
   resource appInsights 'Microsoft.Insights/components@2020-02-02' = {

      name: '${appName}-insights'
      location: location
      kind: 'web'
      properties: {

          Application_Type: 'web'
      }
   }

   // App Service — linked to plan and insights
   resource appService 'Microsoft.Web/sites@2023-01-01' = {

      name: appName
      location: location
      properties: {

          serverFarmId: appServicePlan.id
          siteConfig: {

             appSettings: [
                {
                    name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
                    value: appInsights.properties.ConnectionString
                }
                {
                    name: 'FLASK_ENV'
                    value: environment
                }

             ]
          }
      }
   }

   // Output for CI/CD pipeline to use
   output appServiceUrl string = appService.properties.defaultHostName

•••••• Memory Tip — LEGO Blueprint: Each resource block = one LEGO piece. appServicePlan.id

 references another piece by its ID — like connecting LEGO pieces together. The output is the finished
 LEGO's final measurement.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 52. EngiDock's users are complaining about slow page loads on the course catalogue page. How do you use Application Insights to diagnose the performance issue?

```text
Application Insights is like a doctor's stethoscope for your app. I would use the following
  investigative steps:
  Step 1 — Performance Blade: In Azure Portal → Application Insights → Performance, look at
  the Server Response Time for the GET /courses endpoint. Check the p95 and p99 response
  times (95th and 99th percentile).
  Step 2 — End-to-End Transaction: Click on a slow request sample. Application Insights
  shows the full trace: time spent in the API, time in the database query, any external calls. This
  drill-down reveals if the bottleneck is in code or in DB.
  Step 3 — KQL Query for slow requests:

   // KQL — Find slow requests on /courses endpoint
   requests
   | where name contains "/courses"
   | where timestamp > ago(1h)
   | summarize

          avg_duration = avg(duration),

          p95_duration = percentile(duration, 95),
          count = count()
      by name
   | order by p95_duration desc

   // Find exceptions in last 24 hours
   exceptions
   | where timestamp > ago(24h)
   | summarize count() by type, outerMessage
   | order by count_ desc

   // Check dependency (DB) call times
   dependencies
   | where name contains "SQL"
   | where duration > 1000 // > 1 second queries
   | project timestamp, name, duration, data
   | order by duration desc

•••••• Memory Tip — Hospital MRI: App Insights = full body MRI for your app. Performance blade = vital

 signs. End-to-end trace = X-ray of a specific complaint. KQL queries = the radiologist's detailed analysis.
 Each layer gives more detail.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 53. EngiDock's AKS cluster needs to expose the Flask API to the internet with HTTPS and route traffic based on URL path (/api/courses to one service, /api/users to another). How do you configure this?

```text
Use an Ingress Controller (NGINX or Azure Application Gateway Ingress Controller). An
  Ingress is like a smart receptionist at EngiDock's office — visitors (HTTP requests) arrive at
  the front door (Ingress), the receptionist reads the URL (path rules), and sends them to the
  right department (Service/Pod).

   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:

      name: engidock-ingress
      annotations:

          kubernetes.io/ingress.class: "nginx"
          cert-manager.io/cluster-issuer: "letsencrypt-prod"
   spec:
      tls:
          - hosts:

                - api.engidock.com

             secretName: engidock-tls
      rules:

          - host: api.engidock.com
             http:
                paths:
                    - path: /api/courses
                       pathType: Prefix
                       backend:
                          service:
                              name: courses-service
                              port:
                                 number: 80
                    - path: /api/users
                       pathType: Prefix
                       backend:
                          service:
                              name: users-service
                              port:
                                 number: 80

•••••• Memory Tip — Airport Terminal: Ingress Controller = airport. URL paths = flight destinations.

 /api/courses = Gate A. /api/users = Gate B. TLS = security scanner at the entrance. Passengers
 (requests) are routed correctly.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 54. How do you write a PowerShell script to send a Slack notification after every Azure DevOps deployment completes — success or failure?

```text
Use PowerShell's Invoke-RestMethod to call Slack's Incoming Webhook URL. This can be
     added as the final step in any Azure DevOps pipeline or Jenkins post-action block.

# Send-SlackNotification.ps1

param(

   [string]$Status,        # "success" or "failure"

   [string]$BuildNumber,

   [string]$BuildUrl,

   [string]$WebhookUrl = $env:SLACK_WEBHOOK_URL

)

$color = if ($Status -eq "success") { "good" } else { "danger" }

$emoji = if ($Status -eq "success") { "✅" } else { "❌" }

$payload = @{

   attachments = @(

        @{

            color      = $color

            title      = "$emoji EngiDock Deployment #$BuildNumber"

            title_link = $BuildUrl

            text       = "Status: $Status | Build: $BuildNumber"

            footer     = "EngiDock DevOps"

            ts         = [int][DateTimeOffset]::UtcNow.ToUnixTimeSeconds()

        }

             )
      } | ConvertTo-Json -Depth 5
      Invoke-RestMethod -Method POST -Uri $WebhookUrl `

             -ContentType "application/json" -Body $payload
      Write-Host "Slack notification sent: $Status"

   •••••• Memory Tip — Telegram Bot: Invoke-RestMethod = PowerShell sending a WhatsApp message.

    The Slack Webhook URL = your friend's phone number. ConvertTo-Json = formatting the message
    properly before sending. Simple HTTP POST.

⚓ Section 10: Kubernetes Core Concepts
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 55. How do you securely manage secrets like database connection strings and API keys in Azure DevOps pipelines for EngiDock?

```text
Never hardcode secrets in YAML files — that's like writing your house key on the front door. I
  use Azure Key Vault integration with Azure DevOps in two ways:

  Option 1 — Variable Groups linked to Key Vault: In Azure DevOps → Library → Variable
  Groups, link to the EngiDock Key Vault. Secrets auto-sync. In the pipeline, reference as
  $(DB_CONNECTION_STRING).

  Option 2 — Azure Key Vault task inside pipeline: Use the AzureKeyVault@2 task to pull
  secrets at runtime directly into the pipeline's environment variables.

   # Pulling secrets from Key Vault inside pipeline
   steps:

      - task: AzureKeyVault@2
          inputs:
             azureSubscription: 'EngiDock-ServiceConnection'
             KeyVaultName: 'engidock-keyvault'
             SecretsFilter: 'DB-CONNECTION-STRING,RAZORPAY-SECRET'
             RunAsPreJob: true

      - script: |
             # Secret is now available as environment variable
             echo "Deploying EngiDock with secure config"
             flask db upgrade

          env:
             DATABASE_URL: $(DB-CONNECTION-STRING)

•••••• Memory Tip — Locker Room: Key Vault is a locker room. The pipeline is an athlete. It shows its ID

 (Service Connection), unlocks its locker (Key Vault), gets its gear (secrets), and goes to play. Gear never
 leaves the locker room publicly.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 56. EngiDock wants zero-downtime deployments on Azure App Service. The team is nervous about deploying during business hours. What strategy do you recommend?

```text
Deployment Slots are the answer. Azure App Service lets you maintain multiple "slots" —
     think of them as parallel stages of the same theatre. The production slot is the live show.
     The staging slot is the dress rehearsal.
     Workflow: Deploy the new version to the staging slot first, run smoke tests, then do a Slot
     Swap. Azure swaps the routing instantly — users are now hitting the new version with zero
     downtime. If something is wrong, swap back in 30 seconds.

      Deployment Slot Strategy for EngiDock:
      STEP 1: Deploy new Flask version to STAGING slot

                engidock-webapp-staging.azurewebsites.net
                ↓
STEP 2: Run smoke tests on staging URL

STEP 3: All good? Click SWAP

┌──────────────────────────────────────────┐

│ STAGING ←── SWAP ──→ PRODUCTION                          │

│ (new v2)                    (old v1)                     │

└──────────────────────────────────────────┘

After swap:

Production = v2 (new) ← Users see this

Staging = v1 (old) ← Keep as rollback buffer

STEP 4: Bug found? Swap BACK in 30 seconds!

•••••• Memory Tip — TV Channel Switch: Staging is your preview channel. Production is what viewers see.

Slot swap is pressing the channel button — instant. If the show is bad, press back immediately.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 57. When a new user registers on EngiDock, a welcome email + profile thumbnail generation needs to happen asynchronously. How would you design this with Azure Functions?

```text
Use an Azure Service Bus Queue Trigger or Azure Storage Queue Trigger. The Flask app
     (main API) pushes a message to the queue after registration. The Azure Function picks up the
     message and handles background tasks independently — so the user gets their registration
     confirmation instantly without waiting for email sending or image processing.

      EngiDock Registration Flow with Azure Functions:

User Clicks Register

↓

Flask API → saves user to DB → returns 200 OK (instant)

↓

Flask API → drops message in Azure Storage Queue

                      ↓

   [Queue Trigger Azure Function wakes up]

                      ↓

   ┌───────────────────────────────┐

   │ 1. Generate profile thumbnail │

   │ 2. Send welcome email                        │

   │ 3. Create learning dashboard │

   └───────────────────────────────┘

   (All done in background, ~5 seconds)

•••••• Memory Tip — Restaurant Ticket: The Flask API is the waiter. It takes your order (registration), gives

you a receipt (200 OK), and drops the order ticket (queue message) in the kitchen window. The chef
(Azure Function) picks it up and cooks — you don't stand and wait.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 58. You need to do a rolling update for the EngiDock API on AKS from v2.1 to v2.2 with zero downtime. Walk through the process and explain rollback.

```text
Kubernetes rolling update is the default deployment strategy. Instead of shutting all pods
down and restarting (which causes downtime), it replaces pods one-by-one. Think of rotating
tires on a car while it's still moving — new tires replaced one at a time, car keeps rolling.

# Update image via kubectl (triggers rolling update)
kubectl set image deployment/engidock-api \

   flask-api=engidock.azurecr.io/engidock-app:v2.2

# Watch the rolling update live
kubectl rollout status deployment/engidock-api

# If v2.2 has a bug, rollback instantly
kubectl rollout undo deployment/engidock-api

# Rollback to specific revision
kubectl rollout undo deployment/engidock-api --to-revision=3

# Control rolling update speed in deployment spec

strategy:

type: RollingUpdate

rollingUpdate:

maxUnavailable: 1 # max 1 pod down at a time

maxSurge: 1          # max 1 extra pod during update

•••••• Memory Tip — Pit Stop: Rolling update = F1 pit stop. Tires changed one at a time, car never stops.

kubectl rollout undo = reversing into the pit if the new tires are defective.

•••••• Section 5: ARM Templates & Bicep
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 59. EngiDock's Flask web application is hosted on Azure App Service. During a peak sale on a course, response times spiked. How do you configure Auto-scaling to handle traffic bursts?

```text
Azure App Service supports two types of scaling — think of your team size. Scale Up is
     upgrading everyone to a bigger desk (stronger machine). Scale Out is hiring more people
     (more instances). For traffic bursts, Scale Out (horizontal) is the right choice.
     In the Azure Portal → App Service Plan → Scale Out → configure rules:

Auto-Scale Rule for EngiDock:

SCALE OUT (add instances):
   IF CPU% > 70% for 5 minutes
   THEN add 2 instances
   MAX instances: 10

SCALE IN (remove instances):
   IF CPU% < 30% for 10 minutes
   THEN remove 1 instance
   MIN instances: 2

Schedule-based Rule (course launch day):
   Every Monday 9 AM → set minimum = 5
   Every Monday 9 PM → set minimum = 2

Visual:          [App1] [App2]                ← auto added
Normal traffic:  [App1] [App2] [App3] [App4]  ← auto removed
Traffic spike:   [App1] [App2]
Traffic drops:

•••••• Memory Tip — Uber Surge: It's like Uber surge pricing in reverse. More demand → more drivers

(instances) are dispatched. Fewer rides → drivers log off. Azure does this automatically based on the rules
you set.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 60. What is Durable Functions and when would you use it for EngiDock?

```text
Durable Functions extend Azure Functions with stateful workflows. Regular functions
     forget everything between executions (stateless). Durable Functions remember state across
     long-running multi-step processes using an Orchestrator pattern.

     EngiDock Use Case: When a student purchases a premium course bundle, the workflow is: (1)
     Process payment, (2) Wait for payment webhook confirmation (may take 5–10 seconds), (3)
     Unlock course modules, (4) Send enrollment email, (5) Update analytics. This multi-step,
     potentially long-running process is perfect for Durable Functions — the orchestrator
     manages state through all 5 steps without a server running continuously.

   •••••• Memory Tip — Hotel Concierge: Regular Function = a bell boy who runs one errand and forgets

    you. Durable Function = a personal concierge who keeps a notebook, checks on your requests,
    coordinates multiple staff members, and reports back when everything is done.

•••••• Section 4: AKS — Azure Kubernetes Service
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 61. EngiDock uses environment-specific configuration values (like DB URLs, payment gateway keys). Where and how should these be stored for an App Service?

```text
Use App Settings and Connection Strings in App Service (not .env files in the repo). These
     are injected as OS environment variables at runtime. For sensitive values, link the App Setting
     to an Azure Key Vault reference using the syntax
     @Microsoft.KeyVault(SecretUri=...).
     In the App Service → Configuration → Application Settings, add key-value pairs. Flask reads
     them via os.environ.get('DB_URL') just like a local .env file.

   •••••• Memory Tip — Hotel Room Mini-bar: App Settings are like the hotel room's pre-stocked mini-bar

    — configured by management, available to the guest (app) when they check in (start up). The app never
    needs to bring its own supplies.

⚡ Section 3: Azure Functions (Serverless)
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 62. How do you configure custom domain and SSL for EngiDock on Azure App Service?

```text
Three steps: Verify domain ownership → Add custom domain → Bind SSL certificate.
  First, add a TXT or CNAME record in your DNS provider (GoDaddy, Cloudflare) to prove
  domain ownership. Then in Azure Portal → App Service → Custom Domains, add
  Service Managed Certificate (free, auto-renewing) for *.engidock.com.

•••••• Memory Tip — Property Registration: Domain verification = proving you own the land (TXT

 record). SSL binding = putting a security fence (HTTPS lock) around your property.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 63. What are the major offerings of Microsoft Azure Cloud?

```text
Microsoft is a relatively new entrant to Cloud computing with Azure cloud offering. Some of the main products of Microsoft cloud are as follows:

         I. Azure Container Service : This is a cloud computing service fromMicrosoft to run and manage Docker based containers.
        II. StorSimple : It is a Storage solution from Microsoft for Azure cloud.
       III. App Service : By using App Services, users can create Apps for mobile devices as well as websites.
       IV. SQL Database : It is a Cloud based SQL database from Microsoft.
        V. DocumentDB : This is a NoSQL database in cloud by Microsoft.
       VI. Azure Bot Service : We can use Azure Bot Service to create serverless bots that can be scaled up on demand.
      VII. Azure IoT Hub : It is a solution for Internet of Things services in cloud by Microsoft.
```

<sub>Source: adavance interview questions; quetions </sub>

## 64. How do you automate tests in Azure DevOps?

```text
Azure Test Plans for manual and automated test management, unit testing frameworks like NUnit or JUnit integrated
directly into the build pipeline, continuous testing features that run automated tests during build or release, and
publishing results and reports within Azure DevOps for tracking.

                 What is the purpose of Azure Monitor, and how does it work with Azure
       Q193 DevOps?

Azure Monitor provides visibility into application performance, infrastructure health, and usage metrics, and
combined with Azure DevOps and Application Insights, gives teams the insight and alerting needed to catch issues
and improve reliability throughout the development lifecycle.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 65. What is the purpose of using Approval Gates in Azure DevOps?

```text
Approval Gates enforce manual sign-off before a stage proceeds, adding oversight so deployments are verified
against specific criteria by relevant stakeholders, minimizing the risk of an unreviewed change reaching production.

                 What is the significance of using Personal Access Tokens (PAT) in Azure
       Q188 DevOps?

PATs authenticate to Azure DevOps without a username and password, which is especially useful for scripting and
automation. They can be scoped to specific permissions, so managing and securing them carefully -- narrow scope,
reasonable expiration -- matters to avoid unauthorized access.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 66. Explain the concept of Branch Policies in Azure Repos.

```text
Branch Policies enforce rules on how changes reach a branch -- requiring pull requests, code review, or a successful
build before merging -- which maintains code quality and ensures changes are properly reviewed before landing.

                 What is Azure Container Registry (ACR), and how does it integrate with Azure
       Q185 DevOps?

ACR is a managed private Docker registry, and it integrates with Azure Pipelines so container images are built,
pushed, and pulled as part of CI/CD -- a pipeline typically publishes to ACR right after a successful build.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 67. How do you implement security in Azure DevOps?

```text
User and group permission management to control access, service connections to securely link to external services
without exposing raw credentials, Azure Active Directory integration for identity management, and branch policies
with pull request approvals to enforce code quality and security checks before merges.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 68. What is Azure DevOps?

```text
Azure DevOps is Microsoft's cloud-based suite covering the full software development lifecycle -- Azure Repos for
version control, Azure Pipelines for CI/CD, Azure Boards for project management, Azure Artifacts for package
management, and Azure Test Plans for testing, all integrated into one platform.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 69. How do you manage secrets in Azure DevOps?

```text
Azure Key Vault securely stores secrets like passwords and API keys, and the Azure DevOps library can hold
variable groups containing secrets referenced in pipelines -- either way, permissions need to be configured carefully
so only authorized users and services can actually access them.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 70. How do you create and manage Azure DevOps service connections?

```text
In Project Settings under Pipelines, I create a new service connection, choose the type -- Azure Resource Manager,
GitHub, and so on -- provide the authentication details and permissions needed, and then reference that connection
in pipelines for secure access to the external resource.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 71. What are Azure DevOps Extensions, and how do you use them?

```text
Extensions add functionality to Azure DevOps -- integrating third-party tools or adding new features -- available
through the Azure DevOps Marketplace. I install and configure them as needed, and they immediately become
usable features within the existing Azure DevOps environment.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 72. What are Azure DevOps Service Hooks?

```text
Service Hooks integrate Azure DevOps with other services by triggering events on changes -- sending a Slack
notification or triggering a build in Jenkins or GitHub, for example, whenever something like a pull request or
completed build happens in Azure DevOps.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 73. What are the key components of Azure DevOps?

```text
Azure Boards for Kanban-style project tracking, Azure Repos for Git-based source control, Azure Pipelines for build
and release CI/CD, Azure Test Plans for managing tests and defects, and Azure Artifacts for managing and sharing
packages across projects.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 74. What is Azure Bastion?

```text
Azure Bastion provides secure RDP and SSH access to VMs directly through the Azure portal without needing to
assign the VM a public IP at all, which meaningfully reduces the attack surface compared to opening RDP/SSH
directly to the internet.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 75. What are the benefits of using Azure DevTest Labs?

```text
Quick environment setup for testing and development, cost management features to track and cap spending,
reusable templates for consistent environments, and integration with Azure DevOps for automated deployments into
those lab environments.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 76. What is a VPN Gateway in Azure?

```text
A VPN Gateway creates a secure, encrypted connection between an Azure VNet and an on-prem network, which is
the go-to option for hybrid connectivity when a dedicated ExpressRoute circuit isn't justified by the traffic volume or
budget.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 77. What is Azure Monitor Network Insights?

```text
It gives a unified, visual view of network health and topology across Azure resources, which speeds up
troubleshooting by showing connectivity issues and traffic patterns without piecing them together from several
separate tools.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 78. Can you explain the role of Azure Boards in Agile development?

```text
Azure Boards provides Kanban boards, backlogs, sprint planning, and reporting for Agile teams, letting them manage
user stories, tasks, and bugs collaboratively with full visibility throughout the development process.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 79. What is a Route Table in Azure?

```text
Route tables define custom routing rules that control traffic flow within a VNet, letting me override Azure's default
system routes when traffic needs to go through a specific path, like a network virtual appliance.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 80. What is an Application Gateway in Azure?

```text
Application Gateway is a Layer 7 load balancer with built-in Web Application Firewall protection, handling
HTTP/HTTPS routing decisions based on URL path or host, similar in role to an AWS ALB with WAF attached.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 81. What is Azure Front Door?

```text
Front Door is a global, application-layer load balancer and CDN combined, providing fast, secure routing to the
closest healthy backend -- similar in role to AWS Global Accelerator combined with CloudFront.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 82. What is Azure ExpressRoute?

```text
ExpressRoute provides a private, dedicated, high-bandwidth connection between on-prem infrastructure and Azure
that bypasses the public internet -- Azure's direct equivalent to AWS Direct Connect.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 83. What is a Service Endpoint in Azure?

```text
A Service Endpoint extends a VNet's private address space to a specific Azure service, letting resources reach that
service privately without the traffic leaving Azure's backbone network.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 84. What is a DDoS Protection Plan in Azure?

```text
It's Azure's managed protection against distributed denial-of-service attacks, providing enhanced mitigation
capabilities beyond the basic protection every Azure resource gets by default.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 85. What is Azure Traffic Manager?

```text
Traffic Manager is a DNS-based routing service that directs traffic across Azure regions globally, similar in purpose to
Route 53's latency-based or geo-routing policies in AWS.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 86. What is an Azure Private Link?

```text
Private Link provides private connectivity to Azure services over a VNet without that traffic traversing the public
internet, functionally the same purpose as AWS PrivateLink.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 87. What is Azure DNS?

```text
Azure DNS is Microsoft's managed domain hosting service, providing fast, highly available DNS resolution -- the
Azure equivalent of Route 53's hosted zone functionality.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 88. What is a VNet (Virtual Network) in Azure?

```text
A VNet is Azure's equivalent of a VPC -- a private, isolated network where I control IP address space, subnets, and
routing to securely connect and manage resources.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 89. What is a Peering Connection in Azure?

```text
VNet Peering connects two VNets, whether in the same region or across regions, for direct communication,
functioning similarly to AWS VPC Peering.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 90. What is an Azure Public IP Address?

```text
A Public IP resource allows an Azure resource to communicate directly with the internet, similar to an Elastic IP in
AWS.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 91. What is an Azure Pipeline YAML stage?

```text
a

m A major division of a pipeline, containing jobs. Stages run sequentially by default but can be
Ver configured to run in parallel. Each stage can have its own approval requirements.
d Q408. What is an Azure DevOps variable group?
vin A reusable set of variables shared across pipelines. Can be linked to Azure Key Vault to
Ar automatically sync secrets.
by Q409. What is Azure Artifacts?
ed A package management service supporting NuGet, npm, Maven, Python, and Universal Packages.
ar Integrates with Azure Pipelines for publishing build artifacts.
Prep Q410. What is a deployment environment in Azure Pipelines?

A target for deployments (staging, production) with approval checks, deployment history, and
resource tracking (Kubernetes, VMs). Approvers must authorize deployment before it proceeds.
```

<sub>Source: devops interview</sub>

## 92. What is Azure Pipelines condition?

```text
Verm a
Controls when a stage, job, or step runs.

ind condition: and(succeeded(), eq(variables['Build.SourceBranch'],
v 'refs/heads/main'))
by Ar Q421. What is Azure DevOps self-hosted agent?
A build agent you run on your own infrastructure. Used when builds need access to on-premises

ed resources or specific software not available on Microsoft-hosted agents.
par Q422. What is Azure Pipelines matrix strategy?
Pre Runs a job multiple times with different variable combinations — equivalent to GitHub Actions

matrix.

strategy:
   matrix:
      Python38:
         PYTHON_VERSION: '3.8'
      Python311:
         PYTHON_VERSION: '3.11'
```

<sub>Source: devops interview</sub>

## 93. What is Azure DevOps Wiki?

```text
A collaborative documentation space within Azure DevOps. Supports Markdown, code samples,
                                                           a
and diagram rendering. Can be backed by a Git repository.
rm Q430. What is the difference between Classic and YAML pipelines in Azure DevOps?
Ve Classic pipelines are GUI-configured (legacy). YAML pipelines are code-based, stored in the
d repository, reviewable via PRs, and support advanced features like templates and multi-stage
by Arvin deployments. Always use YAML for new pipelines.
Prepared

SECTION 12: GITHUB ACTIONS (25
                  Questions)
```

<sub>Source: devops interview</sub>

## 94. What is the Azure DevOps Publish Test Results task?

```text
red Publishes test results (JUnit, NUnit, xUnit) to Azure DevOps, making them visible in the pipeline
pa run summary with pass/fail trends over time.
Pre Q427. What is dependsOn in Azure Pipelines?

stages:
   - stage: Deploy
      dependsOn: Test
      condition: succeeded('Test')

Defines execution order. A stage won't start until its dependencies complete successfully.
```

<sub>Source: devops interview</sub>

## 95. What is Bicep?

```text
A domain-specific language for Azure infrastructure as code. Compiles to ARM templates. Much
cleaner syntax than JSON ARM templates.

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {

name: 'mystorageaccount'

location: 'eastus'

sku: { name: 'Standard_LRS' }                           a

   kind: 'StorageV2'                                Verm
}
```

<sub>Source: devops interview</sub>

## 96. What is Azure Policy?

```text
ind Enforces organizational standards across Azure resources. Policies can audit, deny, or remediate
rv non-compliant resources. Example: require all resources to have tags, deny creation of non-
by A encrypted storage.
```

<sub>Source: devops interview</sub>

## 97. What is a Managed Identity in Azure?

```text
An automatically managed identity in Azure AD for Azure resources (VMs, AKS pods, Functions).
Eliminates the need for credentials — the resource authenticates to Key Vault and other services
automatically.
```

<sub>Source: devops interview</sub>

## 98. What is Azure Key Vault?

```text
A managed service for storing and accessing secrets, keys, and certificates. Integrates with Azure
Pipelines (variable groups), AKS (CSI driver), and Azure services (managed identity access).
```

<sub>Source: devops interview</sub>

## 99. What is az cli?

```text
Azure's command-line interface for managing all Azure resources.

az login

az aks get-credentials --resource-group myRG --name myAKS

az acr build --registry myACR --image myapp:latest .
```

<sub>Source: devops interview</sub>

## 100. What is Azure Boards?

```text
Work item tracking for Agile development — user stories, tasks, bugs organized into sprints.
Integrates with Azure Repos for linking commits to work items.
```

<sub>Source: devops interview</sub>

## 101. What is an Azure DevOps Service Connection?

```text
A stored connection to an external service (AWS, Kubernetes, Docker Hub, GitHub). Pipelines use
service connections instead of hardcoded credentials.
```

<sub>Source: devops interview</sub>

## 102. How do you centralize logs in a distributed system?

```text
o Use the ELK Stack or Fluentd for log aggregation.
```

<sub>Source: devops over all/1785088617045</sub>

