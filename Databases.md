# Databases Interview Questions

36 unique questions (duplicates across source PDFs removed).

---

## 1. How do you plan and execute a zero-downtime infrastructure migration (e.g., moving a cluster or database)?

```text
Run old and new environments in parallel, replicate data continuously to the new system, gradually shift traffic
(via DNS weighting or load balancer rules) while monitoring error rates, and keep the old environment as a
fallback until the new one is proven stable under full production load.
```

<sub>Source: 100devopsinterview</sub>

## 2. Implement Backup Strategy

```text
• ✅ Schedule regular backups for:
         o Databases (RDS, MySQL, MongoDB, etc.)
         o Persistent volumes and storage
         o Configuration files, manifests, IaC (Terraform, Helm charts)

• ✅ Store backups offsite or in a different region
• ✅ Automate backups and verify backup integrity
```

<sub>Source: 2/devops-interview-part-04</sub>

## 3. Can you tell me something about Memcached?

```text
Memcached is an open-source and free in-memory object caching system that has
high performance and is distributed and generic in nature. It is mainly used for
speeding the dynamic web applications by reducing the database load.

Memcached can be used in the following cases:

      Profile caching in social networking domains like Facebook.
      Web page caching in the content aggregation domain.
      Profile tracking in Ad targeting domain.
      Session caching in e-commerce, gaming, and entertainment domain.
      Database query optimization and scaling in the Location-based services domain.
Benefits of Memcached:

      Using Memcached speeds up the application processes by reducing the hits to a
      database and reducing the I/O access.
      It helps in determining what steps are more frequently followed and helps in
      deciding what to cache.

                                                                                                 DevOps Interview Questions

Some of the drawbacks of using Memcached are:

      In case of failure, the data is lost as it is neither a persistent data store nor a
      database.
      It is not an application-specific cache.
      Large objects cannot be cached.
```

<sub>Source: Important DevOps Interview Questions</sub>

## 4. How do you store DB passwords securely?

```text
The secrets will be stored in AWS Secrets Manager and will be fetched directly using CSI driver
```

<sub>Source: Kubernetes/ScenarioBased-K8s</sub>

## 5. What are the large-scale databases available in Cloud?

```text
In Cloud computing scale is not a limit. So there are very large-scale databases available from cloud providers. Some of these are:

         I. Amazon DynamoDB : Amazon Web Services (AWS) provides a NoSQL web service called DynamoDB that provides highly
              available and partition tolerant database system. It has a multi-master design. It uses synchronous replication across multiple
              datacenters. We can easily integrate it with MapReduce and Elastic MapReduce of AWS.

        II. Google Bigtable : This is a very large-scale high performance cloud based database option from Google. It is available on Google
              Cloud. It can be scaled to peta bytes. It is a Google proprietary implementation. In Bigtable, two arbitrary string values, row key
              and column key, and timestamp are mapped to an arbitrary byte array. In Bigtable MapReduce algorithm is used for modifying and
              generating the data.

       III. Microsoft Azure SQL Database : Microsoft Azure provides cloud based SQL database that can be scaled very easily for
              increased demand. It has very good security features and it can be even used to build multi-tenant apps to service multiple
              customers in cloud.
```

<sub>Source: adavance interview questions; quetions </sub>

## 6. What are the options for open source NoSQL database in a Cloud environment?

```text
Most of the cloud-computing providers support Open Source NoSQL databases. Some of these databases are:
         I. Apache CouchDB : It is a document based NoSQL database from Apache Open Source. It is compatible with Couch
              Replication Protocol. It can communicate in native JSON and can store binary data very well.

        II. HBase : It is a NoSQL database for use with Hadoop based software. It is also available as Open Source from Apache. It is a
              scalable and distributed Big Data database.

       III. MongoDB : It is an open source database system that offers a flexible data model that can be used to store various kinds of data.
              It provides high performance and always-on user experience.
```

