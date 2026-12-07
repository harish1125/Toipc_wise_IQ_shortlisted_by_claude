# Python Interview Questions

74 unique questions (duplicates across source PDFs removed).

---

## 1. Python program to read log file and print

```text
error count

count = 0
with open("app.log", "r") as f:

       for line in f:
              if "ERROR" in line:
                     count += 1

print("Total ERROR messages:", count)
```

<sub>Source: 2/DevOps Interview Cheat Sheet; docker/Docker_Interview_Questions_Combined; docker/container_interview</sub>

## 2. Python - API Health Check

```text
import requests

url = "https://example.com/health"
response = requests.get(url)

if response.status_code == 200:
       print("Application is Healthy")

else:
       print("Application is Down")
```

<sub>Source: 2/DevOps Interview Scripts</sub>

## 3. How do you instrument the EngiDock Python Flask app to send custom telemetry to Application Insights — like tracking which course is most viewed?

```text
Use the opencensus-ext-azure SDK (or the newer azure-monitor-opentelemetry) to
     send custom events, metrics, and traces from the Flask app code.

      # app.py — Flask with Application Insights SDK
      from azure.monitor.opentelemetry import configure_azure_monitor
      from opentelemetry import trace
      import logging

      # Initialize App Insights (reads connection string from env var)
      configure_azure_monitor()
      tracer = trace.get_tracer(__name__)
      logger = logging.getLogger(__name__)

      @app.route('/api/courses/<int:course_id>')
      def get_course(course_id):

             # Custom span for tracing
             with tracer.start_as_current_span("fetch-course") as span:

                   span.set_attribute("course.id", course_id)

                   course = db.get_course(course_id)

                   # Custom event: track course view in App Insights

                    logger.info("course_viewed", extra={
                          "course_id": course_id,
                          "course_name": course.name,
                          "user_id": session.get("user_id")

                    })
                    return jsonify(course.to_dict())

   •••••• Memory Tip — Fitness Tracker: The SDK is like a fitness tracker on your app's wrist. It automatically

    records heartbeat (requests), and you can tap it to manually log custom activities (custom events) like
    "viewed course", "purchased subscription".

•••••• Section 7: Jenkins CI/CD
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 4. What is Python's role in DevOps?

```text
Python's simplicity and rich ecosystem make it useful for automating infrastructure as code alongside tools like
Terraform and Ansible, scripting steps in CI/CD pipelines, and building monitoring and logging integrations with tools
like Prometheus or Grafana APIs where the built-in tooling doesn't cover a specific need.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 5. How do you handle exceptions in Python scripts for DevOps automation?

```text
try-except blocks around anything that can fail, catching specific exceptions like subprocess.CalledProcessError
rather than a bare except, logging the actual error with useful context, and optionally triggering a retry mechanism for
genuinely transient failures.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 6. Can you explain how Python works with cloud services in DevOps?

```text
Cloud SDKs like Boto3 for AWS let Python interact directly with services -- listing S3 buckets, managing EC2
instances -- which is how I've automated infrastructure provisioning, deployment, and scaling tasks beyond what the
CLI conveniently covers.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 7. Install Python Pip

```text
apt-get install python3-pip
```

<sub>Source: cloud_computing/comands</sub>

## 8. Creating Virtual Environments

```text
● Creating and activating a virtual environment:
python
import os

import subprocess # Create virtual environment subprocess.run(['python3', '-m', 'venv', 'myenv']) # Activate virtual environment (Windows) os.system('myenv\\Scripts\\activate') # Activate virtual environment (Linux/Mac) os.system('source myenv/bin/activate')
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 9. Creating Webhooks

```text
● Using Flask to create a simple webhook: python from flask import Flask, request app = Flask(__name__) @app.route('/webhook', methods=['POST']) def webhook(): data = request.json print('Received data:', data) return 'OK', 200 if __name__ == '__main__': app.run(port=5000)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 10. Using Python for Infrastructure as Code

```text
● Using boto3 for AWS operations:
python
import boto3
ec2 = boto3.resource('ec2') instances = ec2.instances.filter(Filters=[{'Name': 'instance-state-name', 'Values': ['running']}]) for instance in instances:
print(instance.id, instance.state)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 11. Testing Code

```text
● Using unittest for unit testing: python

import unittest
def add(a, b): return a + b
class TestMathFunctions(unittest.TestCase): def test_add(self): self.assertEqual(add(2, 3), 5)
if __name__ == '__main__': unittest.main()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 12. Web Scraping

```text
● Using BeautifulSoup to scrape web pages: python import requests from bs4 import BeautifulSoup response = requests.get('http://example.com') soup = BeautifulSoup(response.content, 'html.parser') print(soup.title.string)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 13. Using pytest for Testing

```text
● Simple test case with pytest: python def add(a, b): return a + b def test_add(): assert add(2, 3) == 5
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 14. Automating Documentation Generation (Using pdoc for Python)