<sub>Source: adavance interview questions; quetions </sub>

## 7. How databases in Cloud computing are different from traditional databases?

```text
In a Cloud environment, companies often use different kind of data to store. There are data like email, images, video, pdf, graph etc. in a Cloud
environment. To store this data often NoSQL databases are used.

A NoSQL database like MongoDB provides storage and retrieval of data that cannot be stored efficiently in a traditional RDBMS.

Database like Neo4J provides features to store graph data like Facebook, LinkedIn etc. in a cloud environment.

Hadoop like database help in storing Big Data based information. It can handle very large-scale information that is generated in a large-scale
environment.
```

<sub>Source: adavance interview questions; quetions </sub>

## 8. If I am running on my DB Instance a Multi-AZ deployments, can I use to the stand by the DB Instance for read or write a operation along with to primary DB instance?

```text
Primary db instance does not working.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 9. WHAT IS DBMS (DATABASE MANAGEMENT SYSTEM)?

```text
DBMS IS A COLLECTION OF PROGRAMME WHICH ENABLE ITS USERS TO ACCESS DATABASE, MANIPULATE
DATA, REPORTING/REPRESENTING OF DATA.

IMPORTANT TYPES OF DATABASES :-

    - RELATIONAL DATABASE
    - NON-RELATIONAL DATABASE

RELATIONAL DATABASE (SQL DB)

A RELATIONAL DATABASE IS A TYPE OF DATABASE THAT ORGANIZES AND STORES DATA IN A STRUCTURED
FORMAT.

- A RELATIONAL DATABASE IS A DATA STRUCTURE THAT ALLOWS YOU TO LINK INFORMATION FROM
    DIFFERENT ‘TABLES’ OR DIFFERENT TYPES OF DATA BUCKET.

- TABLES ARE RELATED TO EACH OTHER.
- ALL FIELDS MUST BE FILLED.
- BEST SUITED FOR OLTP (ONLINE TRANSACTIONAL PROCESSING).
- RELATIONAL DATABASES: MYSQL, ORACLE DBMS, IBM DB2

               Name  Age Location Contact
                  X
                  Y  21          India 12345623
                  Z
                     23          China 21345612
- ROW
- COLUMN             34          USA 32345634

- A ROW OF A TABLE IS ALSO CALLED RECORD. IT CONTAINS THE SPECIFIC INFORMATION OF EACH
    INDIVIDUAL ENTRY IN THE TABLE.

- EACH TABLE HAS ITS OWN PRIMARY KEY.
- A SCHEMA (DESIGN OF A DATABASE) IS USED TO STRICTLY DEFINES, TABLE, COLUMN, INDEXES AND

    RELATION BETWEEN TABLES.
- RELATIONAL DB ARE USUALLY USED IN ENTERPRISES APPLICATION/SCENARIO.

    EXCEPTION IN MYSQL, WHICH IS USED FOR WEB APPLICATION.
- CANNOT SCALE OUT HORIZONTALLY.
- VIRTUALLY ALL RELATIONAL DB USES SQL.

Roll no  Name     Branch
  101     Ajay      EC
  102    Abhay      CS
  103    Sonu        IT

Roll no  Subject  Grade
  101     Math      A
  102     ENG       A+
  103      SCI       B

Roll no  Add. Contact
  102    USA 11111111
         UK 22222222

         IN       Null

Subject  Teacher
 Math    Rakesh
 ENG     Suresh
  SCI    Mukesh

LAB:

    1. LAUNCH AN UBUNTU EC2 INSTANCE.
    2. ALLOW MYSQL/AURORA – PORT NO 3306 IN THE SECURITY GROUP.
    3. CREATE A RDS MYSQL DATABASE INSTANCE.
    4. CONNECT YOUR UBUNTU SERVER VIA SSH.
    5. UPDATE AND INSTALL THE MYSQL-SERVER CLIENT ON YOUR UBUNTU MACHINE.
    6. NOW CONNECT TO YOUR MYSQL DATABASE/INSTANCE

         MYSQL -H “ENDPOINT-NAME-OF-SQL-DB” -U “USERNAME” -P
         ENTER YOUR PASSWORD WHICH YOU HAVE CREATED, WHEN U LAUNCHED THE SQL-DB.
    7. CREATE ONE DATABASE - CREATE DATABASE DATABASENAME;