```text
Introduction: This script generates HTML documentation from Python code using
pdoc. It helps automate the process of creating up-to-date documentation from the
source code.
#!/bin/bash

# Generate documentation using pdoc
pdoc --html your-python-module --output-dir docs/

# Optionally, you can zip the generated docs
zip -r docs.zip docs/

# List all cron jobs
crontab -l

# Edit cron jobs
crontab -e

# Remove all cron jobs

crontab -r

# Use a specific editor (e.g., nano)
EDITOR=nano crontab -e

# Cron Job Syntax
# * * * * * command_to_execute
#┬┬┬┬┬
#│││││
# │ │ │ │ └─── Day of the week (0-6, Sunday=0)
# │ │ │ └───── Month (1-12 or JAN-DEC)
# │ │ └─────── Day of the month (1-31)
# │ └───────── Hour (0-23)
# └─────────── Minute (0-59)

# Run a script every minute
* * * * * /path/to/script.sh

# Run a script every 5 minutes
*/5 * * * * /path/to/script.sh

# Run a script every 10 minutes
*/10 * * * * /path/to/script.sh

# Run a script at midnight
0 0 * * * /path/to/script.sh

# Run a script every hour
0 * * * * /path/to/script.sh

# Run a script every 2 hours
0 */2 * * * /path/to/script.sh

# Run a script every Sunday at 3 AM
0 3 * * 0 /path/to/script.sh

# Run a script at 9 AM on the 1st of every month
0 9 1 * * /path/to/script.sh

# Run a script every Monday to Friday at 6 PM
0 18 * * 1-5 /path/to/script.sh

# Run a script on the first Monday of every month
0 9 * * 1 [ "$(date +\%d)" -le 7 ] && /path/to/script.sh

# Run a script on specific dates (e.g., 1st and 15th of the month)
0 12 1,15 * * /path/to/script.sh

# Run a script between 9 AM and 5 PM, every hour
0 9-17 * * * /path/to/script.sh

# Run a script every reboot
@reboot /path/to/script.sh

# Run a script daily at midnight
@daily /path/to/script.sh

# Run a script weekly at midnight on Sunday
@weekly /path/to/script.sh

# Run a script monthly at midnight on the 1st
@monthly /path/to/script.sh

# Run a script yearly at midnight on January 1st
@yearly /path/to/script.sh

# Redirect cron job output to a log file
0 0 * * * /path/to/script.sh >> /var/log/script.log 2>&1

# Run a job only if the previous instance is not running
0 * * * * flock -n /tmp/job.lock /path/to/script.sh

# Run a script with a random delay (0-59 minutes)
RANDOM_DELAY=$((RANDOM % 60)) && sleep $RANDOM_DELAY &&
/path/to/script.sh

# Run a script with environment variables
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
0 5 * * * /path/to/script.sh

# Check cron logs (Ubuntu/Debian)
grep CRON /var/log/syslog

# Check cron logs (Red Hat/CentOS)

grep CRON /var/log/cron

# Restart cron service (Linux)
sudo systemctl restart cron

# Check if cron service is running
sudo systemctl status cron

Python
Python Basics

   ● Run a script: python script.py
   ● Start interactive mode: python
   ● Check Python version: python --version
   ● Install a package: pip install package_name
Create a virtual environment:
python -m venv venv
source venv/bin/activate # On Linux/macOS
venv\Scripts\activate # On Windows
   ● Deactivate virtual environment: deactivate
1. File Operations
    ● Read a file:

       python
       with open('file.txt', 'r') as file:

          content = file.read()
          print(content)
   ● Write to a file:
       python
       with open('output.txt', 'w') as file:
          file.write('Hello, DevOps!')

2. Environment Variables
   ● Get an environment variable:
       python
       import os
       db_user = os.getenv('DB_USER')
       print(db_user)
   ● Set an environment variable:
       python
       import os
       os.environ['NEW_VAR'] = 'value'

3. Subprocess Management
   ● Run shell commands:
       python
       import subprocess

       result = subprocess.run(['ls', '-l'], capture_output=True, text=True)
       print(result.stdout)

4. API Requests
   ● Make a GET request:
       python
       import requests
       response = requests.get('https://api.example.com/data')
       print(response.json())

5. JSON Handling
   ● Read JSON from a file:
       python
       import json
       with open('data.json', 'r') as file:
          data = json.load(file)
          print(data)
   ● Write JSON to a file:
       python
       import json
       data = {'name': 'DevOps', 'type': 'Workflow'}
       with open('output.json', 'w') as file:
          json.dump(data, file, indent=4)

6. Logging

   ● Basic logging setup:

       python

       import logging

       logging.basicConfig(level=logging.INFO)
       logging.info('This is an informational message')

7. Working with Databases

   ● Connect to a SQLite database:

       python

       import sqlite3

       conn = sqlite3.connect('example.db')
       cursor = conn.cursor()
       cursor.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER
       PRIMARY KEY, name TEXT)')
       conn.commit()
       conn.close()

8. Automation with Libraries

   ● Using Paramiko for SSH connections:

       python

       import paramiko

       ssh = paramiko.SSHClient()
       ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
       ssh.connect('hostname', username='user', password='password')

       stdin, stdout, stderr = ssh.exec_command('ls')
       print(stdout.read().decode())
       ssh.close()

9. Error Handling
   ● Try-except block:
       python

       try:
          # code that may raise an exception
          risky_code()

       except Exception as e:
          print(f'Error occurred: {e}')

10. Docker Integration
   ● Using the docker package to interact with Docker:
       python

       import docker

       client = docker.from_env()
       containers = client.containers.list()
       for container in containers:

          print(container.name)

11. Working with YAML Files
   ● Read a YAML file:
       python

       import yaml

       with open('config.yaml', 'r') as file:
          config = yaml.safe_load(file)
          print(config)

   ● Write to a YAML file:

       python
       import yaml
       data = {'name': 'DevOps', 'version': '1.0'}
       with open('output.yaml', 'w') as file:

          yaml.dump(data, file)
12. Parsing Command-Line Arguments

   ● Using argparse:
       python
       import argparse
       parser = argparse.ArgumentParser(description='Process some integers.')
       parser.add_argument('--num', type=int, help='an integer for the accumulator')
       args = parser.parse_args()
       print(args.num)

13. Monitoring System Resources
   ● Using psutil to monitor system resources:
       python
       import psutil
       print(f"CPU Usage: {psutil.cpu_percent()}%")
       print(f"Memory Usage: {psutil.virtual_memory().percent}%")

14. Handling HTTP Requests with Flask
   ● Basic Flask API:
       python

       from flask import Flask, jsonify

       app = Flask( name )

       @app.route('/health', methods=['GET'])
       def health_check():

          return jsonify({'status': 'healthy'})

       if name == ' main ':
          app.run(host='0.0.0.0', port=5000)

15. Creating Docker Containers
   ● Using the Docker SDK to create a container:

       python

       import docker

       client = docker.from_env()
       container = client.containers.run('ubuntu', 'echo Hello World', detach=True)
       print(container.logs())

16. Scheduling Tasks
   ● Using schedule for task scheduling:

       python

       import schedule
       import time

       def job():
          print("Running scheduled job...")

       schedule.every(1).minutes.do(job)

       while True:
          schedule.run_pending()
          time.sleep(1)

17. Version Control with Git

   ● Using GitPython to interact with Git repositories:

       python

       import git

       repo = git.Repo('/path/to/repo')
       repo.git.add('file.txt')
       repo.index.commit('Added file.txt')

18. Email Notifications

   ● Sending emails using smtplib:

       python

       import smtplib
       from email.mime.text import MIMEText

       msg = MIMEText('This is the body of the email')
       msg['Subject'] = 'Email Subject'

       with smtplib.SMTP('smtp.example.com', 587) as server:
          server.starttls()
          server.login('your_username', 'your_password')
          server.send_message(msg)

19. Creating Virtual Environments

   ● Creating and activating a virtual environment:

       python

       import os
       import subprocess

       # Create virtual environment
       subprocess.run(['python3', '-m', 'venv', 'myenv'])
       # Activate virtual environment (Windows)
       os.system('myenv\\Scripts\\activate')
       # Activate virtual environment (Linux/Mac)
       os.system('source myenv/bin/activate')

20. Integrating with CI/CD Tools
   ● Using the requests library to trigger a Jenkins job:
       python
       import requests
       url = 'http://your-jenkins-url/job/your-job-name/build'
       response = requests.post(url, auth=('user', 'token'))
       print(response.status_code)

21. Database Migration
   ● Using Alembic for database migrations:
       bash
       alembic revision -m "initial migration"
       alembic upgrade head

22. Testing Code
   ● Using unittest for unit testing:
       python
       import unittest

       def add(a, b):
          return a + b

       class TestMathFunctions(unittest.TestCase):
          def test_add(self):
             self.assertEqual(add(2, 3), 5)

       if name == ' main ':
          unittest.main()

23. Data Transformation with Pandas

   ● Using pandas for data manipulation:

       python

       import pandas as pd

       df = pd.read_csv('data.csv')
       df['new_column'] = df['existing_column'] * 2
       df.to_csv('output.csv', index=False)

24. Using Python for Infrastructure as Code

   ● Using boto3 for AWS operations:

       python

       import boto3

       ec2 = boto3.resource('ec2')
       instances = ec2.instances.filter(Filters=[{'Name': 'instance-state-name',
       'Values': ['running']}])
       for instance in instances:

          print(instance.id, instance.state)

25. Web Scraping

   ● Using BeautifulSoup to scrape web pages:
       python

       import requests
       from bs4 import BeautifulSoup

       response = requests.get('http://example.com')
       soup = BeautifulSoup(response.content, 'html.parser')
       print(soup.title.string)

26. Using Fabric for Remote Execution
   ● Running commands on a remote server:
       python

       from fabric import Connection

       conn = Connection(host='user@hostname', connect_kwargs={'password':
       'your_password'})
       conn.run('uname -s')
27. Automating AWS S3 Operations
   ● Upload and download files using boto3:
       python

       import boto3

       s3 = boto3.client('s3')

       # Upload a file
       s3.upload_file('local_file.txt', 'bucket_name', 's3_file.txt')

       # Download a file
       s3.download_file('bucket_name', 's3_file.txt', 'local_file.txt')

28. Monitoring Application Logs
   ● Tail logs using tail -f equivalent in Python:
       python
       import time
       def tail_f(file):
          file.seek(0, 2) # Move to the end of the file
          while True:
             line = file.readline()
             if not line:
                time.sleep(0.1) # Sleep briefly
                continue
             print(line)
       with open('app.log', 'r') as log_file:
          tail_f(log_file)

29. Container Health Checks
   ● Check the health of a running Docker container:
       python
       import docker
       client = docker.from_env()
       container = client.containers.get('container_id')
       print(container.attrs['State']['Health']['Status'])

30. Using requests for Rate-Limited APIs
   ● Handle rate limiting in API requests:

       python

       import requests
       import time

       url = 'https://api.example.com/data'
       while True:

          response = requests.get(url)
          if response.status_code == 200:

             print(response.json())
             break
          elif response.status_code == 429: # Too Many Requests
             time.slee
...
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 15. Creating a Custom Python Package

```text
● Structure your project as a package:

    markdown

    my_package/
       ├── init .py
       ├── module1.py
       └── module2.py