```

<sub>Source: aws/AWS Guide</sub>

## 10. SHOW DATABASES;

```text
9. USE DATABASENAME; (TO SWICH INTO DATABASE)
10. NOW-

CREATE TABLE USERS (

       USER_ID INT PRIMARY KEY,

      USERNAME VARCHAR(50),

      EMAIL VARCHAR(100),
      CREATED_AT TIMESTAMP
     );
```

<sub>Source: aws/AWS Guide</sub>

## 11. A database is experiencing performance issues. How do you troubleshoot?

```text
Investigation Steps:
```

<sub>Source: aws/AWS Interview Q&A For Top MNCs; aws/AWS interview Q&A Asked in MNC</sub>

## 12. When you delete your DB instance what will happen to your backups and DB snapshots?

```text
When a DB instance is deleted, RDS retains the user-created DB snapshot along with all
other manually created DB snapshots. Also automated backups are deleted and only
manually created DB Snapshots are retained.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 13. Is this advisable to keep your Standby-Database instance in the same zone where your primary instance is running?

```text
Yes, you can keep
B. Possible only for MySQL instance
C. No, not recommended for any kind of DB instance
D. Recommended only for MS-SQL instance
The answer is: C
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 14. Can you use the Standby DB instance for read and write along with your Primary DB instance?

```text
Standby server cannot be used in parallel with primary server unless your Primary
instance goes down.
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 15. How are reserved instances different from on-demand DB instances?

```text
Reserved instances and on-demand instances are exactly the same when it
     comes to function. They only differ in how they are billed.
     Reserved instances are purchased as one-year or three-year reservations, and
     in return you get very low hourly based pricing when compared to the on-
     demand instances that are billed on an hourly basis.
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) ; aws/AWS interview Guide; aws/Aws-5</sub>

## 16. What is pgBouncer?

```text
erm A lightweight connection pooler for PostgreSQL. Maintains a pool of persistent database
V connections and multiplexes application connections onto them — critical when running many
d Kubernetes pods.
rvin Q543. What is a read replica?
by A A copy of the primary database that handles read-only queries. Reduces load on the primary,

improves read performance, and provides a standby for failover. AWS RDS Multi-AZ provides

ed automatic failover.
par Q544. What is database sharding?
Pre Horizontally partitioning data across multiple database instances. Each shard contains a subset of

data (e.g., users 1-1M on shard 1, 1M-2M on shard 2). Enables horizontal scaling beyond single-

node limits.
```

<sub>Source: devops interview</sub>

## 17. What is a database migration rollback strategy?

```text
Write backward-compatible migrations so both old and new code versions can run against the
same schema simultaneously. Use feature flags to control which code path runs. Never drop
columns in the same release that removes the code using them.
```

<sub>Source: devops interview</sub>

## 18. How do you roll back a bad database migration?

```text
Verm 1. If backward-compatible migration: redeploy old app code — it works with new schema.
```

<sub>Source: devops interview</sub>

## 19. How do you optimize database performance in DevOps?

```text
o Indexing, caching, and database partitioning.
```

<sub>Source: devops over all/1785088617045</sub>

## 20. Database Cheat Sheet

```text
Databases are essential for CI/CD pipelines, monitoring, logging, and cloud automation. DevOps engineers interact with databases to store configurations, manage infrastructure state, and automate deployments. This guide covers SQL, NoSQL, and cloud databases with relevant DevOps commands and use cases.
Database Automation for DevOps
Why Automate Databases in DevOps? ✔ Eliminate manual work in database provisioning, backup, and monitoring ✔ Ensure consistency across environments (dev, staging, production) ✔ Reduce downtime with automated backups and performance monitoring ✔ Enable CI/CD pipelines to manage database migrations
1. SQL Databases (MySQL, PostgreSQL, MariaDB) Database Management SHOW DATABASES; -- List all databases