● setup.py for packaging:

    python

    from setuptools import setup, find_packages

    setup(
       name='my_package',
       version='0.1',
       packages=find_packages(),
       install_requires=[
          'requests',
          'flask'
       ],

    )
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 16. Creating a REST API with Flask-RESTful

```text
● Building REST APIs with Flask-RESTful:
    python
    from flask import Flask
    from flask_restful import Resource, Api
    app = Flask( name )
    api = Api(app)
    class HelloWorld(Resource):
       def get(self):
          return {'hello': 'world'}
    api.add_resource(HelloWorld, '/')

    if name == ' main ':
       app.run(debug=True)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 17. Using pytest Fixtures for Setup and Teardown

```text
● Create a fixture to manage resources:
    python

    import pytest

    @pytest.fixture
    def sample_data():

       data = {"key": "value"}
       yield data # This is the test data
       # Teardown code here (if necessary)

    def test_sample_data(sample_data):
       assert sample_data['key'] == 'value'
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 18. Using Flask for Webhooks

```text
● Handling incoming webhook requests:
    python
    from flask import Flask, request
    app = Flask( name )
    @app.route('/webhook', methods=['POST'])
    def webhook():
       data = request.json
       print(data)
       return '', 200
    if name == ' main ':
       app.run(port=5000)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 19. Load Testing with locust

```text
● Basic Locust load testing setup:

    python

    from locust import HttpUser, task, between

    class MyUser(HttpUser):
       wait_time = between(1, 3)

       @task
       def load_test(self):

          self.client.get('/')

    # To run, save this as locustfile.py and run: locust
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 20. Using flask-cors for Cross-Origin Resource Sharing

```text
● Allow CORS in a Flask app:
    python

    from flask import Flask
    from flask_cors import CORS

    app = Flask( name )
    CORS(app)

    @app.route('/data', methods=['GET'])
    def data():

       return {"message": "Hello from CORS!"}

    if name == ' main ':
       app.run()
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 21. Implementing OAuth with requests-oauthlib

```text
● Authenticate with an API using OAuth:
    python

    from requests_oauthlib import OAuth1Session

    oauth = OAuth1Session(client_key='YOUR_CLIENT_KEY',
    client_secret='YOUR_CLIENT_SECRET')
    response = oauth.get('https://api.example.com/user')
    print(response.json())
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 22. Using flask to Create a Simple API

```text
● Basic API setup with Flask:
    python
    from flask import Flask, jsonify
    app = Flask( name )
    @app.route('/api/data', methods=['GET'])

    def get_data():
       return jsonify({"message": "Hello, World!"})

    if name == ' main ':
       app.run(debug=True)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 23. Using asyncio for Asynchronous Tasks

```text
● Run multiple tasks concurrently:
    python

    import asyncio

    async def say_hello():
       print("Hello")
       await asyncio.sleep(1)
       print("World")

    async def main():
       await asyncio.gather(say_hello(), say_hello())

    asyncio.run(main())
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 24. Implementing Web Scraping with BeautifulSoup

```text
● Scraping a web page for data:
    python
    import requests
    from bs4 import BeautifulSoup
    response = requests.get('http://example.com')
    soup = BeautifulSoup(response.text, 'html.parser')
    for item in soup.find_all('h1'):
       print(item.text)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 25. Using pytest for Unit Testing

```text
● Writing a simple unit test:
   python

   # test_sample.py
   def add(a, b):

      return a + b

   def test_add():
      assert add(1, 2) == 3
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 26. Using json for Data Serialization