CREATE DATABASE db_name; -- Create a database DROP DATABASE db_name; -- Delete a database USE db_name; -- Select a database
User Management CREATE USER 'devops'@'localhost' IDENTIFIED BY 'password'; GRANT ALL PRIVILEGES ON db_name.* TO 'devops'@'localhost'; SHOW GRANTS FOR 'devops'@'localhost'; FLUSH PRIVILEGES;
Table Management SHOW TABLES; CREATE TABLE users (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(100), email VARCHAR(100) UNIQUE); DROP TABLE users;

Database Backups & Restore mysqldump -u root -p db_name > backup.sql mysql -u root -p db_name < backup.sql
pg_dump -U postgres db_name > backup.sql psql -U postgres -d db_name -f backup.sql

Redis redis-cli SET key "value"; GET key; DEL key; FLUSHALL;
3. Database Automation for DevOps Terraform for AWS RDS provider "aws" { region = "us-east-1"

}
resource "aws_db_instance" "default" { identifier = "devops-db" engine = "mysql" instance_class = "db.t3.micro" allocated_storage = 20 username = "admin" password = "password" }
Docker Database Containers docker run -d --name mysql-container -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 mysql:latest docker run -d --name postgres-container -e POSTGRES_PASSWORD=root -p 5432:5432 postgres:latest docker run -d --name mongo-container -p 27017:27017 mongo:latest
Database Monitoring with Prometheus & Grafana ✔ Install mysqld_exporter for MySQL metrics ✔ Use pg_exporter for PostgreSQL monitoring ✔ Connect Prometheus to Redis Exporter

Automating MySQL Setup with Ansible - name: Install MySQL and Configure Database hosts: db_servers become: yes tasks:
- name: Install MySQL Server apt: name: mysql-server state: present
- name: Start MySQL Service service: name: mysql state: started enabled: yes
- name: Create MySQL Database mysql_db: name: devops_db state: present