```text
● Convert Python objects to JSON:
    python
    import json
    data = {"key": "value"}
    json_data = json.dumps(data)

    print(json_data)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 27. pip: externally managed environment

```text
DESCRIPTION  pip refuses to install packages system-wide because the Python installation is
ROOT CAUSE   managed by the OS package manager.
CAUSE
SOLUTION     PEP 668 requires pip to respect OS package manager ownership to prevent
             conflicts.

             Trying to pip install on Python managed by apt/dnf without a virtual environment.

                 • Use virtual environment: python3 -m venv .venv && source

                       .venv/bin/activate

                 • Or use --user flag: pip install --user <package>
                 • Or use pipx for CLI tools: pipx install <tool>
                 • Override (not recommended): pip install --break-system-packages

                       <package>

DevOps Shack — Internal Documentation                                                      Page

DevOps Shack | Linux Troubleshooting Guide — 150 Common Errors  2026 Edition
```

<sub>Source: linux_troubleshoot</sub>

## 28. pip: Could not find a version that satisfies requirement

```text
DESCRIPTION  pip cannot find a package version matching the specified requirement in PyPI or
ROOT CAUSE   configured indexes.
CAUSE
SOLUTION     pip queries configured indexes and finds no release matching the version specifier
             and Python version.

             Package name typo, network issue, Python version incompatibility, or private PyPI
             not configured.

                 • Search: pip search <package> or check pypi.org
                 • Specify compatible Python: pip3 install or python3.9 -m pip
                 • Add index: pip install --index-url <url> <package>
                 • Check network/proxy settings
```

<sub>Source: linux_troubleshoot</sub>

## 29. python: ImportError: No module named

```text
DESCRIPTION  Python cannot import a module because it is not installed or not in the Python
ROOT CAUSE   path.
CAUSE
SOLUTION     Python's import system searches sys.path; if the module directory is not there,
             import fails.

             Module not installed, wrong virtual environment, or PYTHONPATH not set.

                 • Install: pip install <module>
                 • Check venv: which python and pip list
                 • Add to path: export PYTHONPATH=/path/to/module:$PYTHONPATH
                 • Use full path to python: /path/to/venv/bin/python script.py
```

<sub>Source: linux_troubleshoot</sub>

## 30. What is GIL? What does it do?Talk to me about the GIL. How does it impact concurrency in Python?

```text
What kinds of applications does it impact
                more than others?

                Ans.Python's GIL is intended to serialize access to interpreter internals from
                different threads. On multi-core systems, it means that multiple threads can't
                effectively make use of multiple cores. (If the GIL didn't lead to this problem,
                most people wouldn't care about the GIL - it's only being raised as an issue
                because of the increasing prevalence of multi-core systems.)
                Note that Python's GIL is only really an issue for CPython, the reference
                implementation. Jython and IronPython don't have a GIL. As a Python
                developer, you don't generally come across the GIL unless you're writing a C
                extension. C extension writers need to release the GIL when their extensions do
                blocking I/O, so that other threads in the Python process get a chance to run.
```

<sub>Source: python/python interviwe questions</sub>

## 31. How do you iterate over a list and pull element indices at the same time?

```text
You are looking for the enumerate function. It takes each element in a
                sequence (like a list) and sticks it's location right before it. For example:
                >>>my_list = ['a','b','c']
                >>>list(enumerate(my_list))
                >>>[(0,'a'),(1,'b'),(2,'c')]
                Note that enumerate() returns an object to be iterated over, so wrapping it in
                list() just helps us see what enumerate() produces.

                An example that directly answers the question is given below

                my_list =['a','b','c']
               for i,char in enumerate(my_list):

                      print i,char
               The output is:

               0a
                1b
               2c

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 9
```

<sub>Source: python/python interviwe questions</sub>

## 32. Is python strongly typed or weakly typed language?

```text
Strong.

              In a weakly typed language a compiler / interpreter will sometimes change the
              type of a variable. For example, in some languages (like JavaScript) you can add
              strings to numbers 'x' + 3 becomes 'x3'. This can be a problem because if you
              have made a mistake in your program, instead of raising an exception execution
              will continue but your variables now have wrong and unexpected values. In a
              strongly typed language (like Python) you can't perform operations inappropriate
              to the type of the object - attempting to add numbers to strings will fail. Problems
              like these are easier to diagnose because the exception is raised at the point
              where the error occurs rather than at some other, potentially far removed, place.
```

<sub>Source: python/python interviwe questions</sub>

## 33. How do we share global variables across modules in Python?

```text
We can create a config file and store the entire global variable to be
                shared across modules in it. By simply importing config, the entire global
                variable defined will be available for use in other modules.

                For example I want a, b & c to share between modules. config.py :

                a=0
                b=0
                c=0
                module1.py:
                import config
                config.a =1
                config.b =2
                config.c=3
                print "value of a is %d, value of b is %d, value of c is %d" % (config.a, config
                .b, config.c)
                ------------------------------------------------------------------------
                output of module1.py will be “value of a is 1, value
                of b is 2, value of c is 3”
```

<sub>Source: python/python interviwe questions</sub>

## 34. How do I get a list of all files (and directories) in a given directory in Python?

```text
Following is one possible solution there can be other similar ones:-
                import os
               for dirname,dirnames,filenames in os.walk('.'):
                      # print path to all subdirectories first
                      for subdirname in dirnames:
                             print os.path.join(dirname,subdirname)
                      # print path to all for filenames.
                      for filename in filenames:
                             print os.path.join(dirname,filename)
                      # Advanced usage:
                        # editing the 'dirnames' list will stop os.walk()
                        # from recursing into there.

                      if '.git'in dirnames:
                             # don't go into any .git directories.
                             dirnames.remove('.git')
```

<sub>Source: python/python interviwe questions</sub>

## 35. How is memory managed in Python?

```text
Memory management in Python involves a private heap containing all
               Python objects and data structures. Interpreter takes care of Python heap and
               the programmer has no access to it. The allocation of heap space for Python
               objects is done by Python memory manager. The core API of Python provides
               some tools for the programmer to code reliable and more robust program. Python
               also has a built-in garbage collector which recycles all the unused memory.

               The gc module defines functions to enable /disable garbage collector:
               gc.enable() -Enables automatic garbage collection. gc.disable
               ()-Disables automatic garbage collection
```

<sub>Source: python/python interviwe questions</sub>

## 36. Why is not all memory freed when python exits?

```text
Objects referenced from the global namespaces of Python modules are not
                always de-allocated when Python exits. This may happen if there are circular
                references. There are also certain bits of memory that are allocated by the C
                library that are impossible to free (e.g. a tool like the one Purify will complain
                about these). Python is, however, aggressive about cleaning up memory on exit
                and does try to destroy every single object. If you want to force Python to delete
                certain things on de-allocation, you can use the at exit module to register one or
                more exit functions to handle those deletions.
```

<sub>Source: python/python interviwe questions</sub>

## 37. What is a docstring?

```text
docstring is the documentation string for a function. It can be accessed by
                >> function_name.__doc__

           45) Given the list below remove the repetition of an element.
                Ans. words =['one','one','two','three','three','two']

                A bad solution would be to iterate over the list and checking for copies
                somehow and then remove them.

                A very good solution would be to use the set type. In a Python set, duplicates
                are not allowed.

                So, list(set(words)) would remove the duplicates.
```

<sub>Source: python/python interviwe questions</sub>

## 38. Do sets, dictionaries and tuples also support comprehensions?

```text
Sets and dictionaries support it. However tuples are immutable and
              have generators but not comprehensions.

              Set Comprehension:
               r = {x for x in range(2,101)
               if not any(x%y==0 for y in range(2,x))}
              Dictionary Comprehension:
               {i:j for i,j in {1:'a',2:'b'}.items()}

              Since, {1:'a',2:'b'}.items() returns a list of 2-Tuple.
               i is the first element of tuple j is the second.

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 3
```

<sub>Source: python/python interviwe questions</sub>

## 39. What is Pickling and unpickling?

```text
Pickle is a standard module which serializes & de-serializes a python
                 object structure. pickle module accepts any python object converts it into a
                 string representation & dumps it into a file(by using dump() function) which can
                 be used later, process is called pickling. Whereas unpickling is process of
                 retrieving original python object from the stored string representation for use.

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 12
```

<sub>Source: python/python interviwe questions</sub>

## 40. When is not a good time to use python generators?

```text
Use list instead of generator when:

     1- You need to access the data multiple times (i.e. cache the results instead of
     recomputing them)
     2- You need random access (or any access other than forward sequential order):
     3- You need to join strings (which requires two passes over the data)
     4- You are using PyPy which sometimes can't optimize generator code as much
     as it can with normal function calls and list manipulations.

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 4
```

<sub>Source: python/python interviwe questions</sub>

## 41. Is python statically typed or dynamically typed?

```text
Dynamic.

              In a statically typed language, the type of variables must be known (and usually
              declared) at the point at which it is used. Attempting to use it will be an error. In
              a dynamically typed language, objects still have a type, but it is determined at
              runtime. You are free to bind names (variables) to different objects with a
              different type. So long as you only perform operations valid for the type the
              interpreter doesn't care what type they actually are.
```

<sub>Source: python/python interviwe questions</sub>

## 42. What is the difference between lists and tuples explain with its usage?

```text
First list are mutable while tuples are not, and second tuples can be hashed
                e.g. to be used as keys for dictionaries. As an example of their usage, tuples are
                used when the order of the elements in the sequence matters e.g. a geographic
                coordinates, "list" of points in a path or route, or set of actions that should be
                executed in specific order. Don't forget that you can use them a dictionary keys. For
                everything else use lists
```

<sub>Source: python/python interviwe questions</sub>

## 43. How can we pass optional or keyword parameters from one function to another in Python?

```text
Gather the arguments using the * and ** specifiers in the function's
                parameter list. This gives us positional arguments as a tuple and the keyword
                arguments as a dictionary. Then we can pass these arguments while calling
                another function by using * and **:
                >>> def fun1(a,*tup,**keywordArg):
                                  keywordArg['width']='23.3c'
                                  fun2(a, *tup,**keywordArg)