- name: Create MySQL User mysql_user: name: devops_user password: DevOps@123 priv: "devops_db.*:ALL" state: present
ansible-playbook -i inventory mysql-setup.yml
Automating Database Backup & Restore with Jenkins groovy pipeline {
agent any environment {
MYSQL_ROOT_PASSWORD = credentials('mysql-root-pass') } stages {
stage('Backup Database') { steps { sh 'mysqldump -u root -p$MYSQL_ROOT_PASSWORD devops_db >
/var/backups/devops_db.sql'

} } stage('Restore Database') {
steps { sh 'mysql -u root -p$MYSQL_ROOT_PASSWORD devops_db <
/var/backups/devops_db.sql' }
} } }
✔ Store mysql-root-pass as a credential in Jenkins ✔ Run the pipeline to schedule automated backups
Monitoring MySQL Performance with Prometheus & Grafana wget https://github.com/prometheus/mysqld_exporter/releases/download/v0.14.0/mysql d_exporter-0.14.0.linux-amd64.tar.gz tar xvf mysqld_exporter-0.14.0.linux-amd64.tar.gz mv mysqld_exporter /usr/local/bin/
mysqld_exporter --config.my-cnf=/etc/.my.cnf &

scrape_configs: - job_name: 'mysql' static_configs:
- targets: ['localhost:9104']
docker-compose up -d
Deploying MongoDB for DevOps Pipelines with Docker version: '3.8' services: mongo:
image: mongo container_name: mongodb restart: always environment: MONGO_INITDB_ROOT_USERNAME: admin MONGO_INITDB_ROOT_PASSWORD: DevOps@123 ports: - "27017:27017"
docker-compose up -d

docker-compose down
Automating DynamoDB for Terraform State Storage aws dynamodb create-table --table-name TerraformState \
--attribute-definitions AttributeName=id,AttributeType=S \ --key-schema AttributeName=id,KeyType=HASH \ --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
aws dynamodb scan --table-name TerraformState
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 21. Working with Redis

```text
● Basic operations with Redis using redis-py: python import redis r = redis.StrictRedis(host='localhost', port=6379, db=0) # Set a key r.set('foo', 'bar') # Get a key print(r.get('foo'))
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 22. Database Migration

```text
● Using Alembic for database migrations: bash alembic revision -m "initial migration" alembic upgrade head
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 23. Using sqlalchemy for Database Interaction

```text
● Define a model and perform CRUD operations:

    python

    from sqlalchemy import create_engine, Column, Integer, String
    from sqlalchemy.ext.declarative import declarative_base
    from sqlalchemy.orm import sessionmaker

    Base = declarative_base()

    class User(Base):
          tablename = 'users'

       id = Column(Integer, primary_key=True)
       name = Column(String)
    engine = create_engine('sqlite:///example.db')
    Base.metadata.create_all(engine)
    Session = sessionmaker(bind=engine)
    session = Session()
    # Create
    new_user = User(name='Alice')
    session.add(new_user)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 24. Using sqlite3 for Lightweight Database Management

```text
● Basic SQLite operations:
    python
    import sqlite3
    conn = sqlite3.connect('example.db')
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS users (id INTEGER
    PRIMARY KEY, name TEXT)''')
    c.execute("INSERT INTO users (name) VALUES ('Alice')")
    conn.commit()
    for row in c.execute('SELECT * FROM users'):
       print(row)
    conn.close()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 25. Implementing Redis Caching with redis-py

```text
● Basic operations with Redis:
    python
    import redis
    r = redis.StrictRedis(host='localhost', port=6379, db=0)
    # Set and get value
    r.set('key', 'value')
    print(r.get('key').decode('utf-8'))
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 26. Database Migration with Alembic

```text
● Script to initialize Alembic migrations:
    python
    from alembic import command
    from alembic import config
    alembic_cfg = config.Config("alembic.ini")
    command.upgrade(alembic_cfg, "head")
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 27. Using dotenv for Environment Variables

```text
● Load environment variables from a .env file:
    python

    from dotenv import load_dotenv
    import os

    load_dotenv()

    database_url = os.getenv('DATABASE_URL')
    print(database_url)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 28. Databases

```text
• SQL Databases (MySQL, PostgreSQL,
  MariaDB)
• NoSQL Databases
• Database Automation for DevOps
```

<sub>Source: aws/AWS Guide; devops over all/DevOps Cheat Sheet-3</sub>

## 29. How to Update locate DB ?

```text
cd/var/lib/mlocate
updatedb
```

<sub>Source: linux/inux interview q</sub>

## 30. MySQL: Too many connections

```text
DESCRIPTION     MySQL refuses new connections because the maximum connection count is
ROOT CAUSE      reached.
CAUSE
SOLUTION        MySQL maintains a global connection pool limited by max_connections;
                exceeding it returns error 1040.

                Application connection leak, connection pool misconfigured, or max_connections
                too low.

                    • Check: SHOW STATUS LIKE "Threads_connected"
                    • Increase: SET GLOBAL max_connections = 500
                    • Set permanently in my.cnf: max_connections=500
                    • Implement connection pooling (ProxySQL, PgBouncer)
                    • Fix connection leaks in application code
```

<sub>Source: linux_troubleshoot</sub>

## 31. PostgreSQL: FATAL: role does not exist

```text
DESCRIPTION     A connection to PostgreSQL fails because the specified database role is not
ROOT CAUSE      defined.
CAUSE
                PostgreSQL authentication maps connection user to pg_roles; an unknown role is
                rejected.

                Role not created, connecting as wrong user, or pg_hba.conf misconfiguration.

DevOps Shack — Internal Documentation                                Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition

SOLUTION     • Create role: CREATE ROLE <rolename> LOGIN;
             • Check roles: \du in psql
             • Check pg_hba.conf allows connection for role
             • Ensure application uses correct username
```

<sub>Source: linux_troubleshoot</sub>

## 32. MongoDB: Not primary or slave

```text
DESCRIPTION  A write operation to a MongoDB replica set member fails because it is not the
ROOT CAUSE   primary.
CAUSE
SOLUTION     MongoDB replica sets enforce that writes go to the primary; secondaries return
             this error for writes.

             Connecting to secondary directly, primary election in progress, or application not
             using replica set URI.

                 • Use replica set connection string:

                       mongodb://host1,host2,host3/db?replicaSet=rs0

                 • Check primary: rs.status() in mongo shell
                 • Configure readPreference correctly for reads
                 • Wait for election to complete if primary changed
```

<sub>Source: linux_troubleshoot</sub>

## 33. PostgreSQL: could not connect to server: No such file or

```text
directory

DESCRIPTION  The psql client cannot connect to PostgreSQL because the UNIX socket file
ROOT CAUSE   does not exist.
CAUSE
SOLUTION     PostgreSQL creates a UNIX socket in /var/run/postgresql/ by default; if the
             server is not running, no socket exists.

             PostgreSQL service not running, or socket directory path mismatch.

                 • Start service: systemctl start postgresql
                 • Check socket: ls /var/run/postgresql/
                 • Specify host explicitly: psql -h 127.0.0.1 -p 5432
                 • Check service logs: journalctl -u postgresql
```

<sub>Source: linux_troubleshoot</sub>

## 34. MySQL: Table is crashed

```text
DESCRIPTION  A MySQL table is in a crashed state and cannot be read or written.
ROOT CAUSE
             The MyISAM storage engine (and sometimes InnoDB) can mark a table as
CAUSE        crashed when it detects structural inconsistency.
SOLUTION
             Power failure during write, disk error, or MySQL killed during table operation.

                 • Repair: REPAIR TABLE <table>;
                 • Or: myisamchk -r /var/lib/mysql/<db>/<table>.MYI
                 • For InnoDB: set innodb_force_recovery=1 to 6 incrementally
                 • Restore from backup for severe corruption
```

<sub>Source: linux_troubleshoot</sub>

## 35. Redis: NOAUTH Authentication required

```text
DESCRIPTION  A Redis command fails because the client has not authenticated with the required
ROOT CAUSE   password.
CAUSE
SOLUTION     Redis requirepass enforces password authentication; unauthenticated clients
             receive NOAUTH error.

             Password set in redis.conf but client not sending AUTH command.

                 • Authenticate: AUTH <password>
                 • Configure client with password in connection string
                 • Check redis.conf requirepass setting
                 • Use ACL for fine-grained access control in Redis 6+
```

<sub>Source: linux_troubleshoot</sub>

## 36. BEHAVIORAL: How do you handle disagreements with developers about infrastructure decisions?

```text
Category: Behavioral — Collaboration / Communication
I approach disagreements by focusing on data, business outcomes, and mutual education —
not on being right.

- I first listen fully to understand the developer's requirements and constraints.
- I explain the infrastructure implications (security, cost, reliability) with concrete examples — not
just 'best practices.'
- I document the pros and cons of each approach and let the data drive the decision.
- When still unresolved, I involve an architect or senior stakeholder with full context presented
objectively.

Real-Time Example: A dev team wanted to use a single shared database for all microservices
to 'save time.' I documented the risks (noisy neighbor problem, blast radius, schema coupling)
with examples from past incidents. I proposed a middle ground: a shared PostgreSQL server
with separate databases per service, managed by Terraform, meeting both the cost goal and
the isolation requirement. The team adopted it and it became the company standard.
```

<sub>Source: top20devopsquestions</sub>