```

<sub>Source: python/python interviwe questions</sub>

## 44. What are generators in Python?

```text
A generator is simply a function which returns an object on which you can
    call next, such that for every call it returns some value, until it raises a Stop
    Iteration exception, signaling that all values have been generated. Such an
    object is called an iterator.

    Normal functions return a single value using return, just like in Java. In Python,
    however, there is an alternative, called yield. Using yield anywhere in a function
    makes it a generator.
```

<sub>Source: python/python interviwe questions</sub>

## 45. How can I find methods or attributes of an object in Python?

```text
Built-in dir() function of Python ,on an instance shows the instance variables
                as well as the methods and class attributes defined by the instance's class and
                all its base classes alphabetically. So by any object as argument to dir() we can
                find all the methods & attributes of the object’s class

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 5
```

<sub>Source: python/python interviwe questions</sub>

## 46. What is the usage of “self” in python?

```text
“Self” is a variable that represents the instance of the object to itself. In
                most of the object oriented programming languages, this is passed to the
                methods as a hidden parameter that is defined by an object. But, in python it is
                passed explicitly. It refers to separate instance of the variable for individual
                objects. The variables are referred as “self.xxx”.
```

<sub>Source: python/python interviwe questions</sub>

## 47. What is the difference between range and xrange functions?

```text
Range returns a list while xrange returns an xrange object which take the
                same memory no matter of the range size. In the first case you have all items
                already generated (this can take a lot of time and memory). In Python 3
                however, range is implemented with xrange and you have to explicitly call the
                list function if you want to convert it to a list.
```

<sub>Source: python/python interviwe questions</sub>

## 48. Explain the role of repr function.

```text
Python can convert any value to a string by making use of two functions
                repr() or str(). The str() function returns representations of values which are
                human-readable, while repr() generates representations which can be read by
                the interpreter.

                repr() returns a machine-readable representation of values, suitable for
                an exec command.
```

<sub>Source: python/python interviwe questions</sub>

## 49. What is map?

```text
The syntax of map is: map(aFunction,aSequence)
                The first argument is a function to be executed for all the elements of the
                iterable given as the second argument. If the function given takes in more than
                1 arguments, then many iterables are given.

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 10
```

<sub>Source: python/python interviwe questions</sub>

## 50. Explain how to copy an object in Python.?

```text
There are two ways in which objects can be copied in python. Shallow
                 copy & Deep copy. Shallow copies duplicate as minute as possible whereas
                 Deep copies duplicate everything.
                 If a is object to be copied then …
                  -copy.copy(a) returns a shallow copy of a.
                  -copy.deepcopy(a) returns a deep copy of a.
```

<sub>Source: python/python interviwe questions</sub>

## 51. When should you use generator expressions vs. list comprehensions in Python and vice-versa?

```text
Iterating over the generator expression or the list comprehension will do the
                same thing. However, the list comp will create the entire list in memory first while
                the generator expression will create the items on the fly, so you are able to use it
                for very large (and also infinite!) sequences.
```

<sub>Source: python/python interviwe questions</sub>

## 52. What is the purpose of #!/usr/bin/python on the first line in the above code? Is there any advantage?

```text
By specifying #!/usr/bin/python you specify exactly which interpreter will
              be used to run the script on a particular system.This is the hardcoded path to
              the python interpreter for that particular system. The advantage of this line is that
              you can use a specific python version to run your code.
```

<sub>Source: python/python interviwe questions</sub>

## 53. Python - How do you make a higher order function in Python?

```text
A higher-order function accepts one or more functions as input and returns
                a new function. Sometimes it is required to use function as data To make high
                order function , we need to import functools module The functools.partial()
                function is used often for high order function.
```

<sub>Source: python/python interviwe questions</sub>

## 54. What is namespace in Python?

```text
In Python, every name introduced has a place where it lives and can be
                hooked for. This is known as namespace. It is like a box where a variable
                name is mapped to the object placed. Whenever the variable is searched out,
                this box will be searched, to get corresponding object.
```

<sub>Source: python/python interviwe questions</sub>

## 55. What are the rules for local and global variables in Python?

```text
If a variable is defined outside function then it is implicitly global.If variable is
              assigned new value inside the function means it is local.If we want to make it
              global we need to explicitly define it as global. Variable referenced inside the
              function are implicit global.
```

<sub>Source: python/python interviwe questions</sub>

## 56. What is a negative index in Python?

```text
Python arrays and list items can be accessed with positive or negative
              numbers. A negative Index accesses the elements from the end of the list
              counting backwards.

              Example:
              a=[1,2,3]

              print a[-1]
              print a[-2]
              Outputs:
```

<sub>Source: python/python interviwe questions</sub>

## 57. What is the output of the following program?

```text
list =['a','b','c','d','e']
  print list[10:]

Ans.Output: []
 The above code will output [], and will not result in an IndexError.
As one would expect, attempting to access a member of a list using an
index that exceeds the number of members results in an IndexError.
```

<sub>Source: python/python interviwe questions</sub>

## 58. Print the length of each line in the file ‘file.txt’ not including any whitespaces at the end of the lines?

```text
With open("filename.txt","r") as f1:
                            print len(f1.readline().rstrip())
                rstrip() is an inbuilt function which strips the string from the right end of spaces or
                tabs (whitespace characters).
```

<sub>Source: python/python interviwe questions</sub>

## 59. What can you use Python generator functions for?

```text
One of the reasons to use generator is to make the solution clearer for
    some kind of solutions.

    The other is to treat results one at a time, avoiding building huge lists of results
    that you would process separated anyway.
```

<sub>Source: python/python interviwe questions</sub>

## 60. What are Python decorators?

```text
A Python decorator is a specific change that we make in Python syntax to
                alter functions easily.

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 11
```

<sub>Source: python/python interviwe questions</sub>

## 61. How does Python's list.sort work at a high level? Is it stable?

```text
What's the runtime?
Ans.In early python-versions, the sort function implemented a modified
version of quicksort. However, it was deemed unstable and as of 2.3 they
switched to using an adaptive mergesort algorithm.
```

<sub>Source: python/python interviwe questions</sub>

## 62. How to check if string A is substring of string B?

```text
The easiest way is to use the in operator.
                         >> ‘abc’ in ‘abcdefg’: True

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 8
```

<sub>Source: python/python interviwe questions</sub>

## 63. What is __init__.py?

```text
It is used to import a module in a directory, which is called
               package import.

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 6
```

<sub>Source: python/python interviwe questions</sub>

## 64. What is PEP8?

```text
PEP8 is a coding convention (a set of recommendations) how to write your
                Python code in order to make it more readable and useful for those after you.
```

<sub>Source: python/python interviwe questions</sub>

## 65. How to append to a string in Python?

```text
The easiest way is to use the += operator. If the string is a list of
                character, join() function can also be used.
```

<sub>Source: python/python interviwe questions</sub>

## 66. Print contents of a file ensuring proper error handling?

```text
try:
      with open('filename','r')as f:
      print f.read()
except IOError:
      print "No such file exists"
```

<sub>Source: python/python interviwe questions</sub>

## 67. What is the python syntax for switch case statements?

```text
Python doesn’t support switch­case statements. You can use if-else
              statements for this purpose.
```

<sub>Source: python/python interviwe questions</sub>

## 68. Does Python support Multithreading?

```text
Yes

P y t h o n P r e p a r a t i o n G u i d e p o w e r e d b y w w w . p y t h o n - f a q . c o m Page 7
```

<sub>Source: python/python interviwe questions</sub>

## 69. How to convert a string to lowercase in Python?

```text
use lower() function.
                Example:
                         s ='MYSTRING' prints.lower()
```

<sub>Source: python/python interviwe questions</sub>

## 70. Print the index of a specific item in a list?

```text
use the index() function
                          >>>["foo","bar","baz"].index('bar')
```

<sub>Source: python/python interviwe questions</sub>

## 71. What does this list comprehension do:

```text
[x**2 for x in range(10) if x%2==0]

Ans.Creates the following list:[0,4,16,36,64]
```

<sub>Source: python/python interviwe questions</sub>

## 72. What type of a language is python? Interpreted or Compiled?

```text
Python is an interpreted, interactive, object-oriented programming
```

<sub>Source: python/python interviwe questions</sub>

## 73. Create a unicode string in python with the string “This is a test string”?

```text
some_variable = u'This is a test string'
```

<sub>Source: python/python interviwe questions</sub>

## 74. How do you write Python scripts for DevOps automation?

```text
Give a real example.

Category: Technical — Python Scripting
I use Python extensively for operational automation — from AWS/Azure SDK (boto3/azure-sdk)
scripts to custom CLI tools and Lambda functions for event-driven automation.

Example — Python script to identify and stop idle EC2 instances:

            import boto3
            from datetime import datetime, timezone

ec2 = boto3.client('ec2', region_name='us-east-1')
cw = boto3.client('cloudwatch')

            def get_idle_instances(threshold=5.0, days=7):

instances = ec2.describe_instances(Filters=[{'Name':'instance-state-name','Values':['running']}])
idle = []
for r in instances['Reservations']:
for i in r['Instances']:
iid = i['InstanceId']
metrics = cw.get_metric_statistics(
Namespace='AWS/EC2', MetricName='CPUUtilization',
Dimensions=[{'Name':'InstanceId','Value':iid}],
StartTime=datetime.now(timezone.utc).replace(days=-days),
EndTime=datetime.now(timezone.utc),
Period=86400, Statistics=['Average'])
avg = sum(p['Average'] for p in metrics['Datapoints']) / max(len(metrics['Datapoints']),1)
if avg < threshold:
idle.append(iid)
return idle

Real-Time Example: This script ran as a Lambda on a daily schedule via EventBridge. It
identified 23 idle instances in staging environments, saving $4,200/month in EC2 costs.
```

<sub>Source: top20devopsquestions</sub>

